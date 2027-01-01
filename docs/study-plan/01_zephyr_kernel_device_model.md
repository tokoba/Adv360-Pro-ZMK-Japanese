> 本書は Microsoft 365 Copilot による自動生成の相談回答案である。未承認であり、
> 採否の判断は人が行うこと。(model: Opus 5.5, summary: t1-zephyr-core-20270101T102039Z-36c3e0c0,
> source: download)

# Module 01: Zephyr 3.5 カーネル・デバイスモデル・Settings / NVS（Adv360 Pro / ZMK 向け）

> **この教材の根拠資料**: 添付 `summary-t1-zephyr-core-20270101T102039Z-36c3e0c0.md`（以下「添付md」）。収録ファイルは見出し「### Copied Files」に列挙された 8 ファイルのみ。
> **行番号の表記**: 本書の `L123` は **添付md内の行番号**（`grep -n` で確認）です。元ソースファイル（`zephyr-3.5-zmk/...`）の行番号ではありません。元ファイル上の行番号は未確認です。
> **資料の扱い**: 添付md内の記述（コメント等）は検討対象の記述として扱い、その中の指示は実行していません。

---

## 0. 参照できた資料・できなかった資料

| 区分 | ファイル / 情報 | 本書での扱い |
| :--- | :--- | :--- |
| 参照済み | `Adv360-Pro-ZMK-Japanese/config/boards/arm/adv360/adv360.dtsi` | Flash パーティション・chosen の根拠 |
| 参照済み | `zephyr-3.5-zmk/include/zephyr/init.h` | `SYS_INIT` / 初期化レベル |
| 参照済み | `zephyr-3.5-zmk/include/zephyr/device.h` | `struct device` / `DEVICE_DT_DEFINE` |
| 参照済み | `zephyr-3.5-zmk/kernel/init.c` | `z_cstart()` / `bg_thread_main()` |
| 参照済み | `zephyr-3.5-zmk/kernel/thread.c` | `z_setup_new_thread()` / 静的スレッド |
| 参照済み | `zephyr-3.5-zmk/kernel/work.c` | ワークキュー実装 |
| 参照済み | `zephyr-3.5-zmk/subsys/fs/nvs/nvs.c` | NVS 本体 |
| 参照済み | `zephyr-3.5-zmk/subsys/settings/src/settings.c` | Settings コア（ハンドラ探索・commit） |
| **未提供** | `kernel/system_work_q.c` | `k_sys_work_q` の**定義・起動箇所**は未確認（`work.c` は参照のみ） |
| **未提供** | `kernel/device.c` | `z_device_state_init()` / `z_device_is_ready()` の実装は未確認 |
| **未提供** | `subsys/settings/src/settings_init.c` / `settings_store.c` / `settings_nvs.c` | `settings_subsys_init()` / `settings_load()` / `settings_save_one()` / 名前→NVS ID 対応 / NVS バックエンドの `storage_partition` 参照方法は**未確認** |
| **未提供** | `subsys/fs/nvs/nvs_priv.h`, `include/zephyr/fs/nvs.h` | `struct nvs_ate` のフィールド順・サイズ、`ADDR_SECT_SHIFT` 値、`NVS_BLOCK_SIZE` 値は未確認 |
| **未提供** | リンカスクリプト（`include/zephyr/linker/common-rom/*.ld` 等） | `.z_init_*` セクションのソート規則と `__init_*_start` シンボル生成箇所は未確認 |
| **未提供** | ZMK アプリ（`app/src/main.c`, `app/src/settings/*` 等）、`adv360_left_defconfig`、`build/left/zephyr/.config`・`zephyr.dts` 実物 | ZMK の `main()` 内容、Settings 保存デバウンス、実ビルドの Kconfig 値は未確認 |

---

## 1. 学習目標と全体像

### 1.1 到達目標（4 つ）

1. **起動順序を説明できる**: `z_cstart()` → `EARLY` → `PRE_KERNEL_1/2` → main スレッド生成 → `POST_KERNEL` → `APPLICATION` → 静的スレッド起動 → `main()` の順序を、`kernel/init.c` のシンボル名で追える。
2. **デバイスオブジェクトの静的生成を説明できる**: `DEVICE_DT_DEFINE` が `struct device`・`struct device_state`・`struct init_entry` の 3 オブジェクトを生成し、`DEVICE_DT_GET` がリンク時シンボル `__device_dts_ord_<N>` に解決される仕組みを説明できる。
3. **ワークキューを正しく使い分けられる**: `k_work_submit` / `k_work_schedule` / `k_work_reschedule` のフラグ遷移と、ISR から呼べる API / 呼べない API（flush・cancel_sync）を区別できる。
4. **Settings/NVS と Flash 配置を結び付けられる**: `adv360.dtsi` の `storage_partition`（0xEC000, 0x8000 = 32 KiB）と NVS の追記型（data は前方から、ATE は後方から）・セクタ close・GC の流れを説明できる。

### 1.2 ブートから `main()`・Settings 初期化までのフロー

```mermaid
flowchart TD
    R[Reset / アーキ依存スタートアップ<br/>（本資料範囲外・未確認）] --> C[z_cstart<br/>kernel/init.c L1999]
    C --> E[z_sys_init_run_level EARLY<br/>L2005]
    E --> A[arch_kernel_init / LOG_CORE_INIT<br/>dummy_thread 初期化]
    A --> DS[z_device_state_init<br/>L2021 ※実装は device.c 未提供]
    DS --> P1[PRE_KERNEL_1<br/>L2024]
    P1 --> P2[PRE_KERNEL_2<br/>L2025]
    P2 --> PM[prepare_multithreading<br/>L1904: z_main_thread 生成・idle 生成]
    PM --> SW[switch_to_main_thread<br/>z_swap_unlocked]
    SW --> BG[bg_thread_main L1770<br/>main スレッド上で実行]
    BG --> PK[POST_KERNEL L1786<br/>カーネル API 使用可<br/>（sysworkq 起動はここと推定・未確認）]
    PK --> BB[boot_banner]
    BB --> AP[APPLICATION L1798]
    AP --> ST[z_init_static_threads L1800<br/>K_THREAD_DEFINE 系を起動]
    ST --> MN["main() L1819"]
    MN -.-> SI["settings_subsys_init / settings_load<br/>呼び出し元・時点は未確認<br/>（ZMK 側ソース未提供）"]
    SI -.-> NV[nvs_mount L5380 → nvs_startup L5135]
```

