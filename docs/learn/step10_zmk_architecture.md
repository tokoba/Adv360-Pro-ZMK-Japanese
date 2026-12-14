# Step 10: ZMK アーキテクチャ全体像 ― ソースツリー・起動シーケンス・イベントマネージャ

> 前提: [Step05](./step05_zephyr_kernel.md)（Zephyr カーネル）、[Step06](./step06_zephyr_devicetree.md)（Devicetree）、[Step07](./step07_zephyr_kconfig.md)（Kconfig）、[Step09](./step09_build_env_docker_ci.md)（ビルド環境） / 所要時間目安: 3〜4時間 / 難易度: ★★★☆☆

## 学習目標

- ZMK のソースツリー（`app/src` 配下）について、どのファイルが何の役割を持つのかを地図として説明できる
- 電源投入から `main()` を経てキー入力を受け付けるまでの初期化の順番（`SYS_INIT` の優先度）を追える
- ZMK イベントマネージャの仕組み（`ZMK_EVENT_DECLARE` / `ZMK_EVENT_IMPL` / `ZMK_LISTENER` / `ZMK_SUBSCRIPTION`）と、BUBBLE / HANDLED / CAPTURED の意味を説明できる
- スプリット構成で左（セントラル）と右（ペリフェラル）にどのコードが入るか、CMake の条件から読み取れる
- Kinesis フォーク（`refil/zmk` の `adv360-z3.5-2` ブランチ）が upstream ZMK のどこを変えているかを把握する

---

## 1. 概念: ZMK は「Zephyr アプリケーション」である

ZMK はそれ自体が OS というわけではありません。**Zephyr RTOS の上で動く 1 つのアプリケーション**です。
[Step05](./step05_zephyr_kernel.md)〜[Step07](./step07_zephyr_kconfig.md) で学んだ Zephyr の仕組み（スレッド、ワークキュー、Devicetree、Kconfig）を、ZMK はそのまま使っています。

```
┌───────────────────────────────────────────────────────────┐
│ config/ (このリポジトリ)  : adv360.keymap, boards/arm/adv360 │  ← ユーザー設定
├───────────────────────────────────────────────────────────┤
│ ZMK app (refil/zmk adv360-z3.5-2)                          │
│   keymap / behaviors / hid / endpoints / split / studio    │  ← キーボードのロジック
├───────────────────────────────────────────────────────────┤
│ Zephyr v3.5.0+zmk-fixes                                    │
│   kernel / drivers (gpio, usb_dc_nrfx, spi) / BLE / settings│  ← RTOS とドライバ
├───────────────────────────────────────────────────────────┤
│ nRF52840 (Cortex-M4F) + Adafruit nRF52 UF2 ブートローダー(推定)│  ← ハードウェア
└───────────────────────────────────────────────────────────┘
```

どのリビジョンを使うかは、[`config/west.yml`](../../config/west.yml) で指定されています。

```yaml
projects:
  - name: zmk
    remote: refil
    revision: adv360-z3.5-2
    import: app/west.yml
```

`import: app/west.yml` があるので、ZMK 側の `app/west.yml` に書かれた Zephyr（`zmkfirmware/zephyr` の `v3.5.0+zmk-fixes`）やモジュールも一緒に取得されます。

> 補足: ブートローダーの種類は Kinesis が公開していないため **推定** です。UF2 で書き込む仕組みや `RST_UF2` (0x57) については [Step19](./step19_bootloader_flashing.md) を参照してください。

---

## 2. 仕組み: ソースツリー地図

### 2.1 トップレベル `app/` の構成

| パス | 役割 |
|------|------|
| `app/src/` | ZMK 本体の C ソース |
| `app/include/zmk/` | ZMK 内部 API のヘッダ |
| `app/include/dt-bindings/zmk/` | キーマップで使うマクロ（`keys.h`, `bt.h`, `rgb.h` など） |
| `app/dts/behaviors/*.dtsi` | 標準ビヘイビアのノード定義（`&kp`, `&mo` など） |
| `app/dts/bindings/` | Devicetree バインディング YAML |
| `app/module/` | ZMK 独自のドライバ（kscan など）とライブラリ（debounce） |
| `app/boards/` | ZMK 同梱のボード定義（`adv360pro` を含む） |
| `app/Kconfig`, `Kconfig.behaviors`, `Kconfig.defaults` | ZMK の設定項目 |
| `app/CMakeLists.txt` | どのソースをビルドに含めるかの条件 |
| `app/include/linker/zmk-events.ld` | イベント用リンカセクションの定義 |

### 2.2 `app/src/` 直下のファイル（全件）

