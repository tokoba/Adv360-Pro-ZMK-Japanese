# Step 05: Zephyr カーネル実践 — ZMK のコードで読むスレッド・ワークキュー・初期化・デバイスモデル

> 前提: [Step 04](./step04_rtos_fundamentals.md) / 所要時間目安: 5〜6 時間 / 難易度: ★★★★☆

## 学習目標

- Zephyr の **スレッド** と優先度（協調 / プリエンプティブ）、`K_PRIO_COOP` / `K_PRIO_PREEMPT` を説明できる
- **システムワークキュー** と ZMK / Kinesis フォークが追加する **専用ワークキュー** を一覧にし、それぞれの優先度・スタック・用途を答えられる
- `k_work`、`k_work_delayable`、`k_timer`、`k_msgq` を、ZMK の実コード（kscan、activity、underglow、hog）で説明できる
- **ISR → ワーク** の遅延処理パターンを、キー押下の流れに沿って追える
- `SYS_INIT` と **初期化レベル**（EARLY → PRE_KERNEL_1/2 → POST_KERNEL → APPLICATION）と `kernel/init.c` の起動シーケンスを説明できる
- **デバイスモデル**（`struct device`、`DEVICE_DT_DEFINE`、`DEVICE_DT_GET`、`device_get_binding`）と **ロギング** の仕組みを説明できる

> 本ステップのソース参照は、ZMK フォーク `refil/zmk` の `adv360-z3.5-2` ブランチ（以下 `zmk/`）と、`zmkfirmware/zephyr` の `v3.5.0+zmk-fixes`（以下 `zephyr/`）です。行番号はこの版のものです。

---

## 1. スレッド

### 1.1 スレッドの作り方

Zephyr のスレッドは 2 通りで作れます。

```c
/* 静的定義（リンク時に確保、起動時に自動開始） */
K_THREAD_DEFINE(my_tid, 1024, my_entry, NULL, NULL, NULL, 7, 0, 0);

/* 動的作成（スタックは静的に確保しておく） */
K_THREAD_STACK_DEFINE(my_stack, 1024);
struct k_thread my_thread;
k_thread_create(&my_thread, my_stack, K_THREAD_STACK_SIZEOF(my_stack),
                my_entry, NULL, NULL, NULL, K_PRIO_PREEMPT(7), 0, K_NO_WAIT);
```

ZMK 本体は **自前のスレッドをほとんど作らず**、代わりに **ワークキュー**（中身はスレッド）を使います。`grep -rn K_THREAD_DEFINE zmk/app/src` をしても見つかりません（ハンズオン 1）。

### 1.2 優先度の数値

```text
   高い ◄──────────────────────────────────────────────► 低い
   -16  ...  -2   -1  │  0   1   2  ...  14  │  15(idle)
   └──── 協調 ────────┘  └── プリエンプティブ ─┘
   K_PRIO_COOP(x)  = -(CONFIG_NUM_COOP_PRIORITIES - x)
   K_PRIO_PREEMPT(x) = x
```

| Kconfig（`zephyr/kernel/Kconfig`） | 既定 |
|---|---|
| `NUM_COOP_PRIORITIES` | 16 |
| `NUM_PREEMPT_PRIORITIES` | 15 |
| `MAIN_THREAD_PRIORITY` | 0 |
| `MAIN_STACK_SIZE` | 1024 |
| `IDLE_STACK_SIZE` | 320（ARM で FPU 関連が有効な場合）/ 256 |
| `ISR_STACK_SIZE` | 2048 |

### 1.3 main スレッド

`zmk/app/src/main.c` の `main()` は短く、初期化が終わると **return します**。

```c
LOG_MODULE_REGISTER(zmk, CONFIG_ZMK_LOG_LEVEL);

int main(void) {
    LOG_INF("Welcome to ZMK!\n");

#if IS_ENABLED(CONFIG_SETTINGS)
    settings_subsys_init();
    settings_load();          // NVS から BT ボンド・キーマップ変更・RGB 状態などを読み込む
#endif

#ifdef CONFIG_ZMK_DISPLAY
    zmk_display_init();
#endif /* CONFIG_ZMK_DISPLAY */

    return 0;
}
```

ZMK の本体は、`SYS_INIT` で初期化されたモジュール群が **イベント駆動**（割込み → ワーク → イベントマネージャ）で動く構造です。main が終わっても、ワークキューのスレッドや BT スレッドが動き続けます。

---

## 2. ワークキュー

### 2.1 ワークキューとは

**ワークキュー** = 「`k_work` を FIFO で受け取り、順番にハンドラを実行するだけのスレッド」です。

```mermaid
flowchart LR
    ISR["ISR / タイマ満了<br/>（待てない）"] -- k_work_submit --> Q[("キュー")]
    T["他スレッド"] -- k_work_submit --> Q
    Q --> W["ワークキュースレッド<br/>handler(work) を順に実行"]
```

- 同じ `k_work` を何度 submit しても、**実行待ちの間は 1 回分しかキューに入らない**（重複排除）。
- ハンドラはスレッドコンテキストなので、ブロック API も **技術的には** 呼べるが、同じキューの他のワークを止めてしまう。

### 2.2 システムワークキュー（sysworkq）

