# Step 04: RTOS 基礎 — スーパーループからプリエンプティブ・スケジューラまで

> 前提: [Step 02](./step02_hardware_nrf52840.md)、[Step 03](./step03_hardware_adv360_board.md) / 所要時間目安: 4〜6 時間 / 難易度: ★★★☆☆

## 学習目標

- ベアメタルの **スーパーループ**（QMK 型）と **RTOS**（ZMK/Zephyr 型）の違いを、キーボードが同時にこなす仕事（スキャン・BLE・USB・LED）を例に説明できる
- **優先度ベースのプリエンプティブ・スケジューリング**、協調（cooperative）スレッド、タイムスライスの違いを説明できる
- Cortex-M4 における **割込み（NVIC）**、**PendSV によるコンテキストスイッチ**、例外スタックフレームの流れを図で説明できる
- セマフォ・ミューテックス・メッセージキュー・イベントなどの **同期プリミティブ** の使い分けと、**優先度逆転** とその対策（優先度継承）を説明できる
- **ティックレス** カーネル、ソフトウェアタイマ、スタック / ヒープ / 静的確保の違いを説明できる
- キー押下から PC に届くまでの **遅延予算**（デバウンス・スキャン・BLE 接続間隔・USB ポーリング）を見積もれる

---

## 1. なぜキーボードに OS が要るのか

### 1.1 キーボードがやっていること

Adv360 Pro の左手（central）は、ざっと次の仕事を **同時に** こなしています。

| 仕事 | 時間的な要求 | 担当（ZMK/Zephyr） |
|---|---|---|
| キーマトリクスのスキャンとデバウンス | 1 ms 周期（押下中） | kscan ドライバ + `k_work_delayable` |
| キーマップ評価（レイヤー、hold-tap、combo） | イベント駆動、タイムアウト付き（例: 200 ms tapping-term） | ZMK イベントマネージャ |
| BLE ホスト接続（PC へ HID レポート） | 接続イベントごと（7.5〜15 ms 程度） | Zephyr BT Host + Controller |
| BLE split 接続（右手からキー位置受信） | 接続イベントごと（7.5 ms） | Zephyr BT + ZMK split |
| USB HID | 1 ms ポーリング | Zephyr USB device stack |
| RGB / バックライト / インジケータ | 50 ms ごとのアニメーション等 | ZMK underglow（低優先度ワークキュー） |
| 設定の保存（Flash 書込み） | 遅延 OK、ただし数十 ms ブロックし得る | Zephyr settings + NVS |
| アイドル検出・省電力 | 1 s ごと | `k_timer` + ワーク |

特に **BLE のリンク層（Controller）** は、無線のタイミングをマイクロ秒単位で守らなければ接続が切れます。これを他の処理と共存させるのが RTOS の役目です。

### 1.2 スーパーループ（ベアメタル）

QMK に代表されるベアメタル方式では、`main()` の無限ループで仕事を順番に呼びます。

```c
/* 概念的なスーパーループ（QMK の keyboard_task() に近い考え方） */
int main(void) {
    init_all();
    while (1) {
        matrix_scan();        /* キースキャン */
        process_keys();       /* キーマップ処理 */
        usb_task();           /* USB HID 送信 */
        led_task();           /* LED 更新 */
        /* 何もなければすぐ次の周回へ */
    }
}
```

| 長所 | 短所 |
|---|---|
| 単純。デバッグしやすい | 1 つの仕事が長引くと **全部が遅れる**（例: LED アニメの重い計算） |
| オーバーヘッドが小さい | 時間制約の厳しい仕事（無線）を入れにくい |
| 有線 USB キーボードには十分 | 「待つ」処理を書くとループ全体が止まるので、状態機械で書く必要がある |
| | 何もしないときも回り続けがち（省電力に不利） |

> QMK も割込みや ChibiOS（RTOS）の上で動く構成がありますが、キーボード処理そのものは基本的にメインループ駆動です。ここでは「概念モデル」として比較しています。

### 1.3 RTOS

RTOS では、仕事を **スレッド**（タスク）や **ワークアイテム** に分け、**スケジューラ** が「今いちばん優先度の高い実行可能なもの」に CPU を渡します。

```text
            ┌────────────── スケジューラ ──────────────┐
            │  実行可能リスト（優先度順）              │
            │   BT Controller(高) → BT RX → sysworkq → │
            │   main → lowprio_work_q → idle(最低)     │
            └──────────────────────────────────────────┘
                 ▲ 割込み・タイマ満了・同期オブジェクトで「起こされる」
```

| 長所 | 短所 |
|---|---|
| 高優先度の仕事が **低優先度の仕事を中断（プリエンプト）** できる | スレッドごとのスタック RAM が必要 |
| 「待つ」を自然に書ける（`k_sleep`, `k_sem_take`） | 競合状態・デッドロック・優先度逆転といった並行性バグ |
| 何もなければ idle スレッドで CPU を止められる（省電力） | 学習コスト |
| BLE スタックなど既存の大規模ソフトを統合しやすい | |

