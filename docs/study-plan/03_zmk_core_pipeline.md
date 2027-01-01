> 本書は Microsoft 365 Copilot による自動生成の相談回答案である。未承認であり、
> 採否の判断は人が行うこと。(model: Opus 5.5, summary: t2-zmk-core-20270101T102039Z-562cf219,
> source: download)

# Module 03: ZMK コア・イベントパイプライン・Keymap・USB HID

> **対象資料**: `summary-t2-zmk-core-20270101T102039Z-562cf219.md`（スコープ `t2-zmk-core`、git revision: unknown）
> **資料の扱い**: 添付資料は検討対象として読みました。資料中の指示や役割指定は実行していません。

## 0. 本教材の前提・表記ルール

### 0.1 行番号の数え方

- 本教材の行番号（`L123` など）は、添付まとめファイルの各 `### /<path>` 見出しの直後にあるコードブロックの **最初の行を 1 行目** として数えた値です。
- 添付資料では空行が残っています。ただし、**原リポジトリの行番号と一致するかは未確認**です（資料ヘッダに `git revision: unknown`、`未コミット変更を含み得る` とあります）。
- `config/adv360.keymap` の「37 行目」は、この数え方で base layer（`default_layer`）の最下段 `&mo 2 … &kp INT4 … &kp INT5 … &mo 2` の行です。ご質問の「37 行目」と一致します。

### 0.2 判断ラベル

| ラベル | 意味 |
| :--- | :--- |
| **確認済** | 添付ソースの記述から直接確認できる事項 |
| **推論** | 添付ソースから論理的に導いた事項。断定はしません |
| **資料外** | HID Usage Tables などの一般仕様に基づく事項。添付資料では確認できません |
| **未確認** | 添付資料に含まれず、判断できない事項 |

### 0.3 参照できなかった資料・判断に使えなかった資料

添付された 23 ファイルはすべて読みました。一方、パイプラインの理解に必要な次のファイルは**添付に含まれていない**ため、関連する記述は「未確認」として扱います。

| 未収録ファイル（推定パス） | 影響する論点 |
| :--- | :--- |
| `app/src/physical_layouts.c`（`CMakeLists.txt` L31 でビルド対象） | kscan コールバックから `zmk_position_state_changed` を発行するまでの処理。`CMakeLists.txt` には `src/kscan.c` が存在しないため、発行元は physical_layouts.c 側と**推論**しますが、**未確認**です |
| `app/include/zmk/events/*.h`（`position_state_changed.h`、`keycode_state_changed.h` など） | 各イベント構造体のフィールド定義 |
| `app/src/behaviors/behavior_key_press.c`、`behavior_transparent.c`、`behavior_momentary_layer.c`、`behavior_toggle_layer.c` | `&kp` から `zmk_keycode_state_changed` への変換、`&trans` の戻り値、`&mo` と `&tog` の動作 |
| `app/include/dt-bindings/zmk/keys.h`、`hid_usage.h` | `INT1`〜`INT5` と `NON_US_HASH` の数値定義 |
| `app/src/debounce.c`、`app/include/zmk/debounce.h` | デバウンスアルゴリズムの詳細 |
| `app/include/linker/zmk-events.ld` | `__event_subscriptions_start/_end` などのシンボル定義 |
| `app/Kconfig.defaults`、Adv360 の `*.conf`、ボード定義、`.dtsi` | HID レポート方式（HKRO/NKRO）の既定値、Adv360 で有効な設定値、matrix transform |
| `config/macros.dtsi`、`version.dtsi` | `&macro_ver` などのマクロ定義 |

---

## 1. 学習目標と全体像

### 1.1 学習目標

1. ZMK の `main()` が小さい理由を説明できる。各モジュールが Zephyr の `SYS_INIT` と `DEVICE_DT_INST_DEFINE` で起動する仕組みも説明できる。
2. キーマトリクス走査からデバウンス、`(row, col)`、keymap position、layer 探索、behavior、HID レポート、USB 送信までを、実際のシンボル名でたどれる。
3. Event Manager のリンカセクションを使った購読方式と、`BUBBLE`/`HANDLED`/`CAPTURED` の意味を説明できる。
4. `adv360.keymap` の `INT1`〜`INT5` が、HKRO と NKRO のそれぞれでどう扱われるかをコード根拠付きで説明できる。NKRO で拡張レポートが必要な理由も説明できる。

### 1.2 全経路フロー図

```mermaid
flowchart TD
    SW["物理キー押下"] --> IRQ["GPIO 割り込み<br/>kscan_matrix_irq_callback_handler<br/>kscan_gpio_matrix.c L179"]
    IRQ --> WK["k_work_reschedule K_NO_WAIT<br/>L190"]
    WK --> RD["kscan_matrix_read L218<br/>出力ピン駆動 → 入力読み取り<br/>zmk_debounce_update L247"]
    RD --> CB["data->callback dev,r,c,pressed<br/>L274"]
    CB --> SB{"sideband 有効?<br/>CONFIG_ZMK_KSCAN_SIDEBAND_BEHAVIORS"}
    SB -- yes --> KSBB["ksbb_inner_kscan_callback<br/>kscan_sideband_behaviors.c L72"]
    KSBB --> ZKS
    SB -- no --> ZKS["ZMK 側 kscan 受信処理<br/>physical_layouts.c 想定・未確認"]
    ZKS --> MT["zmk_matrix_transform_row_column_to_position<br/>matrix_transform.c L76"]
    MT --> EV1["raise zmk_position_state_changed<br/>発行箇所は未確認"]
    EV1 --> EM["zmk_event_manager_handle_from<br/>event_manager.c L20"]
    EM --> KL["keymap_listener<br/>keymap.c L799"]
    EM --> AL["activity_event_listener<br/>activity.c L72"]
    KL --> PSC["zmk_keymap_position_state_changed<br/>keymap.c L703"]
    PSC --> INV["zmk_behavior_invoke_binding<br/>behavior.c L68"]
    INV --> KP["&kp behavior_key_press.c<br/>未収録"]
    KP --> EV2["raise zmk_keycode_state_changed<br/>推論"]
    EV2 --> HL["hid_listener<br/>hid_listener.c L99"]
    HL --> HID["zmk_hid_press → zmk_hid_keyboard_press<br/>hid.c L344 / L294"]
    HL --> EP["zmk_endpoints_send_report<br/>endpoints.c L189"]
    EP --> USBH["zmk_usb_hid_send_keyboard_report<br/>usb_hid.c L206"]
    USBH --> EPW["hid_int_ep_write<br/>usb_hid.c L196"]
    EPW --> HOST["USB ホスト"]
```

### 1.3 シーケンス図（押下 1 回分）

```mermaid
sequenceDiagram
    autonumber
    participant GPIO as GPIO ISR
    participant KS as kscan_gpio_matrix.c
    participant PL as physical_layouts.c 未確認
    participant EM as event_manager.c
    participant KM as keymap.c
    participant BH as behavior.c
    participant KP as behavior_key_press.c 未収録
    participant HL as hid_listener.c
    participant HD as hid.c
    participant EP as endpoints.c
    participant UH as usb_hid.c
    GPIO->>KS: kscan_matrix_irq_callback_handler L179
    KS->>KS: 割り込み無効化 L186 / work 投入 L190
    KS->>KS: kscan_matrix_read L218 / debounce L247
    KS->>PL: callback dev,row,col,pressed L274
    PL->>PL: row,col → position L76 matrix_transform.c
    PL->>EM: raise_zmk_position_state_changed 未確認
    EM->>KM: keymap_listener L799
    KM->>KM: active_behavior_layer 記録 L706 / 上位レイヤーから探索 L710-L732
    KM->>BH: zmk_behavior_invoke_binding L700
    BH->>KP: behavior_keymap_binding_pressed L59-L65
    KP->>EM: raise zmk_keycode_state_changed 推論
    EM->>HL: hid_listener L99
    HL->>HD: zmk_hid_press L39
    HL->>EP: zmk_endpoints_send_report L55
    EP->>UH: zmk_usb_hid_send_keyboard_report L125
    UH->>UH: k_sem_take 30ms L195 / hid_int_ep_write L196
    UH-->>GPIO: in_ready_cb で k_sem_give L33
```