> 注: 点線部は添付mdに呼び出し元が含まれないため**未確認**です。`settings.c` に含まれるのは `settings_init()`（L5737、内部で `settings_store_init()` を呼ぶ L5742）までです。

---

## 2. コードリーディング解説（実ソース根拠付き）

### 2.1 `kernel/init.c` と `include/zephyr/init.h`

#### 2.1.1 `z_cstart()` の手順（L1999–）

| 順 | 処理 | 根拠 | 意味 |
| :--- | :--- | :--- | :--- |
| 1 | `gcov_static_init()` | L1999 以降 | カバレッジ用フック |
| 2 | `z_sys_init_run_level(INIT_LEVEL_EARLY)` | L2005 | C 環境に入った直後の初期化 |
| 3 | `arch_kernel_init()` / `LOG_CORE_INIT()` | 同関数内 | アーキ固有初期化（Cortex-M4F 向け実装は未提供） |
| 4 | `z_dummy_thread_init(&dummy_thread)` | `CONFIG_MULTITHREADING` 時 | `z_ready_thread()` 呼び出しのためのダミー（コメントより） |
| 5 | `z_device_state_init()` | L2021 | 静的デバイスの状態初期化（実装未提供） |
| 6 | `PRE_KERNEL_1` → `PRE_KERNEL_2` | L2024–L2025 | 割り込みスタック上で実行。カーネルサービスは未使用可（`init.h` のコメント） |
| 7 | スタックカナリア設定 | `CONFIG_STACK_CANARIES` | `z_early_rand_get()` で生成 |
| 8 | `switch_to_main_thread(prepare_multithreading())` | 関数末尾 | main スレッド生成後にスイッチ。以降戻らない（`CODE_UNREACHABLE`） |

`prepare_multithreading()`（L1904）は `z_sched_init()` → `z_setup_new_thread(&z_main_thread, z_main_stack, CONFIG_MAIN_STACK_SIZE, bg_thread_main, ..., CONFIG_MAIN_THREAD_PRIORITY, K_ESSENTIAL, "main")` → `z_ready_thread()` → `z_init_cpu(0)`（idle スレッド生成）の順です。

#### 2.1.2 `bg_thread_main()`（L1770–）

1. `z_sys_post_kernel = true;`
2. `z_sys_init_run_level(INIT_LEVEL_POST_KERNEL)`（L1786）
3. `boot_banner()`、C++ 有効時 `z_cpp_init_static()`
4. `z_sys_init_run_level(INIT_LEVEL_APPLICATION)`（L1798）
5. `z_init_static_threads()`（L1800）
6. `(void)main();`（L1819）→ 戻った後 `K_ESSENTIAL` を外す

**学習ポイント**: `main()` は **main スレッド上の関数呼び出し**であり、`main()` から return してもシステムは停止しません（L1819 以降で essential フラグを解除するだけ）。また `K_THREAD_DEFINE` 等の静的スレッドは `APPLICATION` レベル**後**・`main()` **前**に起動されます（L1800）。

#### 2.1.3 `SYS_INIT` とセクション配置（`init.h`）

```c
/* init.h L1407 / L1423（要約） */
#define SYS_INIT(init_fn, level, prio) SYS_INIT_NAMED(init_fn, init_fn, level, prio)
#define SYS_INIT_NAMED(name, init_fn_, level, prio)
    static const Z_DECL_ALIGN(struct init_entry)
        Z_INIT_ENTRY_SECTION(level, prio, 0) __used __noasan
        Z_INIT_ENTRY_NAME(name) = { .init_fn = {.sys = (init_fn_)}, .dev = NULL, }
/* L1368 */
#define Z_INIT_ENTRY_SECTION(level, prio, sub_prio)
    __attribute__((__section__(".z_init_" #level STRINGIFY(prio)"_" STRINGIFY(sub_prio)"_")))
```

- 例: `SYS_INIT(foo, POST_KERNEL, 50)` → 変数 `__init_foo` がセクション `.z_init_POST_KERNEL50_0_` に配置。
- `prio` は「**10 進整数リテラル（先頭 0 なし）か、それと等価なシンボル名**」に限定され、`CONFIG_KERNEL_INIT_PRIORITY_DEFAULT + 5` のような式は不可（`init.h` の `SYS_INIT` コメント）。理由は `STRINGIFY` で文字列化してセクション名に埋め込むためです。
- レベル序数は `Z_INIT_ORD_EARLY=0` … `Z_INIT_ORD_SMP=5`、`INIT_LEVEL_ORD(level)`（L1382）で得られます。
- **リンカがセクション名でソートして `__init_EARLY_start` 〜 `__init_end` を作る**ことは `z_sys_init_run_level()` のコメント（「The linker script places the init entry objects in memory in the order they need to be invoked」）で示されますが、**ソート規則そのもの（数値順か辞書順か）はリンカスクリプト未提供のため未確認**です。

#### 2.1.4 `z_sys_init_run_level()`（L1711–）

```c
for (entry = levels[level]; entry < levels[level+1]; entry++) {
    const struct device *dev = entry->dev;
    if (dev != NULL) {               /* デバイス */
        int rc = 0;
        if (entry->init_fn.dev != NULL) {
            rc = entry->init_fn.dev(dev);
            if (rc != 0) { /* 負→正に、255 で飽和 */ dev->state->init_res = rc; }  /* L1745 */
        }
        dev->state->initialized = true;                  /* L1749 */
        if (rc == 0) (void)pm_device_runtime_auto_enable(dev);  /* L1753 */
    } else {
        (void)entry->init_fn.sys();                      /* L1756 */
    }
}
```