ZMK が Zephyr を選んだ最大の理由は、**BLE スタック・USB スタック・ドライバ群・省電力管理** を一式持っていることです（Step 01）。

---

## 2. スレッドとスケジューリング

### 2.1 スレッドの状態

```mermaid
stateDiagram-v2
    [*] --> Ready: k_thread_create / 静的定義
    Ready --> Running: スケジューラが選択
    Running --> Ready: より高優先度がReadyに（プリエンプト）<br/>k_yield / タイムスライス満了
    Running --> Waiting: k_sleep / k_sem_take / k_msgq_get など
    Waiting --> Ready: タイムアウト / give / put
    Running --> Suspended: k_thread_suspend
    Suspended --> Ready: k_thread_resume
    Running --> [*]: return / k_thread_abort
```

- **Running**: CPU で実行中（シングルコアなので常に 1 つ）
- **Ready**: 実行できるが CPU 待ち
- **Waiting (Pending)**: 何かを待っている（時間、セマフォ、キューなど）

### 2.2 優先度ベースのプリエンプション

「Ready の中で最も優先度の高いスレッドが常に走る」のが原則です。

```text
優先度
 高 │            ┌──BT RX──┐
    │            │         │
    │  ┌─main─┐  │         │  ┌─main(続き)─┐
    │  │      │  │         │  │            │
 低 │──┘      └──┘         └──┘            └──idle──
    └──────────────────────────────────────────────► 時間
              ▲ 無線受信割込みが BT RX スレッドを Ready にする
                → main はその場で中断され、BT RX が先に走る
```

### 2.3 協調（cooperative）とプリエンプティブ

Zephyr では優先度の **数値が小さいほど高優先度** で、さらに符号で 2 種類に分かれます（Step 05 で詳述）。

| 種類 | 優先度値 | 性質 |
|---|---|---|
| 協調スレッド | 負（-16〜-1 が既定） | 自分から待つ / yield するまで **他スレッドにプリエンプトされない**（割込みは入る） |
| プリエンプティブスレッド | 0 以上（0〜14 が既定） | より高い優先度のスレッドが Ready になると即座に中断される |

既定値は `zephyr/kernel/Kconfig` の `NUM_COOP_PRIORITIES=16`、`NUM_PREEMPT_PRIORITIES=15` です。

協調スレッドは「処理の途中で他のスレッドに割り込まれない」ので、共有データの扱いが楽になる一方、長い処理を書くと他のスレッドを止めてしまいます。**Zephyr のシステムワークキュー（`sysworkq`）は既定で優先度 -1 の協調スレッド** です（`CONFIG_SYSTEM_WORKQUEUE_PRIORITY` の既定 -1）。ZMK のキー処理の多くはこの上で走るため、**ワークハンドラで長時間ブロックしてはいけない** という ZMK のコーディング上の注意につながります。

### 2.4 タイムスライス（ラウンドロビン）

同じ優先度のプリエンプティブスレッドが複数 Ready のとき、一定時間ごとに交代させるのがタイムスライスです。Zephyr では `CONFIG_TIMESLICING=y` が既定ですが `CONFIG_TIMESLICE_SIZE=0`（既定）なので **実質無効** で、同優先度間は「自分から待つまで走り続ける」動きになります（`kernel/sched.c` の `k_sched_time_slice_set()` で実行時に変更可能）。

### 2.5 他のスケジューリング方式との比較

| 方式 | 説明 | 例 |
|---|---|---|
| 固定優先度プリエンプティブ | 優先度は静的、高いものが常に勝つ | Zephyr（既定）、FreeRTOS |
| EDF（Earliest Deadline First） | 締切の近いものから | Zephyr `CONFIG_SCHED_DEADLINE`（オプション） |
| ラウンドロビン | 順番に一定時間ずつ | タイムスライス |
| 協調のみ | 自分から譲るまで切り替えない | 古い組込み OS、Zephyr の協調スレッド |
| 公平スケジューラ | CPU 時間を公平に配分 | Linux CFS（汎用 OS） |

キーボードのように「無線は絶対に遅らせない、LED は遅れてもよい」という **重要度の差がはっきりした** システムには、固定優先度が素直に合います。

---

## 3. 割込みと NVIC

### 3.1 割込みの基本

**割込み（IRQ）** は、ハードウェアが「今すぐ CPU に知らせたいこと」を通知する仕組みです。CPU は今の命令列を中断し、**ISR（割込みサービスルーチン）** を実行し、終わったら元に戻ります。

Cortex-M4 の **NVIC**（Nested Vectored Interrupt Controller）は次を提供します（Step 02 の 2.2）。

- 各 IRQ の有効 / 無効、ペンディング状態
- 優先度（nRF52840 は **3 ビット = 8 段階**、`nrf52840.dtsi` の `arm,num-irq-priority-bits = <3>`）
- **ネスト**: 高優先度の割込みは、低優先度の ISR 実行中にも割り込める
- **テールチェイン**: ISR 終了時に次の保留中割込みがあれば、復帰処理を省いて直接次へ