```c
/* zephyr/kernel/system_work_q.c */
static K_KERNEL_STACK_DEFINE(sys_work_q_stack,
                             CONFIG_SYSTEM_WORKQUEUE_STACK_SIZE);

struct k_work_q k_sys_work_q;

static int k_sys_work_q_init(void)
{
    struct k_work_queue_config cfg = {
        .name = "sysworkq",
        .no_yield = IS_ENABLED(CONFIG_SYSTEM_WORKQUEUE_NO_YIELD),
    };

    k_work_queue_start(&k_sys_work_q,
                sys_work_q_stack,
                K_KERNEL_STACK_SIZEOF(sys_work_q_stack),
                CONFIG_SYSTEM_WORKQUEUE_PRIORITY, &cfg);
    return 0;
}

SYS_INIT(k_sys_work_q_init, POST_KERNEL, CONFIG_KERNEL_INIT_PRIORITY_DEFAULT);
```

- `k_work_submit(&work)` は **このキューに投入** します（`kernel/work.c` L405 で `k_work_submit_to_queue(&k_sys_work_q, work)` を呼ぶ）。
- 優先度 `CONFIG_SYSTEM_WORKQUEUE_PRIORITY` 既定 **-1**（最も低い協調優先度）。
- スタック: Zephyr 既定 1024 → **ZMK が 2048 に上書き**（`zmk/app/Kconfig` の `config SYSTEM_WORKQUEUE_STACK_SIZE` / `default 2048`）。

### 2.3 ZMK / Kinesis フォークのワークキュー一覧

| キュー | 定義場所 | 優先度 | スタック | 用途 | 左 / 右 |
|---|---|---|---|---|---|
| `k_sys_work_q` "sysworkq" | `zephyr/kernel/system_work_q.c` | -1（協調） | 2048（ZMK） | kscan、キーマップ、HID、設定保存、activity など大半 | 両方 |
| `lowprio_work_q` "Low Priority Work Queue" | `zmk/app/src/workqueue.c` | 10 | 768 | RGB アンダーグローのアニメーション等 | 両方（`ZMK_RGB_UNDERGLOW` が select） |
| `hog_work_q` | `zmk/app/src/hog.c` | 5（`ZMK_BLE_THREAD_PRIORITY`） | 768 | BLE HID レポートの notify | 左（central / ホスト接続側） |
| `split_central_split_run_q` | `zmk/app/src/split/bluetooth/central.c` | 5 | 512 | peripheral 側で behavior を実行させる書込み | 左 |
| `split_central_split_led_q` ★ | 同上 | 5 | 512 | **Kinesis 追加**: LED（インジケータ）状態を右手へ | 左 |
| `split_central_split_bl_q` ★ | 同上 | 5 | 512 | **Kinesis 追加**: バックライト状態を右手へ | 左 |
| `service_work_q` | `zmk/app/src/split/bluetooth/service.c` | 5 | 756 | キー位置状態を central へ notify | 右（peripheral） |

★ = 上流 ZMK にはない Kinesis フォーク独自のもの（Step 18）。

```c
/* zmk/app/src/split/bluetooth/central.c（抜粋） */
static int zmk_split_bt_central_init(void) {
    k_work_queue_start(&split_central_split_run_q, split_central_split_run_q_stack,
                       K_THREAD_STACK_SIZEOF(split_central_split_run_q_stack),
                       CONFIG_ZMK_BLE_THREAD_PRIORITY, NULL);

#if IS_ENABLED(CONFIG_ZMK_RGB_UNDERGLOW)
    k_work_queue_start(&split_central_split_led_q, split_central_split_led_q_stack,
                       K_THREAD_STACK_SIZEOF(split_central_split_led_q_stack),
                       CONFIG_ZMK_BLE_THREAD_PRIORITY, NULL);
#endif

#if IS_ENABLED(CONFIG_ZMK_BACKLIGHT)
    k_work_queue_start(&split_central_split_bl_q, split_central_split_bl_q_stack,
                       K_THREAD_STACK_SIZEOF(split_central_split_bl_q_stack),
                       CONFIG_ZMK_BLE_THREAD_PRIORITY, NULL);
#endif
    ...
}
...
SYS_INIT(zmk_split_bt_central_init, APPLICATION, CONFIG_ZMK_BLE_INIT_PRIORITY);
```

> **注意**: 優先度・スタックはすべて Kconfig 既定値です。本リポジトリの defconfig / `config/*.conf` はこれらを上書きしていません（ハンズオン 2 で `.config` を見て確認できます）。

### 2.4 `k_work_delayable`

「指定時間後にワークを投入する」ワークです。

| API（`kernel/work.c`） | 行 | 意味 |
|---|---|---|
| `k_work_init_delayable` | L833 | 初期化 |
| `k_work_schedule` | L978 | まだ予定されていなければ予定する（既存の予定は **変えない**） |
| `k_work_reschedule` | L1014 | 既存の予定を **上書き** して予定し直す |
| `k_work_cancel_delayable` | L1026 | 予定を取り消す |

`schedule` と `reschedule` の違いは重要です。

```text
t=0  k_work_schedule(&w, 100ms)   → t=100 に実行予定
t=50 k_work_schedule(&w, 100ms)   → 変化なし（t=100 のまま）
t=50 k_work_reschedule(&w, 100ms) → t=150 に延期（デバウンス的な使い方）
```