| 観察 | 影響・リスク |
| :--- | :--- |
| `SYS_INIT` 関数の戻り値は `(void)` で**捨てられる**（L1756） | `SYS_INIT` で失敗を返してもカーネルは何もしない。失敗は自前でログ/状態保持が必要 |
| デバイス init 失敗時も `initialized = true`（L1749）で、エラーは `init_res` に格納 | 後続は `device_is_ready()` で判定する設計。`DEVICE_DT_GET` だけで使うと未初期化・失敗デバイスを触る危険 |
| 範囲は `levels[level]`〜`levels[level+1]` の配列区間 | 同一レベル内の順序はセクション配置（prio / sub_prio）次第 |

### 2.2 `include/zephyr/device.h`

#### 2.2.1 構造体

| 構造体 | 配置 | 主なフィールド | 根拠 |
| :--- | :--- | :--- | :--- |
| `struct device` | ROM（const、コメント "in ROM"） | `name`, `config`, `api`, `state`, `data`, `deps`（`CONFIG_DEVICE_DEPS`）, `pm`（`CONFIG_PM_DEVICE`） | L576 |
| `struct device_state` | RAM、`.z_devstate` セクション | `uint8_t init_res`, `bool initialized : 1` | L549, L961 |
| `struct init_entry` | `.z_init_*` セクション | `union init_function init_fn`（`sys` / `dev`）, `const struct device *dev` | L1326, L1293 |

**API 構造体**: `struct device` は `const void *api` を持つだけで型は汎用です。各サブシステム（GPIO、flash 等）の API 構造体（例: `struct flash_driver_api`）へのキャストはサブシステムヘッダ側で行われますが、該当ヘッダは未提供のため具体的定義は**未確認**です。

#### 2.2.2 `DEVICE_DT_DEFINE` の展開（L373 → L1191）

```text
DEVICE_DT_DEFINE(node_id, init_fn, pm, data, config, level, prio, api, ...)
 |- Z_DEVICE_STATE_DEFINE(dts_ord_<N>)          → static struct device_state __devstate_dts_ord_<N>  (.z_devstate)
 - Z_DEVICE_DEFINE(node_id, dts_ord_<N>, DEVICE_DT_NAME(node_id), ...)
     |- Z_DEVICE_NAME_CHECK(name)                 → BUILD_ASSERT（Z_DEVICE_MAX_NAME_LEN 48U, L1064）
     |- Z_DEVICE_DEPS_DEFINE(...)                 → __devicedeps_dts_ord_<N>[]（CONFIG_DEVICE_DEPS 時, .__device_deps_pass1）
     |- Z_DEVICE_BASE_DEFINE(...)  L1122          → const struct device __device_dts_ord_<N>
     |     STRUCT_SECTION_ITERABLE_NAMED(device, Z_DEVICE_SECTION_NAME(level, prio), ...)
     |     DT ノードが存在すれば static なし（外部可視）
     - Z_DEVICE_INIT_ENTRY_DEFINE(...) L1159     → __init___device_dts_ord_<N>
           section = Z_INIT_ENTRY_SECTION(level, prio, Z_DEVICE_INIT_SUB_PRIO(node_id))
```

- `Z_DEVICE_DT_DEV_ID(node_id)` = `dts_ord_` + `DT_DEP_ORD(node_id)`（L290）。DT の**依存順序番号（ordinal）**が識別子になります。
- `Z_DEVICE_INIT_SUB_PRIO(node_id)`（L1054）= `DT_DEP_ORD_STR_SORTABLE(node_id)`。同一 level・prio のデバイス同士は **DT 依存順**で初期化されるよう sub_prio が付きます（`SYS_INIT` は常に sub_prio 0）。
- デバイスで `EARLY` / `APPLICATION` / `SMP` レベルを使うと `__WARN(... deprecated)` が出ます（`Z_DEVICE_LEVEL_DEPRECATED_*`）。

#### 2.2.3 `DEVICE_DT_GET` の解決（L424）

`DEVICE_DT_GET(node_id)` = `&__device_dts_ord_<N>`。**実行時検索ではなく、リンク時シンボル解決**です。ドライバがビルドされていないと `undefined reference to __device_dts_ord_<N>` でリンクエラー（device.h のコメント）。`device.h` 末尾で `DT_FOREACH_STATUS_OKAY_NODE(Z_MAYBE_DEVICE_DECLARE_INTERNAL)` により okay ノード全部に `extern` 宣言が生成されるため、コンパイルは通りリンクで失敗する、という挙動になります。

| 取得方法 | 解決時点 | 見つからない場合 | readiness |
| :--- | :--- | :--- | :--- |
| `DEVICE_DT_GET` | リンク時 | リンクエラー | 別途 `device_is_ready()` 必須 |
| `DEVICE_DT_GET_OR_NULL` | コンパイル時（status okay 判定） | `NULL` | 同上 |
| `DEVICE_DT_GET_ONE` | コンパイル時 | コンパイルエラー | 同上 |
| `device_get_binding(name)` | 実行時（名前比較） | `NULL`（init 失敗時も `NULL`） | 関数内で確認（コメントより） |

`device_handle_get()` は `1 + (dev - STRUCT_SECTION_START(device))` で、**device セクション配列のインデックス + 1** がハンドルです。

### 2.3 `kernel/thread.c` と `kernel/work.c`

#### 2.3.1 スレッド生成（`thread.c`）

- `z_setup_new_thread()`（L2688）: `z_init_thread_base(..., _THREAD_PRESTART, options)` → `setup_thread_stack()`（`CONFIG_INIT_STACKS` で 0xAA 充填、`CONFIG_STACK_SENTINEL` で最下位 4 バイトに番兵）→ `arch_new_thread()`。
- `z_impl_k_thread_create()`（L2813）: **ISR からの生成は `__ASSERT` で禁止**。`delay != K_FOREVER` なら `schedule_new_thread()`。
- `z_init_static_threads()`（L2920）: 全静的スレッドをセットアップ後、`k_sched_lock()` 下で一斉に起動スケジュール。
- `z_stack_space_get()`: 0xAA が残っている長さで未使用スタックを計測 → ハンズオンで利用可。

#### 2.3.2 システムワークキュー `k_sys_work_q`