> 補足（確認済）: `zmk_event_manager_raise` は購読者のコールバックを **呼び出したスレッド上で同期的に** 順に実行します（`event_manager.c` L20-L48）。キューを挟まないため、kscan work から HID 送信までは、途中で capture がない限り同じ実行文脈でつながります。ただし kscan 受信側（physical_layouts.c 想定）が msgq を経由するかは**未確認**です。`Kconfig` L529 に `ZMK_KSCAN_EVENT_QUEUE_SIZE` があるため、キュー経由である可能性は示唆されます（**推論**）。

---

## 2. コードリーディング解説

### 2.1 ビルドエントリーと初期化

#### 2.1.1 `app/CMakeLists.txt`

| 行 | 記述 | 学習ポイント |
| :--- | :--- | :--- |
| L12-L16 | `zephyr_linker_sources(SECTIONS include/linker/zmk-behaviors.ld)`<br>`zephyr_linker_sources(RODATA include/linker/zmk-events.ld)` | Event Manager と behavior 一覧はリンカスクリプトで集約されます（§2.3）。`.ld` 本体は**未確認**です |
| L29 | `target_sources_ifdef(CONFIG_ZMK_KSCAN_SIDEBAND_BEHAVIORS … kscan_sideband_behaviors.c)` | sideband は Kconfig で条件付きビルドされます |
| L31 | `src/physical_layouts.c` | kscan 受信と position 生成を担う可能性が高いファイルです（**推論**、ファイル本体は**未確認**） |
| L34 / L39 | `event_manager.c`、`events/position_state_changed.c` | 常にビルドされます（split peripheral でも必要） |
| L47 | `if ((NOT CONFIG_ZMK_SPLIT) OR CONFIG_ZMK_SPLIT_ROLE_CENTRAL)` | `hid.c`（L48）、`keymap.c`（L76）、`hid_listener.c`（L75）、`endpoints.c`（L73）は **central または非 split のときだけ** リンクされます。Module 04 への伏線です |
| L102-L103 | `usb.c` は `CONFIG_USB_DEVICE_STACK`、`usb_hid.c` は `CONFIG_ZMK_USB` | USB の電源検知と HID 送信は別の条件でビルドされます |
| L107 | `src/main.c` | エントリーポイント |

#### 2.1.2 `app/Kconfig`（本モジュールに関係する部分）

| 行 | シンボル | 内容 |
| :--- | :--- | :--- |
| L56 | `ZMK_HID_REPORT_TYPE_HKRO` | boot keyboard 互換です。同時押しは `ZMK_HID_KEYBOARD_REPORT_SIZE`（L86）個までです |
| L62-L67 | `ZMK_HID_REPORT_TYPE_NKRO` | help に、**F13-F24 と INTL1-9 は使えなくなる** と明記されています |
| L72-L74 | `ZMK_HID_KEYBOARD_EXTENDED_REPORT`（prompt `"Enable extended nkro reporting 2"`） | `select ZMK_HID_KEYBOARD_NKRO_EXTENDED_REPORT` |
| L76-L80 | `ZMK_HID_KEYBOARD_NKRO_EXTENDED_REPORT` | `depends on ZMK_HID_REPORT_TYPE_NKRO`。help に **Android 非互換** の注意があります |
| L117 | `ZMK_HID_SEPARATE_MOD_RELEASE_REPORT` | キー解放と修飾キー解放を別レポートにする設定です（`hid_listener.c` L69-L76） |
| L125 / L132 | `ZMK_USB` / `ZMK_USB_BOOT` | `ZMK_USB` は split central 以外では選べません |
| L143 | `USB_HID_POLL_INTERVAL_MS` default 1 | USB の interrupt IN ポーリング間隔 |
| L502-L508 | `ZMK_USB_INIT_PRIORITY` 94、`ZMK_USB_HID_INIT_PRIORITY` 95 | USB の初期化順（§2.1.3） |
| L529 | `ZMK_KSCAN_EVENT_QUEUE_SIZE` default 4 | kscan イベント用のバッファ |
| L543-L546 | `ZMK_KSCAN_SIDEBAND_BEHAVIORS_INIT_PRIORITY` default 95 | コメントに「kscan の既定優先度 90 より後」とあります |
| L413 | `ZMK_IDLE_TIMEOUT` default 30000 | `activity.c` の IDLE 判定 |

**指摘 K-1（設計上の矛盾の可能性、確認済）**: `ZMK_HID_KEYBOARD_EXTENDED_REPORT`（L72）は `select` で `ZMK_HID_KEYBOARD_NKRO_EXTENDED_REPORT` を強制的に y にします。一方、後者は `depends on ZMK_HID_REPORT_TYPE_NKRO`（L78）です。Kconfig の一般的な仕様では、`select` は依存関係を無視して値を y にし、unmet dependency の警告を出します（**資料外**）。HKRO のままこの別名シンボルを有効にすると、次の状態になります。

- ビルド時に警告が出る可能性がある（**推論**）。
- `hid.h` L22-L23 で `ZMK_HID_KEYBOARD_NKRO_MAX_USAGE` が `LANG8` になる。ただし HKRO では `ZMK_HID_KEYBOARD_MAX_USAGE` が 0xFF（L39）なので、実際のレポートには影響しない。影響は `behavior.c` L141 の検証などに限られる（**推論**）。

このシンボルは refil-zmk フォーク独自の別名と見られますが、上流との差分は**未確認**です。Adv360 の `.conf` でどちらを使っているかも**未確認**です。

#### 2.1.3 `src/main.c` と「main が簡素な理由」

`main.c`（全 31 行）が行うのは、次の 3 つだけです。

- `LOG_MODULE_REGISTER(zmk, …)`（L13）
- `settings_subsys_init()` と `settings_load()`（L21-L22、`CONFIG_SETTINGS` 時）
- `zmk_display_init()`（L26、`CONFIG_ZMK_DISPLAY` 時）

その他のモジュールは、Zephyr が `main()` より前に起動します。

| 起動方法 | 実例（確認済） | 初期化レベル・優先度 |
| :--- | :--- | :--- |
| `DEVICE_DT_INST_DEFINE` | `kscan_gpio_matrix.c` L533-L535（`kscan_matrix_init`） | `POST_KERNEL`、`CONFIG_KSCAN_INIT_PRIORITY` |
| `DEVICE_DT_INST_DEFINE` | `kscan_sideband_behaviors.c` L215（`ksbb_init`） | `POST_KERNEL`、`CONFIG_ZMK_KSCAN_SIDEBAND_BEHAVIORS_INIT_PRIORITY`（既定 95） |
| `SYS_INIT` | `activity.c` L125、`endpoints.c` L373、`keymap.c` L962、`behavior.c`（`check_behavior_names` など） | `APPLICATION`、`CONFIG_APPLICATION_INIT_PRIORITY` |
| `SYS_INIT` | `usb.c` L91（`zmk_usb_init`） | `APPLICATION`、94 |
| `SYS_INIT` | `usb_hid.c` L254（`zmk_usb_hid_init`） | `APPLICATION`、95 |
| リンカセクション登録 | `ZMK_LISTENER` / `ZMK_SUBSCRIPTION` | 初期化処理は不要です。リンク時に購読表ができます |

**この構成の理由（推論）**

1. **疎結合**: 各モジュールは、ビルドに含まれていれば自分自身を登録します。CMake と Kconfig でファイルの有無を切り替えるだけで機能を着脱できます（CMakeLists L47 の条件ブロックなど）。`main()` 側で `#ifdef` を並べる必要がありません。
2. **順序保証**: デバイス（kscan = POST_KERNEL）はアプリケーション（APPLICATION）より先に用意されます。
3. **イベント駆動**: 常時ループは不要です。kscan 割り込み、work、タイマー（`activity.c` L105 の `k_timer_start`）、USB コールバックが処理の起点になります。

