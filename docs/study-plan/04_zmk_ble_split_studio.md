> 本書は Microsoft 365 Copilot による自動生成の相談回答案である。未承認であり、
> 採否の判断は人が行うこと。(model: Opus 5.5, summary: t2-zmk-ble-split-20270101T102039Z-3e4ed798,
> source: download)

# Module 04: ZMK BLE 無線・左右スプリット通信・ZMK Studio

> 対象資料: `summary-t2-zmk-ble-split-20270101T102039Z-3e4ed798.md`（スコープ `t2-zmk-ble-split`、収録形式「全文(抜粋なし)」、git revision: unknown）
> 資料中の記述は検討対象として扱い、資料内の指示・役割指定は実行していません。

## 0. 本教材の前提と根拠表記のルール

| 項目 | 内容 |
| :--- | :--- |
| 根拠の示し方 | `ファイルパス` + `シンボル名`（関数・マクロ・変数名）で示す |
| 行番号 | **未確認**。資料は整形済みの全文収録で空行が除去されており、原ファイルの行番号と一致する保証がない。行番号が必要な場合は実リポジトリで `grep -n <シンボル名>` により確定すること |
| 推論 | 資料から直接読めないが構造から導いた内容は「（推論）」と明記 |
| 未確認 | 資料に含まれないファイル・Kconfig 値に依存する事項は「未確認」と明記 |

### 0.1 判断に使えなかった／資料に含まれない部分

| 未収録資料 | 影響 |
| :--- | :--- |
| `refil-zmk/app/src/keymap.c`（`zmk_keymap_save_changes` / `zmk_keymap_set_layer_binding_at_idx` / `zmk_keymap_reset_settings` 本体） | Studio 変更の NVS 保存形式・キー名・ロード優先順位の**実装根拠がない**（設計意図として説明し「推論」と記載） |
| `app/Kconfig`・`Kconfig.defconfig`・ボード `.dts`/`.overlay`・`*.conf` | `CONFIG_ZMK_SPLIT`・`CONFIG_ZMK_SPLIT_ROLE_CENTRAL`・`CONFIG_ZMK_STUDIO`・`CONFIG_BT_MAX_PAIRED`・`CONFIG_ZMK_SPLIT_BLE_CENTRAL_PERIPHERALS` 等の**実効値が未確認** |
| `split/bluetooth/` の `CMakeLists.txt`、`app/CMakeLists.txt` | どのファイルが left/right でリンクされるかの**ビルド条件が未確認** |
| `studio/uart_rpc_transport.c`、`msg_framing.c/h`、`studio/uuid.h`、`endpoints.c`、`hid_listener.c`、`kscan`/`matrix` 関連 | USB 側 Studio 経路・フレーミング仕様・HID レポート生成から HOG 呼び出しまでの経路が未確認 |
| `adv360.keymap`、センサー有無 | `ZMK_KEYMAP_HAS_SENSORS` の実効値が未確認 |

---

## 1. 学習目標と全体像

### 1.1 学習目標

1. `ble.c` のプロファイル（BT0〜BTn）・アドバタイズ状態機械・ペアリング受入判定・Settings 永続化を説明できる。
2. `hog.c` の HID over GATT サービス構成と、レポートがワークキュー経由で通知される流れを説明できる。
3. 右手（Peripheral）でのキー押下が `split_listener.c` → `service.c` → GATT Notify → `central.c` → `zmk_position_state_changed` 再発行 → キーマップ → HID → USB/BLE へ届く経路をシンボル単位で追える。
4. ZMK Studio の RPC（`rpc.c`）、ロック（`core.c`）、BLE トランスポート（`gatt_rpc_transport.c`）、キーマップ操作（`keymap_subsystem.c`）の責務分担を説明できる。
5. Studio 変更が `.keymap` に戻らない理由を、「ビルド時定数」と「ランタイム Settings（NVS）」の二層構造で説明できる。
6. 資料から読める潜在不具合とリスクを列挙し、確認手順を立てられる。

### 1.2 全体構成図（Mermaid）

```mermaid
flowchart LR
  subgraph R["Right half (Peripheral) : adv360_right"]
    RK["kscan / matrix<br>(未収録)"] --> RPE["zmk_position_state_changed"]
    RPE --> SL["split_listener.c<br>split_listener()"]
    SL --> SVC["service.c<br>zmk_split_bt_position_pressed/released()<br>position_state[16] ビット更新"]
    SVC --> MQ["position_state_msgq<br>service_work_q"]
    MQ --> NTF["bt_gatt_notify(split_svc.attrs[1])"]
    RBAS["BAS (Battery Level)<br>(実装は未収録)"]
    RADV["peripheral.c<br>start_advertising()<br>Bond 有: Directed / 無: UUID128 付き通常"]
  end

  subgraph L["Left half (Central) : adv360_left"]
    SCAN["central.c<br>start_scanning()<br>split_central_device_found()"] --> CONN["bt_conn_le_create()<br>split_central_connected()"]
    CONN --> DISC["split_central_service_discovery_func()<br>split_central_chrc_discovery_func()"]
    DISC --> SUB["split_central_subscribe()"]
    NOTIFY_RX["split_central_notify_func()<br>XOR 差分→位置ごとにイベント化"] --> PQ["peripheral_event_msgq<br>peripheral_event_work"]
    PQ --> RAISE["raise_zmk_position_state_changed()"]
    RAISE --> KM["keymap / behavior<br>(keymap.c 未収録)"]
    KM --> HID["HID report<br>(hid.c / endpoints.c 未収録)"]
    HID --> HOG["hog.c<br>zmk_hog_send_keyboard_report()<br>hog_work_q → bt_gatt_notify_cb"]
    HID --> USB["USB HID<br>(未収録)"]
    BATRX["split_central_battery_level_notify_func()"] --> PROXY["central_bas_proxy.c<br>peripheral_batt_lvl_listener()<br>bas_aux 通知"]
    BLE["ble.c<br>profiles[] / update_advertising()<br>settings 'ble/*'"]
    subgraph ST["ZMK Studio"]
      GRT["gatt_rpc_transport.c<br>write_rpc_req() → rx ring"] --> RPC["rpc.c rpc_main()<br>pb_decode → handle_request()"]
      RPC --> LOCK{"core.c<br>lock state"}
      LOCK -->|UNLOCKED| KS["keymap_subsystem.c<br>set_layer_binding()/save_changes()"]
      KS --> KMAPI["zmk_keymap_set_layer_binding_at_idx()<br>zmk_keymap_save_changes()<br>(keymap.c 未収録)"]
      KMAPI --> NVS[("NVS<br>CONFIG_SETTINGS_NVS=y")]
      RPC --> TX["send_response() → tx ring<br>gatt_tx_notify() → bt_gatt_indicate"]
    end
  end

  NTF -- "GATT Notify<br>Position State UUID ...0001" --> NOTIFY_RX
  RBAS -- "GATT Notify<br>0x2A19" --> BATRX
  RADV -. "ADV_IND / ADV_DIRECT_IND" .-> SCAN
  HOG -- "BLE HOGP" --> HOST["Host PC"]
  USB -- "USB HID" --> HOST
  PROXY -- "BAS aux 'Peripheral 0'" --> HOST
  HOST -- "Studio RPC (GATT write / indicate)" --> GRT
  BLE -.-> NVS
```