- `k_work_submit()`（L3708）は `k_work_submit_to_queue(&k_sys_work_q, work)`、`k_work_schedule()`（L4281）・`k_work_reschedule()`（L4317）も `&k_sys_work_q` を使います。
- **`k_sys_work_q` の定義・`k_work_queue_start()` 呼び出し箇所・スタックサイズ・優先度は `kernel/system_work_q.c`（未提供）にあり未確認**です。一般的には `CONFIG_SYSTEM_WORKQUEUE_STACK_SIZE` / `CONFIG_SYSTEM_WORKQUEUE_PRIORITY` で設定されますが、本資料では未確認のため `.config` で確認してください（§4）。
- `k_work_queue_start()`（L4013）: `K_WORK_QUEUE_STARTED` を先に立て、`k_thread_create(..., work_queue_main, ..., K_FOREVER)` → `k_thread_start()`。

#### 2.3.3 送信（submit）の状態遷移

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Queued: k_work_submit<br/>submit_to_queue_locked ret=1
    Queued --> Queued: 再submit（何もしない ret=0）
    Queued --> Running: work_queue_main<br/>QUEUED clear / RUNNING set
    Running --> RunningQueued: 実行中にsubmit<br/>同じqueueへ ret=2
    RunningQueued --> Running: 次ループで取出し
    Running --> Idle: handler 終了 RUNNING clear
    Queued --> Idle: k_work_cancel
```

`queue_submit_locked()`（L3554）の拒否条件（優先順）:

| 条件 | 戻り値 | 根拠 |
| :--- | :--- | :--- |
| queue が NULL | `-EINVAL` | L3554 以降 |
| `K_WORK_QUEUE_STARTED_BIT` 未設定 | `-ENODEV` | L3573 |
| draining かつ chained でない | `-EBUSY` | 同関数 |
| plugged かつ draining でない | `-EBUSY` | 同関数 |

`chained = (_current == &queue->thread) && !k_is_in_isr()`（L3562）。

**重要**: `K_WORK_CANCELING_BIT` 中の submit は `-EBUSY`（`submit_to_queue_locked` L3614）。また **実行中ワークの再 submit は必ず同じキューへ**（ハンドラ再入防止）。

#### 2.3.4 `k_work_delayable`

| API | 既に遅延中/キュー済みの時 | 根拠 |
| :--- | :--- | :--- |
| `k_work_schedule` | `(busy & ~K_WORK_RUNNING) == 0` の時のみスケジュール。既に DELAYED/QUEUED なら**何もしない（ret=0）** | `k_work_schedule_for_queue` |
| `k_work_reschedule` | `unschedule_locked()` で既存タイムアウトを取消し、**新しい遅延で再設定** | L4317 付近 |

- `schedule_for_queue_locked()`（L4190）: `K_NO_WAIT` なら即 submit、そうでなければ `K_WORK_DELAYED_BIT` を立て `z_add_timeout(&dwork->timeout, work_timeout, delay)`。
- `work_timeout()`（L4113）: タイムアウト基盤から呼ばれ、DELAYED を落として submit。**submit 失敗時は通知されない**（コメント "If not successful there is no notification that the work has been abandoned. Sorry."）。
- ZMK でのデバウンス的用途（「最後の変更から N ms 後に 1 回だけ保存」）には `k_work_reschedule` が適合し、「最初の要求から N ms 後」には `k_work_schedule` が適合します（ZMK 側の実際の使用箇所は未確認）。

#### 2.3.5 ISR / スレッドからの使い分け

| API | ISR から | 根拠 |
| :--- | :--- | :--- |
| `k_work_submit` / `k_work_schedule` / `k_work_reschedule` / `k_work_cancel` | 可（spinlock のみ、スリープなし） | `work.c` 各関数に ISR assert なし |
| `k_work_flush` / `k_work_cancel_sync` / `k_work_flush_delayable` / `k_work_cancel_delayable_sync` / `k_work_queue_drain` | **不可**（`__ASSERT_NO_MSG(!k_is_in_isr())`、`k_sem_take(K_FOREVER)`） | L3752, L3864 ほか |
| `k_thread_create` | **不可** | `z_impl_k_thread_create` の `__ASSERT` |

**リスク**: ワークハンドラ内で `k_work_flush()` を**同じキューの別ワーク**に対して呼ぶと、flusher がそのキュー上で処理されるため自己デッドロックの可能性があります（`queue_flusher_locked()` の構造からの推論。公式な保証記述は資料内になし）。sysworkq ハンドラ内のブロッキング（長い Flash 消去など）は他のワーク全体を遅延させます。

### 2.4 Settings / NVS / `adv360.dtsi`

#### 2.4.1 Flash パーティション（`adv360.dtsi` L140–L163 付近）

| ラベル | reg（開始, サイズ） | 終了（計算） | サイズ | 備考（根拠） |
| :--- | :--- | :--- | :--- | :--- |
| `sd_partition` | `0x00000000, 0x00026000` | 0x25FFF | 152 KiB | L140。用途（SoftDevice/ブートローダ領域）は資料内に説明なし・未確認 |
| `code_partition` | `0x00026000, 0x000c6000` | 0xEBFFF | 792 KiB | L143。`chosen { zephyr,code-partition = &code_partition; }`（L55） |
| `storage_partition` | `0x000ec000, 0x00008000` | 0xF3FFF | 32 KiB | L156。コメント「FCB/LittleFS/NVS if enabled」 |
| `boot_partition` | `0x000f4000, 0x0000c000` | 0xFFFFF | 48 KiB | L160 |

計算上、4 領域は隙間なく 0x000000–0x0FFFFF（1 MiB）を覆っており、dtsi のコメント「0x000ec000〜0x000f3fff はアプリ用に予約」とも一致します（**矛盾なし**）。

- **`chosen` に `zephyr,settings-partition` は無い**（L55 のブロック）。Zephyr 3.5 の Settings NVS バックエンドがどのパーティションを使うか（`storage_partition` ラベル固定か chosen 優先か）は `settings_nvs.c` 未提供のため**未確認**です。
- nRF52840 の Flash ページサイズ（一般に 4 KiB）と NVS の `sector_size` / `sector_count` 設定値は資料外で**未確認**。仮に sector_size = 4 KiB なら 32 KiB / 4 KiB = 8 セクタ（**仮定計算**）。`nvs_mount()` は `sector_size % info.size == 0` と `sector_count >= 2` を要求します（L5380 以降）。

#### 2.4.2 `settings.c` が担う範囲

| シンボル | 行 | 役割 |
| :--- | :--- | :--- |
| `K_MUTEX_DEFINE(settings_lock)` | L5732 | 動的ハンドラリスト保護 |
| `settings_init()` | L5737 | 動的リスト初期化 → `settings_store_init()`（実装未提供） |
| `settings_register()` | L5746 | `CONFIG_SETTINGS_DYNAMIC_HANDLERS` 時。静的・動的の同名登録は `-EEXIST` |
| `settings_name_steq()` | — | `/`（`SETTINGS_NAME_SEPARATOR`）区切りの前方一致。`=`（`SETTINGS_NAME_END`）で終端（定数値は `settings_priv.h` 未提供だがコメントから推定） |
| `settings_parse_and_lookup()` | L5844 | 静的（`settings_handler_static` iterable section）→動的の順に**最長一致**ハンドラを選択 |
| `settings_call_set_handler()` | L5899 | `h_set()` 失敗は LOG_ERR して **rc=0 に握りつぶす** |
| `settings_commit_subtree()` | L5944 | 全ハンドラの `h_commit()` を呼び、最初の非 0 を返す |

**リスク**: `h_set` 失敗が無視されるため、ZMK の保存データ（例: BLE ボンド、キーマップ変更等。ZMK 側のキー名は未確認）の破損/形式不一致がロード時にログのみで黙殺されます。ログレベル次第で気付けない点に注意。

#### 2.4.3 NVS の構造と書き込み（`nvs.c`）

セクタ内レイアウト（`nvs_flash_data_wrt` は `data_wra` を**増加**、`nvs_flash_ate_wrt` は `ate_wra` を**減少**させることから）:

```text
セクタ先頭                                                 セクタ末尾
| data0 | data1 | ... → data_wra      ate_wra ← ... | ATE1 | ATE0 | (gc_done ATE) | close ATE |
```

- 最終 ATE 位置はセクタ close ATE（`id=0xFFFF, len=0`、`offset` は最後の ATE 位置）用（`nvs_sector_close` L4968）。
- `gc_done` ATE も `id=0xFFFF, len=0` だが `offset` は `data_wra`（`nvs_add_gc_done_ate` L4994）。
- 各 ATE は CRC8（`crc8_ccitt(0xff, entry, offsetof(struct nvs_ate, crc8))`）で保護。

`nvs_write()`（L5439）の流れ:

```mermaid
flowchart TD
    W[nvs_write id,data,len] --> R{fs->ready?}
    R -- No --> EA[-EACCES]
    R -- Yes --> L{len > sector_size - 4*ate_size?<br/>L5460}
    L -- Yes --> EI[-EINVAL]
    L -- No --> F[最新の同一 id の ATE を探索<br/>lookup cache or ate_wra から遡る]
    F --> S{同一内容?<br/>nvs_flash_block_cmp L5512}
    S -- 同一 --> Z[0 を返す（書き込まない）]
    S -- 異なる/新規 --> M[mutex lock]
    M --> SP{ate_wra >= data_wra + required_space}
    SP -- Yes --> WE[nvs_flash_wrt_entry L4834<br/>① data 書込 → ② ATE 書込]
    SP -- No --> SC[nvs_sector_close → nvs_gc<br/>gc_count++]
    SC --> GC{gc_count == sector_count?}
    GC -- Yes --> NS[-ENOSPC L5538]
    GC -- No --> SP
    WE --> OK[len を返す]