ZMK の設定保存（`backlight.c` など）は `k_work_reschedule(&save_work, K_MSEC(CONFIG_ZMK_SETTINGS_SAVE_DEBOUNCE))` で「最後の変更から一定時間たったら 1 回だけ Flash に保存」しています。Flash の書込み回数を減らす典型パターンです。

---

## 3. 実例 1: キースキャン（GPIO 割込み → `k_work_delayable`）

`zmk/app/module/drivers/kscan/kscan_gpio_matrix.c` は、ISR → ワークの模範例です。

### 3.1 割込みハンドラ（ISR コンテキスト）

```c
static void kscan_matrix_irq_callback_handler(const struct device *port, struct gpio_callback *cb,
                                              const gpio_port_pins_t pin) {
    struct kscan_matrix_irq_callback *irq_data =
        CONTAINER_OF(cb, struct kscan_matrix_irq_callback, callback);
    struct kscan_matrix_data *data = irq_data->dev->data;

    // Disable our interrupts temporarily to avoid re-entry while we scan.
    kscan_matrix_interrupt_disable(data->dev);

    data->scan_time = k_uptime_get();

    k_work_reschedule(&data->work, K_NO_WAIT);
}
```

ISR がやっていることは 3 つだけです: ① 自分の割込みを止める ② 時刻を記録 ③ ワークを「今すぐ」予定する。

### 3.2 ワークハンドラ（sysworkq スレッド）

```c
static void kscan_matrix_work_handler(struct k_work *work) {
    struct k_work_delayable *dwork = k_work_delayable_from_work(work);
    struct kscan_matrix_data *data = CONTAINER_OF(dwork, struct kscan_matrix_data, work);
    kscan_matrix_read(data->dev);
}
```

`CONTAINER_OF` で、`k_work` へのポインタからそれを含むドライバのデータ構造体を逆算しています。Zephyr で頻出のイディオムです。

### 3.3 スキャン継続と終了

```c
static void kscan_matrix_read_continue(const struct device *dev) {
    const struct kscan_matrix_config *config = dev->config;
    struct kscan_matrix_data *data = dev->data;

    data->scan_time += config->debounce_scan_period_ms;

    k_work_reschedule(&data->work, K_TIMEOUT_ABS_MS(data->scan_time));
}

static void kscan_matrix_read_end(const struct device *dev) {
#if USE_INTERRUPTS
    // Return to waiting for an interrupt.
    kscan_matrix_interrupt_enable(dev);
#else
    ...
#endif
}
```

- `K_TIMEOUT_ABS_MS` は **絶対時刻** 指定。相対時間だと処理時間の分だけ周期がずれていくのを防ぎます。
- 押されているキーがある（デバウンス中を含む）間は 1 ms 周期で continue、全部離されたら割込み待ちに戻ります。

### 3.4 全体の流れ

```mermaid
sequenceDiagram
    participant HW as GPIO(行ピン)
    participant ISR as GPIOTE ISR
    participant WQ as sysworkq(-1)
    participant EM as ZMK イベントマネージャ
    participant HID as HID/BLE
    HW->>ISR: 行が High（レベル割込み）
    ISR->>ISR: 割込み無効化, scan_time 記録
    ISR->>WQ: k_work_reschedule(K_NO_WAIT)
    loop 1ms ごと（押下中）
        WQ->>WQ: kscan_matrix_read(): 列を順に High にして行を読む
        WQ->>WQ: zmk_debounce_update()
        WQ-->>EM: デバウンス確定 → kscan コールバック → position イベント
    end
    EM->>HID: keymap → hid → hog_work_q / USB
    WQ->>HW: 全キー解放 → 割込み再有効化・全列 High
```

---

## 4. 実例 2: アイドル検出（`k_timer` → `k_work`）

```c
/* zmk/app/src/activity.c（抜粋） */
void activity_work_handler(struct k_work *work) {
    int32_t current = k_uptime_get();
    int32_t inactive_time = current - activity_last_uptime;
#if IS_ENABLED(CONFIG_ZMK_SLEEP)
    if (inactive_time > MAX_SLEEP_MS && !is_usb_power_present()) {
        ...
        sys_poweroff();
    } else
#endif /* IS_ENABLED(CONFIG_ZMK_SLEEP) */
        if (inactive_time > MAX_IDLE_MS) {
            set_state(ZMK_ACTIVITY_IDLE);
        }
}

K_WORK_DEFINE(activity_work, activity_work_handler);

void activity_expiry_function(struct k_timer *_timer) { k_work_submit(&activity_work); }

K_TIMER_DEFINE(activity_timer, activity_expiry_function, NULL);

static int activity_init(void) {
    activity_last_uptime = k_uptime_get();

    k_timer_start(&activity_timer, K_SECONDS(1), K_SECONDS(1));
    return 0;
}
...
SYS_INIT(activity_init, APPLICATION, CONFIG_APPLICATION_INIT_PRIORITY);
```

| 要素 | コンテキスト | 役割 |
|---|---|---|
| `activity_timer` | — | 1 秒周期の `k_timer` |
| `activity_expiry_function` | **ISR**（`zephyr/kernel/timer.c` L27 `z_timer_expiration_handler` から呼ばれる） | `k_work_submit` だけ |
| `activity_work_handler` | sysworkq スレッド | 無操作時間を計算し、`ZMK_IDLE_TIMEOUT`（既定 30000 ms）を超えたら IDLE 状態へ |