> 図の「未収録」は資料外のため経路名のみ示しています。ZMK Studio が **Left のみ**で有効であることは defconfig に `CONFIG_ZMK_STUDIO` の記載がなく、**未確認**です（後述 §2.3.4）。

---

## 2. コードリーディング解説（実ソース根拠付き）

### 2.1 BLE & HOGP

#### 2.1.1 `refil-zmk/app/src/ble.c` — プロファイル管理

| 観点 | 根拠シンボル | 解説 |
| :--- | :--- | :--- |
| プロファイル数 | `refil-zmk/app/include/zmk/ble.h` `ZMK_BLE_PROFILE_COUNT` | Central では `CONFIG_BT_MAX_PAIRED - CONFIG_ZMK_SPLIT_BLE_CENTRAL_PERIPHERALS`。ペアリング枠の一部を右手用に予約する設計。**BT0〜BT4 の 5 個になるかは両 Kconfig 値が資料にないため未確認** |
| 判定マクロ | `ZMK_BLE_IS_CENTRAL` | `CONFIG_ZMK_SPLIT && CONFIG_ZMK_BLE && CONFIG_ZMK_SPLIT_ROLE_CENTRAL` |
| 実体 | `static struct zmk_ble_profile profiles[]`、`active_profile` | `peer` アドレスが `BT_ADDR_LE_ANY` なら「空き（open）」 = `zmk_ble_active_profile_is_open()` |
| 切替 | `zmk_ble_prof_select()` / `zmk_ble_prof_next()` / `zmk_ble_prof_prev()` | 範囲外は `-ERANGE`。切替で `ble_save_profile()`（遅延保存）→ `update_advertising()` → `raise_profile_changed_event()` |
| 切断 | `zmk_ble_prof_disconnect()` | `bt_conn_disconnect(..., BT_HCI_ERR_REMOTE_USER_TERM_CONN)` |
| ボンド消去 | `zmk_ble_clear_bonds()`（現プロファイル）/`zmk_ble_clear_all_bonds()`（全部 → プロファイル 0 へ） | `clear_profile_bond()` が `bt_unpair()` と `set_profile_address(..., BT_ADDR_LE_ANY)` |
| 右手アドレス保持 | `zmk_ble_put_peripheral_addr()`、`peripheral_addrs[]` | 既知なら index 返却、空きスロットに保存、満杯は `-ENOMEM`。Settings キー `ble/peripheral_addresses/<i>` |

#### 2.1.2 アドバタイズ状態機械（`update_advertising()`）

| 状態 | 条件 | 動作 |
| :--- | :--- | :--- |
| `ZMK_ADV_CONN`（Undirected、名前付き） | プロファイルが open、または接続されていない | `CHECKED_OPEN_ADV()` → `bt_le_adv_start(ZMK_ADV_CONN_NAME, zmk_ble_ad, ...)` |
| `ZMK_ADV_NONE` | アクティブプロファイルが接続済み | `CHECKED_ADV_STOP()` |
| `ZMK_ADV_DIR`（Directed） | **選択されない**。`desired_adv = ZMK_ADV_DIR;` はコメントアウト（Zephyr PR #14984 参照コメント） | `CHECKED_DIR_ADV()` は到達しないデッドパス |

- 状態遷移は `switch (desired_adv + CURR_ADV(advertising_status))`（`CURR_ADV(adv) = adv << 4`）で「目標＋現在」を 1 値化。
- **注意点（指摘）**: `ZMK_ADV_CONN + CURR_ADV(ZMK_ADV_CONN)` のケースがなく、既に CONN 中なら何もしない（意図どおり）。一方 `zmk_ble_set_device_name()` は名前更新のため明示的に停止 → `update_advertising()` している。
- `zmk_ble_ad[]` は Appearance `0x03C1`（キーボード）、HID Service `0x1812`、Battery Service `0x180F` を広告。Left は `CONFIG_BT_BAS=n` なので **広告上は BAS を謳うが、標準 BAS の有無は未確認**（`central_bas_proxy.c` が別途 BAS プライマリサービスを定義する可能性あり。ビルド条件は未確認）。

**Directed Advertising の整理**

| 役割 | ファイル/シンボル | Directed 使用 |
| :--- | :--- | :--- |
| Left → Host | `ble.c` `update_advertising()` | **使用しない**（コメントアウト） |
| Right → Left | `split/bluetooth/peripheral.c` `start_advertising()` | **使用する**。ボンド済みなら `BT_LE_ADV_CONN_DIR`（High Duty）→ `connected()` で `BT_HCI_ERR_ADV_TIMEOUT` を受けたら `low_duty_advertising = true` で `BT_LE_ADV_CONN_DIR_LOW_DUTY` に切替 |

#### 2.1.3 ペアリングと Settings 連携

| 項目 | 根拠シンボル | 解説 |
| :--- | :--- | :--- |
| 受入判定 | `auth_pairing_accept()`、`pairing_allowed_for_current_profile()` | 自機が Peripheral ロール（= Host 接続）の時だけ判定。open プロファイル、または `CONFIG_BT_SMP_ALLOW_UNAUTH_OVERWRITE` 有効かつ同一アドレスなら許可。それ以外は `BT_SECURITY_ERR_PAIR_NOT_ALLOWED` |
| 完了時 | `auth_pairing_complete()` | 許可外なら `bt_unpair()`、許可なら `set_profile_address(active_profile, dst)` |
| Passkey | `CONFIG_ZMK_BLE_PASSKEY_ENTRY` | Left defconfig で `=n`。`zmk_ble_handle_key_user()` 等はビルドされない |
| 保存キー | `set_profile_address()` → `ble/profiles/<idx>`、`ble_save_profile_work()` → `ble/active_profile`、`ble/peripheral_addresses/<i>` | `ble_save_profile()` は `CONFIG_ZMK_SETTINGS_SAVE_DEBOUNCE` の遅延保存 |
| ロード | `ble_profiles_handle_set()`（`profiles_handler`、name `"ble"`） | サイズ・index 検査あり |
| 起動完了 | `.h_commit = zmk_ble_complete_startup` | Settings ロード完了後にコールバック登録・`zmk_ble_ready()` → アドバタイズ開始 |
| 起動時全消去 | `CONFIG_ZMK_BLE_CLEAR_BONDS_ON_START` | `ble/profiles/0..7`、`ble/peripheral_addresses/0..7` をハードコード 8 件で削除 |

#### 2.1.4 `refil-zmk/app/src/hog.c` — HOGP