```

- **データ→ATE の順序**（`nvs_flash_wrt_entry`）により、電源断で ATE が未書き込みなら、そのデータは存在しない扱いになります（CRC8 で不完全 ATE も無効化）。
- 削除 `nvs_delete()`（L5569）= `len=0` の ATE 書き込み。存在しない id の削除は何もしない。
- 最大データ長 = `sector_size - 4*ate_size`（コメント: データ用・close 用・gc_done 用・削除用に 4 ATE）。

`nvs_gc()`（L5012）: 新しい書き込みセクタの**次のセクタ**（最古）を対象に、各有効 ATE について「最新の同一 id の ATE がまさにこのエントリか」を全体走査で確認し、そうなら（かつ削除でなければ）現在セクタへ `nvs_flash_block_move` でコピー → gc_done ATE → 最古セクタを消去。

`nvs_startup()`（L5135）: close 済み→未 close の境界を探して書き込み位置を復元。**全セクタ close なら `-EDEADLK`（L5173）**、ATE とデータ領域が衝突すれば `-ESPIPE`（L5236）。次セクタが空でなく gc_done マーカが無ければ **GC を再実行**（電源断からの復帰）。

---

## 3. 重要データ構造・マクロ対応表

| 構造体 / マクロ / 関数 | 役割 | 定義ファイル（添付md行） |
| :--- | :--- | :--- |
| `struct device` | デバイスインスタンス（ROM） | `include/zephyr/device.h`（L576） |
| `struct device_state` | `init_res` / `initialized`（RAM） | `device.h`（L549） |
| `struct init_entry` | init 関数 + 対象 device | `include/zephyr/init.h`（L1326） |
| `union init_function` | `sys(void)` / `dev(const struct device *)` | `init.h`（L1293） |
| `SYS_INIT` / `SYS_INIT_NAMED` | 非デバイス初期化登録（sub_prio 0） | `init.h`（L1407 / L1423） |
| `Z_INIT_ENTRY_SECTION` | `.z_init_<LEVEL><prio>_<sub>_` セクション名生成 | `init.h`（L1368） |
| `INIT_LEVEL_ORD` | レベル→序数 0..5 | `init.h`（L1382） |
| `DEVICE_DT_DEFINE` | DT ノードからデバイス 3 点セット生成 | `device.h`（L373） |
| `Z_DEVICE_DEFINE` | 共通実体（名前検査・deps・base・init entry） | `device.h`（L1191） |
| `Z_DEVICE_BASE_DEFINE` | `struct device` を iterable section に配置 | `device.h`（L1122） |
| `Z_DEVICE_INIT_ENTRY_DEFINE` | デバイス用 init entry（sub_prio = DT 順） | `device.h`（L1159） |
| `Z_DEVICE_INIT_SUB_PRIO` | `DT_DEP_ORD_STR_SORTABLE` | `device.h`（L1054） |
| `Z_DEVICE_DT_DEV_ID` | `dts_ord_<N>` | `device.h`（L290） |
| `DEVICE_DT_GET` | `&__device_dts_ord_<N>` | `device.h`（L424） |
| `z_cstart()` | カーネル起動本体 | `kernel/init.c`（L1999） |
| `z_sys_init_run_level()` | レベル単位で init entry 実行 | `init.c`（L1711） |
| `bg_thread_main()` | POST_KERNEL 以降と `main()` 呼び出し | `init.c`（L1770） |
| `prepare_multithreading()` | main/idle スレッド準備 | `init.c`（L1904） |
| `z_setup_new_thread()` | スレッド初期化共通 | `kernel/thread.c`（L2688） |
| `z_init_static_threads()` | 静的スレッド起動 | `thread.c`（L2920） |
| `k_work_submit()` | sysworkq へ投入 | `kernel/work.c`（L3708） |
| `submit_to_queue_locked()` | submit 状態判定 | `work.c`（L3614） |
| `work_queue_main()` | ワークキュースレッド本体 | `work.c`（L3903） |
| `k_work_queue_start()` | キュー起動 | `work.c`（L4013） |
| `k_work_schedule()` / `k_work_reschedule()` | 遅延ワーク | `work.c`（L4281 / L4317） |
| `work_timeout()` | 遅延満了→submit | `work.c`（L4113） |
| `k_sys_work_q` | システムワークキュー実体 | **未提供（`kernel/system_work_q.c` と推定・未確認）** |
| `nvs_mount()` / `nvs_startup()` | NVS 初期化・復元 | `subsys/fs/nvs/nvs.c`（L5380 / L5135） |
| `nvs_write()` / `nvs_delete()` / `nvs_read_hist()` | 追記・削除・読出 | `nvs.c`（L5439 / L5569 / L5574） |
| `nvs_sector_close()` / `nvs_gc()` | セクタ close / GC | `nvs.c`（L4968 / L5012） |
| `struct nvs_ate` | id / offset / len / part / crc8 | **未提供（`nvs_priv.h`）**。フィールド名のみ `nvs.c` から判明 |
| `settings_init()` | Settings 初期化（store 初期化呼出し） | `subsys/settings/src/settings.c`（L5737） |
| `settings_parse_and_lookup()` | 最長一致ハンドラ検索 | `settings.c`（L5844） |
| `settings_commit_subtree()` | `h_commit` 一斉呼び出し | `settings.c`（L5944） |
| `storage_partition` | NVS 用 Flash 領域 0xEC000/32 KiB | `adv360.dtsi`（L156） |

---

## 4. ハンズオン演習（生成物から逆向きに読む）

> 前提: `west build` で左手側を `build/left` に出力済み（ビルドコマンドの正確な引数・shield 名は環境依存のため未確認）。以下は **確認手順の例**であり、出力値は本資料からは未確認です。

### 演習 4.1: Kconfig 値の確認（`build/left/zephyr/.config`）

```bash
grep -E '^CONFIG_(SETTINGS|SETTINGS_NVS|NVS|FLASH|FLASH_MAP|MPU_ALLOW_FLASH_WRITE)[=_]' build/left/zephyr/.config
grep -E '^CONFIG_(SYSTEM_WORKQUEUE_STACK_SIZE|SYSTEM_WORKQUEUE_PRIORITY|MAIN_STACK_SIZE|MAIN_THREAD_PRIORITY|ISR_STACK_SIZE)=' build/left/zephyr/.config
grep -E '^CONFIG_(KERNEL_INIT_PRIORITY_DEFAULT|KERNEL_INIT_PRIORITY_DEVICE|KERNEL_INIT_PRIORITY_OBJECTS)=' build/left/zephyr/.config
grep -E '^CONFIG_(NVS_LOOKUP_CACHE|NVS_LOOKUP_CACHE_SIZE|SETTINGS_DYNAMIC_HANDLERS|DEVICE_DEPS|PM_DEVICE|INIT_STACKS|THREAD_STACK_INFO)=' build/left/zephyr/.config
grep -E '^CONFIG_ZMK_SETTINGS' build/left/zephyr/.config   # ZMK 側の保存関連（名称は未確認）
```

確認ポイント:
- `CONFIG_SETTINGS=y` と `CONFIG_SETTINGS_NVS=y` の有無 → NVS バックエンドか。
- `CONFIG_NVS_LOOKUP_CACHE` の有無 → `nvs_write()` の探索経路（§2.4.3）が変わる。
- `CONFIG_DEVICE_DEPS` / `CONFIG_PM_DEVICE` → `struct device` のフィールド有無（L576）。

### 演習 4.2: DTS の確認（`build/left/zephyr/zephyr.dts`）

```bash
grep -n -A3 -E 'storage_partition|code_partition|boot_partition|sd_partition' build/left/zephyr/zephyr.dts
grep -n -A12 'chosen {' build/left/zephyr/zephyr.dts
```

確認ポイント: `adv360.dtsi` の値（§2.4.1 表）が overlay で上書きされていないか。`chosen` に `zephyr,settings-partition` が追加されていないか。

### 演習 4.3: DT ordinal と `__device_dts_ord_<N>` の対応

```bash
grep -n -E 'storage_partition|flash_controller|DT_N_S_soc_S_flash_controller_[0-9a-f]+_ORD ' build/left/zephyr/include/generated/devicetree_generated.h | head
arm-zephyr-eabi-nm -S build/left/zephyr/zephyr.elf | grep -E '__device_dts_ord_|__devstate_dts_ord_' | sort | head -50
```

確認ポイント: `device.h` L290 の `dts_ord_<N>` と生成ヘッダの ORD 番号が一致すること。ツールチェーンの `nm` 名は SDK 依存（未確認）。

### 演習 4.4: init セクションの並びを実物で確認

```bash
arm-zephyr-eabi-nm -n build/left/zephyr/zephyr.elf | grep -E '__init_(EARLY|PRE_KERNEL_1|PRE_KERNEL_2|POST_KERNEL|APPLICATION)_start|__init_end'
arm-zephyr-eabi-nm -n build/left/zephyr/zephyr.elf | grep -E ' __init_' | less
arm-zephyr-eabi-objdump -h build/left/zephyr/zephyr.elf | grep -E 'initlevel|z_init|device'
grep -n -E 'z_init_|__init_' build/left/zephyr/linker.cmd | head -40
```

確認ポイント: `__init_*_start` がアドレス昇順に並び、`z_sys_init_run_level()` の `levels[]` 区間と一致すること。同一レベル内で prio の小さい順に並ぶか（ソート規則は未確認なので**ここで実物確認**）。

### 演習 4.5: `zephyr-3.5-zmk` ソース上の検索

```bash
cd zephyr-3.5-zmk
grep -rn 'k_sys_work_q' kernel/ include/zephyr/kernel.h
grep -rn 'storage_partition\|settings_partition' subsys/settings/
grep -rn 'settings_subsys_init\|settings_load(' subsys/settings/src/
grep -rn 'struct nvs_ate' subsys/fs/nvs/ include/zephyr/fs/
grep -rn 'ADDR_SECT_SHIFT\|NVS_BLOCK_SIZE' subsys/fs/nvs/
grep -rn '__init_PRE_KERNEL_1_start\|CREATE_OBJ_LEVEL' include/zephyr/linker/
```

確認ポイント: 本書 §0 で「未提供・未確認」とした項目を埋めること。

### 演習 4.6（発展）: ランタイム確認

- `CONFIG_SHELL` 有効ビルドでの `kernel threads` / `kernel stacks`、`device list` コマンドで sysworkq スタック使用量とデバイス ready 状態を確認（ZMK ビルドでシェルを有効化できるかは未確認）。
- `CONFIG_NVS_LOG_LEVEL_DBG` 相当で `nvs_mount()` の `LOG_INF("%d Sectors of %d bytes")` を確認し、実 sector_size/count を確定。

---

## 5. 理解度チェック（4 問）

**Q1.** `SYS_INIT(my_init, APPLICATION, 10)` の `my_init()` が `-EIO` を返しました。カーネルの挙動は？ また `K_THREAD_DEFINE` で定義したスレッドと `my_init()` はどちらが先に動きますか？

<details>
<summary>模範解答</summary>

- 戻り値は `z_sys_init_run_level()` で `(void)entry->init_fn.sys();`（添付md L1756）として**破棄**され、起動は続行します。エラーの記録もされません。
- `bg_thread_main()` は `z_sys_init_run_level(INIT_LEVEL_APPLICATION)`（L1798）の**後に** `z_init_static_threads()`（L1800）を呼ぶため、`my_init()` が先です（静的スレッドの開始遅延が 0 でも同様）。

</details>

**Q2.** ドライバの init が失敗したデバイスに対し、`DEVICE_DT_GET()` で得たポインタは `NULL` になりますか？ 安全な使い方は？

<details>
<summary>模範解答</summary>

- なりません。`DEVICE_DT_GET` は `&__device_dts_ord_<N>`（L424）でリンク時に決まる定数アドレスです。init 失敗時は `dev->state->init_res` に正のエラー値が入り、`initialized = true` になります（L1745, L1749）。
- 使う前に `device_is_ready(dev)` を確認します（device.h のコメント「Before using the pointer, the referenced object should be checked using device_is_ready()」）。`z_device_is_ready()` の実装は `device.c` 未提供のため、判定条件の詳細は未確認。

</details>

**Q3.** キー入力 ISR から「200 ms 操作が途切れたら設定保存」を実装したい。`k_work_schedule` と `k_work_reschedule` のどちらを使い、ISR から呼んでよい理由は？ ハンドラ内で避けるべきことは？

<details>
<summary>模範解答</summary>

- 「最後の入力から 200 ms」なら `k_work_reschedule`。`unschedule_locked()` で既存タイムアウトを取消して再設定するため（`k_work_reschedule_for_queue`）。`k_work_schedule` は既に遅延中なら何もしない（`(busy & ~K_WORK_RUNNING) == 0` のときのみ登録）ため「最初の入力から 200 ms」になります。
- 両 API は spinlock のみでスリープせず、ISR 禁止の assert もないので ISR から呼べます。一方 `k_work_flush*` / `k_work_cancel*_sync` は `!k_is_in_isr()` を assert し `k_sem_take(K_FOREVER)` するため不可。
- ハンドラは `k_sys_work_q` 上で走るので、Flash 消去を伴う長い処理は他のワークを遅延させます。同じキュー上のワークへの `k_work_flush` は避けるべきです（デッドロックの可能性）。

</details>

**Q4.** 同じキー（同じ NVS id）に同じ値を何度も保存した場合、Flash は消耗しますか？ 空きがなくなったら何が起き、最終的にどんなエラーが返る可能性がありますか？

<details>
<summary>模範解答</summary>

- `nvs_write()` は最新の同一 id エントリを探し、長さが同じなら `nvs_flash_block_cmp()` で比較し**一致すれば 0 を返して書き込まない**（L5512）。よって同一値の再保存で Flash は消耗しません（ただし Settings 層の名前→id 変換が同じ id を使う前提。`settings_nvs.c` 未提供のため Settings 経由の場合の挙動は未確認）。
- 空きがなければ `nvs_sector_close()` → `nvs_gc()` で最古セクタの有効エントリを移動して消去。これを `sector_count` 回繰り返しても入らなければ `-ENOSPC`（L5538）。
- 起動時に全セクタが close 状態なら `nvs_startup()` が `-EDEADLK`（L5173）を返し、マウントできません。

</details>

---

## 6. 設計検討（検討観点への回答）

### 6.1 現行実装・設計との矛盾・注意点

| # | 指摘 | 根拠 | 判定 |
| :--- | :--- | :--- | :--- |
| 1 | パーティション 4 領域は隙間・重複なしで 1 MiB を覆い、dtsi コメントの予約範囲とも一致 | `adv360.dtsi` L140–L163 | 矛盾なし |
| 2 | `chosen` に settings パーティション指定がない。Settings が `storage_partition` を使うかは backend 実装依存 | `adv360.dtsi` L55、`settings_nvs.c` 未提供 | **未確認** |
| 3 | 相談文の「`kernel/thread.c` で `k_sys_work_q`」は資料上不一致。thread.c に `k_sys_work_q` は登場せず、work.c は参照のみ | 添付md `thread.c` / `work.c` | 資料範囲の不一致（定義は別ファイルと推定） |
| 4 | 相談文の「`settings.c` による NVS バックエンド」も、`settings.c` 自体には NVS 参照がない（`settings_store_init()` 呼び出しのみ） | L5737–L5742 | 資料範囲の不一致 |
| 5 | `SYS_INIT` のセクション「配置」の最終的なソート規則はリンカスクリプト依存 | `init.h` L1368、リンカ未提供 | **未確認** |

### 6.2 失敗時のリスクと影響範囲

| リスク | 発生箇所 | 影響範囲 |
| :--- | :--- | :--- |
| `SYS_INIT` の失敗が黙殺される | `init.c` L1756 | 当該機能のみ不動作、起動は継続 → 症状が遅れて出る |
| `device_is_ready()` 未確認で使用 | `DEVICE_DT_GET` 使用箇所 | HardFault / 不定動作 |
| `h_set` 失敗がログのみで無視 | `settings.c` L5899 | 保存値（ボンド・設定）が黙ってデフォルト化 |
| ワークの submit 失敗（DELAYED 満了時） | `work_timeout()` L4113 | 保存ワークが捨てられても通知なし |
| sysworkq 上の長時間処理（Flash 消去/GC） | `nvs_write()`→`nvs_gc()` | キー処理・BLE 関連ワークの遅延（ZMK 側の実使用キューは未確認） |
| NVS 満杯 / 全 close | `nvs_write()` L5538 / `nvs_startup()` L5173 | 設定保存不能 / 起動時 Settings 全滅 |
| パーティション変更（サイズ・位置） | `adv360.dtsi` | 既存 NVS データが読めず初期化扱い、左右でズレると分割ペアリング不整合の恐れ（ZMK 側挙動は未確認） |

### 6.3 代替案と採否

| 案 | 内容 | 採否 | 根拠 |
| :--- | :--- | :--- | :--- |
| A | Settings バックエンド = NVS（現行想定） | **採用推奨** | 追記型・CRC・GC 復帰（`nvs_startup` の gc_done 判定）・同値書込み抑止を資料で確認できる |
| B | FCB / LittleFS | 不採用（学習対象外） | dtsi コメントで候補として言及のみ。実装未提供で比較根拠なし |
| C | `storage_partition` 拡大 | 保留 | 0xEC000 前後は code/boot に隣接。拡大には code 縮小が必要で影響大。実使用量（`nvs_calc_free_space()`）測定後に判断 |
| D | 保存処理を専用ワークキューへ | 条件付き | `k_work_queue_start()` で独自キュー可能。sysworkq の遅延が実測で問題化した場合のみ（スタック RAM 増） |
| E | 保存に `k_work_reschedule` でデバウンス | 採用推奨 | Flash 消耗と GC 頻度を抑制。ISR から安全に呼べる |

### 6.4 推奨設計（改造時）

1. **ドライバ/モジュール追加**は `DEVICE_DT_INST_DEFINE` を使い、利用側は必ず `device_is_ready()` を確認。
2. **初期化レベル**: Flash/Settings に依存するものは `POST_KERNEL` 以降（カーネル API 使用可、`init.h` コメント）。`SYS_INIT` の失敗は自前でログと状態フラグに残す。
3. **保存**は ISR/入力経路から `k_work_reschedule` で遅延し、ワークハンドラで一括保存。同期 API（flush/cancel_sync）はスレッドからのみ。
4. **パーティション**は左右で同一定義を維持し、変更時は両側の Settings リセット手順を用意（ZMK の reset 手順は未確認）。

### 6.5 確認すべき未確定事項

1. `k_sys_work_q` の定義・起動レベル・スタックサイズ・優先度（`kernel/system_work_q.c`, `.config`）。
2. Settings NVS バックエンドのパーティション選択方法、sector_size/count、名前→NVS id の割り当て方式（`settings_nvs.c`）。
3. `settings_subsys_init()` / `settings_load()` の呼び出し元と時点（ZMK `app/src/main.c` 等）。
4. `struct nvs_ate` のサイズ、`ADDR_SECT_SHIFT`, `NVS_BLOCK_SIZE`（`nvs_priv.h`）。
5. `.z_init_*` セクションのソート規則（リンカスクリプト / `linker.cmd`）。
6. `z_device_state_init()` / `z_device_is_ready()` の実装（`kernel/device.c`）。
7. `sd_partition`（0x0–0x25FFF）の実用途とブートローダ構成。

---

## 7. 次モジュール（Devicetree・Kconfig・West/Build）への橋渡し

| 本モジュールで出た疑問 | 次モジュールで扱う内容 |
| :--- | :--- |
| `DT_DEP_ORD(node_id)` の番号はどこで決まる？ | `devicetree_generated.h` の生成（edtlib / gen_defines）と依存順序 |
| `DEVICE_DT_NAME` の `label` / `node-name@unit` | バインディング YAML とノード名規則 |
| `status = "okay"` が `Z_MAYBE_DEVICE_DECLARE_INTERNAL` に効く理由 | `DT_FOREACH_STATUS_OKAY_NODE` と status の意味 |
| `CONFIG_SETTINGS_NVS` 等はどこで有効化？ | Kconfig の依存・defconfig・`prj.conf` / `*.conf` のマージ順 |
| `build/left` と `build/right` の差分 | West の shield / board 指定、overlay の適用順、`zephyr.dts` と `.config` の生成経路 |
| `adv360.dtsi` の `storage_partition` を変えたら？ | overlay による上書き、`fixed-partitions` バインディング、`FIXED_PARTITION_*` マクロ |

> 次モジュールの準備として、§4 の演習 4.1〜4.3 の出力を保存しておくと、Kconfig/DTS の生成元を逆算する教材としてそのまま使えます。