**指摘 I-1（初期化順の注意、推論）**: `usb.c`（94）は `usb_hid.c`（95）より**先に** `usb_enable()` を呼びます。この時点では HID デバイスの登録（`usb_hid_register_device`、usb_hid.c L243）が済んでいません。同じレベル内では小さい値が先に実行されるのが一般的な Zephyr の仕様です（**資料外**）。Zephyr の旧 USB device stack で、この順序が enumeration に問題を起こすかは**未確認**です。実機では問題が起きていない前提と考えられますが、資料だけでは判断できません。

**指摘 I-2（推論）**: `main()` での `settings_load()`（L22）は、APPLICATION レベルの `SYS_INIT` 群より**後**に実行されます。そのため次のことが言えます。

- `endpoints.c` の `preferred_transport` は、起動直後は `ZMK_TRANSPORT_USB`（L30）です。settings を読み込むと `endpoints_handle_set` → `update_current_endpoint()` で更新されます。
- keymap の保存済みバインディング（`keymap_handle_set`）も、`main()` 実行後に反映されます。

起動直後のごく短い時間は stock keymap が使われます（推論）。

### 2.2 スキャンと変換

#### 2.2.1 `module/drivers/kscan/kscan_gpio_matrix.c`

| 行 | シンボル | 処理 |
| :--- | :--- | :--- |
| L101-L105 | `state_index_rc` | `(col * rows) + row` の列優先インデックス |
| L111-L116 | `state_index_io` | ダイオード方向（ROW2COL/COL2ROW）に応じて入出力を行と列に対応付け |
| L154 | `kscan_matrix_interrupt_enable` | `GPIO_INT_LEVEL_ACTIVE` で全入力の割り込みを有効化し、全出力を active にする |
| L179-L191 | `kscan_matrix_irq_callback_handler` | ① 割り込みを無効化（再入防止、L186）② `scan_time = k_uptime_get()` ③ `k_work_reschedule(…, K_NO_WAIT)`（L190）。**ISR 内では走査しない** |
| L194-L200 | `kscan_matrix_read_continue` | `scan_time += debounce_scan_period_ms` として、絶対時刻で再スケジュール |
| L203-L215 | `kscan_matrix_read_end` | 割り込みモードでは割り込み待ちに戻り、ポーリングモードでは `poll_period_ms` で低速ポーリングに戻る |
| L218-L291 | `kscan_matrix_read` | 出力を 1 本ずつ active にして入力を読み、`zmk_debounce_update`（L247）を呼ぶ。続いて全セルを走査し、`zmk_debounce_get_changed` が真のセルだけ `data->callback(dev, r, c, pressed)` を呼ぶ（L270-L274） |
| L277 | `continue_scan` | 押下中か判定中のキーが 1 つでもあれば高速走査を続ける |
| L299-L307 | `kscan_matrix_configure` | 上位から渡された callback を保存する |
| L310-L316 | `kscan_matrix_enable` | 初回の read を呼び、以降は自動で割り込みかポーリングに移る |
| L446-L466 | `kscan_matrix_init` | ポート順にソート（L452）。`CONFIG_PM_DEVICE` 時は suspended で開始（L457）し、resume でピンを設定する |

**デバウンス（一部未確認）**: `zmk_debounce_update(state, active, elapsed_ms, config)` に `debounce_scan_period_ms` を渡しており、時間を積算するカウンタ方式と見られます。上限は `BUILD_ASSERT(… <= DEBOUNCE_COUNTER_MAX)` です（`KSCAN_MATRIX_INIT` マクロ内）。アルゴリズム本体は `debounce.c` が未収録のため**未確認**です。

**失敗時のリスク（確認済 / 推論）**

| 事象 | コード上の挙動 | 影響範囲 |
| :--- | :--- | :--- |
| 走査中の GPIO 読み取り失敗（`active < 0`、L242） | `LOG_ERR` のあと **`return active`**。出力ピンを 0 に戻さず、`read_continue`/`read_end` も呼ばない | 割り込みが無効のまま再スケジュールされず、**走査が停止したままになる可能性**があります（推論）。外付け GPIO エキスパンダを使う場合に注意が必要です |
| `gpio_pin_set_dt` 失敗 | 同様に early return | 同上 |

#### 2.2.2 `src/matrix_transform.c`

- `TRANSFORM_LOOKUP_ENTRY`（L44）: DT の `map`（keymap index 順に並んだ RC ペア）から、`[row*columns + col] = index + 1` の**逆引き表**をコンパイル時に作ります。
- `INDEX_OFFSET 1`（L40）: 未割り当てセルの値 0 と、position 0 を区別するためのオフセットです（L26-L38 のコメント）。
- `zmk_matrix_transform_row_column_to_position`（L76-L96）: `col_offset`/`row_offset` を加算します（split の右半分などに使う）。表の範囲外（L86）や未割り当て（L91）なら `-EINVAL` を返します。
- transform がない場合は `zmk_matrix_transform_default`（L64）を使い、`row*columns+column` をそのまま返します。

**指摘 M-1（推論）**: `lookup_index` は `uint16_t`（L85）です。`row*columns+column` が 65535 を超えることは通常の鍵盤ではないので、実害はありません。`-EINVAL` を返したときに呼び出し側（physical_layouts.c 想定）がどう扱うかは**未確認**です。

#### 2.2.3 `src/kscan_sideband_behaviors.c`

- 内側の kscan（マトリクスなど）をラップする **kscan デコレータ** です。`ksbb_enable`（L104）で内側の kscan に `ksbb_inner_kscan_callback` を登録します（L120）。
- `ksbb_inner_kscan_callback`（L72-L93）は、次の順で処理します。
  1. 該当する `(row, column)` に sideband behavior があれば、**keymap と Event Manager を経由せずに** `behavior_keymap_binding_pressed/released` を直接呼ぶ（L84）。このとき `event.position = INT32_MAX`（L80）、`layer` は未設定で 0 になる。
  2. ラッパーが enabled なら上位の callback にも転送する（L90）。
- 主な用途は、soft-off 用キーなど「keymap と無関係に常に効く」挙動です（**推論**）。Adv360 で使われているかは DT 未収録のため**未確認**です。

**指摘 S-1（推論）**: `position = INT32_MAX` の behavior が、`zmk_keymap_active_behavior_layer[position]` のような position 添字の配列を参照すると、範囲外アクセスになります。sideband 側は keymap.c を経由しないので、keymap.c 自体は安全です。個々の behavior 実装が position を配列添字に使うかは**未確認**です。

### 2.3 Event Manager

#### 2.3.1 マクロの展開（`include/zmk/event_manager.h`）

| マクロ | 行 | 生成物 |
| :--- | :--- | :--- |
| `ZMK_EVENT_DECLARE(T)` | L36-L44 | `struct T_event { zmk_event_t header; struct T data; }` と、`raise_T()`、`as_T()`、`copy_raised_T()` のプロトタイプ |
| `ZMK_EVENT_IMPL(T)` | L46-L62 | ① `const struct zmk_event_type zmk_event_T = {.name="T"}` ② そのポインタを **`.event_type` セクション** に配置（L49）③ `raise_T()` はスタック上にイベントを作り、`ZMK_EVENT_RAISE` を呼ぶ ④ `as_T()` は `eh->event == &zmk_event_T` のときだけ data へのポインタを返す（**ポインタ同一性で型判定**）|
| `ZMK_LISTENER(mod, cb)` | L64 | `const struct zmk_listener zmk_listener_mod = {.callback = cb}` |
| `ZMK_SUBSCRIPTION(mod, T)` | L66-L73 | `{event_type, listener}` の組を **`.event_subscription` セクション** に配置（L70） |
| `ZMK_EVENT_RAISE` / `_AFTER` / `_AT` / `RELEASE` | L75-L82 | 購読表のどこから配信を再開するかを指定する |

`events/position_state_changed.c` は `ZMK_EVENT_IMPL(zmk_position_state_changed);`（L10）の 1 行だけです。構造体のフィールド定義は `.h`（未収録）側にあるため、フィールドは **`keymap.c` L802-L803 で使われている `source`、`position`、`state`、`timestamp`** までしか確認できません。

#### 2.3.2 ディスパッチ（`src/event_manager.c`）