| ファイル | 行数 | 役割 |
|----------|-----:|------|
| `activity.c` | 125 | アクティブ/アイドル/スリープ状態を管理する |
| `backlight.c` | 235 | バックライト（PWM LED）の制御 |
| `battery.c` | 177 | バッテリー残量を読み、`battery_state_changed` を発行する |
| `behavior.c` | 414 | ビヘイビアの検索と呼び出し（`zmk_behavior_invoke_binding`）、locality に応じた振り分け |
| `behavior_queue.c` | 82 | マクロなどが使う「遅延実行キュー」 |
| `ble.c` | 814 | BLE プロファイル管理、広告、ペアリング |
| `combo.c` | 548 | コンボ（複数キー同時押し）の検出 |
| `conditional_layer.c` | 124 | 条件付きレイヤー（if-layers → then-layer） |
| `endpoints.c` | 373 | 出力先（USB か BLE か）を選ぶ |
| `event_manager.c` | 82 | イベントの配送（このステップの主題） |
| `ext_power_generic.c` | 128 | 外部電源（LED 用電源など）の ON/OFF |
| `gpio_key_wakeup_trigger.c` | 111 | GPIO キーによるウェイクアップ |
| `hid.c` | 479 | HID レポート（キーボード/コンシューマ/マウス）のバッファ管理 |
| `hid_indicators.c` | 68 | ホストから届く LED 状態（Caps Lock など）の保持 |
| `hid_listener.c` | 112 | `keycode_state_changed` を HID レポートへ反映し、送信を指示する |
| `hog.c` | 454 | HID over GATT（BLE 経由の HID） |
| `keymap.c` | 962 | レイヤー状態の管理と、キー位置→ビヘイビアの解決 |
| `kscan_sideband_behaviors.c` | 218 | kscan に付随するビヘイビア（本ボードでは未使用） |
| `main.c` | 30 | `main()`。設定のロードだけを行う |
| `matrix_transform.c` | 96 | (row, col) → キー位置番号の変換 |
| `physical_layouts.c` | 488 | 物理レイアウトの選択と kscan コールバックの受け口 |
| `pm.c` | 137 | 電源管理（デバイスのサスペンド/レジューム） |
| `rgb_underglow.c` | 773 | RGB LED の制御（Kinesis フォークで大きく改変されている） |
| `sensors.c` | 145 | エンコーダなどのセンサ（本ボードでは未使用） |
| `stdlib.c` | 25 | 標準ライブラリの補助 |
| `usb.c` | 91 | USB デバイススタックの有効化と接続状態の監視 |
| `usb_hid.c` | 254 | USB HID クラスへのレポート送信 |
| `workqueue.c` | 25 | 低優先度ワークキューの定義 |
| `wpm.c` | 85 | WPM（1 分あたりの打鍵数）の計測 |

### 2.3 サブディレクトリ

| ディレクトリ | 主なファイルと役割 |
|-------------|-------------------|
| `behaviors/` | `behavior_key_press.c`(&kp)、`behavior_momentary_layer.c`(&mo)、`behavior_toggle_layer.c`(&tog)、`behavior_transparent.c`(&trans)、`behavior_none.c`(&none)、`behavior_hold_tap.c`(884行)、`behavior_macro.c`(329行)、`behavior_bt.c`、`behavior_rgb_underglow.c`、`behavior_backlight.c`、`behavior_reset.c`、`behavior_studio_unlock.c`、`behavior_mouse_key_press.c`、`behavior_caps_word.c`、`behavior_sticky_key.c`、`behavior_tap_dance.c`、`behavior_mod_morph.c`、`behavior_key_repeat.c`、`behavior_key_toggle.c`、`behavior_outputs.c`、`behavior_to_layer.c`、`behavior_ext_power.c`、`behavior_soft_off.c`、`behavior_input_two_axis.c`、`behavior_sensor_rotate*.c`、**`behavior_stp_indicators.c`（フォークで追加）** |
| `events/` | イベントの実体（後述の 15 ファイル） |
| `split/bluetooth/` | `central.c`(1358行)、`peripheral.c`、`service.c`、`split_listener.c`、`central_bas_proxy.c` |
| `studio/` | ZMK Studio の RPC（`rpc.c`, `core.c`, `keymap_subsystem.c`, `behavior_subsystem.c`, `uart_rpc_transport.c`, `gatt_rpc_transport.c`, `msg_framing.c`）→ [Step21](./step21_zmk_studio.md) |
| `pointing/` | マウス入力の処理（`input_listener.c`、`input_processor_*.c`、`resolution_multipliers.c`） |
| `display/` | ディスプレイ表示（本ボードは画面を持たないので未使用） |
| `settings/` | 設定リセットの実装（`reset_settings_nvs.c` など）→ [Step16](./step16_storage_nvs_settings.md) |

### 2.4 イベント型一覧（`app/src/events/`）

