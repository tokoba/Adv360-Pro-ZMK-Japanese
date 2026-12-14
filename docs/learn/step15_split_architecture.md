# Step 15: 左右スプリット通信と Kinesis の拡張

> 前提: [Step 11](./step11_zmk_input_pipeline.md)（position イベント）/ [Step 14](./step14_ble_wireless.md)（BLE・GATT の基礎）
> 所要時間目安: 4〜5 時間
> 難易度: ★★★★☆

## 学習目標

- Adv360 Pro の左右が「左 = central、右 = peripheral」という BLE 接続で結ばれていることを、Kconfig とソースから説明できる
- ZMK の split GATT サービスの UUID 体系と各 Characteristic（position state / run behavior / physical layout など）の役割を説明できる
- 右手でキーを押してから左手の keymap が処理するまでの流れを、シーケンス図で描ける
- 左右の発見（スキャン/アドバタイズ）、ボンディング、アドレス固定（ピン留め）の仕組みを説明できる
- Kinesis フォークが追加した「RGB / バックライト状態の central → peripheral 送信」（UUID 7, 8）の実装と、関連するロックアップ修正を読める
- 右手だけ `CONFIG_ZMK_RGB_UNDERGLOW_AUTO_OFF_IDLE=n` である理由を、実装から説明できる

---

## 1. スプリットキーボードの基本概念

### 1.1 なぜ「central / peripheral」に分けるのか

左右どちらにも nRF52840 が載っていますが、**PC から見えるキーボードは 1 台**でなければなりません。ZMK は次のように役割を分けます。

| 役割 | 担当 | やること |
|---|---|---|
| **central** | 左手（`adv360_left`） | keymap と behavior を実行し、HID レポートを作って PC に送る。右手に接続しに行く（BLE Central ロール） |
| **peripheral** | 右手（`adv360_right`） | 自分のキーマトリクスをスキャンし、「どのキー位置が押されたか」だけを左手へ送る。keymap は持たない（実行しない） |

この「キー位置だけを送る」設計により、keymap を変えても**左手だけ書き換えれば済む**場面が多くなります。ただし、右手のボード設定や LED 動作に関わる変更は右手の書き換えも必要です。

### 1.2 本リポジトリでの役割決定

出典: [`config/boards/arm/adv360/Kconfig.defconfig`](../../config/boards/arm/adv360/Kconfig.defconfig)

```kconfig
if BOARD_ADV360_LEFT

config ZMK_KEYBOARD_NAME
    default "Adv360 Pro"

config ZMK_SPLIT_ROLE_CENTRAL
    default y

endif # BOARD_ADV360_LEFT

if BOARD_ADV360_RIGHT

config ZMK_KEYBOARD_NAME
    default "Adv360 Pro rt"

endif # BOARD_ADV360_RIGHT

if BOARD_ADV360_LEFT || BOARD_ADV360_RIGHT
...
config ZMK_SPLIT
    default y
...
```

- `ZMK_SPLIT=y` は両方で有効です。`ZMK_SPLIT_ROLE_CENTRAL=y` は**左だけ**なので、右は自動的に peripheral になります。
- ZMK の `app/CMakeLists.txt` では次のようにコンパイルするファイルが分かれます（[Step 14](./step14_ble_wireless.md) 参照）。
  - **central**: `split/bluetooth/central.c` と、`ble.c` / `hog.c` / `behavior_bt.c`
  - **peripheral**: `split/bluetooth/peripheral.c`、`service.c`、`split_listener.c`

### 1.3 Kconfig が自動で設定するもの

出典: [`app/src/split/bluetooth/Kconfig`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/split/bluetooth/Kconfig)、[`Kconfig.defaults`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/split/bluetooth/Kconfig.defaults)

| 対象 | 設定 | 値 | 意味 |
|---|---|---|---|
| central | `BT_MAX_CONN` / `BT_MAX_PAIRED` | 6 / 6 | PC 5 台 + 右手 1 台 |
| central | `ZMK_SPLIT_BLE_CENTRAL_PERIPHERALS` | 1 | 接続する peripheral は右手 1 台 |
| central | `select BT_CENTRAL`, `BT_GATT_CLIENT`, `BT_GATT_AUTO_DISCOVER_CCC`, `BT_SCAN_WITH_IDENTITY` | | スキャンと GATT クライアント機能 |
| peripheral | `BT_MAX_PAIRED` / `BT_MAX_CONN` | 1 / 1 | 左手とだけ接続する |
| peripheral | `BT_GAP_AUTO_UPDATE_CONN_PARAMS` | n | 接続パラメータは central の指定に従う |
| 両方 | `ZMK_SPLIT_BLE` が `select BT_USER_PHY_UPDATE`, `BT_AUTO_PHY_UPDATE` | | PHY 更新の手続きを許可する |
| 左右接続 | `ZMK_SPLIT_BLE_PREF_INT` | 6 | 6 × 1.25 ms = **7.5 ms**（BLE の最短間隔） |
| 左右接続 | `ZMK_SPLIT_BLE_PREF_LATENCY` | 30 | 最大 30 イベントのスキップ |
| 左右接続 | `ZMK_SPLIT_BLE_PREF_TIMEOUT` | 400 | 400 × 10 ms = **4 s** |

左右間は 7.5 ms 間隔で接続し、レイテンシ 30 で省電力を図っています。右手でキーを押したときの遅延は、最悪でも接続間隔の 1 回分（約 7.5 ms）程度です。理論上の目安で、無線の再送があればさらに延びます。