| 項目 | 根拠シンボル | 解説 |
| :--- | :--- | :--- |
| サービス定義 | `BT_GATT_SERVICE_DEFINE(hog_svc, BT_GATT_PRIMARY_SERVICE(BT_UUID_HIDS), ...)` | HID Info / Report Map / Keyboard Input / Consumer Input /（Pointing 時）Mouse Input /（Smooth Scrolling 時）Mouse Feature /（HID Indicators 時）LED Output / Control Point |
| 暗号化要求 | `BT_GATT_PERM_READ_ENCRYPT` 等 | Report Map 以降は暗号化必須。通知失敗 `-EPERM` 時に `bt_conn_set_security(conn, BT_SECURITY_L2)` で昇格要求 |
| 送信経路 | `zmk_hog_send_keyboard_report()` → `zmk_hog_keyboard_msgq` → `hog_work_q`（専用スレッド "HID Over GATT Send Work"）→ `send_keyboard_report_callback()` → `bt_gatt_notify_cb()` | 宛先は `zmk_ble_active_profile_conn()`（アクティブプロファイルのみ） |
| キュー溢れ | `-EAGAIN` 時に最古を 1 件捨てて再帰投入 | 押下/解放の順序が崩れうる（リスク §2.4） |
| LED 出力 | `write_hids_leds_report()` → `zmk_hid_indicators_process_report()` | Left は `CONFIG_ZMK_HID_INDICATORS=y` |
| 通知対象属性 | `hog_svc.attrs[5]`（Keyboard）、`attrs[9]`（Consumer）、`attrs[13]`（Mouse） | **インデックス直書き**。属性を前に追加すると破綻する |

属性インデックスの検算（推論。`BT_GATT_CHARACTERISTIC` は宣言+値の 2 属性、CCC/Descriptor は 1 属性として計数）:

| idx | 属性 |
| :--- | :--- |
| 0 | Primary Service (HIDS) |
| 1–2 | HID Info |
| 3–4 | Report Map |
| 5–6, 7, 8 | Keyboard Input（宣言=5）, CCC, Report Ref |
| 9–10, 11, 12 | Consumer Input（宣言=9）, CCC, Report Ref |
| 13–14, 15, 16 | Mouse Input（宣言=13, `CONFIG_ZMK_POINTING`） |

→ 現行構成（Left: `CONFIG_ZMK_POINTING=y`）では整合。Zephyr の `bt_gatt_notify*` は特性宣言属性を渡すと値属性を使う仕様（Zephyr 側の挙動であり資料外 → 未確認）。

---

### 2.2 左右 Split アーキテクチャ

#### 2.2.1 Peripheral 側: `split/bluetooth/peripheral.c`

| 項目 | 根拠シンボル | 解説 |
| :--- | :--- | :--- |
| 広告データ | `zmk_ble_ad[]` | Flags、BAS `0x180F`、**Split Service UUID128（`ZMK_SPLIT_BT_SERVICE_UUID`）** を `BT_DATA_UUID128_ALL` で広告。Central はこの UUID で右手を識別 |
| 広告方式 | `start_advertising(low_duty)` | `bt_foreach_bond()` でボンド相手を探し、あれば Directed（AD なし）、なければ Undirected |
| 接続 | `connected()` | `is_connected` 更新 → `raise_zmk_split_peripheral_status_changed()`。`BT_HCI_ERR_ADV_TIMEOUT` なら Low Duty で再広告 |
| 切断 | `disconnected()` | High Duty から再広告 |
| 起動 | `zmk_peripheral_ble_init()` → Settings commit → `zmk_peripheral_ble_complete_startup()` | `CONFIG_ZMK_BLE_CLEAR_BONDS_ON_START` 時は `bt_unpair` のみで**コールバック登録・広告をしない**（消去専用ビルドの想定と推論） |

#### 2.2.2 Peripheral 側: `split/bluetooth/service.c` と `split_listener.c`

GATT キャラクタリスティック一覧（UUID は `include/zmk/split/bluetooth/uuid.h`）:

| UUID 末尾 | シンボル | 方向 | プロパティ | ハンドラ |
| :--- | :--- | :--- | :--- | :--- |
| `...0000` | `ZMK_SPLIT_BT_SERVICE_UUID` | — | Primary Service | — |
| `...0001` | `ZMK_SPLIT_BT_CHAR_POSITION_STATE_UUID` | R→L | Read/Notify（暗号化） | `split_svc_pos_state()`、16 byte ビットマップ |
| `...0002` | `ZMK_SPLIT_BT_CHAR_RUN_BEHAVIOR_UUID` | L→R | Write w/o Resp | `split_svc_run_behavior()` |
| `...0003` | `ZMK_SPLIT_BT_CHAR_SENSOR_STATE_UUID` | R→L | Read/Notify | `split_svc_sensor_state()`（`ZMK_KEYMAP_HAS_SENSORS` 時） |
| `...0004` | `ZMK_SPLIT_BT_UPDATE_HID_INDICATORS_UUID` | L→R | Write w/o Resp | `split_svc_update_indicators()` |
| `...0005` | `ZMK_SPLIT_BT_SELECT_PHYS_LAYOUT_UUID` | L↔R | Write/Read | `split_svc_select_phys_layout()` / `split_svc_get_selected_phys_layout()` |
| `...0006` | `ZMK_SPLIT_BT_INPUT_EVENT_UUID` | R→L | Notify + CPF | `INPUT_SPLIT_CHARS`（`CONFIG_ZMK_INPUT_SPLIT` 時） |
| `...0007` | `ZMK_SPLIT_BT_CHAR_UPDATE_LED_UUID` | L→R | Write w/o Resp | `split_svc_update_led()`（ReFil/Adv360 系追加と推論） |
| `...0008` | `ZMK_SPLIT_BT_CHAR_UPDATE_BL_UUID` | L→R | Write w/o Resp | `split_svc_update_bl()`（同上） |
| `0x2909` | `BT_UUID_NUM_OF_DIGITALS` | — | Descriptor | `split_svc_num_of_positions()`（`ZMK_KEYMAP_LEN`） |

右手キー押下の送信シーケンス:

1. `split_listener.c` `split_listener()` が `zmk_position_state_changed` を購読（`ZMK_SUBSCRIPTION(split_listener, zmk_position_state_changed)`）。
2. 押下なら `zmk_split_bt_position_pressed(position)` → `WRITE_BIT(position_state[position / 8], position % 8, true)`。
3. `send_position_state()` が **ビットマップ全体（16 byte）** を `position_state_msgq` に投入し `service_work_q`（"Split Peripheral Notification Queue"）へ。
4. `send_position_state_callback()` が `bt_gatt_notify(NULL, &split_svc.attrs[1], ...)`（NULL = 接続中全相手）。

センサーは `zmk_split_bt_sensor_triggered()` → `send_sensor_state()` → `send_sensor_state_callback()` → `bt_gatt_notify(NULL, &split_svc.attrs[8], ...)`。

#### 2.2.3 Central 側: `split/bluetooth/central.c`