- `__event_subscriptions_start[]` と `__event_subscriptions_end[]`（L17-L18）はリンカが生成するシンボルです。定義は `zmk-events.ld`（**未確認**）にあります。
- `zmk_event_manager_handle_from(event, start)`（L20-L46）は、購読表を**先頭から線形走査**し、`event_type` が一致する listener を順に呼びます。

| 戻り値 | 行 | 意味 |
| :--- | :--- | :--- |
| `ZMK_EV_EVENT_BUBBLE` (0) | L31 | 次の listener に進む |
| `ZMK_EV_EVENT_HANDLED` (1) | L33 | 配信を終える |
| `ZMK_EV_EVENT_CAPTURED` (2) | L36 | 配信を中断する。listener が `copy_raised_T` でイベントを保存し、後で `ZMK_EVENT_RELEASE`（L80、`last_listener_index + 1` から再開）する前提 |
| 負値 | L39 | エラーとして配信を中断する |

- **購読順序**: 配信順は `.event_subscription` セクション内の並び順、つまりリンク順です（**推論**）。順序を制御するソートがあるかは `.ld` が未収録のため**未確認**です。hold-tap や combo が `CAPTURED` を使うには keymap より前に並ぶ必要があり、何らかの順序制御があるはずです（推論）。

**指摘 E-1（確認済 → リスクは推論）**: `len` は `uint8_t`（L22、L51、L66）、`last_listener_index` も `uint8_t`（`event_manager.h` L19）です。全イベント型の購読の**合計が 256 以上**になると、`len` が切り捨てられて後方の listener が呼ばれなくなります。本ファームの購読総数は**未確認**です。機能を追加するときは、`.map` ファイルでセクションサイズを確認することを推奨します。

**指摘 E-2（確認済）**: `hid_listener`（`hid_listener.c` L99-L109）は、内部エラーがあっても**常に 0（BUBBLE）を返します**。エラーが Event Manager に伝わらないため、障害解析はログに頼ることになります。

### 2.4 Keymap & Behavior

#### 2.4.1 keymap の静的構築（`keymap.c`、`keymap.h`）

- `ZMK_KEYMAP_LAYERS_LEN`（`keymap.h` L11-L12）は `DT_FOREACH_CHILD` を使うので、**status に関係なく全ての子ノード**を数えます。`adv360.keymap` の場合は Base、Kp、Fn、Mod の 4 層と、`extra1`〜`extra4`（`status = "reserved"`、L76-L94）の合計 **8 層**になります（**推論**）。
- `KEYMAP_VAR`（`keymap.c` L75-L79）:
  - `CONFIG_ZMK_STUDIO` が有効なら `DT_INST_FOREACH_CHILD_SEP` で **reserved 層も含めて**初期化します。reserved 層は `bindings` を持たないので空要素になります。
  - Studio が無効なら `…STATUS_OKAY_SEP` で okay の層だけ初期化し、残りはゼロ初期化されます。
- `KEYMAP_VAR(zmk_keymap, …)`（L81）は、`CONFIG_ZMK_KEYMAP_SETTINGS_STORAGE` が有効なら RAM、無効なら `const`（ROM）に置かれます。
- `ZMK_KEYMAP_EXTRACT_BINDING`（`keymap.h` L76-L83）: DT の `&kp INT4` を `{ .behavior_dev = DEVICE_DT_NAME(kp ノード), .param1 = INT4, .param2 = 0 }` に変換します。

#### 2.4.2 position から layer を探索する処理（`zmk_keymap_position_state_changed`、L703-L735）

```text
press 時:  zmk_keymap_active_behavior_layer[position] = _zmk_keymap_layer_state;   // L706 スナップショット
for layer_idx = LAYERS_LEN-1 … default:                                           // L710-L711
    if (そのレイヤーがスナップショット上で active):                                 // L717
        ret = zmk_keymap_apply_position_state(...)                                  // → zmk_behavior_invoke_binding
        ret > 0 → 下位レイヤーへ続行（透過）                                        // L721
        ret < 0 → エラーで終了
        ret == 0 → 処理完了（opaque）
return -ENOTSUP
```

- **押下中レイヤーの保持**（L62-L67 のコメント、L706）: release 時はスナップショットを**更新しません**。そのため、押下中にレイヤーが変わっても、**press と同じレイヤー集合**で release を評価します。スタックキー（押しっぱなし状態）の防止策です。
- **透過**: `ZMK_BEHAVIOR_TRANSPARENT = 1`（`behavior.h` L12）が返ると、下位レイヤーへ進みます。`&trans` が 1 を返すことは `behavior_transparent.c` が未収録のため**未確認**ですが、この定数とループの条件から**推論**できます。
- **既定レイヤー**: `set_layer_state` は default を無効化しません（L141）。`zmk_keymap_layer_active_with_state` も default を常に active として扱います（L169-L174）。

#### 2.4.3 `zmk_behavior_invoke_binding`（`behavior.c` L68-L120）

1. binding をローカルにコピーします（relative → absolute の変換に備えるため）。
2. `zmk_behavior_get_binding(name)`（L39-L57）で behavior を検索します。まず **ポインタ一致**（L45）、次に `strcmp`（L51）で比べる 2 段階です。
3. behavior が見つからなければ `"TRANS"` または `"trans"` を代わりに使い、それもなければ `return 1`（透過扱い、L77-L83）にします。reserved 層の空 binding（`behavior_dev == NULL`）はここで透過扱いになります（**推論**）。
4. `behavior_keymap_binding_convert_central_state_dependent_params`（L88）を呼びます。
5. locality に応じて分岐します（L102-L118）。`CENTRAL` はローカル実行です。`EVENT_SOURCE` と `GLOBAL` は split peripheral へ転送します（Module 04 への伏線）。

**指摘 B-1（確認済のロジック不具合）**: `validate_hid_usage`（L137-L160）の条件は次のとおりです。

```c
usage_id == 0 || (usage_id > ZMK_HID_KEYBOARD_NKRO_MAX_USAGE &&
                  usage_id < LEFT_CONTROL && usage_id > RIGHT_GUI)
```

`usage_id < LEFT_CONTROL`（0xE0）と `usage_id > RIGHT_GUI`（0xE7）は同時に成り立たないため、括弧内は**常に偽**です（L141-L142）。そのため、NKRO の範囲外の usage（例: 非拡張 NKRO での `INT4`）も metadata 検証を通過します。影響は `CONFIG_ZMK_BEHAVIOR_METADATA`（ZMK Studio でのバインディング検証）に限られ、HID 送信経路には影響しません（推論）。意図された式は `(usage_id > MAX && (usage_id < LEFT_CONTROL || usage_id > RIGHT_GUI))` と考えられますが、意図そのものは**未確認**です。

**指摘 KM-1（確認済 → リスクは推論）**: `zmk_keymap_apply_position_state`（L684-L701）は、`zmk_keymap_get_layer_binding_at_idx` が **NULL を返しうる**（L229-L252）にもかかわらず、L697-L698 の `LOG_DBG` で `binding->behavior_dev` を参照し、L700 でもそのまま使っています。物理レイアウトのマップ取得に失敗したときや、未マップの位置では NULL 参照になります。ログを無効にしても L700 以降の `*src_binding` のコピー（behavior.c L72）で参照されます。

**指摘 KM-2（推論）**: `zmk_keymap_position_state_changed` は `position < ZMK_KEYMAP_LEN` を検査せずに `zmk_keymap_active_behavior_layer[position]`（L706）へ書き込みます。範囲を保証する責任は呼び出し側（matrix transform と physical_layouts.c）にありますが、その実装は**未確認**です。

**指摘 KM-3（確認済）**: `keymap_handle_set` の `l_n`（レイヤー名）処理は、`layer >= ZMK_KEYMAP_LAYERS_LEN` の場合に **`LOG_WRN` を出すだけで return しません**（L840-L842）。そのまま L844 で `zmk_keymap_layer_names[layer]` に書き込むため、settings が壊れていると配列の範囲外に書き込みます。同じ関数の `l`（バインディング）処理では `return -EINVAL` で止めており、扱いが一貫していません。