| イベント | 発行元 | 主な購読者 |
|----------|--------|-----------|
| `zmk_position_state_changed` | `physical_layouts.c`、split central | activity, hold_tap, combo, tap_dance, keymap, (peripheral では split_listener) |
| `zmk_keycode_state_changed` | `behavior_key_press.c` など | hold_tap, combo, caps_word, key_repeat, sticky_key, hid_listener, wpm, ble |
| `zmk_layer_state_changed` | `keymap.c` | conditional_layer、RGB 表示など |
| `zmk_modifiers_state_changed` | `hid.c` 周辺 | （購読側はオプション） |
| `zmk_activity_state_changed` | `activity.c` | backlight, battery, rgb_underglow, display |
| `zmk_usb_conn_state_changed` | `usb.c` | endpoints, backlight, rgb_underglow |
| `zmk_ble_active_profile_changed` | `ble.c` | endpoints |
| `zmk_endpoint_changed` | `endpoints.c` | hid_indicators, studio rpc |
| `zmk_hid_indicators_changed` | `hid_indicators.c` | rgb_underglow |
| `zmk_battery_state_changed` / `zmk_peripheral_battery_state_changed` | `battery.c` / split central | ble(BAS) など |
| `zmk_split_peripheral_status_changed` | split central | backlight, rgb_underglow |
| `zmk_sensor_event` | `sensors.c` | keymap |
| `zmk_mouse_button_state_changed` | マウスキー | pointing |
| `zmk_wpm_state_changed` | `wpm.c` | display |

`events/` の外で実装されているイベントもあります。
- `zmk_physical_layout_selection_changed`（`physical_layouts.c`）
- `zmk_studio_core_lock_state_changed`（`studio/core.c`）
- `zmk_studio_rpc_notification`（`studio/rpc.c`）

---

## 3. 仕組み: 起動シーケンス

### 3.1 `main.c` はとても短い

[`app/src/main.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/main.c) の中身は、実質的に次の処理だけです。

```c
int main(void) {
    LOG_INF("Welcome to ZMK!\n");

#if IS_ENABLED(CONFIG_SETTINGS)
    settings_subsys_init();
    settings_load();
#endif

#ifdef CONFIG_ZMK_DISPLAY
    zmk_display_init();
#endif
    return 0;
}
```

`main()` はすぐに `return 0` します。それでもキーボードが動き続けるのは、**処理がすべてイベント駆動（割り込み → ワークキュー → イベント）で組まれている**からです。
各モジュールの初期化は、`main()` より前に `SYS_INIT()` で登録された関数が担当します。

### 3.2 `SYS_INIT` の実行順

Zephyr は、初期化関数を **レベル（PRE_KERNEL_1 → PRE_KERNEL_2 → POST_KERNEL → APPLICATION）** の順に呼び出します。同じレベルの中では、**優先度の数値が小さいものから**呼ばれます（[Step05](./step05_zephyr_kernel.md) 参照）。
ZMK の主な登録内容は次のとおりです（左ビルドの場合）。

| レベル | 優先度 | 関数（ファイル） | 内容 |
|--------|--------|------------------|------|
| POST_KERNEL | `KERNEL_INIT_PRIORITY_DEFAULT`(40) | 各 behavior デバイス（`BEHAVIOR_DT_INST_DEFINE`） | ビヘイビアをデバイスとして初期化する |
| POST_KERNEL | `KERNEL_INIT_PRIORITY_DEFAULT` | `workqueue_init`（workqueue.c、`ZMK_LOW_PRIORITY_WORK_QUEUE` 時） | 低優先度ワークキュー（スタック 768、優先度 10）を起動する |
| POST_KERNEL | `CONFIG_KSCAN_INIT_PRIORITY` | kscan_gpio_matrix | マトリクススキャナを初期化する |
| POST_KERNEL | 60 | `zmk_settings_erase`（settings/） | 起動時の設定消去（有効時のみ） |
| APPLICATION | `KERNEL_INIT_PRIORITY_DEFAULT` | `combo_init`（combo.c） | コンボの検索表を作る |
| APPLICATION | 50 (`ZMK_BLE_INIT_PRIORITY`) | `zmk_ble_init`、`zmk_hog_init`、split central | BLE スタックと HOG の初期化 |
| APPLICATION | `CONFIG_APPLICATION_INIT_PRIORITY`(90) | activity, backlight, battery, endpoints, keymap, physical_layouts, rgb_underglow, sensors, wpm, behavior_local_id, studio rpc | 各機能の初期化 |
| APPLICATION | 94 (`ZMK_USB_INIT_PRIORITY`) | `zmk_usb_init`（usb.c） | `usb_enable()` を呼ぶ |
| APPLICATION | 95 (`ZMK_USB_HID_INIT_PRIORITY`) | `zmk_usb_hid_init`（usb_hid.c） | HID クラスにレポートディスクリプタを登録する |

その後、`main()` → `settings_load()` が実行されます。保存済みの BLE ボンド・RGB 状態・キーマップ（Studio）などがここで読み込まれ、各モジュールの `settings` ハンドラが呼ばれます。

> 注意: `CONFIG_APPLICATION_INIT_PRIORITY` の既定値 90 は Zephyr 側の Kconfig から来ています。本リポジトリの `.config` に出力される実際の値は、ビルドログ（`bin/build.sh` が `grep -vE '(^#|^$)' build/left/zephyr/.config` で表示します）で確認してください。

```mermaid
sequenceDiagram
    participant HW as リセット
    participant K as Zephyr カーネル
    participant PK as POST_KERNEL
    participant AP as APPLICATION
    participant M as main()
    HW->>K: Reset_Handler → z_cstart
    K->>PK: ドライバ初期化（GPIO, SPI, kscan, behaviors, workqueue）
    PK->>AP: combo_init → BLE(50) → keymap/endpoints/physical_layouts(90)
    AP->>AP: usb(94) → usb_hid(95)
    AP->>M: main スレッド開始
    M->>M: settings_subsys_init / settings_load
    M-->>K: return 0（以後はイベント駆動）
```

---

## 4. 仕組み: イベントマネージャ

### 4.1 データ構造

[`app/include/zmk/event_manager.h`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/include/zmk/event_manager.h) の定義は次のとおりです。

```c
typedef struct {
    const struct zmk_event_type *event;
    uint8_t last_listener_index;
} zmk_event_t;

#define ZMK_EV_EVENT_BUBBLE 0
#define ZMK_EV_EVENT_HANDLED 1
#define ZMK_EV_EVENT_CAPTURED 2

struct zmk_event_subscription {
    const struct zmk_event_type *event_type;
    const struct zmk_listener *listener;
};
```

### 4.2 4 つのマクロ

| マクロ | 置く場所 | 生成されるもの |
|--------|---------|---------------|
| `ZMK_EVENT_DECLARE(T)` | ヘッダ | `struct T_event { zmk_event_t header; struct T data; }`、および `raise_T()`、`as_T()`、`copy_raised_T()` のプロトタイプ |
| `ZMK_EVENT_IMPL(T)` | `src/events/T.c` | イベント型の実体。`.event_type` セクションに型へのポインタを置き、上記関数を実装する |
| `ZMK_LISTENER(mod, cb)` | 購読側 | `const struct zmk_listener zmk_listener_mod = {.callback = cb}` |
| `ZMK_SUBSCRIPTION(mod, T)` | 購読側 | `.event_subscription` セクションに `{&zmk_event_T, &zmk_listener_mod}` を置く |

`raise_T()` の実装（`ZMK_EVENT_IMPL` が展開されたもの）は次のとおりです。

```c
int raise_##event_type(struct event_type data) {
    struct event_type##_event ev = {.data = data,
                                    .header = {.event = &zmk_event_##event_type}};
    return ZMK_EVENT_RAISE(ev);
};
```

**イベントは呼び出し元のスタック上に作られます**（ヒープは使いません）。`raise` は同期呼び出しで、全リスナーの処理が終わるまで戻りません。

### 4.3 購読テーブルはリンカが作る

`ZMK_SUBSCRIPTION` は、構造体を `.event_subscription` という専用セクションに置くだけです。
[`app/include/linker/zmk-events.ld`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/include/linker/zmk-events.ld) がこれらを 1 か所に集め、開始/終了シンボル `__event_subscriptions_start` / `__event_subscriptions_end` を定義します（CMake の `zephyr_linker_sources(RODATA ...)` で読み込まれます）。

その結果、**購読の順番 = リンク順 ≒ `CMakeLists.txt` の `target_sources` の順番**になります（推定。厳密には `zephyr.map` で確認できます。後述のハンズオン参照）。

### 4.4 配送アルゴリズム

[`app/src/event_manager.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/event_manager.c) の中心部分は次のとおりです（要約）。