### 3.2 Zephyr における割込み優先度

Zephyr の Cortex-M 移植（ARMv7-M）は、最上位の優先度を **フォールト / SVC 用に予約** し、ドライバが指定した優先度にオフセットを加えて NVIC に設定します（`include/zephyr/arch/arm/cortex_m/exc.h` の `_IRQ_PRIO_OFFSET`）。

```c
/* include/zephyr/arch/arm/cortex_m/exc.h（抜粋） */
#define _IRQ_PRIO_OFFSET (_EXCEPTION_RESERVED_PRIO + _EXC_SVC_PRIO)
#define IRQ_PRIO_LOWEST (BIT(NUM_IRQ_PRIO_BITS) - (_IRQ_PRIO_OFFSET) - 1)
#define _EXC_PENDSV_PRIO 0xff
```

- nRF のペリフェラルは Devicetree で `interrupts = <番号 NRF_DEFAULT_IRQ_PRIORITY>` と書かれ、`NRF_DEFAULT_IRQ_PRIORITY` は `nrf_common.dtsi` で **1** です。
- **PendSV は最低優先度（0xff）** に設定されます（`arch/arm/include/cortex_m/exc.h` の `NVIC_SetPriority(PendSV_IRQn, _EXC_PENDSV_PRIO)`）。これがコンテキストスイッチの鍵です（次節）。

> BLE Controller の無線関連割込み（RADIO, RTC0, TIMER0 など）は、Zephyr の BT Controller 実装が別途高い優先度を設定します。具体的な値は Controller の Kconfig に依存するため、本ステップでは扱いません（Step 14）。

### 3.3 ISR でやってよいこと・いけないこと

| やってよい | やってはいけない |
|---|---|
| レジスタを読んでフラグを立てる | 長い計算、ループ |
| `k_sem_give`, `k_msgq_put(K_NO_WAIT)`, `k_work_submit` | `k_sleep`, `k_msleep`, `k_sem_take(K_FOREVER)` など **待つ API** |
| `k_timer_start` | ミューテックスの取得 |
| ログ（遅延ロギングなら軽い） | Flash の書込み、BLE 送信など重い処理 |

原則は **「ISR では最小限のことだけをして、残りはスレッドやワークに任せる」**（**遅延処理 / deferred processing**、Linux の top half / bottom half と同じ考え方）です。ZMK の kscan ドライバは、行ピンの GPIO 割込みを受けたら割込みを止めて `k_work_reschedule()` するだけで、実際のスキャンはワークキュー上で行います（Step 03 の 3.4、Step 05 で詳述）。

---

## 4. Cortex-M のコンテキストスイッチ

### 4.1 コンテキストとは

スレッドを中断して後で再開するには、そのスレッドの **CPU 状態** を保存しておく必要があります。

| 保存対象 | 保存者 |
|---|---|
| R0–R3, R12, LR, PC, xPSR | 例外進入時に **ハードウェアが自動で** スタックに積む（例外スタックフレーム） |
| R4–R11 | ソフトウェア（Zephyr の PendSV ハンドラ）が `struct _callee_saved` に保存 |
| PSP（プロセススタックポインタ） | ソフトウェア |
| S16–S31 など FPU レジスタ | FPU を使うスレッドのみ（`CONFIG_FPU_SHARING` 時） |

Cortex-M には 2 本のスタックポインタがあります。

- **MSP**（Main Stack Pointer）: 割込み / 例外ハンドラが使う（Zephyr の ISR スタック、`CONFIG_ISR_STACK_SIZE` 既定 2048）
- **PSP**（Process Stack Pointer）: スレッドが使う（スレッドごとに別スタック）

### 4.2 PendSV による切り替え

Zephyr（ARM）は切り替えを **PendSV 例外** で行います。

```c
/* arch/arm/core/cortex_m/swap.c（抜粋） */
int arch_swap(unsigned int key)
{
    ...
    /* set pending bit to make sure we will take a PendSV exception */
    SCB->ICSR |= SCB_ICSR_PENDSVSET_Msk;

    /* clear mask or enable all irqs to take a pendsv */
    ...
}
```

```mermaid
sequenceDiagram
    participant T1 as スレッドA（PSP_A）
    participant HW as Cortex-M ハードウェア
    participant ISR as 割込みハンドラ（MSP）
    participant PSV as PendSV ハンドラ<br/>(swap_helper.S z_arm_pendsv)
    participant T2 as スレッドB（PSP_B）
    T1->>HW: 実行中に GPIO 割込み発生
    HW->>HW: R0-R3,R12,LR,PC,xPSR を PSP_A に自動保存
    HW->>ISR: ISR 実行（k_work_submit 等でBをReadyに）
    ISR->>HW: 「より高優先度がReady」→ PendSV をペンディング
    HW->>PSV: 他の割込みがすべて終わってから PendSV（最低優先度）
    PSV->>PSV: R4-R11 と PSP_A を A の TCB に保存
    PSV->>PSV: 次のスレッド B を選び、R4-R11 と PSP_B を復元
    PSV->>HW: 例外リターン（EXC_RETURN）
    HW->>T2: PSP_B から R0-R3… を自動復元し B を再開
```