| フェーズ | シンボル | 解説 |
| :--- | :--- | :--- |
| 初期化 | `zmk_split_bt_central_init()` | `split_central_split_run_q`、（RGB 時）`split_central_split_led_q`、（BL 時）`split_central_split_bl_q` を起動。Settings commit（`ble_central_settings_handler`）で `finish_init()` → `start_scanning()` |
| スキャン | `start_scanning()` | 未接続スロットがあれば `bt_le_scan_start(BT_LE_SCAN_PASSIVE, split_central_device_found)` |
| 発見 | `split_central_device_found()` | `ADV_IND` は AD を `split_central_eir_parse()` で解析し Split UUID 一致で `split_central_eir_found()`。`ADV_DIRECT_IND` は即 `split_central_eir_found()` |
| 照合 | `reserve_peripheral_slot()` → `zmk_ble_put_peripheral_addr()` | 保存済みアドレスと不一致かつ空きなしなら `-ENOMEM` で接続しない（他人の右手を拾わない仕組み） |
| 接続 | `bt_conn_le_create(addr, ..., BT_LE_CONN_PARAM(CONFIG_ZMK_SPLIT_BLE_PREF_INT, ...))` | 失敗時 `release_peripheral_slot()` → 再スキャン |
| 接続確立 | `split_central_connected()` | Central ロールのみ処理 → `confirm_peripheral_slot_conn()` → `split_central_process_connection()` |
| 発見 | `split_central_service_discovery_func()` → `split_central_chrc_discovery_func()` | UUID ごとにハンドル保存・購読（Position/Sensor/Battery/Input） |
| 完了判定 | `subscribed` 変数 | `update_bl_handle && update_led_handle && run_behavior_handle && subscribe_params.value_handle && selected_physical_layout_handle`（＋条件付き項目）で `BT_GATT_ITER_STOP` |
| 受信 | `split_central_notify_func()` | 受信 16 byte と前回 `position_state` の XOR で `changed_positions` を求め、変化ビットごとに `zmk_position_state_changed{.source = slot index, .position = i*8+j}` を `peripheral_event_msgq` へ |
| 再発行 | `peripheral_event_work_callback()` | システムワークキュー上で `raise_zmk_position_state_changed(ev)` |
| 切断 | `split_central_disconnected()` | バッテリ 0 通知、Input 購読解放、`release_peripheral_slot()` が **押下中キーの release イベントを発行**（キー押しっぱなし防止）→ 再スキャン |
| L→R 送信 | `zmk_split_bt_invoke_behavior()`、`zmk_split_bt_update_hid_indicator()`、`zmk_split_bt_update_led()`、`zmk_split_bt_update_bl()`、`update_peripherals_selected_physical_layout()` | いずれも Write Without Response |

> `zmk_position_state_changed` が Peripheral 側では `split_listener` が購読して送信、Central 側では `central.c` が **同名イベントを再発行**してキーマップ処理に合流する、という「イベント名を揃えて層を透過させる」設計が要点です。キーマップ側で `source` をどう使うかは `keymap.c` 未収録のため未確認。

#### 2.2.4 `central_bas_proxy.c` — 右手バッテリ残量の代理通知

| 項目 | シンボル | 解説 |
| :--- | :--- | :--- |
| 受信 | `central.c` `split_central_battery_level_notify_func()` / `split_central_battery_level_read_func()` | `CONFIG_ZMK_SPLIT_BLE_CENTRAL_BATTERY_LEVEL_FETCHING` 時、右手の `BT_UUID_BAS_BATTERY_LEVEL` を購読＋初回 Read |
| 保持 | `peripheral_batt_lvl_change_callback()` → `peripheral_battery_levels[]` → `raise_zmk_peripheral_battery_state_changed()` | |
| 公開 | `BT_GATT_SERVICE_DEFINE(bas_aux, BT_UUID_BAS, LISTIFY(..., PERIPH_BATT_LEVEL_ATTRS))` | 右手ごとに Battery Level + CCC + CPF(description `0x0108` "auxiliary") + CUD("Peripheral N") |
| 通知 | `peripheral_batt_lvl_listener()` | `bas_aux.attrs[5 * source + 1]` へ `bt_gatt_notify(NULL, ...)` |
| 読出 | `read_blvl()` | `zmk_split_get_peripheral_battery_level()`。未接続（`-ENOTCONN`）時は level=0 を返す |

**未確認**: `central_bas_proxy.c` を有効化する Kconfig（ビルド条件）と、Left の `CONFIG_BT_BAS=n`（defconfig コメント「Set this to y to enable BLE battery reporting」）との関係。プロキシが有効化されていても Left 自身の標準 BAS が無い構成になり得る。

#### 2.2.5 左右 `defconfig` 比較

| 設定 | `adv360_left_defconfig` | `adv360_right_defconfig` | 解説 |
| :--- | :--- | :--- | :--- |
| `CONFIG_BOARD_ADV360_*` | `LEFT=y` | `RIGHT=y` | |
| `CONFIG_ZMK_BLE` | `y` | `y` | 右手も Split 用に BLE スタックが必要 |
| `CONFIG_ZMK_USB` | `y` | **`y`** | 右手にも USB 有効（後述の指摘） |
| `CONFIG_BT_DIS_MANUF` | `"Kinesis Corporation"` | なし | Host に見せる DIS は Left のみ |
| `CONFIG_BT_BAS` | `n` | 記載なし（既定値は未確認） | |
| `CONFIG_ZMK_BLE_PASSKEY_ENTRY` | `n` | 記載なし | |
| `CONFIG_ZMK_HID_INDICATORS` | `y` | なし | Host からの LED 状態受信は Central の仕事 |
| `CONFIG_ZMK_HID_KEYBOARD_EXTENDED_REPORT` | `y` | なし | HID レポート生成は Central のみ |
| `CONFIG_ZMK_POINTING` | `y` | なし | HOG の Mouse レポート（`hog_svc.attrs[13]`）は Left のみ |
| `CONFIG_ZMK_BEHAVIOR_LOCAL_ID_TYPE_CRC16` | `y` | なし | Studio の `behavior_id`（`zmk_behavior_get_local_id()`）の型。Studio は Left 側機能と読める |
| `CONFIG_ZMK_HID_REPORT_TYPE_NKRO` | `y` | `y` | 右手側に必要かは未確認（共通化の名残の可能性：推論） |
| `CONFIG_ZMK_RGB_UNDERGLOW_AUTO_OFF_IDLE` | `y` | **`n`** | 右手は Left からの `UPDATE_LED` で制御される前提と推論 |
| `CONFIG_ZMK_SPLIT` / `ROLE_CENTRAL` / `CONFIG_ZMK_STUDIO` | 記載なし | 記載なし | **未確認**（Kconfig.defconfig・board 側で設定されると推測されるが資料外） |
| NVS/Settings/Flash | 両方 `y` | 両方 `y` | 右手もボンド情報保存に Settings を使う |

**「Central のみ USB/BLE Host/Studio が必要」という前提の検証**

- HID 生成・HOGP・Studio はキーマップを持つ Central の責務であり、Peripheral は位置情報を送るだけ（`service.c`）。この点は資料と整合。
- ただし `adv360_right_defconfig` には `CONFIG_ZMK_USB=y` があり、「USB は Central のみ」という記述とは**資料上矛盾**。右手 USB が給電・ブートローダ用途か、実際に USB HID を出すのかは `Kconfig`/`CMakeLists.txt` 未収録のため**未確認**。
- Studio が Left のみ有効であることも defconfig からは読めず**未確認**。

---

### 2.3 ZMK Studio（RPC）

#### 2.3.1 `studio/core.c` — ロック状態