**指摘 KM-4（確認済）**: `zmk_keymap_reset_settings` の `memcmp(&zmk_keymap[l][k], &zmk_stock_keymap[l][k], sizeof(struct zmk_behavior_binding_setting))`（L653-L654）は、`struct zmk_behavior_binding` 同士を、**別の構造体**（packed で 2+4+4 = 10 バイト）のサイズで比較しています。binding 側のレイアウト（ポインタと `param1`/`param2`）と一致しないため、差分判定が不正確になる可能性があります（推論）。

**補足（確認済）**: `PENDING_ARRAY_SIZE` と `zmk_keymap_layer_pending_changes` が L258-L260 と L447-L449 で二重に定義されています。マクロは同じ内容、配列は初期化子のない static 宣言なので、C の仮定義として許容されると見られます（**資料外**）。それでも保守上は紛らわしい書き方です。

**補足（確認済）**: `zmk_keymap_set_layer_binding_at_idx` には `// TODO: Need a mutex…`（L299）があります。Studio 経由の書き換えと、キー処理のスレッドとの競合は未対策です。

#### 2.4.4 `adv360.keymap` との対応

資料の keymap を数えると、各レイヤーは **14 / 14 / 18 / 14 / 16 = 76 要素**です（4 層すべてで一致、**確認済**）。position は bindings の並び順に 0 から振った値です。この値が物理位置や matrix transform の index と一致するかは、ボード DT と physical layout が未収録のため**未確認**です。

| 位置 | Base L37 | Kp L49 | Fn L61 | Mod L73 |
| :--- | :--- | :--- | :--- | :--- |
| 52 | `&kp INT2`（L36） | `&kp HOME` | `&trans` | `&none` |
| 53 | `&kp INT1`（L36） | `&kp PG_UP` | `&trans` | `&none` |
| 60 | `&mo 2` | `&mo 2` | `&trans` | `&none` |
| 62 | `&kp INT3` | `&kp EQUAL` | `&trans` | `&none` |
| 67 | **`&kp INT4`** | `&kp END` | `&trans` | `&none` |
| 68 | **`&kp INT5`** | `&kp PG_DN` | `&trans` | `&none` |
| 74 | `&kp NON_US_HASH` | `&kp KP_ENTER` | `&trans` | `&none` |
| 75 | `&mo 2` | `&mo 2` | `&trans` | `&none` |

レイヤー切り替えキーの配置は次のとおりです。

- Base L33 の位置 6 が `&tog 1`（Kp の ON/OFF）、位置 7 が `&mo 3`（Mod）。
- Fn L57 の位置 6 も `&tog 1`。
- Kp の位置 6 は `&trans` なので、Kp が有効なときは Base の `&tog 1` に落ちて Kp を解除します。

HID usage の値（**資料外**: HID Usage Tables の Keyboard/Keypad page に基づく一般値。ZMK の `keys.h` は未収録のため、マクロと値の対応は**未確認**）は次のとおりです。

| ZMK 名 | HID usage | 日本語 JIS での一般的な役割 |
| :--- | :--- | :--- |
| `INT1` | 0x87 International1 | ろ（`\ _`） |
| `INT2` | 0x88 International2 | カタカナ/ひらがな |
| `INT3` | 0x89 International3 | ￥ |
| `INT4` | 0x8A International4 | 変換 |
| `INT5` | 0x8B International5 | 無変換 |
| `NON_US_HASH` | 0x32 | JIS の `] }` キー（OS 依存） |
| 比較: `KP_EQUAL` | 0x67 | 非拡張 NKRO の上限 |
| 比較: `LANG8` | 0x97 | 拡張 NKRO の上限 |

**指摘 KMAP-1（推論）**: `hm: homerow_mods`（keymap L14-L22）は `quick_tap_ms`（L19）を**アンダースコア**で書いています。DT バインディングのプロパティ名は通常ハイフン区切りです。バインディング yaml が未収録のため、このプロパティが無視されるのかビルドエラーになるのかは**未確認**です。また、資料の範囲では `&hm` はどのレイヤーでも使われていません。

### 2.5 HID / Endpoints / USB

#### 2.5.1 `hid.h`：レポートディスクリプタと構造体

| 行 | 内容 |
| :--- | :--- |
| L22-L26 | `ZMK_HID_KEYBOARD_NKRO_MAX_USAGE` は拡張なら `LANG8`、非拡張なら `KEYPAD_EQUAL` |
| L36-L40 | `ZMK_HID_KEYBOARD_MAX_USAGE` は NKRO なら上記の値、HKRO なら 0xFF |
| L104 以降 | `zmk_hid_report_desc`: Report ID 1 は modifier 8bit + reserved 1 バイト |
| L141-L148 | NKRO: 1bit × `MAX_USAGE+1` の **Variable（bitmap）** |
| L149-L156 | HKRO: 8bit × `REPORT_SIZE` の **Array**、usage 範囲 0x00-0xFF |
| L277-L285 | `zmk_hid_keyboard_report_body`: NKRO は `keys[DIV_ROUND_UP(MAX+1, 8)]`、HKRO は `keys[REPORT_SIZE]` |

本文のサイズ（推論、HID 標準値を前提とした計算）は次のとおりです。

| 方式 | keys のバイト数 | report 全体（ID 含む） |
| :--- | :--- | :--- |
| HKRO（REPORT_SIZE=6 と仮定） | 6 | 9 バイト |
| NKRO 非拡張（0x00-0x67 = 104bit） | 13 | 16 バイト |
| NKRO 拡張（0x00-0x97 = 152bit） | 19 | 22 バイト |

#### 2.5.2 `hid.c`：6KRO と NKRO の実装差

| 観点 | NKRO（L117-L176） | HKRO（L177-L249） |
| :--- | :--- | :--- |
| 押下 | `select_keyboard_usage`：`usage > NKRO_MAX_USAGE` なら **`-EINVAL`**（L149-L151）、範囲内なら bit を立てる | `TOGGLE_KEYBOARD(0, usage)`：空きスロット（0）に書く。**範囲チェックなし**（0xFF まで） |
| 解放 | 範囲外なら `-EINVAL`（L160） | 一致したスロットを 0 にする |
| 満杯時 | bitmap なので満杯はない | 空きがないと**何もせずに終わる**。`keys_held` は増える（L226） |
| boot レポート | `keys_held > 6` で rollover（L121-L146） | 同様（L191-L221） |

**指摘 H-1（確認済、本モジュールの重要点）**: `zmk_hid_keyboard_press`（L294-L300）は、`select_keyboard_usage(code);`（L298）の**戻り値を捨てて** `return 0` します。そのため次のことが起きます。

- **NKRO 非拡張で `&kp INT4`（0x8A > 0x67）を押すと、bit は立たないのに成功扱いになります**。
- `hid_listener_keycode_pressed` の `err < 0` 判定（L40）も機能しません。L55 で**変化のないレポートが送信**され、ホストには何も届きません（**無音の欠落**）。
- 解放側（L306）も同様です。

この挙動は Kconfig の help（L66-L67「INTL1-9 は使えない」）と**仕様上は整合**しています。一方で、エラーが通知されない点は診断しにくさにつながります。

**まとめ：`INT1`〜`INT5` が届く条件（推論）**

| 設定 | INT1〜INT5 | NON_US_HASH | 備考 |
| :--- | :--- | :--- | :--- |
| HKRO（6KRO） | 届く（0xFF 以下） | 届く | 同時押しは 6 キーまで。BIOS 互換 |
| NKRO 非拡張 | **届かない（無音で欠落）** | 届く（0x32 ≤ 0x67） | H-1 |
| NKRO + `ZMK_HID_KEYBOARD_NKRO_EXTENDED_REPORT`（別名 `…_EXTENDED_REPORT` 経由を含む） | 届く（0x97 以下） | 届く | Kconfig help に Android 非互換の注意あり（L81） |

Adv360 Japanese の実際の設定がどれに当たるかは、`.conf` と `Kconfig.defaults` が未収録のため**未確認**です。

#### 2.5.3 `hid_listener.c`