**PendSV を最低優先度にする理由**: 割込みがネストしている途中でスレッドを切り替えると、ネストした ISR のスタック状態が壊れます。最低優先度にしておけば、**すべての ISR が終わった最後** に 1 回だけ切り替えが起きるので安全かつ効率的です。

### 4.3 SysTick と nRF52840 の場合

多くの Cortex-M RTOS は **SysTick**（コア内蔵タイマ）で周期的な「ティック」割込みを起こし、時間管理やタイムスライスを行います。

**しかし nRF52840 上の Zephyr は SysTick を使いません。** `nrf52840.dtsi` で `&systick { status = "disabled"; }` となっており、代わりに **RTC1**（32.768 kHz の低消費電力カウンタ）をシステムタイマにしています（`drivers/timer/nrf_rtc_timer.c` の `#define RTC NRF_RTC1`）。

| | SysTick | nRF RTC1 |
|---|---|---|
| クロック | CPU クロック（64 MHz） | LFCLK 32.768 kHz |
| System ON アイドル時 | HFCLK が必要 → 電力大 | LFCLK だけで動く → **数 µA** |
| 分解能 | 高い | 約 30.5 µs |
| Zephyr での使用 | nRF では無効 | `CONFIG_SYS_CLOCK_HW_CYCLES_PER_SEC=32768` |

電池で何週間も動くキーボードにとって、この違いは決定的です。

---

## 5. 時間管理: ティックとティックレス

### 5.1 ティック方式

従来の RTOS は、たとえば 1 ms ごとに必ずティック割込みを起こし、カウンタを進めてタイムアウトを調べます。**何もすることがなくても 1 秒に 1000 回 CPU が起きる** ため、省電力に不利です。

### 5.2 ティックレス

Zephyr は既定で **ティックレス**（`CONFIG_TICKLESS_KERNEL=y`、対応ハードでは既定）です。

```text
ティック方式:   |  |  |  |  |  |  |  |  |  |  |  |    ← 毎ティック起床
ティックレス:   |                    |              |    ← 次のタイムアウトの時刻にだけ起床
                ^ k_sleep(100ms)     ^ 起床         ^ 次のタイマ
```

- カーネルは「次に満了するタイムアウト」を計算し、RTC1 の比較レジスタ（CC）にその時刻をセットして CPU を止めます（`WFI`）。
- nRF52840 では、ティックレス時 `CONFIG_SYS_CLOCK_TICKS_PER_SEC` が 32768 になり、1 ティック = RTC の 1 カウント ≈ 30.5 µs です（`soc/arm/nordic_nrf/Kconfig.defconfig` の `default 128 if !TICKLESS_KERNEL` / `default 32768`。Zephyr 汎用の既定 10000 を nRF 用に上書き）。

### 5.3 ソフトウェアタイマ

RTOS は 1 つのハードウェアタイマの上に、多数の **ソフトウェアタイマ**（タイムアウトキュー）を載せます。

- Zephyr の `k_timer`: 満了時のコールバックは **ISR コンテキスト**（`kernel/timer.c` の `z_timer_expiration_handler` から `expiry_fn` を呼ぶ）。重い処理はワークに回す。
- Zephyr の `k_work_delayable`: 時間が来たらワークキューに投入される（スレッドコンテキストで実行）。
- `k_sleep` / API のタイムアウト引数も、内部では同じタイムアウトキューを使います。

---

## 6. 同期とスレッド間通信

### 6.1 なぜ必要か: 競合状態

```c
/* 2 つのスレッドが同じカウンタを増やす */
counter = counter + 1;   /* 実際は LDR → ADD → STR の 3 命令 */
```

```text
スレッドA: LDR (=5)                ADD (6) STR (=6)
スレッドB:          LDR (=5) ADD (6) STR (=6)
結果: 2 回増やしたのに 6（本来 7）
```

途中でプリエンプトされると値が失われます。これを防ぐのが同期プリミティブです。

### 6.2 主要な同期プリミティブ

| プリミティブ | Zephyr API | 用途 | ISR から |
|---|---|---|---|
| 割込み禁止 / スピンロック | `irq_lock()`, `k_spin_lock()` | ごく短いクリティカルセクション | ○ |
| スケジューラロック | `k_sched_lock()` | プリエンプトだけ止める（割込みは入る） | × |
| セマフォ | `k_sem_give/take` | 「イベントが起きた」通知、資源カウント | give のみ ○ |
| ミューテックス | `k_mutex_lock/unlock` | 共有資源の排他（所有者あり・再帰可・**優先度継承**） | × |
| メッセージキュー | `k_msgq_put/get` | 固定長データの受け渡し（コピー） | put/get(K_NO_WAIT) ○ |
| FIFO / LIFO | `k_fifo_put/get` | 可変データ（ポインタ）受け渡し | put ○ |
| イベント | `k_event_post/wait` | 複数ビットの条件待ち | post ○ |
| 条件変数 | `k_condvar_wait/signal` | ミューテックスと組で条件待ち | × |
| ワークキュー | `k_work_submit` | 処理を別スレッドで実行（遅延処理） | ○ |