| シンボル | 解説 |
| :--- | :--- |
| `state` 初期値 | `CONFIG_ZMK_STUDIO_LOCKING` 有効時 `LOCKED`、無効時 `UNLOCKED` |
| `zmk_studio_core_unlock()` | UNLOCKED にしてアイドルタイマを再設定 |
| `core_idle_lock_timeout` | `CONFIG_ZMK_STUDIO_LOCK_IDLE_TIMEOUT_SEC > 0` で一定時間後に自動ロック |
| 変化通知 | `raise_zmk_studio_core_lock_state_changed()` |

アンロック操作の起点（キー behavior 等）は資料外で**未確認**。

#### 2.3.2 `studio/rpc.c` — RPC コア

| シンボル | 解説 |
| :--- | :--- |
| `rpc_main()`（`studio_rpc_thread`、`K_LOWEST_APPLICATION_THREAD_PRIO`） | rx リングバッファから `pb_decode(zmk_studio_Request_msg)` → `handle_request()` → `send_response()` |
| `rpc_read_cb()` | `studio_framing_process_byte()` で SOF/ESC/EOF フレーミングを解く（実装 `msg_framing.c` 未収録） |
| `handle_request()` | ロックタイマ再設定 → `find_subsystem_for_choice()` → サブシステム関数 |
| `zmk_rpc_subsystem_delegate_to_subs()` | `ZMK_STUDIO_RPC_HANDLER_SECURED` のハンドラは UNLOCKED でなければ `UNLOCK_REQUIRED` を返す |
| `refresh_selected_transport()` | `zmk_endpoints_selected().transport`（USB/BLE）に一致する `zmk_rpc_transport` を選ぶ。**Studio の通信路は HID の出力先エンドポイントに追従**する |
| `studio_rpc_listener_cb()` | `zmk_endpoint_changed` でトランスポート再選択、`zmk_studio_rpc_notification` を Response(notification) として送信 |

#### 2.3.3 `studio/gatt_rpc_transport.c` — BLE トランスポート

| シンボル | 解説 |
| :--- | :--- |
| `rpc_interface` サービス | `ZMK_STUDIO_BT_SERVICE_UUID` / `ZMK_STUDIO_BT_RPC_CHRC_UUID`（値は `studio/uuid.h` 未収録で未確認）。Write/Read/Indicate、暗号化必須 |
| `write_rpc_req()` | `handling_rx` が真のときのみ rx リングへ格納し `zmk_rpc_rx_notify()` |
| `rpc_ccc_cfg_changed()` | Indicate 有効化時に `CONFIG_ZMK_STUDIO_TRANSPORT_BLE_PREF_LATENCY` で接続パラメータ更新要求 |
| `notif_rpc_tx_cb()` | tx リングを `notify_size` ごとに `bt_gatt_indicate()`、失敗時 200 ms 間隔で再試行 |
| `gatt_rpc_listener()` | `zmk_ble_active_profile_changed` で notify サイズ更新、`CONFIG_ZMK_STUDIO_LOCK_ON_DISCONNECT` 時は未接続でロック |

#### 2.3.4 `studio/keymap_subsystem.c` — キーマップ操作

| RPC | ハンドラ | 下位 API（`keymap.c` 未収録） | 未保存通知 |
| :--- | :--- | :--- | :--- |
| get_keymap | `get_keymap()` | `zmk_keymap_get_layer_binding_at_idx()` 等 | — |
| set_layer_binding | `set_layer_binding()` | `zmk_behavior_find_behavior_name_from_local_id()` → `zmk_behavior_validate_binding()` → `zmk_keymap_set_layer_binding_at_idx()` | `true` |
| check_unsaved_changes | `check_unsaved_changes()` | `zmk_physical_layouts_check_unsaved_selection()`、`zmk_keymap_check_unsaved_changes()` | — |
| save_changes | `save_changes()` | `zmk_physical_layouts_save_selected()` → `zmk_keymap_save_changes()` | `false` |
| discard_changes | `discard_changes()` | `zmk_physical_layouts_revert_selected()`、`zmk_keymap_discard_changes()` | `false` |
| move/add/remove/restore_layer | 各関数 | `zmk_keymap_move_layer()` 等 | `true` |
| set_layer_props | `set_layer_props()` | `zmk_keymap_set_layer_name()` | `true` |
| set_active_physical_layout | `set_active_physical_layout()` | `zmk_physical_layouts_select()` | `true` |
| 設定リセット | `ZMK_RPC_SUBSYSTEM_SETTINGS_RESET(keymap, keymap_settings_reset)` | `zmk_keymap_reset_settings()` | — |

全ハンドラが `ZMK_STUDIO_RPC_HANDLER_SECURED`（アンロック必須）。

#### 2.3.5 なぜ Studio の変更は NVS にのみ保存され `.keymap` に戻らないのか

| 層 | 実体 | 根拠 / 確度 |
| :--- | :--- | :--- |
| ビルド時 | `.keymap`（Devicetree）→ ビルドで C の定数初期値（キーマップ配列）に展開 | `.keymap` 処理は資料外。**一般的な ZMK 構造としての説明（推論）** |
| ランタイム RAM | `zmk_keymap_set_layer_binding_at_idx()` が RAM 上のバインディングを更新、未保存フラグ | `keymap_subsystem.c` から API 名のみ確認。実装は**未確認** |
| 永続化 | `zmk_keymap_save_changes()` が Settings API（`CONFIG_SETTINGS_NVS=y`）経由で NVS に差分/全体を書き込む | defconfig で NVS バックエンドは確認。キー名・形式は**未確認** |
| 起動時 | Settings ロード（`h_set`）が NVS 値でビルド時初期値を**上書き** | `ble.c` の `profiles_handler` と同型のパターンであることは確認。keymap 側ハンドラは**未確認（推論）** |

理由のまとめ:

1. **物理的に戻せない**: `.keymap` はホスト PC 上のソースで、ファームウェアは Devicetree をコンパイルした結果しか持たない。RPC には `.keymap` テキストを生成・書き戻す経路がない（`keymap_subsystem.c` のハンドラ一覧に該当なし）。
2. **優先関係（推論）**: 起動時に Settings ロードがビルド時初期値を上書きするため、**NVS に Studio 変更が残っている限り、`.keymap` を書き換えて再ビルド・書込みしても Studio 変更が優先されて見える**ことがある。`.keymap` の変更を確実に反映するには NVS の keymap 設定を消去する必要がある（§4.2）。
3. **Split での注意（推論）**: 変更はキーマップを解釈する Central の NVS のみ。右手は `run_behavior` 以外でバインディングを持たないため同期不要（`service.c` `split_svc_run_behavior()` は Central から送られた behavior を実行するだけ）。

---

### 2.4 現行実装・資料間の矛盾と潜在不具合（検討観点 1・2）