IDLE になると `zmk_activity_state_changed` イベントが発行され、RGB（右手 defconfig は `RGB_UNDERGLOW_AUTO_OFF_IDLE=n`、左手は `y`）やバックライト（`BACKLIGHT_AUTO_OFF_IDLE=y`）が消灯します。

> `CONFIG_ZMK_SLEEP` は `depends on HAS_POWEROFF` で、本リポジトリの defconfig では設定されていないため、`sys_poweroff()` の分岐はビルドされません（`ZMK_IDLE_SLEEP_TIMEOUT` 既定 900000 ms も無効）。

---

## 5. 実例 3: RGB アニメーション（`k_timer` → 低優先度キュー）

```c
/* zmk/app/src/rgb_underglow.c（抜粋） */
K_WORK_DEFINE(underglow_tick_work, zmk_rgb_underglow_tick);

static void zmk_rgb_underglow_tick_handler(struct k_timer *timer) {
    ...
    k_work_submit_to_queue(zmk_workqueue_lowprio_work_q(), &underglow_tick_work);
}

K_TIMER_DEFINE(underglow_tick, zmk_rgb_underglow_tick_handler, NULL);
...
k_timer_start(&underglow_tick, K_NO_WAIT, K_MSEC(50));   // 50ms = 20fps
```

activity との違いは **投入先が低優先度キュー（優先度 10）** であることです。LED の色計算と SPI 送信がどれだけ時間を食っても、sysworkq（-1）のキースキャンや hog_work_q（5）の BLE 送信を邪魔しません。

---

## 6. 実例 4: BLE HID 送信（`k_msgq` + 専用ワークキュー）

```c
/* zmk/app/src/hog.c（抜粋） */
K_THREAD_STACK_DEFINE(hog_q_stack, CONFIG_ZMK_BLE_THREAD_STACK_SIZE);

struct k_work_q hog_work_q;

K_MSGQ_DEFINE(zmk_hog_keyboard_msgq, sizeof(struct zmk_hid_keyboard_report_body),
              CONFIG_ZMK_BLE_KEYBOARD_REPORT_QUEUE_SIZE, 4);

void send_keyboard_report_callback(struct k_work *work) {
    struct zmk_hid_keyboard_report_body report;

    while (k_msgq_get(&zmk_hog_keyboard_msgq, &report, K_NO_WAIT) == 0) {
        struct bt_conn *conn = zmk_ble_active_profile_conn();
        ...
        int err = bt_gatt_notify_cb(conn, &notify_params);
        ...
    }
}

K_WORK_DEFINE(hog_keyboard_work, send_keyboard_report_callback);

int zmk_hog_send_keyboard_report(struct zmk_hid_keyboard_report_body *report) {
    int err = k_msgq_put(&zmk_hog_keyboard_msgq, report, K_MSEC(100));
    if (err) {
        switch (err) {
        case -EAGAIN: {
            LOG_WRN("Keyboard message queue full, popping first message and queueing again");
            struct zmk_hid_keyboard_report_body discarded_report;
            k_msgq_get(&zmk_hog_keyboard_msgq, &discarded_report, K_NO_WAIT);
            return zmk_hog_send_keyboard_report(report);
        }
        ...
    }

    k_work_submit_to_queue(&hog_work_q, &hog_keyboard_work);
    ...
}
```

```text
sysworkq（キーマップ処理）                     hog_work_q（優先度 5）
   │ zmk_hog_send_keyboard_report(r1)              │
   │   k_msgq_put(r1) ──► [r1]                     │
   │   submit ───────────────────────────────────► │ （プリエンプティブ 5 は協調 -1 に
   │ zmk_hog_send_keyboard_report(r2)              │   割り込めないので、sysworkq が
   │   k_msgq_put(r2) ──► [r1][r2]                 │   ワークを終えて待ちに入るまで待つ）
   ▼ ワーク終了                                    ▼
                                             k_msgq_get(r1) → notify
                                             k_msgq_get(r2) → notify
```

設計上のポイント:

- **メッセージキューはデータをコピー** するので、送り手のスタック上の `report` がすぐ消えても安全。
- キューの深さ `CONFIG_ZMK_BLE_KEYBOARD_REPORT_QUEUE_SIZE` 既定 **20**。BLE が詰まって満杯（100 ms 待っても空かない = `-EAGAIN`）になったら **最古を捨てて** 最新を入れる。
- `while (k_msgq_get(...))` で溜まった分をまとめて送る。`k_work` の重複排除と相性が良い。

---

## 7. 初期化: `SYS_INIT` と起動シーケンス

### 7.1 初期化レベル

| レベル | タイミング | 使える機能 | 例（このビルド） |
|---|---|---|---|
| `EARLY` | `z_cstart` 直後 | ほぼ何もない | — |
| `PRE_KERNEL_1` | カーネルオブジェクト使用前 | 割込みなし、カーネルサービスなし | `soc.c` の nRF 初期化（ICACHE・DCDC）、クロック制御 |
| `PRE_KERNEL_2` | 同上（PRE_KERNEL_1 に依存するもの） | 同上 | システムタイマ |
| `POST_KERNEL` | カーネル起動後、main スレッド上 | スレッド・セマフォ・タイマ等 | sysworkq、ZMK lowprio キュー、kscan、ext_power、GPIO などのデバイス |
| `APPLICATION` | POST_KERNEL の後、`main()` の前 | すべて | ZMK の大半（BLE、hog、split、activity、underglow、USB） |
| `SMP` | マルチコアのみ | — | nRF52840 では不使用 |