---

## 2. split GATT サービスの UUID 体系

### 2.1 UUID の作り方

出典: [`app/include/zmk/split/bluetooth/uuid.h`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/include/zmk/split/bluetooth/uuid.h)

```c
#define ZMK_BT_SPLIT_UUID(num) BT_UUID_128_ENCODE(num, 0x0096, 0x7107, 0xc967, 0xc5cfb1c2482a)
#define ZMK_SPLIT_BT_SERVICE_UUID ZMK_BT_SPLIT_UUID(0x00000000)
#define ZMK_SPLIT_BT_CHAR_POSITION_STATE_UUID ZMK_BT_SPLIT_UUID(0x00000001)
#define ZMK_SPLIT_BT_CHAR_RUN_BEHAVIOR_UUID ZMK_BT_SPLIT_UUID(0x00000002)
#define ZMK_SPLIT_BT_CHAR_SENSOR_STATE_UUID ZMK_BT_SPLIT_UUID(0x00000003)
#define ZMK_SPLIT_BT_UPDATE_HID_INDICATORS_UUID ZMK_BT_SPLIT_UUID(0x00000004)
#define ZMK_SPLIT_BT_SELECT_PHYS_LAYOUT_UUID ZMK_BT_SPLIT_UUID(0x00000005)
#define ZMK_SPLIT_BT_INPUT_EVENT_UUID ZMK_BT_SPLIT_UUID(0x00000006)
#define ZMK_SPLIT_BT_CHAR_UPDATE_LED_UUID ZMK_BT_SPLIT_UUID(0x00000007)
#define ZMK_SPLIT_BT_CHAR_UPDATE_BL_UUID ZMK_BT_SPLIT_UUID(0x00000008)
```

- 128 bit の独自 UUID `xxxxxxxx-0096-7107-c967-c5cfb1c2482a` の先頭 32 bit を番号として使っています。
- サービス本体は `00000000-0096-7107-c967-c5cfb1c2482a` です。
- **7（UPDATE_LED）と 8（UPDATE_BL）は Kinesis フォークの追加**です（`kinesis_fork_diff.patch` の `uuid.h` 差分）。本家 ZMK は 6（INPUT_EVENT）までです。

### 2.2 Characteristic 一覧

出典: [`app/src/split/bluetooth/service.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/split/bluetooth/service.c) の `BT_GATT_SERVICE_DEFINE(split_svc, ...)`

| # | Characteristic | 方向 | プロパティ | パーミッション | 用途 |
|---|---|---|---|---|---|
| 1 | Position State | 右 → 左 | READ, NOTIFY（+CCC） | READ_ENCRYPT | 押下中キーのビットマップ（16 byte = 128 キー分） |
| 2 | Run Behavior | 左 → 右 | WRITE_WITHOUT_RESP | WRITE_ENCRYPT | 右手で実行すべき behavior（locality が global/source の behavior。例: `&rgb_ug`、`&bootloader`） |
| 7 | **Update LED**（Kinesis） | 左 → 右 | WRITE_WITHOUT_RESP | WRITE_ENCRYPT | レイヤー、HID インジケータ、エフェクト、ON/OFF |
| 8 | **Update BL**（Kinesis） | 左 → 右 | WRITE_WITHOUT_RESP | WRITE_ENCRYPT | バックライト輝度、ON/OFF |
| — | Number of Digitals ディスクリプタ（0x2909） | 右 → 左 | READ | READ | キー数 |
| 3 | Sensor State | 右 → 左 | READ, NOTIFY | READ_ENCRYPT | エンコーダ等（`ZMK_KEYMAP_HAS_SENSORS` 時のみ。Adv360 は無し） |
| 4 | Update HID Indicators | 左 → 右 | WRITE_WITHOUT_RESP | WRITE_ENCRYPT | `CONFIG_ZMK_SPLIT_PERIPHERAL_HID_INDICATORS` 時のみ |
| 5 | Select Physical Layout | 左 ↔ 右 | WRITE, READ | ENCRYPT | ZMK Studio の物理レイアウト切替（[Step 21](./step21_zmk_studio.md)） |

> **観察（属性テーブルの位置ずれ）**: Kinesis の LED/BL 特性は Run Behavior と NUM_OF_DIGITALS ディスクリプタの**間**に挿入されています。GATT ではディスクリプタは直前の特性に属します。このため 0x2909 ディスクリプタは本家と違い Update BL 特性の配下になります。また `service.c` のセンサ通知は `&split_svc.attrs[8]` という**インデックス直書き**です。挿入によって本家とは別の属性を指すことになります。Adv360 Pro にはセンサ（エンコーダ）が無く、`ZMK_KEYMAP_HAS_SENSORS` 部分はビルドされないので、**本ビルドでは実害はない**と考えられます。ただし、フォークにセンサを追加するなら要注意です。

### 2.3 ペイロード構造体

出典: [`app/include/zmk/split/bluetooth/service.h`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/include/zmk/split/bluetooth/service.h)

```c
struct zmk_split_run_behavior_data {
    uint8_t position;
    uint8_t source;
    uint8_t state;
    uint32_t param1;
    uint32_t param2;
} __packed;

struct zmk_split_run_behavior_payload {
    struct zmk_split_run_behavior_data data;
    char behavior_dev[ZMK_SPLIT_RUN_BEHAVIOR_DEV_LEN];
} __packed;

/* 以下 Kinesis 追加 */
#if IS_ENABLED(CONFIG_ZMK_RGB_UNDERGLOW)
struct zmk_split_update_led_data {
    uint8_t layer;
    uint8_t indicators;
    uint8_t effect;
    bool on;
} __packed;
#endif

#if IS_ENABLED(CONFIG_ZMK_BACKLIGHT)
struct zmk_split_update_bl_data {
    uint8_t brightness;
    bool on;
} __packed;
#endif
```

（`ZMK_SPLIT_RUN_BEHAVIOR_DEV_LEN` は 9 です。behavior のデバイス名は 8 文字 + NUL までしか送れません。ZMK が `bootloader: bootload { ... }` のように短いノード名を付けているのはこのためです（`app/dts/behaviors/reset.dtsi`）。）

- LED 用データは 4 byte、BL 用は 2 byte と非常に小さいので、`WRITE_WITHOUT_RESP`（応答なし書き込み）1 回で送れます。
- Run Behavior は behavior のデバイス名（DT ノード名。例: `&bootloader` は `bootload`、`&rgb_ug` は `rgb_ug`）を文字列で送ります。右手は名前で behavior を探して実行します。

---

## 3. 接続確立の仕組み

### 3.1 右手（peripheral）のアドバタイズ

出典: [`app/src/split/bluetooth/peripheral.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/split/bluetooth/peripheral.c)