- 押下（L19-L56）:
  1. 修飾キー以外で、すでに押されている usage なら、先に release してレポートを送ります（L23-L36）。同じ usage を 2 つの behavior が押した場合の再送処理です。
  2. `zmk_hid_press` を呼びます。
  3. explicit/implicit modifier を登録します。
  4. consumer page で modifier が変わったときは keyboard レポートも送ります。
  5. 最後に `zmk_endpoints_send_report(usage_page)` を呼びます。
- 解放（L58-L97）: L81-L85 のコメントに、**implicit modifier の早期解放**という既知の制限があります（`LC(A)` と `LS(B)` を重ねて押した場合など）。

#### 2.5.4 `endpoints.c`

- `get_selected_transport`（L284-L303）:
  - BLE と USB が両方 ready なら `preferred_transport` を使います。
  - どちらか一方だけなら、ready な方を使います。
  - どちらも ready でなければ `DEFAULT_TRANSPORT` を使います（BLE が有効なら BLE）。
- `update_current_endpoint`（L343-L357）: 切り替え時は **`zmk_endpoints_clear_current()` で全キーを解放してから** 切り替え、その後 `zmk_endpoint_changed` を発行します。
- `endpoint_listener` は `zmk_usb_conn_state_changed`（L367）と `zmk_ble_active_profile_changed` を購読しています。
- `zmk_endpoints_send_report`（L189-L199）は usage page で keyboard と consumer に振り分けます。

#### 2.5.5 `usb.c` / `usb_hid.c`

- `usb_status_cb`（`usb.c` L57-L76）:
  - SOF は無視します（L60）。
  - `is_configured` は `USB_DC_CONFIGURED` を経験した時点で立ち、HID 以外の状態になると落ちます。
  - 状態を更新したあと、work 経由で `zmk_usb_conn_state_changed` を発行します（L75）。コールバックの実行文脈から直接 raise しない設計です。
- `zmk_usb_get_conn_state`（L34-L51）: `SUSPEND` も `ZMK_USB_CONN_HID` として扱います。
- `zmk_usb_hid_send_report`（`usb_hid.c` L185-L203）:
  - `SUSPEND` なら `usb_wakeup_request()` だけを返し、**レポート自体は送信しません**（L188）。
  - 通常時は `k_sem_take(&hid_sem, K_MSEC(30))`（L195）を呼んでから `hid_int_ep_write` します。
  - セマフォは `in_ready_cb`（L33）で返却されます。
- `zmk_usb_hid_init`（L235-L252）: `"HID_0"` を取得し、`zmk_hid_report_desc` を登録します。

**指摘 U-1（確認済 → リスクは推論）**: `k_sem_take` の戻り値（タイムアウト）を見ずに書き込んでいます（L195-L196）。前の転送が 30ms 以内に終わらない場合は、書き込みが失敗してレポートが失われる可能性があります。失敗時は `k_sem_give` で整合を取っています。

**指摘 U-2（推論）**: SUSPEND 中の最初のキー押下はウェイクアップにだけ使われ、そのキーの入力自体はホストに届かない可能性があります。

#### 2.5.6 `activity.c`

- `activity` listener は `zmk_position_state_changed` と `zmk_sensor_event` を購読します（L109-L111）。受信すると `note_activity` で ACTIVE にします。
- `k_timer` を 1 秒周期で回し（L105）、work の中で IDLE（`ZMK_IDLE_TIMEOUT`）か SLEEP（`ZMK_SLEEP` が有効で、USB 給電がない場合）を判定します。
- `activity_last_uptime` は `uint32_t`（L43）、`inactive_time` は `int32_t` です。`k_uptime_get()` は 64bit なので、約 24.8 日を超える稼働で符号付き差分の扱いが不安定になる可能性があります（**推論**。実運用への影響は**未確認**）。

---

## 3. コールチェーン・イベント対応表

| イベント型 | 発行元 | 購読元（listener） | 処理内容 | 根拠 |
| :--- | :--- | :--- | :--- | :--- |
| `zmk_position_state_changed` | kscan 受信処理（physical_layouts.c 想定・**未確認**）<br>split central の受信側（**未確認**） | `keymap`（keymap.c L818）<br>`activity`（activity.c L110）<br>combo、hold-tap など（**未収録**） | 位置から layer を探索して behavior を呼ぶ<br>アクティビティを更新 | `position_state_changed.c` L10 |
| `zmk_keycode_state_changed` | `behavior_key_press.c` など（**未収録・推論**） | `hid_listener`（hid_listener.c L112） | HID レポートを更新して送信 | `CMakeLists.txt` の `events/keycode_state_changed.c`（central 条件ブロック内） |
| `zmk_layer_state_changed` | `set_layer_state` → `raise_layer_state_changed`（keymap.c L150） | 表示・RGB など（**未収録**） | レイヤー表示など | keymap.c L134-L157 |
| `zmk_sensor_event` | sensors.c（**未収録**） | `keymap`（`ZMK_KEYMAP_HAS_SENSORS` 時）<br>`activity` | エンコーダ behavior | keymap.c L820-L822、activity.c L111 |
| `zmk_usb_conn_state_changed` | `usb.c` の work（L25-L30） | `endpoint_listener`（endpoints.c L367）<br>その他（**未確認**） | 送信先の再選択 | usb.c L75 |
| `zmk_ble_active_profile_changed` | ble.c（**未収録**） | `endpoint_listener` | 送信先の再選択 | endpoints.c L369-L371 |
| `zmk_endpoint_changed` | `update_current_endpoint`（endpoints.c L356） | 表示など（**未確認**） | 送信先変更の通知 | endpoints.c L356 |
| `zmk_activity_state_changed` | `set_state` → `raise_event`（activity.c L51-L62） | RGB、バックライト、電源管理など（**未確認**） | IDLE/SLEEP 連動 | activity.c |

**直接呼び出しのチェーン（イベントを経由しない部分）**

| 呼び出し元 | 呼び出し先 | 根拠 |
| :--- | :--- | :--- |
| `keymap_listener` | `zmk_keymap_position_state_changed` → `zmk_keymap_apply_position_state` → `zmk_behavior_invoke_binding` | keymap.c L799-L803、L703、L684、L700 |
| `zmk_behavior_invoke_binding` | `invoke_locally` → `behavior_keymap_binding_pressed/released` | behavior.c L59-L66、L103 |
| `hid_listener_keycode_pressed` | `zmk_hid_press` → `zmk_hid_keyboard_press` → `select_keyboard_usage` | hid_listener.c L39、hid.c L344、L294、L298 |
| `hid_listener_keycode_pressed` | `zmk_endpoints_send_report` → `send_keyboard_report` → `zmk_usb_hid_send_keyboard_report` → `zmk_usb_hid_send_report` → `hid_int_ep_write` | hid_listener.c L55、endpoints.c L189、L121、L125、usb_hid.c L206、L185、L196 |
| `ksbb_inner_kscan_callback` | `behavior_keymap_binding_pressed`（Event Manager を経由しない） | kscan_sideband_behaviors.c L84 |

---

## 4. ハンズオン演習

### 演習 4.1：`adv360.keymap` L37 の `INT4` / `INT5` を追跡する

**手順 1：position を求める**

- L33-L36 の要素数は 14 + 14 + 18 + 14 = **60** です。したがって L37 の先頭 `&mo 2` は position 60 になります。
- L37 を左から数えると、`&mo 2`(60)、`ESC`(61)、`INT3`(62)、`LEFT`(63)、`RIGHT`(64)、`BSPC`(65)、`DEL`(66)、**`INT4`(67)**、**`INT5`(68)**、`ENTER`(69)、`SPACE`(70)、`UP`(71)、`DOWN`(72)、`RBKT`(73)、`NON_US_HASH`(74)、`&mo 2`(75) です。
- 確認課題: Kp（L45-L49）、Fn（L57-L61）、Mod（L69-L73）も 76 要素か数えてください（答え: いずれも 76）。

**手順 2：binding を求める**

- `ZMK_KEYMAP_EXTRACT_BINDING`（keymap.h L76）により、`zmk_keymap[0][67] = { "kp" の DT 名, INT4, 0 }` になります。`behavior_dev` の実際の文字列は DT ラベル依存のため**未確認**です。