同じレベル内では **優先度の数値が小さいほど先** に実行されます。

| Kconfig | 既定 |
|---|---|
| `KERNEL_INIT_PRIORITY_DEFAULT` | 40 |
| `KERNEL_INIT_PRIORITY_DEVICE` | 50 |
| `APPLICATION_INIT_PRIORITY` | 90 |
| `ZMK_BLE_INIT_PRIORITY` | 50 |
| `ZMK_USB_INIT_PRIORITY` | 94（`usb.c`） |
| `ZMK_USB_HID_INIT_PRIORITY` | 95（`usb_hid.c`） |

### 7.2 `kernel/init.c` の流れ

```c
/* zephyr/kernel/init.c L268 */
static void z_sys_init_run_level(enum init_level level)
{
    static const struct init_entry *levels[] = {
        __init_EARLY_start,
        __init_PRE_KERNEL_1_start,
        __init_PRE_KERNEL_2_start,
        __init_POST_KERNEL_start,
        __init_APPLICATION_start,
#ifdef CONFIG_SMP
        __init_SMP_start,
#endif
        /* End marker */
        __init_end,
    };
    const struct init_entry *entry;

    for (entry = levels[level]; entry < levels[level+1]; entry++) {
        const struct device *dev = entry->dev;

        if (dev != NULL) {
            int rc = 0;

            if (entry->init_fn.dev != NULL) {
                rc = entry->init_fn.dev(dev);
                ...
```

`SYS_INIT` や `DEVICE_DT_DEFINE` は、`struct init_entry` を **リンカセクション**（`.z_init_POST_KERNEL_P_50_...` のような名前）に置きます。リンカスクリプトがセクション名でソートして並べるので、`__init_POST_KERNEL_start` から次のレベルの先頭までを順に呼ぶだけで「レベル順・優先度順」の初期化になります。**呼び出し順はコンパイル時に決まり、実行時の登録処理はありません。**

```mermaid
flowchart TD
    R["リセット → z_arm_reset → z_prep_c"] --> C["z_cstart() L556"]
    C --> E["z_sys_init_run_level(EARLY) L562"]
    E --> P1["PRE_KERNEL_1 L581<br/>soc 初期化, クロック"]
    P1 --> P2["PRE_KERNEL_2 L582<br/>システムタイマ(RTC1)"]
    P2 --> SW["switch_to_main_thread(prepare_multithreading()) L598<br/>ここからスレッドとして動く"]
    SW --> BG["bg_thread_main() L327"]
    BG --> PK["POST_KERNEL L343<br/>sysworkq, lowprio_q, GPIO, kscan, ext_power..."]
    PK --> BB["boot_banner() L347"]
    BB --> AP["APPLICATION L355<br/>BLE, hog, split, activity, underglow, USB"]
    AP --> ST["z_init_static_threads() L357<br/>K_THREAD_DEFINE のスレッド開始"]
    ST --> M["main() L376<br/>settings_load()"]
```

> `settings_load()` は **main の中**、つまり APPLICATION レベルの初期化がすべて終わった後で呼ばれます。BT ボンド情報や保存済みの RGB 状態は、各モジュールの初期化後に `SETTINGS_STATIC_HANDLER_DEFINE` のコールバック経由で反映されます（Step 16）。

---

## 8. デバイスモデル

### 8.1 `struct device`

```c
/* zephyr/include/zephyr/device.h（概略） */
struct device {
    const char *name;          /* device_get_binding() で検索される名前 */
    const void *config;        /* ROM: DT から生成された設定（ピン番号など） */
    const void *api;           /* ドライバ API の関数ポインタ表 */
    struct device_state *state;/* 初期化済みフラグ、init の戻り値 */
    void *data;                /* RAM: 実行時の状態 */
    ...                        /* deps, pm など（Kconfig 依存） */
};
```

- **config**（const、Flash）と **data**（RAM）を分けることで、RAM を節約しつつ同じドライバを複数インスタンス化できます。
- **api** は「サブシステム API」（`kscan_driver_api`、`led_strip_driver_api` など）。アプリは `kscan_config(dev, cb)` のような汎用関数を呼び、内部で `dev->api->config(...)` に振り分けられます。

### 8.2 デバイスの定義

| マクロ（`device.h`） | 行 | 用途 |
|---|---|---|
| `DEVICE_DEFINE` | L127 | DT を使わないデバイス |
| `DEVICE_DT_DEFINE(node_id, ...)` | L178 | DT ノードからデバイスを定義 |
| `DEVICE_DT_INST_DEFINE(inst, ...)` | L195 | `DT_DRV_COMPAT` のインスタンス番号版（ドライバで最頻） |
| `DEVICE_DT_GET(node_id)` | L229 | DT ノードに対応する `struct device *` を **コンパイル時に** 取得 |

kscan ドライバの例:

```c
/* kscan_gpio_matrix.c（マクロ展開部の抜粋） */
PM_DEVICE_DT_INST_DEFINE(n, kscan_matrix_pm_action);
DEVICE_DT_INST_DEFINE(n, &kscan_matrix_init, PM_DEVICE_DT_INST_GET(n), &kscan_matrix_data_##n,
                      &kscan_matrix_config_##n, POST_KERNEL, CONFIG_KSCAN_INIT_PRIORITY,
                      &kscan_matrix_api);
```

→ Adv360 の `kscan0` ノード（`compatible = "zmk,kscan-gpio-matrix"`）1 つにつき、1 個の `struct device` が生成され、POST_KERNEL で `kscan_matrix_init()` が呼ばれます。

### 8.3 デバイスの取得: 3 つの方法

```c
/* ① DT ノードから（推奨、コンパイル時解決） */
static const struct device *const ext_power = DEVICE_DT_GET(DT_INST(0, zmk_ext_power_generic));
                                                  /* zmk/app/src/rgb_underglow.c L96 */

/* ② chosen から（ボードが選んだものを使う） */
led_strip = DEVICE_DT_GET(DT_CHOSEN(zmk_underglow));   /* rgb_underglow.c（STRIP_CHOSEN） */

/* ③ 名前検索（実行時、古い方式） */
const struct device *ext_power = device_get_binding("EXT_POWER");
                                                  /* zmk/app/src/behaviors/behavior_ext_power.c */
```

| 方法 | 解決時期 | 失敗の検出 | 備考 |
|---|---|---|---|
| `DEVICE_DT_GET` | コンパイル / リンク時 | ノードがなければ **ビルドエラー** | 使用前に `device_is_ready()` を確認 |
| `DT_CHOSEN` | 同上 | 同上 | ボード差を `chosen` で吸収できる |
| `device_get_binding` | 実行時（文字列比較） | NULL が返る | 名前は `DEVICE_DT_NAME` = `label` プロパティ、なければ **ノード名** |

③のために、Adv360 の `adv360.dtsi` では外部電源ノードが **`EXT_POWER`（大文字）** という名前で定義されています（Step 03 の 6.3）。ノード名を変えると、ビルドは通るのに実行時に `&ext_power` behavior が動かなくなる、という分かりにくい不具合になります。

### 8.4 `chosen` の一覧（Adv360）

| chosen | ノード | 使う側 |
|---|---|---|
| `zmk,kscan` | `&kscan0` | `zmk/app/include/zmk/matrix.h`（`ZMK_MATRIX_NODE_ID`）経由で kscan / 物理レイアウト処理 |
| `zmk,physical-layout` | `&physical_layout0` | `zmk/app/src/physical_layouts.c` |
| `zmk,underglow` | `&led_strip` | `rgb_underglow.c` |
| `zmk,backlight` | `&backlight` | `backlight.c` |
| `zmk,battery` | `&vbatt` | `battery.c` |
| `zephyr,code-partition` / `sram` / `flash` | `&code_partition` / `&sram0` / `&flash0` | Zephyr リンカ |

---

## 9. ロギング

### 9.1 仕組み

```c
LOG_MODULE_REGISTER(zmk, CONFIG_ZMK_LOG_LEVEL);   /* main.c: モジュール "zmk" を登録 */
LOG_MODULE_DECLARE(zmk, CONFIG_ZMK_LOG_LEVEL);    /* 他ファイル: 同じモジュールを共有 */

LOG_ERR("..."); LOG_WRN("..."); LOG_INF("..."); LOG_DBG("Sending event at %i,%i state %s", r, c, ...);
```

- **コンパイル時フィルタ**: `CONFIG_ZMK_LOG_LEVEL`（既定 4 = DBG）より詳細なログは **コードごと消える**。
- `CONFIG_LOG` 自体が無効（本リポジトリの通常ビルド）なら、すべての `LOG_*` は空になり、Flash も CPU も消費しません。
- **遅延（deferred）モード**（Zephyr 既定）: `LOG_*` はバッファに書くだけで、出力は低優先度のログスレッドが行う → ISR からでも呼べる。

### 9.2 ZMK でログを有効にする

| 方法 | 内容 |
|---|---|
| `CONFIG_ZMK_USB_LOGGING=y` | `LOG`、`USB_CDC_ACM` などを select。USB シリアルにログ出力 |
| snippet `zmk-usb-logging` | `zmk/app/snippets/zmk-usb-logging/`。`&zephyr_udc0` の下に `cdc-acm-uart` を追加し `zephyr,console` に設定 |
| `CONFIG_ZMK_RTT_LOGGING=y` | SEGGER RTT 経由（SWD デバッガ必須） |

```bash
west build -s zmk/app -d build/left -b adv360_left -S zmk-usb-logging -- -DZMK_CONFIG="$(pwd)/config"
```

> **注意**: `CONFIG_ZMK_USB_LOGGING` を有効にすると `LOG_PROCESS_THREAD_STARTUP_DELAY_MS` の既定が 1000 になり（`zmk/app/Kconfig`）、起動直後 1 秒間のログは出力が遅れます。また USB CDC やログ処理で RAM・消費電力が増えるため、デバッグ用ビルドと常用ビルドは分けましょう（Step 20）。

---

## コードリーディング: `kernel/timer.c` の満了処理