```c
static const struct bt_data zmk_ble_ad[] = {
    BT_DATA_BYTES(BT_DATA_FLAGS, (BT_LE_AD_GENERAL | BT_LE_AD_NO_BREDR)),
    BT_DATA_BYTES(BT_DATA_UUID16_SOME, 0x0f, 0x18 /* Battery Service */
                  ),
    BT_DATA_BYTES(BT_DATA_UUID128_ALL, ZMK_SPLIT_BT_SERVICE_UUID)};

static int start_advertising(bool low_duty) {
    bt_addr_le_t central_addr = bt_addr_le_none;

    bt_foreach_bond(BT_ID_DEFAULT, each_bond, &central_addr);

    if (bt_addr_le_cmp(&central_addr, BT_ADDR_LE_NONE) != 0) {
        is_bonded = true;
        struct bt_le_adv_param adv_param = low_duty ? *BT_LE_ADV_CONN_DIR_LOW_DUTY(&central_addr)
                                                    : *BT_LE_ADV_CONN_DIR(&central_addr);
        return bt_le_adv_start(&adv_param, NULL, 0, NULL, 0);
    } else {
        is_bonded = false;
        return bt_le_adv_start(BT_LE_ADV_CONN, zmk_ble_ad, ARRAY_SIZE(zmk_ble_ad), NULL, 0);
    }
};
```

| 行 | 解説 |
|---|---|
| `bt_foreach_bond(...)` | Zephyr Host のボンド一覧（NVS の `bt/keys/...` から読み込み済み）を走査する。右手は `BT_MAX_PAIRED=1` なので、ボンドは最大 1 件 |
| ボンドあり → `BT_LE_ADV_CONN_DIR` | **Directed Advertising**（左手のアドレス宛）。高速な directed 広告は約 1.28 秒でタイムアウトする（BLE 仕様） |
| `connected()` で `BT_HCI_ERR_ADV_TIMEOUT` | タイムアウトしたら `low_duty_advertising = true` にして `BT_LE_ADV_CONN_DIR_LOW_DUTY` に切り替える |
| ボンドなし → `BT_LE_ADV_CONN` + `zmk_ble_ad` | 通常のアドバタイズ。**split サービスの 128 bit UUID** を載せて、左手に見つけてもらう |

`is_bonded` と `is_connected` は右手の LED 表示に使われます（後述の Kinesis エフェクト）。

### 3.2 左手（central）のスキャンと接続