| # | 種別 | 根拠（ファイル / シンボル） | 内容 | 失敗時リスク・影響範囲 | 確度 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| F1 | 不具合 | `studio/rpc.c` `send_response()` | `pb_encode` 失敗時に `return -EINVAL;` で `k_mutex_unlock(&rpc_transport_mutex)` を通らない | 以後の `send_response()`・`refresh_selected_transport()` が `K_FOREVER` で停止 → Studio 全停止、エンドポイント変更イベント処理中のスレッドもブロックされうる | 高（コード上明白） |
| F2 | 不具合 | `studio/gatt_rpc_transport.c` `gatt_tx_user_data()` | `memset(&tx_state, sizeof(tx_state), 0)` は引数順が逆で **長さ 0**、初期化されない | `pending_notify` が前メッセージから持ち越し、送信タイミングのずれ。致命度は低 | 高 |
| F3 | 潜在不具合 | `split/bluetooth/service.c` `send_sensor_state_callback()` | `split_svc.attrs[8]` 直書き。ReFil 版は Sensor の前に `UPDATE_LED`・`UPDATE_BL`（各 2 属性）を追加しているため、検算上 `attrs[8]` は **UPDATE_BL の宣言**になり Sensor を指さない | `ZMK_KEYMAP_HAS_SENSORS` 有効時にセンサー（エンコーダ等）通知が届かない/誤属性通知 | 中（属性計数は推論、センサー有無は未確認） |
| F4 | 潜在不具合 | `service.c` `split_svc_run_behavior()` / `split_svc_update_led()` / `split_svc_update_bl()` | `memcpy(payload + offset, ...)` は構造体ポインタ演算で `offset * sizeof(struct)` ずれる。LED/BL は `end_addr` の上限チェックなし | offset≠0（Long Write）や不正長で RAM 破壊。Write w/o Resp 通常時は offset=0 で顕在化しにくい | 中 |
| F5 | 設計脆弱 | `hog.c` `attrs[5]/[9]/[13]`、`central_bas_proxy.c` `PERIPH_BATT_LEVEL_ATTR_COUNT` | 属性インデックス直書き | Kconfig 追加で属性順が変わると誤通知 | 中 |
| F6 | 仕様確認 | `ble.c` `update_advertising()` | Host 向け Directed Advertising は無効化（コメントアウト）。教材要件の「Directed Advertising」は Left→Host では未使用、Right→Left のみ | 学習者の誤解 | 高 |
| F7 | 資料矛盾 | `adv360_right_defconfig` `CONFIG_ZMK_USB=y` | 「Central のみ USB」という前提と矛盾 | 右手 USB 接続時の挙動が不明 | 高（記載事実）／挙動は未確認 |
| F8 | 潜在不具合 | `peripheral.c` `connected()` | `err` が `BT_HCI_ERR_ADV_TIMEOUT` 以外の非 0 のとき再広告しない。ロール判定もない | 接続失敗後に右手が広告停止 → 左右が再接続しない可能性 | 中（Zephyr 側の自動再開有無は未確認） |
| F9 | 性能/順序 | `hog.c` / `service.c` / `central.c` 各 msgq | 満杯時「最古を捨てる」(`-EAGAIN` 分岐) や `K_NO_WAIT` 投入失敗の黙殺 | 押下/解放の欠落 → キー押しっぱなし・取りこぼし | 中 |
| F10 | 誤ログ | `hog.c` `zmk_hog_send_mouse_report()`、`central.c` の split_run/LED/BL | ログ文言が "Consumer message queue full" のコピペ | 調査時の誤認 | 高（軽微） |
| F11 | 要確認 | `gatt_rpc_transport.c` `get_notify_size_for_conn()` | `le.data_len->tx_max_len`（LL ペイロード長）を Indicate 長に使用。ATT MTU−3 ではない | MTU より長い Indicate で失敗 → 最大 6 回リトライ（計 ~1 s `k_sleep`、システムワークキュー占有） | 低〜中（Zephyr 仕様依存で未確認） |
| F12 | 要確認 | `central.c` LED/BL | `peripherals[0]` 固定 | Peripheral 1 台前提。Adv360 では問題なし | 高 |
| F13 | 要確認 | `central.c` `split_central_chrc_discovery_func()` | 完了条件が `update_led_handle`・`update_bl_handle` を無条件要求 | 右手で RGB/BL 無効化すると発見が終了しない。現 defconfig は両方有効で問題なし | 高 |

### 2.5 代替案と採否（検討観点 3・4）

| 論点 | 案 | 採否 | 根拠 |
| :--- | :--- | :--- | :--- |
| F1 | A: `goto exit` に統一しロック解除 / B: 現状維持 | **A 推奨** | 1 行で回避可能、デッドロック影響が大 |
| F2 | A: `memset(&tx_state, 0, sizeof(tx_state))` | **A 推奨** | 自明な引数誤り |
| F3, F5 | A: 属性を名前で検索（`bt_gatt_find_by_uuid()` 等）/ B: インデックスを Kconfig に応じて計算 / C: 現状維持 | **A 推奨**（B は次善） | 属性追加に頑健。`zmk_split_bt_report_input()` が既に UUID 走査方式を採用しており前例あり |
| F4 | A: `(uint8_t *)payload + offset` ＋上限チェック追加 | **A 推奨** | `split_svc_update_indicators()` が既に `(uint8_t *)` キャストと境界チェックを持ち整合 |
| Host Directed Adv | A: 有効化 / B: 無効のまま | **B（現状）維持** | ソースコメントのとおりプライバシー（RPA）Host で問題あり。有効化は実機検証が前提 |
| Studio 変更の管理 | A: Studio 変更を `.keymap` に手動反映し NVS をリセット / B: Studio のみで運用 / C: 併用 | **A 推奨** | `.keymap` を正とし再現性を確保。B はフラッシュ消去で変更喪失 |

### 2.6 推奨設計（まとめ）

1. F1・F2・F4 は機能影響がある割に修正範囲が小さいため優先修正候補（本教材ではコード変更は行わない）。
2. GATT 属性参照はインデックス直書きを避け、UUID 検索に統一する（F3・F5）。
3. 運用上は **`.keymap` を正（Single Source of Truth）** とし、Studio は試行用とする。試行結果を `.keymap` へ反映したら Studio の「設定リセット」（`keymap_settings_reset`）で NVS を消去する。

---

## 3. 左右役割・GATT サービス比較表