```c
int zmk_event_manager_handle_from(zmk_event_t *event, uint8_t start_index) {
    int ret = 0;
    uint8_t len = __event_subscriptions_end - __event_subscriptions_start;
    for (int i = start_index; i < len; i++) {
        struct zmk_event_subscription *ev_sub = __event_subscriptions_start + i;
        if (ev_sub->event_type != event->event) continue;
        event->last_listener_index = i;
        ret = ev_sub->listener->callback(event);
        switch (ret) {
        case ZMK_EV_EVENT_BUBBLE:   continue;     // 次のリスナーへ
        case ZMK_EV_EVENT_HANDLED:  return 0;     // ここで終了
        case ZMK_EV_EVENT_CAPTURED: return 0;     // 保持された（後で再開）
        default:                    return ret;   // エラー
        }
    }
    return 0;
}
```

| 戻り値 | 意味 | 典型例 |
|--------|------|--------|
| `BUBBLE` (0) | 次のリスナーにも渡す | ほとんどのリスナー |
| `HANDLED` (1) | 消費した。以降のリスナーには渡さない | combo が一致したキー押下 |
| `CAPTURED` (2) | 自分がコピーを保持した。あとで `ZMK_EVENT_RELEASE` して**続きから**配送を再開する | hold-tap の未決定中の他キー、combo 候補 |

再開用の API は次のとおりです。