出典: [`app/src/split/bluetooth/central.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/split/bluetooth/central.c)

```c
static void split_central_device_found(const bt_addr_le_t *addr, int8_t rssi, uint8_t type,
                                       struct net_buf_simple *ad) {
    ...
    /* We're only interested in connectable events */
    if (type == BT_GAP_ADV_TYPE_ADV_IND) {
        bt_data_parse(ad, split_central_eir_parse, (void *)addr);
    } else if (type == BT_GAP_ADV_TYPE_ADV_DIRECT_IND) {
        split_central_eir_found(addr);
    }
}

static bool split_central_eir_found(const bt_addr_le_t *addr) {
    // Reserve peripheral slot. Once the central has bonded to its peripherals,
    // the peripheral MAC addresses will be validated internally and the slot
    // reservation will fail if there is a mismatch.
    int slot_idx = reserve_peripheral_slot(addr);
    ...
    int err = stop_scanning();
    ...
    struct bt_le_conn_param *param =
        BT_LE_CONN_PARAM(CONFIG_ZMK_SPLIT_BLE_PREF_INT, CONFIG_ZMK_SPLIT_BLE_PREF_INT,
                         CONFIG_ZMK_SPLIT_BLE_PREF_LATENCY, CONFIG_ZMK_SPLIT_BLE_PREF_TIMEOUT);
    err = bt_conn_le_create(addr, BT_CONN_LE_CREATE_CONN, param, &slot->conn);
    ...
}
```

1. `start_scanning()` は `bt_le_scan_start(BT_LE_SCAN_PASSIVE, ...)` で**パッシブスキャン**を始めます（スキャン要求は送らない）。
2. 受信した広告が `ADV_IND` なら、AD を解析し、split サービスの UUID を持っていれば `split_central_eir_found()` を呼びます。`ADV_DIRECT_IND`（自分宛の directed 広告）なら、即座に呼びます。
3. `reserve_peripheral_slot()` は、内部で `zmk_ble_put_peripheral_addr()`（`ble.c`）を呼びます。
   - **初回**は相手アドレスを `ble/peripheral_addresses/0` として保存します（ピン留め）。
   - **2 回目以降**は、保存済みアドレスと一致しない相手を拒否します。
   - これにより、別の Adv360 の右手に勝手につながることを防ぎます。
4. スキャンを止め、`bt_conn_le_create()` で接続要求を出します。接続パラメータは 7.5 ms / 30 / 4 s です。

### 3.3 サービス探索と購読

接続すると `split_central_connected()` → `split_central_process_connection()` で GATT の探索が始まります。

```mermaid
sequenceDiagram
    participant L as 左手 central.c
    participant R as 右手 service.c / peripheral.c
    R->>L: ADV_IND (UUID128 = split service) または ADV_DIRECT_IND
    L->>L: reserve_peripheral_slot() → アドレス照合/保存
    L->>R: CONNECT_IND (interval 7.5ms, latency 30, timeout 4s)
    Note over L: split_central_connected()<br/>confirm_peripheral_slot_conn()
    L->>R: Discover Primary Service (UUID 0000…0000)
    R-->>L: split_svc ハンドル範囲
    L->>R: Discover Characteristics
    R-->>L: Position State / Run Behavior / LED / BL / Phys Layout ...
    L->>R: CCC 書き込み (Position State に Notify 購読)
    R-->>L: ATT Error: Insufficient Encryption (初回)
    Note over L,R: BT_ATT_RETRY_ON_SEC_ERR により<br/>Host が自動でペアリング/暗号化 → 再試行
    L->>R: CCC 書き込み (再試行)
    Note over L: 全ハンドル取得で探索停止<br/>(update_bl/led, run_behavior, subscribe, phys_layout)
    Note over L: rgb_underglow: 2500ms 後に LED 状態送信
```

探索の終了条件は `split_central_chrc_discovery_func()` の末尾にあります。

```c
    bool subscribed =
        (slot->update_bl_handle && slot->update_led_handle && slot->run_behavior_handle &&
         slot->subscribe_params.value_handle && slot->selected_physical_layout_handle);
    ...
    return subscribed ? BT_GATT_ITER_STOP : BT_GATT_ITER_CONTINUE;
```

Kinesis 版では **LED と BL のハンドル**も揃わないと探索が終わりません。右手のファームウェアが古く、7/8 の特性を持っていない場合を考えます。このとき `update_led_handle` が 0 のままになり、`subscribed` が真になりません。結果として探索は属性テーブルの最後まで走ってから終わります。この場合でも、LED 送信側には後述のガード（ハンドル 0 なら送らない）があります。

### 3.4 セキュリティ（暗号化）はどこで要求されるか

`central.c` には `bt_conn_set_security()` の明示呼び出しはありません。暗号化は Zephyr Host の 2 つの仕組みで行われます。

- **`BT_ATT_RETRY_ON_SEC_ERR`**（Zephyr `subsys/bluetooth/host/Kconfig.gatt`、既定 y）
  - ATT 要求がセキュリティ不足で失敗すると、Host が自動でセキュリティを上げて再試行します。
  - 初回接続時は、central が CCC 書き込みなどで `READ_ENCRYPT`/`WRITE_ENCRYPT` の属性に触れたとき、ペアリングが走ります。
- **`BT_GATT_AUTO_SEC_REQ`**
  - ZMK の `app/Kconfig` で `default (ZMK_SPLIT_BLE && !ZMK_SPLIT_ROLE_CENTRAL)` になっています。**右手では有効**、左手では無効です。
  - 右手は再接続時、暗号化が必要な通知対象（購読済み CCC）があれば、Security Request を自分から送ります。
  - 左手は PC に対して peripheral のとき、この自動要求をしません。代わりに `hog.c` が `-EPERM` を受けて `bt_conn_set_security()` を呼びます（[Step 14](./step14_ble_wireless.md)）。

---

## 4. キーイベントの流れ（右手 → 左手）

### 4.1 右手側: ビットマップを通知

出典: `service.c`

```c
int zmk_split_bt_position_pressed(uint8_t position) {
    WRITE_BIT(position_state[position / 8], position % 8, true);
    return send_position_state();
}

void send_position_state_callback(struct k_work *work) {
    uint8_t state[POS_STATE_LEN];

    while (k_msgq_get(&position_state_msgq, &state, K_NO_WAIT) == 0) {
        int err = bt_gatt_notify(NULL, &split_svc.attrs[1], &state, sizeof(state));
        ...
    }
};
```

- 右手の `split_listener.c` が、ローカルの `zmk_position_state_changed` イベントを受けて `zmk_split_bt_position_pressed/released()` を呼びます。
- **差分ではなく、押下状態の全ビットマップ（16 byte）** をスナップショットとして送ります。パケットが 1 つ失われても、次の通知で状態が正しく戻ります。
- `bt_gatt_notify(NULL, ...)` の第 1 引数 `NULL` は「購読している全接続へ」の意味です。
- キュー（`CONFIG_ZMK_SPLIT_BLE_PERIPHERAL_POSITION_QUEUE_SIZE`）が満杯なら、最古を捨てます。

### 4.2 左手側: XOR で変化を検出

出典: `central.c` の `split_central_notify_func()`

```c
    for (int i = 0; i < POSITION_STATE_DATA_LEN; i++) {
        slot->changed_positions[i] = ((uint8_t *)data)[i] ^ slot->position_state[i];
        slot->position_state[i] = ((uint8_t *)data)[i];
    }

    for (int i = 0; i < POSITION_STATE_DATA_LEN; i++) {
        for (int j = 0; j < 8; j++) {
            if (slot->changed_positions[i] & BIT(j)) {
                uint32_t position = (i * 8) + j;
                bool pressed = slot->position_state[i] & BIT(j);
                struct zmk_position_state_changed ev = {.source =
                                                            peripheral_slot_index_for_conn(conn),
                                                        .position = position,
                                                        .state = pressed,
                                                        .timestamp = k_uptime_get()};

                k_msgq_put(&peripheral_event_msgq, &ev, K_NO_WAIT);
                k_work_submit(&peripheral_event_work);
            }
        }
    }
```

| 行 | 解説 |
|---|---|
| `data[i] ^ position_state[i]` | 前回と今回の XOR で、**変化したビットだけ** 1 になる |
| `position = i * 8 + j` | ビット位置がキー位置番号。右手の matrix_transform は `col-offset = 10` なので、右手のキーは keymap 上の右側の位置番号になる（[Step 06](./step06_zephyr_devicetree.md)） |
| `.source = slot index` | どの peripheral から来たか（0）。behavior の locality 判定（右手で実行するか）に使う |
| `.timestamp = k_uptime_get()` | **左手で受信した時刻**。右手で押した時刻ではない（hold-tap の時間判定に影響しうる） |
| `k_msgq_put` → `k_work_submit` | BT の受信コンテキストからシステムワークキューへ移し、そこでイベントを発行する |

切断時（`split_central_disconnected()` → `release_peripheral_slot()`）は、押されたままのキーに対して**リリースイベントを発行**します。これで「右手が切れたらキーが押しっぱなし」を防ぎます。

### 4.3 左 → 右: behavior の実行依頼

`&bootloader` や `&rgb_ug` のように「押したキーが属する側（source）」や「全デバイス（global）」で実行する behavior があります。これらは、左手が Run Behavior 特性に `zmk_split_run_behavior_payload` を書き込んで右手に実行させます。キューとワークキューは `split_central_split_run_q` です。

本リポジトリでは、Mod レイヤーの右側の `&bootloader`（[`config/adv360.keymap`](../../config/adv360.keymap) 70 行目付近）がこの仕組みで右手を UF2 ブートローダに入れます（[Step 19](./step19_bootloader_flashing.md)）。

---

## 5. Kinesis 拡張: RGB / バックライト状態の同期

### 5.1 なぜ必要か

本家 ZMK では、`&rgb_ug` は locality が global の behavior として左右それぞれで実行されます。しかし Kinesis のインジケータ表示は次の状態を必要とします。

- **レイヤー状態**: keymap を持つのは左手だけ
- **HID インジケータ**（Caps/Num/Scroll Lock）: PC から受け取るのは左手だけ

右手は単独ではこれらを知りえません。そこで Kinesis は、左手からこれらを**状態として送る**特性を追加しました。関連コミットは "Send RGB state over to the peripheral"（548af64d）、"Add on state to rgb transmission"（178f2b27）などです。

### 5.2 左手（送信側）

出典: [`app/src/rgb_underglow.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/rgb_underglow.c) の `zmk_rgb_underglow_effect_kinesis()`