```c
/* zephyr/kernel/timer.c L27 付近（概略） */
void z_timer_expiration_handler(struct _timeout *t)
{
    struct k_timer *timer = CONTAINER_OF(t, struct k_timer, timeout);
    ...
    /* 周期タイマなら次の満了を再登録 */
    ...
    timer->status += 1U;
    ...
    /* invoke timer expiry function */
    if (timer->expiry_fn != NULL) {
        timer->expiry_fn(timer);        /* ← activity_expiry_function はここで呼ばれる（ISR 内） */
    }
    ...
    /* k_timer_status_sync() で待っているスレッドを起こす */
}
```

このハンドラは、システムタイマ（RTC1）の割込みから `sys_clock_announce()` → タイムアウトキュー処理 → の流れで呼ばれます。したがって `expiry_fn` は **割込みコンテキスト** で走ります。

---

## 図解: Adv360 左手のスレッド / ワークキュー構成

```text
 優先度  スレッド / キュー                 主なワーク
 ───── ────────────────────────────── ─────────────────────────────────────
  協調  BT Controller / Host スレッド     無線・HCI・L2CAP（Step 14）
  -1    sysworkq          (2048B)       kscan読取, keymap, hid, activity, 設定保存
   0    main              (1024B)       settings_load() → return
   5    hog_work_q        (768B)        BLE HID notify ← k_msgq(20)
   5    split_run_q       (512B)        右手へ behavior 実行指示
   5    split_led_q ★     (512B)        右手へ LED 状態   ← k_msgq(5)
   5    split_bl_q  ★     (512B)        右手へ BL 状態    ← k_msgq(5)
  10    lowprio_work_q    (768B)        RGB アニメ(50ms), underglow off
  15    idle                           WFI（RTC1 で起床）
 ───── ────────────────────────────── ─────────────────────────────────────
 割込み: GPIOTE(kscan), RTC1(sys timer → k_timer), USBD, RADIO/RTC0/TIMER0(BT), SPIM3, SAADC
```

（BT スレッドの具体的な優先度・スタックは Zephyr BT の Kconfig で決まり、Step 14 で扱います。右手は hog/split_* の代わりに `service_work_q`(5, 756B) を持ちます）

---

## ハンズオン

### ハンズオン 1: スレッド / ワークキュー定義を列挙

```bash
cd <west workspace>
grep -rn "K_THREAD_DEFINE\|k_thread_create\|k_work_queue_start" zmk/app/src zmk/app/module
```

**期待結果**: `K_THREAD_DEFINE` は見つからず、`k_work_queue_start` が `workqueue.c`、`hog.c`、`split/bluetooth/central.c`（3 か所）、`split/bluetooth/service.c` などで見つかる。

### ハンズオン 2: `.config` で実際の値を確認

```bash
grep -E "CONFIG_(SYSTEM_WORKQUEUE_(PRIORITY|STACK_SIZE)|ZMK_LOW_PRIORITY_THREAD_(PRIORITY|STACK_SIZE)|ZMK_BLE_THREAD_(PRIORITY|STACK_SIZE)|ZMK_BLE_KEYBOARD_REPORT_QUEUE_SIZE|ZMK_SPLIT_BLE_CENTRAL_SPLIT_(LED|BL|RUN)_STACK_SIZE|APPLICATION_INIT_PRIORITY|KERNEL_INIT_PRIORITY_DEFAULT)=" build/left/zephyr/.config
```

**期待結果**: 2.3 節の表と一致する値。

### ハンズオン 3: 初期化順をリンカマップで見る

```bash
grep -n "\.z_init_" build/left/zephyr/zephyr.map | head -60
```

**期待結果**: `.z_init_PRE_KERNEL_1_P_...`、`.z_init_POST_KERNEL_P_...`、`.z_init_APPLICATION_P_...` のようなセクションが並ぶ。どの関数 / デバイスがどのレベル・優先度に入っているかを 5 つ書き出してください。

> セクション名の形式は Zephyr のバージョンで変わることがあります。出力が違う場合は `grep -n "__init_" build/left/zephyr/zephyr.map` も試してください。

### ハンズオン 4: 自分でワークを書く（ビルドのみ）

`config/` に独自 C コードを追加する仕組みはこのリポジトリにはないため、ZMK のローカルクローン上で試します（Step 21 でモジュール化を扱います）。`zmk/app/src/` に次のファイルを置き、`CMakeLists.txt` に追加してビルドが通ることを確認してください。

```c
/* hello_work.c — 学習用。実機には書き込まないこと */
#include <zephyr/kernel.h>
#include <zephyr/init.h>
#include <zephyr/logging/log.h>
LOG_MODULE_DECLARE(zmk, CONFIG_ZMK_LOG_LEVEL);

static void hello_handler(struct k_work *work) { LOG_INF("hello from sysworkq"); }
static K_WORK_DELAYABLE_DEFINE(hello_work, hello_handler);

static int hello_init(void) {
    k_work_schedule(&hello_work, K_SECONDS(5));
    return 0;
}
SYS_INIT(hello_init, APPLICATION, CONFIG_APPLICATION_INIT_PRIORITY);
```

**発展**: `k_work_schedule` を `k_timer` + `k_work_submit` に書き換えて、同じ動作になることを説明してください。