### 6.3 ZMK での実例

- **メッセージキュー**: `zmk/app/src/hog.c` の `K_MSGQ_DEFINE(zmk_hog_keyboard_msgq, ...)` は、HID レポートを BLE 送信スレッド（`hog_work_q`）に渡します。キューが満杯なら最古のレポートを捨てて入れ直します。
- **ワークキュー**: ほぼすべての遅延処理（kscan、設定保存、RGB 更新、split 送信）。
- **Kinesis 独自**: `zmk/app/src/split/bluetooth/central.c` の `split_led_q` / `split_bl_q` は、左手から右手へ LED / バックライト状態を送るための専用ワークキューとメッセージキューです（Step 18）。

### 6.4 デッドロック

```text
スレッドA: lock(M1) → lock(M2) を待つ
スレッドB: lock(M2) → lock(M1) を待つ   → 互いに永遠に待つ
```

対策: ロック順序を全体で固定する、タイムアウト付きで取る、ロックを持ったまま他のロックを取らない設計にする。

---

## 7. 優先度逆転

### 7.1 何が起きるか

```text
優先度  H ───────────┐待ち(Mutex)................................┌─H 実行
        M                       ┌───── M がずっと走る ─────┐       │
        L ──┐lock(Mutex)──┐中断 │                          │ L 続き→unlock
            └─────────────┘     └──────────────────────────┘
                     ▲ H は L の持つ Mutex を待つが、L は M に負けて動けない
                       → H が「無関係な」M のせいで遅れる = 優先度逆転
```

有名な実例は 1997 年の火星探査機 Mars Pathfinder で、優先度逆転によりウォッチドッグリセットが繰り返されました（優先度継承を有効にして解決）。

### 7.2 優先度継承

**優先度継承（priority inheritance）**: 高優先度スレッドがミューテックスを待ち始めたら、その所有者（L）の優先度を一時的に H まで引き上げます。L は M に邪魔されずに走ってすぐ unlock でき、unlock 時に元の優先度に戻ります。

Zephyr の `k_mutex` は優先度継承を実装しています。

```c
/* kernel/mutex.c（抜粋、行番号は v3.5.0+zmk-fixes） */
static int32_t new_prio_for_inheritance(int32_t target, int32_t limit)   /* L80 */
{
    int new_prio = z_is_prio_higher(target, limit) ? target : limit;

    new_prio = z_get_new_prio_with_ceiling(new_prio);

    return new_prio;
}

static bool adjust_owner_prio(struct k_mutex *mutex, int32_t new_prio)    /* L89 */
```

> **注意**: 優先度継承は `k_mutex` だけの機能です。`k_sem` をロック代わりに使うと継承は起きません。

### 7.3 その他の対策

- **優先度シーリング**: ロック取得時に、そのロックを使う最高優先度まで一時的に上げる
- **ロック区間を短くする / ロックを使わない設計**（メッセージパッシング、単一スレッドに所有させる）

ZMK は後者の思想が強く、キー処理の多くを「システムワークキューという 1 本の協調スレッド」に集約することで、ロックの必要性自体を減らしています。

---

## 8. メモリ管理

### 8.1 3 種類の確保

| 種類 | 確保時期 | 例 | 長所 / 短所 |
|---|---|---|---|
| 静的確保 | コンパイル / リンク時 | `K_THREAD_STACK_DEFINE`, `K_MSGQ_DEFINE`, グローバル配列 | 使用量がリンク時に確定、断片化なし / 柔軟性が低い |
| スタック | 関数呼び出し時 | ローカル変数 | 高速 / **溢れると他のメモリを破壊** |
| ヒープ | 実行時 `k_malloc` | 可変長データ | 柔軟 / 断片化、確保失敗、実行時間が非決定的 |

組込み RTOS では **静的確保が基本** です。Zephyr の `CONFIG_HEAP_MEM_POOL_SIZE` は既定 **0**（システムヒープなし）で、必要なサブシステムが自分で値を増やします。

### 8.2 スタックサイズ

スレッドごとにスタックが要るため、RAM 256 KB の nRF52840 でもスタック設計は重要です。ZMK / Zephyr の例:

| スレッド / キュー | スタック | 出典 |
|---|---|---|
| main | 1024（Zephyr 既定、ZMK で上書きの場合あり） | `CONFIG_MAIN_STACK_SIZE` |
| idle | 320（ARM + FPU 構成）/ 256 | `CONFIG_IDLE_STACK_SIZE` |
| ISR（MSP） | 2048 | `CONFIG_ISR_STACK_SIZE` |
| システムワークキュー | 2048（ZMK の既定上書き。Zephyr 既定は 1024） | `CONFIG_SYSTEM_WORKQUEUE_STACK_SIZE` |
| ZMK 低優先度ワークキュー | 768 | `CONFIG_ZMK_LOW_PRIORITY_THREAD_STACK_SIZE` |
| ZMK BLE（HOG）ワークキュー | 768 | `CONFIG_ZMK_BLE_THREAD_STACK_SIZE` |

### 8.3 スタックオーバーフロー対策

- **MPU スタックガード**（`CONFIG_MPU_STACK_GUARD`）: スタック末尾にアクセス禁止領域を置き、溢れたら MemManage フォールトで止める（Step 02 の MPU）。
- **スタック使用量の計測**: `CONFIG_THREAD_ANALYZER=y` でスレッドごとの最大使用量をログに出せる（Step 20）。
- **カナリア**: `CONFIG_STACK_SENTINEL` / `CONFIG_STACK_CANARIES`。

---

## 9. リアルタイム性とキーボードの遅延

### 9.1 ハードリアルタイムとソフトリアルタイム

| 区分 | 締切を破ると | キーボードでの例 |
|---|---|---|
| ハード | システムとして失敗 | BLE 無線のタイミング（外すと接続断） |
| ソフト | 品質が落ちる | キー入力の遅延、LED アニメのカクつき |

RTOS の目的は「平均を速く」ではなく **最悪ケースを予測可能に** することです。

### 9.2 キー押下から PC までの遅延予算（このビルドの既定値で概算）

```mermaid
flowchart LR
    A["接点が閉じる"] --> B["GPIO 割込み<br/>（数 µs）"]
    B --> C["スキャン + デバウンス<br/>押下確定 ~5 ms<br/>(debounce-press-ms=5)"]
    C --> D["キーマップ評価<br/>通常キー: ~0 ms<br/>hold-tap: 最大 200 ms"]
    D --> E1["USB: 次のポーリング<br/>≤1 ms (USB_HID_POLL_INTERVAL_MS=1)"]
    D --> E2["BLE: 次の接続イベント<br/>7.5〜15 ms<br/>(PREF_MIN_INT=6, MAX_INT=12 ×1.25ms)"]
    E1 --> F["PC"]
    E2 --> F
```

右手のキーは、さらに **split BLE リンク**（`CONFIG_ZMK_SPLIT_BLE_PREF_INT` 既定 6 = 7.5 ms 間隔）を経由して左手に届きます。

| 区間 | 左手キー（USB） | 右手キー（BLE→PC） |
|---|---|---|
| デバウンス | 5 ms | 5 ms |
| split 転送 | — | 最大 ~7.5 ms |
| キーマップ評価 | ~0 | ~0 |
| PC への送信 | ≤1 ms | 最大 ~7.5〜15 ms |
| 合計（目安・最悪） | ~6 ms | ~20〜28 ms |

> **注意**: これは Kconfig / DT の既定値からの **机上の概算** です。実際の接続間隔は PC 側（BLE central）が決め、ZMK の値は「希望値」にすぎません。`homerow_mods`（`tapping-term-ms = <200>`）を使うキーは、判定が確定するまで最大 200 ms 遅れます。実測は Step 20 で扱います。

### 9.3 RTOS が遅延に与える影響

- システムワークキューは協調スレッドなので、**前のワークが終わるまで次のワークは待つ**。重いワーク（例: 設定の Flash 保存）があると、キー処理が数 ms 遅れることがある。
- そのため ZMK は RGB アニメーションのような「遅れても困らない仕事」を **低優先度ワークキュー（プリエンプティブ優先度 10）** に分離しています（`zmk/app/src/workqueue.c`）。
- BLE Controller は最上位の割込み / スレッド優先度で動き、キーボード処理の重さに影響されにくい構造です。

---

## 10. コードリーディング: ZMK の低優先度ワークキュー

```c
/* zmk/app/src/workqueue.c（コメント①〜⑤は筆者） */
#include <zephyr/kernel.h>
#include <zephyr/device.h>

#include <zmk/workqueue.h>

K_THREAD_STACK_DEFINE(lowprio_q_stack, CONFIG_ZMK_LOW_PRIORITY_THREAD_STACK_SIZE);  // ① 静的スタック確保

static struct k_work_q lowprio_work_q;                                               // ② キュー本体（静的）

struct k_work_q *zmk_workqueue_lowprio_work_q(void) { return &lowprio_work_q; }     // ③ 他モジュールへの公開

static int workqueue_init(void) {
    static const struct k_work_queue_config queue_config = {.name = "Low Priority Work Queue"};
    k_work_queue_start(&lowprio_work_q, lowprio_q_stack, K_THREAD_STACK_SIZEOF(lowprio_q_stack), // ④ スレッド起動
                       CONFIG_ZMK_LOW_PRIORITY_THREAD_PRIORITY, &queue_config);
    return 0;
}

SYS_INIT(workqueue_init, POST_KERNEL, CONFIG_KERNEL_INIT_PRIORITY_DEFAULT);         // ⑤ 起動時に自動実行
```