```c
static void zmk_rgb_underglow_effect_kinesis() {
#if ZMK_BLE_IS_CENTRAL
    // update state and propagate to peripheral if necessary
    old_led_data.layer = led_data.layer;
    old_led_data.indicators = led_data.indicators;
    led_data.indicators = zmk_hid_indicators_get_current_profile();
    led_data.layer = zmk_keymap_highest_layer_active();

    if (old_led_data.layer != led_data.layer || old_led_data.indicators != led_data.indicators) {
        zmk_rgb_underglow_central_send();
    }
#endif
```

- エフェクトの tick（`zmk_rgb_underglow_tick`、定期タイマ）のたびに、最上位のアクティブレイヤーと HID インジケータを取得します。**変化があったときだけ**送信します。
- `zmk_rgb_underglow_on()` / `off()` / エフェクト切替（`select_effect`）でも `zmk_rgb_underglow_central_send()` が呼ばれます。
- 右手との接続イベント（`split_peripheral_status_changed` の connected）を受けると、`k_work_reschedule(&led_update_work, K_MSEC(2500))` で **2.5 秒後に**現在状態を送ります。探索と暗号化が終わるのを待つための遅延と考えられます。

送信本体（`central.c`）は次のとおりです。

```c
void split_central_split_led_callback(struct k_work *work) {
    struct zmk_split_update_led_data payload;

    while (k_msgq_get(&zmk_split_central_split_led_msgq, &payload, K_NO_WAIT) == 0) {
        if (peripherals[0].state != PERIPHERAL_SLOT_STATE_CONNECTED) {
            LOG_ERR("Source not connected");
            return;
        }

        if (peripherals[0].update_led_handle == 0) {
            LOG_ERR("handle not discovered");
            return;
        }
        if (bt_conn_get_security(peripherals[0].conn) < BT_SECURITY_L2) {
            return;
        }

        int err = bt_gatt_write_without_response(peripherals[0].conn,
                                                 peripherals[0].update_led_handle, &payload,
                                                 sizeof(struct zmk_split_update_led_data), true);
        ...
    }
}
```