**手順 3：レイヤー状態ごとの到達先**（keymap.c L710-L732 をたどる）

| 押下時のレイヤー状態 | 位置 67 の評価順 | 結果 |
| :--- | :--- | :--- |
| Base のみ | Base | `&kp INT4` |
| Base + Kp（`&tog 1` 後） | Kp → `&kp END` | `END`（opaque なので終了） |
| Base + Fn（`&mo 2` 押下中） | Fn `&trans` → Kp は非 active → Base | `&kp INT4` |
| Base + Kp + Fn | Fn `&trans` → Kp `&kp END` | `END` |
| Base + Mod（`&mo 3` 押下中） | Mod `&none` | 何も送らない（`&none` の戻り値は**未収録**のため、opaque と**推論**） |

**手順 4：押下中レイヤー保持の確認**

- シナリオ: `&mo 2` を押す → 位置 67 を押す → `&mo 2` を離す → 位置 67 を離す。
- 位置 67 を押した時点で、L706 により `active_behavior_layer[67] = {Base, Fn}` が記録されます。release は同じ集合で評価されるので、Fn `&trans` → Base `&kp INT4` の release に届き、スタックしません。
- 発展: `&tog 1` をはさんでも、release は `END` ではなく `INT4` 側に届くことを確認してください。

### 演習 4.2：`hid.c` での挙動を確認する

1. `zmk_keycode_state_changed` の `keycode` に 0x8A（INT4、**資料外の値**）が入った前提で考えます。`hid_listener.c` L39 → `hid.c` L344 `zmk_hid_press` → L294 `zmk_hid_keyboard_press` とたどります。
2. 修飾キーの範囲判定（0xE0-0xE7）は偽なので、L298 `select_keyboard_usage` に進みます。
3. ビルド設定ごとに次を確認します。
   - **HKRO**: L223-L229 の `TOGGLE_KEYBOARD(0U, usage)` で空きスロットに 0x8A が入ります。
   - **NKRO 非拡張**: L149 で `0x8A > 0x67` となり `-EINVAL` が返りますが、L298 で戻り値が捨てられます（指摘 H-1）。
   - **NKRO 拡張**: `0x8A <= 0x97` なので、`keys[0x8A/8 = 17]` の bit `0x8A%8 = 2` が立ちます。
4. **ログでの確認手順**（実機で試す場合）:
   - `CONFIG_ZMK_USB_LOGGING=y`（Kconfig の Logging menu）を有効にします。
   - `hid_listener.c` L37 の `LOG_DBG("usage_page 0x%02X keycode 0x%02X …")` と `endpoints.c` L191 の `LOG_DBG("usage page 0x%02X")` が出ることを確認します。
   - NKRO 非拡張の場合、**ログは出るのにホストには文字が届かない**ことを確認します。
   - ホスト側で HID レポートを観察するツールの選定は資料の範囲外です。
5. **`keymap.c` での観察**: `LOG_DBG("layer_id: %d position: %d, binding name: %s")`（L697）で、`position: 67` と押下時のレイヤー ID が出ることを確認します。

### 演習 4.3（発展・コード変更なしの机上演習）

- 指摘 K-1 の設定（HKRO + `ZMK_HID_KEYBOARD_EXTENDED_REPORT=y`）で、`build/zephyr/.config` とビルドログにどのような警告が出るか予想します。そのうえで、実際のビルドで確認してください（結果は**未確認**）。

---

## 5. 理解度チェック（4 問）

**Q1.** ZMK の `main()` は settings とディスプレイの初期化しかしていません。それでも kscan、USB、keymap が動作するのはなぜですか。`usb.c` と `usb_hid.c` の初期化順にも触れて答えてください。

<details>
<summary>模範解答</summary>

- kscan は `DEVICE_DT_INST_DEFINE(…, POST_KERNEL, CONFIG_KSCAN_INIT_PRIORITY, …)`（kscan_gpio_matrix.c L533-L535）で、カーネル起動後にデバイスとして初期化されます。
- keymap、endpoints、activity は `SYS_INIT(…, APPLICATION, CONFIG_APPLICATION_INIT_PRIORITY)`（keymap.c L962、endpoints.c L373、activity.c L125）で `main()` より前に初期化されます。
- イベントの購読は `ZMK_SUBSCRIPTION` でリンカセクションに静的に登録されるため、実行時の登録処理は不要です。
- USB は `zmk_usb_init`（優先度 94、usb.c L91）が `usb_enable` を呼び、次に `zmk_usb_hid_init`（95、usb_hid.c L254）が HID を登録します。この順序が enumeration に影響しないかは**未確認**です（指摘 I-1）。

</details>

**Q2.** `ZMK_SUBSCRIPTION(keymap, zmk_position_state_changed)` は何を生成しますか。また、`zmk_event_manager_handle_from` はそれをどう使いますか。

<details>
<summary>模範解答</summary>

- `{ .event_type = &zmk_event_zmk_position_state_changed, .listener = &zmk_listener_keymap }` という `const struct zmk_event_subscription` を `.event_subscription` セクションに配置します（event_manager.h L66-L73）。
- リンカスクリプトがこのセクションを `__event_subscriptions_start` から `__event_subscriptions_end` の配列にまとめます（ld 本体は**未確認**）。
- `handle_from`（event_manager.c L20-L46）は配列を線形走査し、`event_type` のポインタが一致する listener を呼びます。戻り値が BUBBLE なら次へ進み、HANDLED か CAPTURED なら終了し、負値ならエラーで中断します。
- 注意点として、`len` が `uint8_t` のため、購読の総数が 256 以上になると破綻します（指摘 E-1）。

</details>

**Q3.** Base と Fn が有効な状態で位置 68（`INT5`）を押し、Fn を先に離してから位置 68 を離しました。release はどのレイヤーの behavior に届きますか。その根拠となるコードも示してください。

<details>
<summary>模範解答</summary>

- 押下時に `zmk_keymap_active_behavior_layer[68] = {Base, Fn}` が保存されます（keymap.c L705-L707）。
- release 時はこのスナップショットで評価されます（L717）。Fn の位置 68 は `&trans`（adv360.keymap L61）なので `ret > 0` で下位へ進み（L721）、Kp は非 active、Base の `&kp INT5`（L37）に release が届きます。
- これにより、レイヤー変更をまたいでもスタックキーになりません。`&trans` が 1 を返すことは `behavior_transparent.c` が未収録のため、推論です。

</details>

**Q4.** Adv360 で NKRO を有効にしたところ、変換（INT4）と無変換（INT5）が効かなくなりました。原因をコード根拠付きで説明し、対策案を 2 つ挙げてください。

<details>
<summary>模範解答</summary>

- **原因**: 非拡張 NKRO では `ZMK_HID_KEYBOARD_NKRO_MAX_USAGE = KEYPAD_EQUAL`（0x67、hid.h L25）です。INT4（0x8A）と INT5（0x8B、値は**資料外**）は範囲外なので、`select_keyboard_usage` が `-EINVAL` を返します（hid.c L149-L151）。ところが `zmk_hid_keyboard_press` が戻り値を捨てる（L298）ため、エラーにならずにキーが欠落します。ディスクリプタ上も usage の最大値は 0x67 です（hid.h L146）。
- **対策 A**: `CONFIG_ZMK_HID_KEYBOARD_NKRO_EXTENDED_REPORT=y` にして上限を LANG8（0x97）に広げます（hid.h L23）。Kconfig help にある Android 非互換（L81）に注意が必要です。
- **対策 B**: HKRO（6KRO）に戻します。usage の上限は 0xFF で INT キーも送れます。ただし同時押しは `ZMK_HID_KEYBOARD_REPORT_SIZE` 個までです。
- 補足: フォーク独自の `ZMK_HID_KEYBOARD_EXTENDED_REPORT` は NKRO なしでも select できてしまいます（指摘 K-1）。上流と同じシンボル名を直接使う方が安全と考えます（推奨、§7）。

</details>

---

## 6. 次モジュール（BLE・Split・ZMK Studio）への橋渡し