| 番号 | RTOS 概念 |
|---|---|
| ① | **静的確保**。768 バイト（`ZMK_LOW_PRIORITY_THREAD_STACK_SIZE` 既定）がリンク時に RAM に確保される |
| ② | ワークキュー = 「キューを待ち続けるスレッド」 |
| ④ | 優先度 10（`ZMK_LOW_PRIORITY_THREAD_PRIORITY` 既定）= **プリエンプティブ**。sysworkq（-1, 協調）やキー処理に常に負ける |
| ⑤ | カーネル起動後（POST_KERNEL）に自動初期化。初期化レベルは Step 05 |

---

## 図解: RTOS の全体像（キーボード版）

```text
 ┌──────────────────────────────────────────────────────────────────────┐
 │ 割込み（NVIC, MSP）                                                   │
 │  RADIO/RTC0/TIMER0(BT Ctlr)  GPIOTE(kscan)  USBD  RTC1(sys timer)    │
 └───────┬──────────────────────────┬────────────┬──────────┬───────────┘
         │ give/submit              │ reschedule │          │ タイムアウト処理
         ▼                          ▼            ▼          ▼
 ┌──────────────────────────────────────────────────────────────────────┐
 │ スレッド（PSP, 優先度順）                                             │
 │  協調(負) : BT RX/TX, sysworkq(-1) ← kscan, keymap, hid               │
 │  プリエンプト(0〜): main(0), hog_work_q(5), split_*_q(5),             │
 │                     lowprio_work_q(10) ← RGB                          │
 │  idle（最低）: WFI で CPU 停止 → RTC1 が次の起床をセット              │
 └──────────────────────────────────────────────────────────────────────┘
          ▲ 切り替えは常に PendSV（最低優先度の例外）で行う
```

（BT スレッドの優先度は Zephyr の BT Kconfig に依存。Step 14 で扱います）

---

## ハンズオン

### ハンズオン 1: スーパーループと RTOS を PC 上で体験（Python）

```python
# superloop_vs_rtos.py  — 概念モデル
import time, threading, queue

def heavy_led():           # 重い LED 計算
    time.sleep(0.05)

# --- スーパーループ ---
t0 = time.time()
for _ in range(20):
    key_t = time.time()    # キー到着
    heavy_led()            # LED が終わるまでキー処理できない
    print(f"superloop latency {1000*(time.time()-key_t):.1f} ms")
    break

# --- スレッド（優先度はないが、分離の効果を見る） ---
q = queue.Queue()
def key_worker():
    while True:
        t = q.get(); print(f"thread latency {1000*(time.time()-t):.1f} ms")
threading.Thread(target=key_worker, daemon=True).start()
threading.Thread(target=lambda: [heavy_led() for _ in range(10)], daemon=True).start()
q.put(time.time()); time.sleep(0.1)
```

**期待結果**: スーパーループ側は約 50 ms、スレッド側はほぼ 0 ms（OS のスケジューラが別スレッドを動かすため）。※ Python の GIL や OS の都合で厳密ではありません。

### ハンズオン 2: Zephyr のスケジューラ既定値を確認

ビルド後、生成された `.config` を調べます。

```bash
grep -E "CONFIG_(NUM_COOP_PRIORITIES|NUM_PREEMPT_PRIORITIES|TIMESLICE|TICKLESS_KERNEL|SYS_CLOCK_TICKS_PER_SEC|SYSTEM_WORKQUEUE_PRIORITY|SYSTEM_WORKQUEUE_STACK_SIZE|ZMK_LOW_PRIORITY)" build/left/zephyr/.config
```

**期待結果**: `CONFIG_TICKLESS_KERNEL=y`、`CONFIG_SYS_CLOCK_TICKS_PER_SEC=32768`、`CONFIG_SYSTEM_WORKQUEUE_STACK_SIZE=2048`、`CONFIG_ZMK_LOW_PRIORITY_THREAD_PRIORITY=10` など。

### ハンズオン 3: 遅延予算の計算

`CONFIG_BT_PERIPHERAL_PREF_MIN_INT=6`、`MAX_INT=12`、`PREF_LATENCY=30` のとき、

1. 接続間隔の希望範囲を ms で求めよ。
2. スレーブレイテンシ 30 は何を意味するか調べよ（ヒント: peripheral が送るデータがないとき、何回の接続イベントを休めるか）。

<details><summary>答え</summary>

1. 6 × 1.25 = 7.5 ms 〜 12 × 1.25 = 15 ms。
2. Peripheral（キーボード）は送るものがなければ最大 30 回の接続イベントを応答せずに休める → 省電力。キーを押したときは次の接続イベントで即送信できるので、入力遅延は増えない。

</details>

### ハンズオン 4: 優先度逆転を紙で再現