| チェック | 由来 | 防いでいる問題 |
|---|---|---|
| `state != CONNECTED` → return | 当初から | 未接続時の送信 |
| `update_led_handle == 0` → return | `62f5ad22` "Fix race condition causing lockup"（当初は `continue`）→ `fa653463` で `return` に | 探索完了前に無効ハンドル 0 へ書き込む競合 |
| `security < L2` → return | `fa653463` "Fix connection lockups/issues" | 暗号化前に `WRITE_ENCRYPT` 特性へ書いてエラーやロックアップになる問題 |
| 常に `peripherals[0]` | Kinesis 実装 | peripheral は 1 台という前提（Adv360 専用） |

- `return` なので、条件を満たさないときは**キューに残ったデータを捨てずに**ワークを抜けます。次に `k_work_submit` されたとき、まとめて送られます。
- キューが満杯（`CONFIG_ZMK_SPLIT_BLE_CENTRAL_SPLIT_LED_QUEUE_SIZE`、Kinesis 追加の Kconfig で既定 5）のときは、最古を捨てて最新を入れます。
- 専用ワークキュー `split_central_split_led_q`（スタック `..._SPLIT_LED_STACK_SIZE` 既定 512）で処理します。バックライトも同じ構造で、`split_central_split_bl_q` を使います。

### 5.3 右手（受信側）

出典: `service.c`

```c
static ssize_t split_svc_update_led(struct bt_conn *conn, const struct bt_gatt_attr *attrs,
                                    const void *buf, uint16_t len, uint16_t offset, uint8_t flags) {
    struct zmk_split_update_led_data *payload = attrs->user_data;
    uint16_t end_addr = offset + len;

    memcpy(payload + offset, buf, len);

    if ((end_addr == sizeof(struct zmk_split_update_led_data))) {
        struct zmk_periph_led periph = {.layer = payload->layer,
                                        .indicators = payload->indicators,
                                        .effect = payload->effect,
                                        .on = payload->on};
        zmk_rgb_underglow_set_periph(periph);
    }
    return len;
}
```

- **細かい注意**: `payload + offset` は**構造体ポインタの加算**です。このため offset が 1 なら 4 byte 先を指します（バイト単位ではない）。本家の run_behavior ハンドラと同じパターンです。4 byte の書き込みは常に `offset = 0` で 1 回で届くので、実際には問題になりません。
- `zmk_rgb_underglow_set_periph()`（`rgb_underglow.c`）は、受け取った `on` に合わせてローカルの RGB を on/off し、`current_effect` を合わせます。

```c
int zmk_rgb_underglow_set_periph(struct zmk_periph_led periph) {
    led_data = periph;
    if (!state.on && led_data.on)
        zmk_rgb_underglow_on();
    else if (state.on && !led_data.on)
        zmk_rgb_underglow_off();

    state.current_effect = led_data.effect;
    ...
}
```

バックライトの受信は `split_svc_update_bl()` → `zmk_backlight_update_vals()` → `zmk_backlight_update_and_save()` です。**右手は受信のたびに `backlight/state` の保存をスケジュール**します（デバウンス付き。詳しくは [Step 16](./step16_storage_nvs_settings.md)）。

### 5.4 右手の LED 表示

`zmk_rgb_underglow_effect_kinesis()` の peripheral 側の部分です。

| LED | 表示内容 |
|---|---|
| `pixels[2]` | Num Lock（`CONFIG_ZMK_RGB_UNDERGLOW_MOD_COLOR` 色） |
| `pixels[1]` | Scroll Lock |
| `pixels[0]` | レイヤー色（`zmk_led_layer_to_colors()` の right 側） |
| 全 LED **赤の速い点滅** | 左手とボンドしていない（`!zmk_split_bt_peripheral_is_bonded()`） |
| 全 LED **赤の遅い点滅** | ボンド済みだが未接続（`!zmk_split_bt_peripheral_is_connected()`） |

速い点滅の復活は "Restore fast flashing if unpaired to peripheral"（741ccf7f）の変更です。LED の色や配置の詳細は [Step 18](./step18_lighting_kinesis.md) で扱います。

### 5.5 右手だけ `RGB_UNDERGLOW_AUTO_OFF_IDLE=n` の理由

| 設定 | 左 defconfig | 右 defconfig |
|---|---|---|
| `CONFIG_ZMK_RGB_UNDERGLOW_AUTO_OFF_IDLE` | `y` | **`n`** |
| `CONFIG_ZMK_BACKLIGHT_AUTO_OFF_IDLE` | `y` | `y` |

実装から読み取れる理由（**解釈**）は次のとおりです。

1. 左手の `activity.c` が IDLE になると、`rgb_underglow` のリスナが `rgb_underglow_auto_state(false)` → `zmk_rgb_underglow_off()` を呼びます。これで `led_data.on = false` が**右手にも送られます**。
2. 右手の RGB の ON/OFF は、この `led_data.on` で左手から一元制御されます。
3. 右手の `activity.c` は**右手のキーしか見ていません**（左手のキー入力は右手に届かない）。もし右手で自動消灯を有効にすると、左手だけで打っている間（右手は 30 秒無操作）に、右手が勝手に IDLE になって消灯します。その結果、左手の状態と食い違います。
4. そこで右手は自動消灯を無効にし、左手の判断に従わせていると考えられます。