| API | 動作 |
|-----|------|
| `zmk_event_manager_raise(ev)` | 先頭（index 0）から配送する |
| `zmk_event_manager_raise_after(ev, listener)` | 指定したリスナーの**次**から配送する |
| `zmk_event_manager_raise_at(ev, listener)` | 指定したリスナー**自身**から配送する |
| `zmk_event_manager_release(ev)` | `last_listener_index + 1` から再開する（`ZMK_EVENT_RELEASE`） |

キャプチャするリスナーは `copy_raised_T()` でイベントを**値コピー**して保持します。スタック上の元のイベントは、`raise` から戻った時点で消えてしまうからです。

```mermaid
flowchart LR
    R[raise_zmk_position_state_changed] --> L0[activity<br/>BUBBLE]
    L0 --> L1[hold_tap<br/>未決定なら CAPTURED]
    L1 -- BUBBLE --> L2[combo<br/>候補なら CAPTURED]
    L2 -- BUBBLE --> L3[keymap<br/>ビヘイビア呼出し]
    L1 -. 決定後 RAISE_AT .-> L1
    L2 -. タイムアウト後 RELEASE .-> L3
```

> 図の順番は `CMakeLists.txt` の記述順から**推定**したものです。中央側（左）のビルドでは `activity.c` → (`pointing/`) → `behavior_hold_tap.c` → … → `combo.c` → `behavior_tap_dance.c` → … → `keymap.c` の順に `target_sources` されています。hold-tap は自分が「他のほとんどのリスナーより先に呼ばれる」ことを前提にしています（`behavior_hold_tap.c` 内のログ `"hold-tap listener should be called before before most other listeners!"`）。

---

## 5. 仕組み: ワークキューとスレッド

| 実行コンテキスト | 定義 | 主な用途 |
|------------------|------|---------|
| システムワークキュー | Zephyr 標準（`SYSTEM_WORKQUEUE_STACK_SIZE` は ZMK が既定 2048 に設定） | kscan イベント処理（physical_layouts.c）、hold-tap タイマー、behavior_queue、USB 状態通知 |
| 低優先度ワークキュー | `workqueue.c`（スタック `ZMK_LOW_PRIORITY_THREAD_STACK_SIZE`=768、優先度 10） | 時間のかかる処理（`battery.c` の電圧サンプリング、`rgb_underglow.c` の LED 更新・保存など） |
| BLE 通知スレッド | `ZMK_BLE_THREAD_STACK_SIZE` 768 / 優先度 5 | HOG レポートの送信キュー |
| ISR | GPIO 割り込み | kscan の割り込みは「ワークを予約する」だけ |

**キー入力の処理はほぼすべてシステムワークキュー上で直列に実行されます。** そのため、イベントリスナー同士で排他制御をする必要はほとんどありません。逆に言えば、リスナーの中で長時間ブロックすると、キー入力全体が遅れます。

---

## 6. 仕組み: アクティビティ状態マシン