| 項目 | Left（Central） | Right（Peripheral） | 根拠 |
| :--- | :--- | :--- | :--- |
| Split ロール | Central（Host に対しては BLE Peripheral） | Peripheral | `ble.h` `ZMK_BLE_IS_CENTRAL`、`central.c` / `peripheral.c` |
| 主要ソース | `ble.c`、`hog.c`、`split/bluetooth/central.c`、`central_bas_proxy.c`、`studio/*` | `split/bluetooth/peripheral.c`、`service.c`、`split_listener.c` | ファイル構成（リンク条件は未確認） |
| 提供 GATT サービス | HIDS（`hog_svc`）、BAS aux（`bas_aux`、条件未確認）、Studio RPC（`rpc_interface`、条件未確認） | Split Service（`split_svc`）、BAS（実装未収録） | 各 `BT_GATT_SERVICE_DEFINE` |
| GATT クライアント動作 | Split Service を発見・購読、Write | なし | `split_central_chrc_discovery_func()` |
| 広告 | Host 向け Undirected（名前・HID/BAS UUID） | Left 向け：ボンド済み Directed、未ボンド Undirected（Split UUID128） | `update_advertising()` / `start_advertising()` |
| スキャン | する（Passive） | しない | `start_scanning()` |
| Host 経路 | USB / BLE HOGP | なし（USB=y の意味は未確認） | defconfig、`hog.c` |
| 左右通信 R→L | Position State / Sensor / Battery / Input を Notify 受信 | 送信 | `split_central_notify_func()` / `send_position_state_callback()` |
| 左右通信 L→R | Run Behavior / HID Indicators / Physical Layout / LED / BL を Write | 受信・実行 | `zmk_split_bt_invoke_behavior()` 等 / `split_svc_*()` |
| NVS 保存（確認済み） | `ble/profiles/<i>`、`ble/active_profile`、`ble/peripheral_addresses/<i>`、Zephyr BT ボンド情報 | Zephyr BT ボンド情報（Left のアドレス） | `ble.c` `settings_save_one()`、`peripheral.c` `bt_foreach_bond()` |
| NVS 保存（未確認） | Studio キーマップ・レイヤ名・物理レイアウト選択、RGB/BL 状態等 | 物理レイアウト選択（`zmk_physical_layouts_select()` が保存するか未確認） | `keymap.c` 等未収録 |
| Settings ハンドラ | `"ble"`（`profiles_handler`）、`"ble_central"`（空、commit 用） | `"ble_peripheral"`（空、commit 用） | 各 `settings_handler` |
| 専用ワークキュー | `hog_work_q`、`split_central_split_run_q`、`split_central_split_led_q`、`split_central_split_bl_q`、`studio_rpc_thread` | `service_work_q` | 各 `k_work_queue_start` / `K_THREAD_DEFINE` |

---

## 4. ハンズオン演習

> ビルドコマンドは Adv360-Pro-ZMK 系リポジトリの実際のビルド方式（Docker/Makefile/GitHub Actions/west）が資料外のため**未確認**です。以下は west 直叩きの一般形で、実リポジトリの手順に読み替えてください。

### 4.1 演習 A: left/right の `.config` 差分追跡

```bash
# 例: ZMK app ディレクトリで（パス・ボード名・shield 指定は実リポジトリに合わせる）
west build -p -d build/left  -b adv360_left  -- -DZMK_CONFIG=/path/to/Adv360-Pro-ZMK-Japanese/config
west build -p -d build/right -b adv360_right -- -DZMK_CONFIG=/path/to/Adv360-Pro-ZMK-Japanese/config

# 実効 Kconfig の差分（コメント行除外）
diff <(grep -v '^#' build/left/zephyr/.config  | sort) \
     <(grep -v '^#' build/right/zephyr/.config | sort) > left_right_config.diff

# 本モジュールの確認対象だけ抽出
grep -E 'CONFIG_(ZMK_SPLIT|ZMK_SPLIT_ROLE_CENTRAL|ZMK_STUDIO|BT_MAX_PAIRED|ZMK_SPLIT_BLE_CENTRAL_PERIPHERALS|ZMK_SPLIT_BLE_CENTRAL_BATTERY|BT_BAS|ZMK_USB|ZMK_BLE_CLEAR_BONDS_ON_START|ZMK_INPUT_SPLIT|ZMK_SPLIT_PERIPHERAL_HID_INDICATORS|ZMK_SETTINGS_SAVE_DEBOUNCE)=' \
  build/left/zephyr/.config build/right/zephyr/.config
```

| 確認項目 | 何が確定するか |
| :--- | :--- |
| `CONFIG_BT_MAX_PAIRED` と `CONFIG_ZMK_SPLIT_BLE_CENTRAL_PERIPHERALS` | `ZMK_BLE_PROFILE_COUNT`（BT0〜BT4 の 5 個か） |
| `CONFIG_ZMK_STUDIO` が left のみ y か | Studio が Central 専用か（§2.2.5 の未確認事項） |
| right の `CONFIG_ZMK_USB` と USB HID 関連 | F7 の実態 |
| `CONFIG_ZMK_SPLIT_BLE_CENTRAL_BATTERY_LEVEL_*` | `central_bas_proxy.c` の有効化有無 |

リンクされたファイルの確認:

```bash
ninja -C build/left  -t targets all | grep -E 'split/bluetooth|studio|hog|ble\.c'
ninja -C build/right -t targets all | grep -E 'split/bluetooth|studio|hog|ble\.c'
```

### 4.2 演習 B: Studio 変更の NVS リセット手段

| 手段 | 根拠 | 消える範囲 | 備考 |
| :--- | :--- | :--- | :--- |
| Studio の設定リセット（Restore Stock Settings 等の UI 名は未確認） | `keymap_subsystem.c` `ZMK_RPC_SUBSYSTEM_SETTINGS_RESET(keymap, keymap_settings_reset)` → `zmk_keymap_reset_settings()` | keymap サブシステムの設定（詳細は未確認） | BLE ボンドは残る見込み（推論） |
| Studio で `discard_changes` | `discard_changes()` | **未保存**の変更のみ | 保存済み NVS は消えない |
| settings_reset ファームウェアの書込み | 資料外（Adv360 リポジトリの提供有無は未確認） | Settings 全体（ボンド含む想定） | 左右両方に実施し再ペアリングが必要になる想定 |
| `CONFIG_ZMK_BLE_CLEAR_BONDS_ON_START=y` ビルド | `ble.c` `zmk_ble_complete_startup()`、`peripheral.c` `zmk_peripheral_ble_complete_startup()` | BLE ボンド・`ble/profiles/*`・`ble/peripheral_addresses/*` のみ | **キーマップは消えない**。消去後は通常 FW に戻す |

手順例（推奨運用）:

1. Studio で変更 → 実機で試す。
2. 確定した内容を `.keymap` に手で反映してコミット。
3. Studio の設定リセットで keymap 設定を消去。
4. `.keymap` 版 FW を Left に書込み、Studio の `get_keymap` 表示と `.keymap` が一致することを確認。

### 4.3 演習 C: 右手キー押下のログ／シンボル追跡

ログ有効化（`*.conf` 追加例。USB ログは Left のみ確認しやすい）:

```ini
CONFIG_ZMK_USB_LOGGING=y
CONFIG_ZMK_LOG_LEVEL_DBG=y
```

（Kconfig 名の実在はバージョン依存で**未確認**。`.config` で確認すること）

期待ログ（資料内の `LOG_DBG` 文字列）:

| 順 | 側 | 期待ログ | 出力元 |
| :--- | :--- | :--- | :--- |
| 1 | Left | `[NOTIFICATION] data %p length %u` | `split_central_notify_func()` |
| 2 | Left | `data: %d`（16 回） | 同上 |
| 3 | Left | `Trigger key position state change for %d` | `peripheral_event_work_callback()` |
| 4 | Left | （キーマップ・HID 側ログは未収録） | — |
| 5 | Left（BLE 接続時） | 失敗時のみ `Error notifying %d` | `send_keyboard_report_callback()` |
| 参考 | Right | 失敗時 `Error notifying %d` | `send_position_state_callback()` |

シンボル追跡:

```bash
NM=arm-zephyr-eabi-nm   # ツールチェーン名は環境依存（未確認）
$NM -S build/right/zephyr/zephyr.elf | grep -E 'split_listener|zmk_split_bt_position_(pressed|released)|send_position_state|split_svc|position_state_msgq|service_work_q'
$NM -S build/left/zephyr/zephyr.elf  | grep -E 'split_central_notify_func|peripheral_event_(msgq|work)|hog_svc|zmk_hog_send_keyboard_report|bas_aux|rpc_interface|studio_rpc_thread'
# 右手に central/studio シンボルが「無い」ことの確認
$NM build/right/zephyr/zephyr.elf | grep -cE 'split_central_|rpc_interface|hog_svc'
```

発展課題:

1. 右手キーを押したまま右手の電源を切り、`release_peripheral_slot()` による release イベントでキーが離されることを確認する。
2. `split_svc` の属性を `bt_gatt_foreach_attr` 等で列挙するデバッグコードを書く想定で、F3 の `attrs[8]` が何を指すか机上で検算する（実機確認は任意）。

---

## 5. 理解度チェック（4 問）

**Q1.** Left の `update_advertising()` は Host に対して Directed Advertising を行いますか。右手はどうですか。

<details>
<summary>模範解答</summary>

Left は行いません。`ble.c` `update_advertising()` で `desired_adv = ZMK_ADV_DIR;` がコメントアウトされ、未接続時も `ZMK_ADV_CONN`（Undirected）になります（プライバシー Host 向けの問題がコメントで言及）。右手は `peripheral.c` `start_advertising()` で、ボンド済みなら `BT_LE_ADV_CONN_DIR`、タイムアウト（`BT_HCI_ERR_ADV_TIMEOUT`）後は `BT_LE_ADV_CONN_DIR_LOW_DUTY` の Directed を使います。
</details>

**Q2.** 右手で position 37 を押したとき、Left で `zmk_position_state_changed` が発行されるまでの処理を順に説明してください。

<details>
<summary>模範解答</summary>

右手: `split_listener()` → `zmk_split_bt_position_pressed(37)` → `position_state[4]` の bit5 をセット → `send_position_state()` が 16 byte を `position_state_msgq` へ → `service_work_q` 上の `send_position_state_callback()` → `bt_gatt_notify(NULL, &split_svc.attrs[1], ...)`。
左手: `split_central_notify_func()` が前回値との XOR で `changed_positions[4]` bit5 を検出 → `{.source = スロット番号, .position = 4*8+5 = 37, .state = true}` を `peripheral_event_msgq` へ → `peripheral_event_work_callback()` が `raise_zmk_position_state_changed()`。
</details>

**Q3.** 右手との BLE 接続がキー押下中に切れた場合、押しっぱなしにならないのはなぜですか。

<details>
<summary>模範解答</summary>

`central.c` `split_central_disconnected()` → `release_peripheral_slot_for_conn()` → `release_peripheral_slot()` が、`slot->position_state` に立っている全ビットについて `state = false` の `zmk_position_state_changed` を生成して再発行するためです。その後ビットマップとハンドルをクリアし `start_scanning()` で再接続を試みます。ただしキュー満杯時は `k_msgq_put(..., K_NO_WAIT)` が失敗しうる点に注意（F9）。
</details>

**Q4.** Studio でキーを変更・保存後、`.keymap` を編集して再ビルド・書込みしても Studio 側の変更が残って見えるのはなぜですか。どう解消しますか。

<details>
<summary>模範解答</summary>

Studio の `save_changes()` は `zmk_keymap_save_changes()` で Settings（`CONFIG_SETTINGS_NVS=y` の NVS）に保存し、`.keymap`（ホスト上のソース）へ書き戻す RPC は存在しません。起動時は Settings ロードがビルド時の初期キーマップを上書きするため（keymap.c 未収録のため推論）、NVS に残る Studio 変更が優先されます。解消には Studio の設定リセット（`keymap_settings_reset` → `zmk_keymap_reset_settings()`）や Settings 全消去を行い、`.keymap` 版を正とします。
</details>

---

## 6. 次モジュール（ReFil フォーク固有差分）への橋渡し

本モジュールで見えた「ReFil / Adv360 系の追加と推測される要素」を次モジュールの調査起点とします（上流 ZMK との差分確認は資料外のため**未確認**）。

| 次モジュールで検証する項目 | 本モジュールでの手掛かり |
| :--- | :--- |
| LED/バックライト同期キャラクタリスティック | `uuid.h` `...0007`/`...0008`、`service.c` `split_svc_update_led()`/`split_svc_update_bl()`、`central.c` `zmk_split_bt_update_led()`/`zmk_split_bt_update_bl()`、`struct zmk_split_update_led_data`（`layer`/`indicators`/`effect`/`on`） |
| 追加に伴う副作用 | F3（Sensor 属性インデックス）、F13（発見完了条件）、F12（`peripherals[0]` 固定） |
| `zmk_periph_led` と `zmk_rgb_underglow_set_periph()` | `rgb_underglow.c` 未収録 → 次モジュールで読む |
| defconfig の Kinesis 固有値 | `CONFIG_USB_DEVICE_VID=0x29EA` / `PID=0x0362`、`CONFIG_BT_CTLR_TX_PWR_PLUS_8=y`、`ZMK_RGB_UNDERGLOW_AUTO_OFF_IDLE` の左右差 |
| 上流との差分取得 | `git diff <upstream-tag>..HEAD -- app/src/split app/src/studio app/include/zmk/split`（上流タグは未確認） |

---

## 7. 確認すべき未確定事項（一覧）

| # | 未確定事項 | 確認方法 |
| :--- | :--- | :--- |
| U1 | `CONFIG_BT_MAX_PAIRED`・`CONFIG_ZMK_SPLIT_BLE_CENTRAL_PERIPHERALS`（BT0〜BT4 か） | 演習 A の `.config` |
| U2 | `CONFIG_ZMK_STUDIO` / `CONFIG_ZMK_STUDIO_LOCKING` の左右値 | 演習 A |
| U3 | 右手 `CONFIG_ZMK_USB=y` の実際の用途 | `.config`、`CMakeLists.txt`、実機で右手単独 USB 接続 |
| U4 | `central_bas_proxy.c` のビルド条件と `CONFIG_BT_BAS=n` の関係 | `CMakeLists.txt`、nm で `bas_aux` |
| U5 | `ZMK_KEYMAP_HAS_SENSORS` の実効値（F3 の顕在化有無） | `.keymap`/dts のセンサー定義 |
| U6 | keymap の Settings キー名・保存形式・ロード優先順位 | `app/src/keymap.c` |
| U7 | Studio BLE/USB の UUID とフレーミング仕様 | `studio/uuid.h`、`msg_framing.c` |
| U8 | 原ファイルの行番号 | 実リポジトリで `grep -n` |
| U9 | Zephyr の `bt_gatt_notify` に特性宣言属性を渡した場合の挙動、`tx_max_len` と MTU の関係（F11） | 使用 Zephyr バージョンのソース |
| U10 | settings_reset ファームウェアの提供有無 | Adv360-Pro-ZMK-Japanese リポジトリ |