一方、**バックライトの自動消灯は右手でも `y`** です。左手は `zmk_backlight_update()` で状態を送ります。しかし、右手の `activity` が独自に IDLE 判定することもあり、上記 3 と同じ食い違いが起こりうる構成です。実機で「左手だけ打鍵し続けると右手のバックライトだけ消えるか」は**要実機確認**です。

---

## 6. コードリーディング: 切断と再接続

```c
static void split_central_disconnected(struct bt_conn *conn, uint8_t reason) {
    ...
    raise_zmk_split_peripheral_status_changed(
        (struct zmk_split_peripheral_status_changed){.connected = false});
    err = release_peripheral_slot_for_conn(conn);

    if (err < 0) {
        return;
    }

    start_scanning();
}
```

1. まず `split_peripheral_status_changed(connected=false)` を発行します。`rgb_underglow.c` の central 側は、これで `led_update_work` をキャンセルします。
2. スロットを解放します。押下中のキーのリリースを発行し、ハンドル（`update_led_handle` / `update_bl_handle` など）を 0 に戻します（`central.c` 221–222 行付近）。
3. スキャンを再開します。右手は `disconnected()` で `low_duty_advertising = false` に戻し、directed 広告を再開します。

```mermaid
stateDiagram-v2
    direction LR
    state "右手 (peripheral.c)" as R {
        [*] --> Unbonded: ボンドなし
        Unbonded --> AdvOpen: BT_LE_ADV_CONN<br/>(split UUID 付き)
        [*] --> AdvDir: ボンドあり
        AdvDir --> AdvDirLow: ADV_TIMEOUT
        AdvOpen --> Connected: 左手が接続
        AdvDir --> Connected
        AdvDirLow --> Connected
        Connected --> AdvDir: 切断 (low_duty=false)
    }
```

---

## 図解: 左右と PC を含む全体の通信

```mermaid
flowchart LR
    subgraph RIGHT["右手 adv360_right (peripheral)"]
        RK[kscan<br/>col-offset 10] --> RSL[split_listener.c]
        RSL --> RSVC["service.c<br/>split_svc"]
        RSVC -->|"set_periph()"| RRGB[rgb_underglow.c<br/>右 LED]
        RSVC -->|"update_vals()"| RBL[backlight.c<br/>右 BL + NVS 保存]
    end
    subgraph LEFT["左手 adv360_left (central)"]
        LC["central.c"] --> EM[イベントマネージャ<br/>keymap / behavior]
        LK[kscan] --> EM
        EM --> HID[hid.c → hog.c / usb_hid.c]
        LRGB[rgb_underglow.c<br/>kinesis effect] -->|"zmk_split_bt_update_led"| LC
        LBL[backlight.c] -->|"zmk_split_bt_update_bl"| LC
    end
    RSVC == "Notify: Position State (UUID 1)" ==> LC
    LC == "Write w/o rsp: Run Behavior (2) / LED (7) / BL (8)" ==> RSVC
    HID ==> PC[(PC / スマホ)]
```

---

## 7. トラブルシューティング

| 症状 | 確認ポイント | 対処 |
|---|---|---|
| 右手の LED が赤で速く点滅 | 右手にボンドが無い（`is_bonded=false`） | 左右を同時にリセット/ペアリングし直す。最終手段は両方に `settings-reset.uf2` → 各ファームを再書き込み |
| 右手の LED が赤で遅く点滅 | ボンドはあるが未接続 | 左手の電源・距離を確認。左手の `ble/peripheral_addresses/0` と右手のアドレスが不一致の可能性 |
| 右手だけ交換した後につながらない | 左手が旧右手のアドレスをピン留め | **左手**も settings reset が必要（アドレスのピン留めを消すため） |
| 右手のレイヤー色が更新されない | LED 特性が未探索（旧右手ファーム） | 左右を同じバージョンのファームに揃える |
| 右手キーが押しっぱなしになる | 切断時のリリースが届かなかった | 再接続で全ビットマップが同期される。頻発するなら無線環境を確認 |

---

## ハンズオン

### 課題 1: Kconfig の確認

```bash
make            # 左右ビルド
grep -E 'CONFIG_ZMK_SPLIT_ROLE_CENTRAL|CONFIG_BT_MAX_(CONN|PAIRED)|CONFIG_ZMK_SPLIT_BLE_PREF|CONFIG_BT_GATT_AUTO_SEC_REQ|CONFIG_BT_ATT_RETRY_ON_SEC_ERR' build/left/zephyr/.config build/right/zephyr/.config
```

期待結果:
- 左は `CONFIG_ZMK_SPLIT_ROLE_CENTRAL=y`、`CONFIG_BT_MAX_PAIRED=6`
- 右は central 設定が無く、`CONFIG_BT_MAX_PAIRED=1`
- `BT_GATT_AUTO_SEC_REQ` は右だけ `y`

### 課題 2: UUID をスキャナで確認

右手だけ電源を入れ、左手を切った状態にします（または右手をリセット直後に観察します）。スマホの BLE スキャナで、次のいずれかを確認します。

- 128 bit UUID `00000000-0096-7107-c967-c5cfb1c2482a` を含む広告
- 左手宛の directed 広告（多くのスキャナは directed 広告を表示しないことに注意）

### 課題 3: 実装の読み比べ

`kinesis_fork_diff.patch`（または GitHub の比較ビュー）で、`central.c` の追加部分（約 +174 行）と `service.c`（約 +72 行）を読みます。次の 3 点を説明してください。