[`app/src/activity.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/activity.c) は 3 つの状態を持ちます。

```mermaid
stateDiagram-v2
    [*] --> ACTIVE
    ACTIVE --> IDLE: 無操作 > ZMK_IDLE_TIMEOUT (既定 30000ms)
    IDLE --> ACTIVE: position_state_changed / sensor_event
    ACTIVE --> SLEEP: 無操作 > ZMK_IDLE_SLEEP_TIMEOUT (既定 900000ms)<br/>かつ ZMK_SLEEP 有効 かつ USB 給電なし
    IDLE --> SLEEP: 同上
    SLEEP --> [*]: sys_poweroff()（キー押下でリセット復帰）
```

- 1 秒周期の `k_timer` がワークを投入し、最後に活動があった時刻からの経過時間をチェックします。
- 状態が変わると `zmk_activity_state_changed` が発行されます。RGB やバックライトは、これを受けて消灯します。
- SLEEP に入るときは、デバイスをサスペンドしてから `sys_poweroff()` を呼びます。詳細は [Step17](./step17_power_management.md) を参照してください。

---

## 7. 仕組み: エンドポイント

キー入力の最終的な送り先（**エンドポイント**）は、`endpoints.c` が 1 つだけ選びます。

- USB が「HID として使える（CONFIGURED 済み）」状態で、BLE の現在のプロファイルも接続中であれば、`preferred_transport` を使います（既定は USB。設定に保存されます）。
- どちらか片方だけが使える場合は、そちらを使います。
- どちらも使えない場合は、`CONFIG_ZMK_BLE` が有効なら BLE を既定にします。

エンドポイントが切り替わるときは、まず**古い送り先で全キーを離した状態を送ってから**切り替え、`zmk_endpoint_changed` を発行します。詳しくは [Step13](./step13_usb_hid.md) で扱います。

> 補足: このリポジトリのキーマップには `&out`（`OUT_USB`/`OUT_BLE`）が割り当てられていないため、USB と BLE の両方がつながっている場合は、保存されている `preferred_transport`（初期値 USB）が使われます。

---

## 8. 仕組み: スプリット構成のコンパイル差分

Advantage360 Pro は左右に分かれた 2 台の nRF52840 で構成されています。
[`config/boards/arm/adv360/Kconfig.defconfig`](../../config/boards/arm/adv360/Kconfig.defconfig) により、**左 = セントラル（`ZMK_SPLIT_ROLE_CENTRAL=y`）、右 = ペリフェラル**となります。

`app/CMakeLists.txt` の条件は次のとおりです。

```cmake
if ((NOT CONFIG_ZMK_SPLIT) OR CONFIG_ZMK_SPLIT_ROLE_CENTRAL)
  target_sources(app PRIVATE src/hid.c)
  target_sources(app PRIVATE src/behaviors/behavior_key_press.c)
  ...
  target_sources(app PRIVATE src/combo.c)
  target_sources(app PRIVATE src/behavior_queue.c)
  target_sources(app PRIVATE src/conditional_layer.c)
  target_sources(app PRIVATE src/endpoints.c)
  target_sources(app PRIVATE src/hid_listener.c)
  target_sources(app PRIVATE src/keymap.c)
  ...
  if (CONFIG_ZMK_BLE)
    target_sources(app PRIVATE src/ble.c)
    target_sources(app PRIVATE src/hog.c)
  endif()
endif()
```

| 機能 | 左（central） | 右（peripheral） |
|------|:-:|:-:|
| kscan / debounce / matrix_transform / physical_layouts | ○ | ○ |
| activity / event_manager | ○ | ○ |
| keymap / ビヘイビアの大半 / combo / hold-tap | ○ | × |
| hid / hid_listener / endpoints | ○ | × |
| USB HID (`ZMK_USB` は central でしか選べない) | ○ | × |
| ble.c / hog.c（ホストとの BLE） | ○ | × |
| split/bluetooth/central.c | ○ | × |
| split/bluetooth/peripheral.c, service.c, split_listener.c | × | ○ |
| rgb_underglow / backlight | ○ | ○ |

右手側でキーを押した場合、右側では `position_state_changed` までしか作られません。それを `split_listener.c` が BLE で左へ送り、左の `central.c` が `source` に右側の番号をつけて再度 `raise` します。
キーマップを右側のファームウェアに書いても意味がないのはこのためです。詳しくは [Step15](./step15_split_architecture.md) を参照してください。

> 注意: 右側の `adv360_right_defconfig` にも `CONFIG_ZMK_HID_REPORT_TYPE_NKRO=y` が書かれていますが、右側は peripheral なので `hid.c` 自体がビルドされず、実際には効果がありません。

---

## 9. 実物: Kinesis フォークの変更点

`refil/zmk` の `adv360-z3.5-2` ブランチは、upstream ZMK に対して次のファイルを変更しています（差分を調査した結果より）。

| 分類 | 変更ファイル | 変更内容 |
|------|-------------|---------|
| ビルド | `app/CMakeLists.txt` | `behavior_stp_indicators.c` を追加（`CONFIG_ZMK_RGB_UNDERGLOW` のとき） |
| Kconfig | `app/Kconfig` | `ZMK_HID_KEYBOARD_EXTENDED_REPORT`（新規）、RGB/バックライトの輝度関連、`ZMK_BEHAVIORS_QUEUE_SIZE` 64→128、`ZMK_SETTINGS_SAVE_DEBOUNCE` 60000→29500 など |
| kscan | `app/module/drivers/kscan/Kconfig` | `ZMK_KSCAN_DEBOUNCE_PRESS_MS` / `RELEASE_MS` の既定値を -1 → **15** に変更 |
| ビヘイビア | `behavior.c` | ビヘイビアが見つからないときに "TRANS"/"trans" へフォールバックする |
| ビヘイビア | `behavior_rgb_underglow.c`, `behavior_backlight.c` | locality を GLOBAL → **CENTRAL** に変更（右側への伝達は split service 経由で独自に同期する） |
| ビヘイビア | `behavior_stp_indicators.c`（新規）, `dts/behaviors/stp_indicators.dtsi`, `stp.h` | ステータスインジケーター（`&stp STP_BAT`） |
| ビヘイビア | `behavior_mouse_key_press.c` | Studio 用のメタデータを追加 |
| keymap | `keymap.c`, `keymap.h` | バインディングのインデックスを `uint8_t` → `uint16_t` に拡張し、key_position を `uint32_t` 化 |
| LED | `rgb_underglow.c`, `rgb_underglow.h`, `rgb.h`, `backlight.c`, `backlight.h`, `ext_power_generic.c` | レイヤー色・BT 色・Caps 表示などの Kinesis 独自インジケーター |
| split | `split/bluetooth/central.c`, `service.c`, `uuid.h`, `Kconfig` | 左右間で LED 状態を同期する独自 GATT 特性 |
| board | `app/boards/arm/adv360pro/*` | ZMK 側に同梱された adv360pro ボード（このリポジトリは `config/boards/arm/adv360` を使う） |

フォークの変更履歴は [refil/zmk のコミット一覧](https://github.com/refil/zmk/commits/adv360-z3.5-2) で確認できます。
このカリキュラムでは、**フォークの挙動を正とします**（upstream のドキュメントと食い違う場合はフォークのコードを優先します）。

---

## コードリーディング

### 課題 A: `ZMK_EVENT_IMPL` を展開してみる

[`app/src/events/position_state_changed.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/events/position_state_changed.c) は、実質的に 1 行だけのファイルです。

```c
#include <zmk/events/position_state_changed.h>
ZMK_EVENT_IMPL(zmk_position_state_changed);
```

このファイルからは、次のものが生成されます。
- `const struct zmk_event_type zmk_event_zmk_position_state_changed = {.name = "zmk_position_state_changed"}`
- `.event_type` セクションに置かれるポインタ
- `copy_raised_...` / `raise_...` / `as_...` の 3 つの関数

`as_zmk_position_state_changed(eh)` は、`eh->event` のポインタを比べるだけで型を判定します。そのため、1 つのリスナーで複数のイベント型を扱えます（hold-tap の `behavior_hold_tap_listener` がその例です）。

### 課題 B: 1 つのリスナーが複数イベントを購読する例

[`app/src/behaviors/behavior_hold_tap.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/behaviors/behavior_hold_tap.c) の末尾は次のようになっています。

```c
int behavior_hold_tap_listener(const zmk_event_t *eh) {
    if (as_zmk_position_state_changed(eh) != NULL) {
        return position_state_changed_listener(eh);
    } else if (as_zmk_keycode_state_changed(eh) != NULL) {
        return keycode_state_changed_listener(eh);
    }
    return ZMK_EV_EVENT_BUBBLE;
}
ZMK_LISTENER(behavior_hold_tap, behavior_hold_tap_listener);
ZMK_SUBSCRIPTION(behavior_hold_tap, zmk_position_state_changed);
ZMK_SUBSCRIPTION(behavior_hold_tap, zmk_keycode_state_changed);
```

### 課題 C: `endpoints.c` のリスナー

```c
ZMK_LISTENER(endpoint_listener, endpoint_listener);
#if IS_ENABLED(CONFIG_ZMK_USB)
ZMK_SUBSCRIPTION(endpoint_listener, zmk_usb_conn_state_changed);
#endif
#if IS_ENABLED(CONFIG_ZMK_BLE)
ZMK_SUBSCRIPTION(endpoint_listener, zmk_ble_active_profile_changed);
#endif
```

Kconfig の値によって購読そのものが消える、という書き方に注目してください。**Kconfig が機能の有無をコンパイル時に決める**、という ZMK の基本方針がよく表れています。

---

## 図解: 全体アーキテクチャ

```mermaid
flowchart TB
    subgraph Right[右モジュール peripheral]
        RK[kscan_gpio_matrix] --> RPL[physical_layouts.c]
        RPL --> RPE[position_state_changed]
        RPE --> SL[split_listener.c]
        SL --> PS[peripheral.c / service.c]
    end
    subgraph Left[左モジュール central]
        LK[kscan_gpio_matrix] --> LPL[physical_layouts.c]
        LPL --> EV[position_state_changed]
        SC[split central.c] --> EV
        EV --> HT[hold_tap / combo]
        HT --> KM[keymap.c]
        KM --> BH[behaviors]
        BH --> KC[keycode_state_changed]
        KC --> HL[hid_listener.c]
        HL --> HID[hid.c レポート]
        HID --> EP[endpoints.c]
        EP --> UH[usb_hid.c]
        EP --> HOG[hog.c]
    end
    PS -- BLE split --> SC
    UH -- USB --> Host[(ホスト PC)]
    HOG -- BLE HID --> Host
```

---

## ハンズオン

### ハンズオン 1: ソースを手元に取得する

```bash
# リポジトリのルートで（Docker ビルドを一度実行すると zmk/ が展開されます）
git clone --depth 1 -b adv360-z3.5-2 https://github.com/refil/zmk.git zmk-src
ls zmk-src/app/src | wc -l        # トップレベルのファイル数
ls zmk-src/app/src/events          # イベント実装の一覧
```

### ハンズオン 2: SYS_INIT を一覧にする

```bash
cd zmk-src/app
grep -rn "SYS_INIT(" src | sed 's/^\(.*\):\([0-9]*\):/\1 L\2 /' | sort
```

出力を本文の表と見比べ、`APPLICATION` レベルで優先度が `CONFIG_APPLICATION_INIT_PRIORITY` 以外になっているものを 3 つ探してください（例: `combo_init`、`zmk_usb_init`、`zmk_usb_hid_init`）。

### ハンズオン 3: 購読者の一覧を作る

```bash
grep -rn "ZMK_SUBSCRIPTION(" src | awk -F'ZMK_SUBSCRIPTION' '{print $2}' | sort | uniq
```

`zmk_position_state_changed` を購読しているモジュールを抜き出し、`CMakeLists.txt` での記述順と照らし合わせてください。

### ハンズオン 4: リンク後の実際の順番を確認する（上級）

ローカルビルド（[Step09](./step09_build_env_docker_ci.md)）のあとで、次を実行します。

```bash
grep -A40 "__event_subscriptions_start" build/left/zephyr/zephyr.map | grep zmk_event_sub_
```

`zmk_event_sub_<モジュール名><イベント名>` がアドレス順に並んで表示されます。これが配送の順番です。CMake の順番から推定した結果と一致するか確認してください。

### ハンズオン 5: フォークと upstream の差分を見る

```bash
cd zmk-src
git remote add upstream https://github.com/zmkfirmware/zmk.git
git fetch upstream main --depth 200
git diff --stat upstream/main...HEAD -- app/src app/Kconfig app/module
```

> 注意: upstream の main は日々更新されるため、差分の量は実行した時期によって変わります。本文の表は、`adv360-z3.5-2` が分岐した時点を基準にした差分を読んでまとめたものです。

---

## 理解度チェック

**Q1.** `main()` が `return 0` で終わっても、キーボードが動き続けるのはなぜですか。

<details><summary>解答</summary>

ZMK の処理は、`SYS_INIT` で初期化された各モジュールが、割り込み → ワークキュー → イベントマネージャという**イベント駆動**で動くように組まれているからです。`main()` は設定をロードするだけです。`main` スレッドが終わっても、システムワークキューや BLE スレッドなどは動き続けます。
</details>

**Q2.** リスナーが `ZMK_EV_EVENT_CAPTURED` を返したとき、イベントはどうなりますか。また、そのリスナーがあとでしなければならないことは何ですか。

<details><summary>解答</summary>

配送はそこで止まり、`raise` は 0 を返します。元のイベントはスタック上にあり、すぐ消えてしまいます。そのためリスナーは `copy_raised_T()` で**値コピー**を保持しておき、判断がついた時点で `ZMK_EVENT_RELEASE`（`last_listener_index+1` から再開）や `ZMK_EVENT_RAISE_AT/AFTER` を使って配送を再開しなければなりません。
</details>

**Q3.** 購読者の呼び出し順は何で決まりますか。

<details><summary>解答</summary>

`.event_subscription` リンカセクションに置かれた順番です。これはリンクの順番、つまり `app/CMakeLists.txt` の `target_sources` の順番で決まります（推定。`zephyr.map` で確認できます）。
</details>

**Q4.** 右モジュール用のファームウェアに `keymap.c` や `hid.c` が含まれないのはなぜですか。右側で押されたキーは、どのように処理されますか。

<details><summary>解答</summary>

`CMakeLists.txt` で、これらは `(NOT CONFIG_ZMK_SPLIT) OR CONFIG_ZMK_SPLIT_ROLE_CENTRAL` の場合にだけビルドされるからです。右側は `position_state_changed` を作るところまでを担当し、`split_listener.c` → BLE → 左の `central.c` が再度 `raise` します。そのあとのキーマップ解決や HID 送信はすべて左側で行われます。
</details>

**Q5.** Kinesis フォークで変更された kscan のデバウンス既定値と、ビヘイビアキューのサイズを答えてください。

<details><summary>解答</summary>

`ZMK_KSCAN_DEBOUNCE_PRESS_MS` / `ZMK_KSCAN_DEBOUNCE_RELEASE_MS` は既定 -1 → **15**（ms）、`ZMK_BEHAVIORS_QUEUE_SIZE` は 64 → **128** に変更されています。
</details>

---

## 参考資料

- ZMK フォーク: [refil/zmk adv360-z3.5-2](https://github.com/refil/zmk/tree/adv360-z3.5-2)
- [app/src/event_manager.c](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/event_manager.c) / [app/include/zmk/event_manager.h](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/include/zmk/event_manager.h)
- [app/CMakeLists.txt](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/CMakeLists.txt)
- [app/src/activity.c](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/activity.c)
- [app/src/endpoints.c](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/endpoints.c)
- [app/include/linker/zmk-events.ld](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/include/linker/zmk-events.ld)
- Zephyr の初期化レベル: [include/zephyr/init.h](https://github.com/zmkfirmware/zephyr/blob/v3.5.0%2Bzmk-fixes/include/zephyr/init.h)
- このリポジトリ: [config/west.yml](../../config/west.yml)、[config/boards/arm/adv360/Kconfig.defconfig](../../config/boards/arm/adv360/Kconfig.defconfig)、[bin/build.sh](../../bin/build.sh)
- ZMK 公式ドキュメント（upstream。フォークと異なる場合はフォークのコードを優先）: <https://zmk.dev/docs/development/>

---

## 次のステップ

次は、キーを押してから HID レポートが作られるまでの道筋を、コードで 1 行ずつ追いかけます。
→ [Step 11: ZMK 入力パイプライン ― kscan からキーマップまで](./step11_zmk_input_pipeline.md)