H(優先度 1)、M(優先度 5)、L(優先度 10) の 3 スレッドで、「L が mutex を持つ → H が待つ → M が Ready」のタイムチャートを、(a) `k_sem` を使った場合、(b) `k_mutex` を使った場合で描き比べてください。

### ハンズオン 5: ISR→ワークの流れを探す

```bash
grep -rn "k_work_submit\|k_work_reschedule\|k_work_schedule" zmk/app/src zmk/app/module/drivers | head -40
```

見つかった各呼び出しが「ISR / タイマコールバックから呼ばれているか、スレッドから呼ばれているか」を 5 件分類してください（例: `activity.c` の `activity_expiry_function` は `k_timer` の満了関数 = ISR コンテキスト）。

---

## 理解度チェック

**Q1.** スーパーループ方式で BLE キーボードを作るときの最大の困難は何ですか？

<details><summary>解答</summary>

BLE 無線のタイミング要求（マイクロ秒〜ミリ秒単位）を、他の処理（スキャン、LED、Flash 書込み等）の長さに左右されずに守ること。スーパーループでは 1 つの処理が長引くと全体が遅れるため、優先度による中断が必要になる。

</details>

**Q2.** Zephyr で優先度 -1 のスレッドと優先度 5 のスレッドの違いを、「プリエンプト」という言葉を使って説明してください。

<details><summary>解答</summary>

-1 は協調スレッドで、自分から待つ / yield しない限り他のスレッドにプリエンプトされない（割込みは入る）。5 はプリエンプティブスレッドで、より高い優先度（数値が小さい）のスレッドが Ready になると即座に中断される。

</details>

**Q3.** PendSV 例外を最低優先度に設定する理由を説明してください。

<details><summary>解答</summary>

ネストした割込みハンドラの処理中にスレッド切り替えが起きるのを避け、すべての ISR が終わった後に 1 回だけ安全にコンテキストスイッチを行うため。複数の ISR がそれぞれ切り替えを要求しても、PendSV 1 回にまとめられる。

</details>

**Q4.** nRF52840 上の Zephyr が SysTick ではなく RTC1 をシステムタイマに使う理由を、ティックレスと関連付けて説明してください。

<details><summary>解答</summary>

SysTick は CPU クロック（HFCLK）で動くため、アイドル中も高周波クロックを止められず電力を消費する。RTC1 は 32.768 kHz の LFCLK で動き、System ON アイドル時の消費電流が数 µA で済む。ティックレスカーネルは次のタイムアウト時刻だけを RTC の比較レジスタにセットして CPU を WFI で止めるので、電池駆動に適する。

</details>

**Q5.** `k_timer` の満了関数の中で `k_msleep(10)` を呼んではいけない理由と、代わりの方法を答えてください。

<details><summary>解答</summary>

`k_timer` の満了関数は ISR コンテキスト（システムタイマ割込みの中）で呼ばれ、ISR は待つ（ブロックする）ことができないため。代わりに満了関数ではワークを `k_work_submit()` するだけにし、ワークハンドラ（スレッドコンテキスト）で処理する、または最初から `k_work_delayable` を使う。ZMK の `activity.c` がこのパターン。

</details>

---

## 参考資料

- Zephyr Kernel Services（スレッド、スケジューリング、同期）: https://docs.zephyrproject.org/3.5.0/kernel/services/index.html
- Zephyr Scheduling: https://docs.zephyrproject.org/3.5.0/kernel/services/scheduling/index.html
- Zephyr Interrupts: https://docs.zephyrproject.org/3.5.0/kernel/services/interrupts.html
- Zephyr ARM Cortex-M Developer Guide: https://docs.zephyrproject.org/3.5.0/hardware/arch/arm_cortex_m.html
- `kernel/mutex.c`: https://github.com/zmkfirmware/zephyr/blob/v3.5.0%2Bzmk-fixes/kernel/mutex.c
- `arch/arm/core/cortex_m/swap_helper.S`: https://github.com/zmkfirmware/zephyr/blob/v3.5.0%2Bzmk-fixes/arch/arm/core/cortex_m/swap_helper.S
- `drivers/timer/nrf_rtc_timer.c`: https://github.com/zmkfirmware/zephyr/blob/v3.5.0%2Bzmk-fixes/drivers/timer/nrf_rtc_timer.c
- ZMK `workqueue.c`: https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/workqueue.c
- ARM Cortex-M4 Devices Generic User Guide（例外モデル、PendSV）: https://developer.arm.com/documentation/dui0553/latest/
- QMK のメインループ（比較用）: https://github.com/qmk/qmk_firmware/blob/master/quantum/keyboard.c
- Mars Pathfinder の優先度逆転（解説）: https://www.cs.cornell.edu/courses/cs614/1999sp/papers/pathfinder.html

## 次のステップ

- [Step 05: Zephyr カーネル実践](./step05_zephyr_kernel.md) — ここで学んだ概念が Zephyr / ZMK の実コードでどう書かれているかを読みます。