1. LED 送信ワークキューの名前とスタックサイズの Kconfig
2. `62f5ad22` と `fa653463` で何が変わったか
3. `zmk_split_bt_update_bl()` が送るフィールド

### 課題 4（思考実験）: 右手の自動消灯を有効にしたら

右 defconfig の `CONFIG_ZMK_RGB_UNDERGLOW_AUTO_OFF_IDLE=n` を `y` にした場合を考えます。左手だけで 1 分間タイプし続けたとき、右手の LED がどうなるかを、`activity.c` と `rgb_underglow.c` の動作から予測してください。実機で試す場合は、元に戻せるようにしてください。

<details><summary>予測例</summary>

右手の activity は 30 秒（`ZMK_IDLE_TIMEOUT` 既定 30000 ms）で IDLE になり、右手の RGB が消えると予測されます。左手は ACTIVE のままなので、左手からは状態変化が送られず、右手は消えたままになる可能性があります（レイヤー変更などで `led_data` が再送されると `on=true` で再点灯しうる）。
</details>

### 課題 5（発展）: ログで探索を観察

USB ロギング（[Step 20](./step20_debugging.md)）を有効にした左手ファームで、次のログを確認します。

- `split_central_process_connection` の `New connection params: Interval: 6, Latency: 30`
- `Discover complete`

---

## 理解度チェック

**Q1.** 右手が peripheral になるのは、どのファイルのどの設定によるか。

<details><summary>解答</summary>

`config/boards/arm/adv360/Kconfig.defconfig` で、`ZMK_SPLIT` は両方 `y`、`ZMK_SPLIT_ROLE_CENTRAL` は `BOARD_ADV360_LEFT` のときだけ `default y` です。このため右手は central にならず、peripheral としてビルドされます（`peripheral.c` / `service.c` がコンパイルされる）。
</details>

**Q2.** 右手は押されたキーをどんな形式で送り、左手はどうやって変化を検出するか。

<details><summary>解答</summary>

右手は押下状態の全ビットマップ（`POS_STATE_LEN` = 16 byte）を Position State 特性の Notification で送ります。左手は `split_central_notify_func()` で前回値と XOR を取り、変化したビットごとに `zmk_position_state_changed`（`source` = スロット番号）を発行します。
</details>

**Q3.** Kinesis が追加した特性の UUID 番号と、それぞれのペイロードの中身は。

<details><summary>解答</summary>

- 7 = Update LED: `layer`、`indicators`、`effect`、`on`
- 8 = Update BL: `brightness`、`on`

どちらも `WRITE_WITHOUT_RESP` + `WRITE_ENCRYPT` で、左手から右手へ書き込みます。
</details>

**Q4.** コミット `fa653463` で LED 送信に追加された条件と、その意図は。

<details><summary>解答</summary>

`bt_conn_get_security(peripherals[0].conn) < BT_SECURITY_L2` なら送信せず `return` する条件です。また、ハンドル未取得時の `continue` も `return` に変わりました。LED/BL 特性は `WRITE_ENCRYPT` なので、暗号化前に書き込むと失敗します。接続直後の不安定な時期の書き込みによる接続ロックアップを防ぐ意図です。
</details>

**Q5.** 右手の `RGB_UNDERGLOW_AUTO_OFF_IDLE` が `n` である理由を説明せよ。

<details><summary>解答</summary>

右手の RGB の ON/OFF は、左手から送られる `led_data.on`（`zmk_rgb_underglow_set_periph()`）で制御されます。左手の自動消灯は `off()` → 送信により右手にも反映されます。右手の activity は右手のキーしか見ないので、右手で独自に自動消灯すると、左手だけで打っている間に右手だけ消えるなど状態が食い違います。そのため右手は無効にしていると解釈できます。
</details>

---

## 参考資料

- ZMK フォーク: [`split/bluetooth/central.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/split/bluetooth/central.c)、[`service.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/split/bluetooth/service.c)、[`peripheral.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/split/bluetooth/peripheral.c)、[`uuid.h`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/include/zmk/split/bluetooth/uuid.h)、[`rgb_underglow.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/rgb_underglow.c)、[`backlight.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/backlight.c)
- フォークのコミット: [62f5ad22](https://github.com/refil/zmk/commit/62f5ad22)、[fa653463](https://github.com/refil/zmk/commit/fa653463)、[548af64d](https://github.com/refil/zmk/commit/548af64d)
- Zephyr: [`subsys/bluetooth/host/Kconfig.gatt`](https://github.com/zmkfirmware/zephyr/blob/v3.5.0%2Bzmk-fixes/subsys/bluetooth/host/Kconfig.gatt)（`BT_ATT_RETRY_ON_SEC_ERR`、`BT_GATT_AUTO_SEC_REQ`）
- 本リポジトリ: [`Kconfig.defconfig`](../../config/boards/arm/adv360/Kconfig.defconfig)、[`adv360_left_defconfig`](../../config/boards/arm/adv360/adv360_left_defconfig)、[`adv360_right_defconfig`](../../config/boards/arm/adv360/adv360_right_defconfig)、[`adv360_right.dts`](../../config/boards/arm/adv360/adv360_right.dts)
- ZMK ドキュメント: [Split Keyboards](https://zmk.dev/docs/features/split-keyboards)、[Split 設定](https://zmk.dev/docs/config/split)

## 次のステップ

- [Step 16: Flash パーティション / NVS / Settings](./step16_storage_nvs_settings.md) へ進み、ボンド情報やアドレスのピン留めが Flash のどこにどう保存されるかを学びます。