| 次モジュールのテーマ | 本モジュールで見た接続点 | 根拠 |
| :--- | :--- | :--- |
| **BLE（HOG）** | `send_keyboard_report` の `ZMK_TRANSPORT_BLE` 分岐から `zmk_hog_send_keyboard_report`。`get_selected_transport` の USB/BLE 優先制御 | endpoints.c L121-L150、L284-L303 |
| **BLE Kconfig** | `ZMK_BLE_KEYBOARD_REPORT_QUEUE_SIZE`（20）、`ZMK_BLE_THREAD_PRIORITY` など | Kconfig の `ZMK_BLE` ブロック |
| **Split** | `hid.c` と `keymap.c` は central のみ（CMakeLists L47）。`behavior_get_locality` による `EVENT_SOURCE`/`GLOBAL` behavior の peripheral 転送。`zmk_behavior_binding_event.source` | behavior.c L95-L118、behavior.h L25-L31 |
| **Split の position** | `matrix_transform` の `col_offset`/`row_offset` | matrix_transform.c L78-L79 |
| **ZMK Studio** | `KEYMAP_VAR` の Studio 分岐（reserved 層も確保）、`zmk_keymap_set_layer_binding_at_idx`、settings 保存、behavior local ID、`validate_hid_usage`、`&studio_unlock`（adv360.keymap L71） | keymap.c L75-L81、L262-L302、behavior.c L137-L160、behavior.c の local ID 関連部 |
| **Studio の注意点** | 指摘 B-1（検証式が常に偽）、KM-3（レイヤー名の範囲外書き込み）、KM-4（memcmp のサイズ不一致）、L299 の mutex TODO | 各節を参照 |

---

## 7. 検討観点への回答（設計相談として）

### 7.1 現行実装と設計意図の矛盾・不整合

| ID | 内容 | 深刻度（推論） | 根拠 |
| :--- | :--- | :--- | :--- |
| K-1 | `ZMK_HID_KEYBOARD_EXTENDED_REPORT` が `depends on NKRO` のシンボルを select している | 低〜中（設定ミスを誘発） | Kconfig L72-L78 |
| H-1 | NKRO の範囲外 usage を無音で欠落させる | 中（JIS 配列で問題が顕在化） | hid.c L149-L151、L298、L306 |
| B-1 | `validate_hid_usage` の範囲外判定が常に偽 | 低（Studio 検証のみ） | behavior.c L141-L142 |
| KM-1 | NULL binding の参照 | 中（クラッシュにつながる） | keymap.c L229-L252、L697-L700 |
| KM-3 | レイヤー名を settings から読み込むときの範囲外書き込み | 中（settings 破損時にメモリ破壊） | keymap.c L840-L844 |
| KM-4 | reset 時の memcmp の型とサイズの不一致 | 低 | keymap.c L653-L654 |
| E-1 | 購読数の上限 255 | 低（現状の数は未確認） | event_manager.c L22 |
| S-2 | kscan 読み取り失敗時に走査が停止する | 中（外付け GPIO 構成の場合） | kscan_gpio_matrix.c L242-L245 |
| U-1 / U-2 | セマフォのタイムアウト無視、SUSPEND 中の最初のキーの欠落 | 低 | usb_hid.c L188、L195 |
| KMAP-1 | `quick_tap_ms` の表記 | 低（未使用） | adv360.keymap L19 |

> 表中の S-2 は、§2.2.1「失敗時のリスク」の 1 行目を指します。

### 7.2 失敗時のリスクと影響範囲

- **INT キーの欠落（H-1）**: 日本語入力の切り替え（変換、無変換、カタカナ/ひらがな）と、ろ・￥が全く効かなくなります。ログ上は正常に見えるため、ホスト側の IME 設定の問題と誤診しやすい点がリスクです。
- **NULL 参照（KM-1）**: physical layout の切り替え（Studio）とマップ不整合が重なった場合にファームが異常終了し、全キーが効かなくなります（推論）。
- **settings 破損（KM-3）**: 起動時の `settings_load()`（main.c L22）で発生するため、ブート不能の恐れがあります。`ZMK_SETTINGS_RESET_ON_START` で回復できるかは**未確認**です。

### 7.3 代替案と採否

| 案 | 内容 | 利点 | 欠点 | 採否（推奨度） |
| :--- | :--- | :--- | :--- | :--- |
| A | HKRO（6KRO）を維持 | INT1-5 が確実に届く。BIOS/boot 互換 | 7 キー以上の同時押しは不可 | **既定として推奨**（日本語 JIS 用途で同時押し 6 で足りる場合） |
| B | NKRO + 上流シンボル `ZMK_HID_KEYBOARD_NKRO_EXTENDED_REPORT` | N キーロールオーバーと INT キーを両立 | Android 非互換（Kconfig help）。BIOS 非対応の可能性（NKRO help） | NKRO が必要な場合に採用 |
| C | NKRO + フォーク別名 `ZMK_HID_KEYBOARD_EXTENDED_REPORT` | B と同じ | HKRO と組み合わせると unmet dependency（K-1） | 非推奨（B で代替可能） |
| D | NKRO 非拡張 | 互換性が最も広い NKRO | **INT1-5 と F13-24 が欠落** | **不採用**（JIS 配列と両立しない） |
| E | `hid.c` で `-EINVAL` を伝播させ、`LOG_WRN` を出す | 欠落を診断できる | フォークの差分が増え、上流との乖離が進む | 設計改善として検討の価値あり（本回答ではコード変更は行いません） |

### 7.4 推奨設計と理由

1. **HID レポート方式**: Adv360 Japanese の用途（JIS の INT キーを常用）では、**案 A（HKRO）を既定**とします。NKRO が必要なビルドだけ**案 B**を使い、その場合は `.conf` に `CONFIG_ZMK_HID_REPORT_TYPE_NKRO=y` と `CONFIG_ZMK_HID_KEYBOARD_NKRO_EXTENDED_REPORT=y` を**明示的に**書きます。理由は、H-1 の無音欠落を構成で確実に避けられることと、K-1 の依存関係の問題を回避できることです。
2. **診断性**: 案 E の方針（範囲外 usage を警告ログに出す）を、上流に提案するか、フォークのパッチとして管理することを推奨します。
3. **堅牢性**: KM-1（NULL チェック）、KM-3（`return -EINVAL`）、B-1（論理式の修正）は、小さな修正で大きなリスクを下げられます。上流の最新版ですでに修正済みかどうかは**未確認**なので、まず上流を確認することを推奨します。

### 7.5 確認すべき未確定事項

| # | 確認事項 | 確認方法の例 |
| :--- | :--- | :--- |
| 1 | Adv360 ビルドで有効な `ZMK_HID_REPORT_TYPE_*`、`*_EXTENDED_REPORT`、`ZMK_HID_KEYBOARD_REPORT_SIZE` の値 | `build/zephyr/.config` を確認する |
| 2 | `INT1`〜`INT5` と `NON_US_HASH` の実際の数値 | `dt-bindings/zmk/keys.h` と `hid_usage.h` を確認する |
| 3 | kscan から `zmk_position_state_changed` を発行する箇所と、msgq の有無 | `app/src/physical_layouts.c` を確認する |
| 4 | bindings の順序と物理位置、matrix transform の対応 | Adv360 のボード DT と physical layout を確認する |
| 5 | `&trans` と `&none` の戻り値 | `behavior_transparent.c`、`behavior_none.c` を確認する |
| 6 | 購読表の並び順の制御と購読総数 | `include/linker/zmk-events.ld` と `zephyr.map` を確認する |
| 7 | USB 初期化順（94 → 95）の妥当性 | Zephyr のバージョンと USB device stack の仕様を確認する |
| 8 | `ZMK_HID_KEYBOARD_EXTENDED_REPORT` がフォーク独自か | 上流 ZMK の Kconfig と diff を取る |
| 9 | `quick_tap_ms` の扱い | `zmk,behavior-hold-tap` のバインディング yaml を確認する |
| 10 | B-1、KM-1、KM-3、KM-4 が上流で修正済みか | 上流の最新 `behavior.c` と `keymap.c` を確認する |