### ハンズオン 5: `device_get_binding` の名前を確認

```bash
grep -n "EXT_POWER" build/left/zephyr/zephyr.dts
grep -rn "device_get_binding" zmk/app/src
```

`EXT_POWER` ノードの名前を仮に `ext_power` に変えたら何が起きるか（ビルドは通るか、実行時どうなるか）を予想してください。

<details><summary>答え</summary>

`DEVICE_DT_GET(DT_INST(0, zmk_ext_power_generic))` は compatible で探すので影響なし、ビルドも通る。しかし `behavior_ext_power.c` の `device_get_binding("EXT_POWER")` は NULL を返し、`&ext_power` behavior が動作しなくなる（エラーログを出して失敗）。

</details>

---

## 理解度チェック

**Q1.** ZMK のキースキャンが「ISR では最小限、残りはワーク」という構造になっている理由を 2 つ挙げてください。

<details><summary>解答</summary>

(1) ISR は待てない（スキャンは列切り替えごとに待ちやデバウンスの時間管理が必要）。(2) ISR の実行時間が長いと、BLE などの他の割込みやスレッドの応答性を損なう。加えて、キースキャン後の処理（キーマップ評価・HID 送信）がスレッドコンテキストを前提にしていることも理由。

</details>

**Q2.** `k_work_schedule` と `k_work_reschedule` の違いを説明し、設定保存のデバウンスにどちらが適するか答えてください。

<details><summary>解答</summary>

`schedule` は既に予定がある場合は変更しない。`reschedule` は既存の予定を上書きして時刻を延ばす。「最後の変更から一定時間後に 1 回保存」したい設定保存には `reschedule` が適する（ZMK の `backlight.c` などが使用）。

</details>

**Q3.** `hog_work_q`（優先度 5）は sysworkq（優先度 -1）より数値が大きいですが、キー入力の BLE 送信が遅れすぎないのはなぜですか？

<details><summary>解答</summary>

sysworkq のワーク（キースキャン、キーマップ処理）は短時間で終わり、終わるとキューが空になって待ち状態になる。その時点で hog_work_q が Ready なら即座に実行される。協調スレッドはプリエンプトされないだけで、CPU を独占し続けるわけではない。また、hog は msgq で溜まった分をまとめて送る。

</details>

**Q4.** `settings_load()` が呼ばれるのは初期化シーケンスのどこですか？ そのことで、各モジュールの初期化コードは何に注意する必要がありますか？

<details><summary>解答</summary>

`bg_thread_main()` の最後に呼ばれる `main()` の中（APPLICATION レベル初期化と静的スレッド開始の後）。そのため各モジュールの `SYS_INIT` 時点では保存値はまだ読み込まれていない。保存値は settings ハンドラのコールバックで後から反映されるので、初期化時は既定値で動き、ロード時に状態を更新できるよう作る必要がある。

</details>

**Q5.** `DEVICE_DT_GET` と `device_get_binding` の違いを、失敗時の挙動の観点から説明してください。

<details><summary>解答</summary>

`DEVICE_DT_GET` はコンパイル時にノードからデバイスを解決し、ノードやデバイスが存在しなければビルド（リンク）エラーになる（使用前に `device_is_ready()` で初期化成功を確認する）。`device_get_binding` は実行時に名前文字列で検索し、見つからなければ NULL を返すだけなので、名前の不一致は実行時まで発覚しない。

</details>

---

## 参考資料

- Zephyr Threads: https://docs.zephyrproject.org/3.5.0/kernel/services/threads/index.html
- Zephyr Workqueue Threads: https://docs.zephyrproject.org/3.5.0/kernel/services/threads/workqueue.html
- Zephyr Timers: https://docs.zephyrproject.org/3.5.0/kernel/services/timing/timers.html
- Zephyr Message Queues: https://docs.zephyrproject.org/3.5.0/kernel/services/data_passing/message_queues.html
- Zephyr Device Driver Model: https://docs.zephyrproject.org/3.5.0/kernel/drivers/index.html
- Zephyr Logging: https://docs.zephyrproject.org/3.5.0/services/logging/index.html
- `kernel/init.c`: https://github.com/zmkfirmware/zephyr/blob/v3.5.0%2Bzmk-fixes/kernel/init.c
- `kernel/work.c`: https://github.com/zmkfirmware/zephyr/blob/v3.5.0%2Bzmk-fixes/kernel/work.c
- `kernel/system_work_q.c`: https://github.com/zmkfirmware/zephyr/blob/v3.5.0%2Bzmk-fixes/kernel/system_work_q.c
- `include/zephyr/device.h`: https://github.com/zmkfirmware/zephyr/blob/v3.5.0%2Bzmk-fixes/include/zephyr/device.h
- ZMK `workqueue.c`: https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/workqueue.c
- ZMK `activity.c`: https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/activity.c
- ZMK `hog.c`: https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/hog.c
- ZMK `split/bluetooth/central.c`: https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/split/bluetooth/central.c
- ZMK USB ロギング: https://zmk.dev/docs/development/usb-logging

## 次のステップ

- [Step 06: Devicetree 入門](./step06_zephyr_devicetree.md) — 本ステップで何度も出てきた `DT_CHOSEN` や `DEVICE_DT_GET` の元になる Devicetree を体系的に学びます。
