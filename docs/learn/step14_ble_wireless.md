# Step 14: BLE 無線 ― 物理層から HID over GATT、プロファイル 0–4 まで

> 前提: [Step 02](./step02_hardware_nrf52840.md)（nRF52840 の無線部）/ [Step 05](./step05_zephyr_kernel.md)（ワークキュー）/ [Step 07](./step07_zephyr_kconfig.md)（Kconfig）/ [Step 13](./step13_usb_hid.md)（HID レポート）
> 所要時間目安: 4〜6 時間（スニッフィングのハンズオンを含めると +2 時間）
> 難易度: ★★★★☆

## 学習目標

- BLE の物理層（2.4 GHz、40 チャネル、アドバタイズ用の 37/38/39 チャネル、1M/2M PHY）と、リンク層・ホストの役割分担を説明できる
- Zephyr の BLE スタックの層構造（Controller / HCI / Host / GAP / GATT / SMP）と、本ビルドで使われるオープンソース Controller（`BT_CTLR`）の位置付けを説明できる
- HID over GATT（HOGP）で、キー入力が「通知（Notification）」としてホストに届くまでを `hog.c` の流れで追える
- ZMK の BLE プロファイル 0–4 が `ble.c` でどう管理され、`&bt BT_SEL` / `BT_CLR` などで何が起きるかを説明できる
- 本リポジトリの defconfig にある BLE 関連設定（送信電力 +8 dBm、パスキー無効、BAS 無効、接続パラメータのコメントアウト、実験的機能）を 1 行ずつ説明できる
- 接続トラブルの切り分けと、nRF Sniffer + Wireshark での BLE パケット観察ができる

---

## 1. BLE の基礎（概念）

### 1.1 物理層（PHY）

Bluetooth Low Energy（BLE）は 2.4 GHz の ISM 帯（2400–2483.5 MHz）を使う無線規格です。

| 項目 | 値 | 備考 |
|---|---|---|
| チャネル数 | 40 本（2 MHz 間隔、2402–2480 MHz） | Classic Bluetooth は 1 MHz 間隔で 79 本 |
| アドバタイズ用チャネル | 37（2402 MHz）、38（2426 MHz）、39（2480 MHz） | Wi-Fi の 1/6/11ch を避ける位置 |
| データ用チャネル | 0–36 の 37 本 | 接続後に周波数ホッピング（AFH）で使う |
| 変調 | GFSK | |
| PHY | LE 1M（1 Msym/s）、LE 2M、LE Coded（S=2/S=8、長距離） | nRF52840 は全部に対応（ハード上） |

> **補足（このビルドでの 2M PHY）**: このフォークの `app/Kconfig` には、`ZMK_BLE_EXPERIMENTAL_CONN` が有効なとき `BT_CTLR_PHY_2M` の既定値を `n` にする設定があります。本リポジトリでは `CONFIG_ZMK_BLE_EXPERIMENTAL_FEATURES=y` なので、Controller の 2M PHY は既定で無効、つまり LE 1M で通信していると考えられます（最終確認は `build/left/zephyr/.config` の `CONFIG_BT_CTLR_PHY_2M` を見る）。
> 出典: [`app/Kconfig`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/Kconfig) の `ZMK_BLE_EXPERIMENTAL_CONN` 付近。

### 1.2 リンク層（Link Layer）の状態

```mermaid
stateDiagram-v2
    [*] --> Standby
    Standby --> Advertising: アドバタイズ開始<br/>(キーボード側)
    Standby --> Scanning: スキャン開始<br/>(PC 側 / 左手 central)
    Standby --> Initiating: 接続要求の準備
    Advertising --> Connection: CONNECT_IND を受信<br/>→ Peripheral(Slave) ロール
    Initiating --> Connection: CONNECT_IND を送信<br/>→ Central(Master) ロール
    Connection --> Standby: 切断 / Supervision Timeout
```

- **Advertising**: 37/38/39ch で一定間隔ごとに「私はここにいる」とブロードキャストする状態。
- **Scanning / Initiating**: 相手を探して接続要求（CONNECT_IND）を送る側。
- **Connection**: 確立後は **Connection Interval**（1.25 ms 単位、7.5 ms〜4 s）ごとに「Connection Event」でパケットを交換します。
  - **Peripheral Latency**: 送るデータがないとき、Peripheral が何回分の Connection Event をスキップしてよいか。省電力に効きます。
  - **Supervision Timeout**: 10 ms 単位。この時間通信が途絶えると切断とみなします。

### 1.3 ホスト側の層（GAP / ATT / GATT / SMP / L2CAP）

```
 +-----------------------------------------------------------+
 |  アプリ (ZMK: ble.c / hog.c / split/bluetooth/*.c)         |
 +-----------------------------------------------------------+
 |  GAP (役割・アドバタイズ・接続管理)  |  GATT (サービス/特性) |
 |                                      |  ATT (属性プロトコル)  |
 |  SMP (ペアリング・鍵配布)            |                        |
 +-----------------------------------------------------------+
 |  L2CAP (多重化: ATT=CID 0x0004, SMP=CID 0x0006)            |
 +=================== HCI (Host Controller Interface) ========+
 |  Controller: Link Layer + PHY  (Zephyr BT_CTLR, nRF52840 RADIO)|
 +-----------------------------------------------------------+
```

- **GAP（Generic Access Profile）**: 役割を決めます。Peripheral（アドバタイズして接続を受ける側）と Central（スキャンして接続する側）です。
- **ATT / GATT**: データを「属性（Attribute）」のテーブルとして公開します。属性は Handle（16 bit）、型（UUID）、パーミッション、値を持ちます。GATT はこれを **Service → Characteristic → Descriptor** という階層にまとめます。
- **Notification**: サーバ（キーボード）がクライアント（PC）に、要求なしで値を送る仕組みです。クライアントが CCC（Client Characteristic Configuration, UUID 0x2902）ディスクリプタに `0x0001` を書いたときだけ送れます。
- **SMP（Security Manager Protocol）**: ペアリング、暗号化、鍵配布（LTK、IRK など）を担当します。

### 1.4 Zephyr の BLE スタックと本ビルドの Controller

nRF52 系の BLE は、Nordic の **SoftDevice**（バイナリ配布のスタック）で動かすことも、**Zephyr のオープンソース Controller** で動かすこともできます。本ボードは後者です。

[`config/boards/arm/adv360/Kconfig.defconfig`](../../config/boards/arm/adv360/Kconfig.defconfig) にこう書かれています。

```kconfig
config BT_CTLR
    default BT
```

- `BT`（Bluetooth）が有効なら、`BT_CTLR`（Zephyr 内蔵の Controller）も既定で有効になる、という意味です。
- Host と Controller は同じ nRF52840 の上で動き、HCI はチップ内の関数呼び出しになります（外部 UART ではない）。

> **注意（SoftDevice 領域の名前）**: [`adv360.dtsi`](../../config/boards/arm/adv360/adv360.dtsi) には `sd_partition`（0x0–0x26000）がありますが、これは UF2 ブートローダ系の配置の都合で確保された領域です。アプリは SoftDevice を使いません。詳しくは [Step 16](./step16_storage_nvs_settings.md) と [Step 19](./step19_bootloader_flashing.md) で扱います。

---

## 2. HID over GATT（HOGP）の仕組み

### 2.1 HOGP の構成

USB HID（[Step 13](./step13_usb_hid.md)）と同じ **HID Report Descriptor** を、BLE では GATT の **HID Service（UUID 0x1812）** の中に入れて公開します。

| Characteristic | UUID | 役割 |
|---|---|---|
| HID Information | 0x2A4A | HID バージョン、国コード、フラグ |
| Report Map | 0x2A4B | HID Report Descriptor そのもの |
| Report（Input） | 0x2A4D + Report Reference（0x2908） | キーボード、Consumer、マウスの入力レポート（Notify） |
| Report（Output） | 0x2A4D | LED インジケータ（Caps Lock など）。ホストから書き込まれる |
| HID Control Point | 0x2A4C | Suspend / Exit Suspend |
| Protocol Mode | 0x2A4E | Boot / Report の切り替え（ZMK では**コメントアウト**） |

### 2.2 ZMK の `hog.c` を読む

出典: [`app/src/hog.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/hog.c)

```c
BT_GATT_SERVICE_DEFINE(
    hog_svc, BT_GATT_PRIMARY_SERVICE(BT_UUID_HIDS),
    //    BT_GATT_CHARACTERISTIC(BT_UUID_HIDS_PROTOCOL_MODE, BT_GATT_CHRC_WRITE_WITHOUT_RESP,
    //                           BT_GATT_PERM_WRITE, NULL, write_proto_mode, &proto_mode),
    BT_GATT_CHARACTERISTIC(BT_UUID_HIDS_INFO, BT_GATT_CHRC_READ, BT_GATT_PERM_READ, read_hids_info,
                           NULL, &info),
    BT_GATT_CHARACTERISTIC(BT_UUID_HIDS_REPORT_MAP, BT_GATT_CHRC_READ, BT_GATT_PERM_READ_ENCRYPT,
                           read_hids_report_map, NULL, NULL),

    BT_GATT_CHARACTERISTIC(BT_UUID_HIDS_REPORT, BT_GATT_CHRC_READ | BT_GATT_CHRC_NOTIFY,
                           BT_GATT_PERM_READ_ENCRYPT, read_hids_input_report, NULL, NULL),
    BT_GATT_CCC(input_ccc_changed, BT_GATT_PERM_READ_ENCRYPT | BT_GATT_PERM_WRITE_ENCRYPT),
    ...
```

- `BT_GATT_SERVICE_DEFINE` は、属性テーブルを**コンパイル時に静的に**作るマクロです。`hog_svc.attrs[]` という配列になります。
- `BT_GATT_PERM_READ_ENCRYPT` により、Report Map や Input Report を読むには**暗号化済みのリンク**が必要です。つまり、ペアリングしないと HID として使えません。
- Protocol Mode 特性はコメントアウトされています。このため **Boot Protocol には対応せず、Report Protocol 専用**です（BIOS 画面などで BLE キーボードが使えないことがあるのはこのため、という一般論に注意）。
- `info.flags = HIDS_NORMALLY_CONNECTABLE | HIDS_REMOTE_WAKE` です。
- 本ビルドは `CONFIG_ZMK_HID_INDICATORS=y`（左 defconfig）なので、Output Report（LED 状態）も公開されます。`CONFIG_ZMK_POINTING=y` なので、マウスレポートも含まれます。

送信部分です。

```c
K_MSGQ_DEFINE(zmk_hog_keyboard_msgq, sizeof(struct zmk_hid_keyboard_report_body),
              CONFIG_ZMK_BLE_KEYBOARD_REPORT_QUEUE_SIZE, 4);

void send_keyboard_report_callback(struct k_work *work) {
    struct zmk_hid_keyboard_report_body report;

    while (k_msgq_get(&zmk_hog_keyboard_msgq, &report, K_NO_WAIT) == 0) {
        struct bt_conn *conn = zmk_ble_active_profile_conn();
        if (conn == NULL) {
            return;
        }

        struct bt_gatt_notify_params notify_params = {
            .attr = &hog_svc.attrs[5],
            .data = &report,
            .len = sizeof(report),
        };

        int err = bt_gatt_notify_cb(conn, &notify_params);
        if (err == -EPERM) {
            bt_conn_set_security(conn, BT_SECURITY_L2);
        } ...
```

| 行 | 意味 |
|---|---|
| `K_MSGQ_DEFINE(... CONFIG_ZMK_BLE_KEYBOARD_REPORT_QUEUE_SIZE ...)` | レポートを貯めるキュー。既定は 20 個（`app/Kconfig`） |
| `zmk_ble_active_profile_conn()` | **現在アクティブなプロファイル**の接続だけに送る。複数台と接続中でも、送信先は 1 台 |
| `.attr = &hog_svc.attrs[5]` | 属性テーブルの 6 番目。キーボード入力レポートの値属性を**インデックス直書き**で指している |
| `bt_gatt_notify_cb` | Notification を送信。CCC が有効でない相手には送られない |
| `err == -EPERM` → `bt_conn_set_security(conn, BT_SECURITY_L2)` | 暗号化されていないと送れないため、暗号化（セキュリティレベル 2）を要求する |

`zmk_hog_send_keyboard_report()` はキューが満杯（`-EAGAIN`）だと**最古のレポートを捨てて**入れ直します。その後、専用ワークキュー `hog_work_q` にワークを投入します。スタックは `CONFIG_ZMK_BLE_THREAD_STACK_SIZE`（既定 768）、優先度は `CONFIG_ZMK_BLE_THREAD_PRIORITY`（既定 5）です。

> **ビルド対象の注意**: `app/CMakeLists.txt` では `ble.c`、`hog.c`、`behavior_bt.c` は **central（左手）または非スプリット時のみ**コンパイルされます。右手（peripheral）は PC とは直接接続しません。

---

## 3. ZMK の BLE プロファイル管理（`ble.c`）

### 3.1 プロファイル数はなぜ 5 個（0–4）か

`app/src/split/bluetooth/Kconfig.defaults`（split central 時）で次のように決まっています。

- `BT_MAX_CONN` = 6、`BT_MAX_PAIRED` = 6
- `ZMK_SPLIT_BLE_CENTRAL_PERIPHERALS` = 1（右手の分）

`include/zmk/ble.h` で `ZMK_BLE_PROFILE_COUNT = BT_MAX_PAIRED − ZMK_SPLIT_BLE_CENTRAL_PERIPHERALS` となるので、**6 − 1 = 5**、プロファイル 0–4 です。本リポジトリのキーマップの Mod レイヤーにも `&bt BT_SEL 0` 〜 `&bt BT_SEL 4` の 5 つが並んでいます（[`config/adv360.keymap`](../../config/adv360.keymap) 69 行目付近）。

### 3.2 データ構造とアドバタイズデータ

出典: [`app/src/ble.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/ble.c)

```c
#define ZMK_ADV_CONN_NAME                                                                          \
    BT_LE_ADV_PARAM(BT_LE_ADV_OPT_CONNECTABLE | BT_LE_ADV_OPT_ONE_TIME | BT_LE_ADV_OPT_USE_NAME |  \
                        BT_LE_ADV_OPT_FORCE_NAME_IN_AD,                                            \
                    BT_GAP_ADV_FAST_INT_MIN_2, BT_GAP_ADV_FAST_INT_MAX_2, NULL)

static struct zmk_ble_profile profiles[ZMK_BLE_PROFILE_COUNT];
static uint8_t active_profile;

BUILD_ASSERT(DEVICE_NAME_LEN <= 16, "ERROR: BLE device name is too long. Max length: 16");

static struct bt_data zmk_ble_ad[] = {
    BT_DATA_BYTES(BT_DATA_GAP_APPEARANCE, 0xC1, 0x03),
    BT_DATA_BYTES(BT_DATA_FLAGS, (BT_LE_AD_GENERAL | BT_LE_AD_NO_BREDR)),
    BT_DATA_BYTES(BT_DATA_UUID16_SOME, 0x12, 0x18, /* HID Service */
                  0x0f, 0x18                       /* Battery Service */
                  ),
};
```

- **アドバタイズ間隔**: `BT_GAP_ADV_FAST_INT_MIN_2`（0x00a0 = 100 ms）〜 `MAX_2`（0x00f0 = 150 ms）です。値は Zephyr の `include/zephyr/bluetooth/gap.h` にあります。
- **`ONE_TIME`**: 接続されたらアドバタイズを自動で再開しません。再開は `update_advertising()` が明示的に行います。
- **`FORCE_NAME_IN_AD`**: デバイス名をスキャン応答ではなく、アドバタイズパケット本体に入れます。名前は `CONFIG_ZMK_KEYBOARD_NAME`（左手は `"Adv360 Pro"`、`Kconfig.defconfig`）から来ます。`BUILD_ASSERT` により **16 文字以下**でなければビルドが失敗します。
- **Appearance**: `0xC1, 0x03` はリトルエンディアンで 0x03C1 = 961（Keyboard）です。
- **UUID16**: 0x1812（HID）と 0x180F（Battery Service）を載せています。

> **注意（BAS の広告と実装の不一致）**: 左 defconfig は `CONFIG_BT_BAS=n` です（後述）。それでもアドバタイズデータには 0x180F（Battery Service）が載ったままです。ホストが接続後に GATT を探索すれば BAS が無いことがわかるので、実害は小さいと考えられます。ただし「広告に BAS があるのに電池残量が出ない」という状態になります。

### 3.3 アドバタイズの状態機械 `update_advertising()`

```c
int update_advertising(void) {
    ...
    if (zmk_ble_active_profile_is_open()) {
        desired_adv = ZMK_ADV_CONN;
    } else if (!zmk_ble_active_profile_is_connected()) {
        desired_adv = ZMK_ADV_CONN;
        // Need to fix directed advertising for privacy centrals. See
        // https://github.com/zephyrproject-rtos/zephyr/pull/14984 ...
        // desired_adv = ZMK_ADV_DIR;
    }
    switch (desired_adv + CURR_ADV(advertising_status)) { ... }
```

```mermaid
flowchart TD
    A[update_advertising 呼び出し] --> B{アクティブプロファイルは<br/>空き (open) ?}
    B -- はい --> C[ZMK_ADV_CONN<br/>誰でも接続可のアドバタイズ]
    B -- いいえ --> D{アクティブプロファイルの<br/>ホストと接続中?}
    D -- いいえ --> C
    D -- はい --> E[ZMK_ADV_NONE<br/>アドバタイズ停止]
    C --> F["switch(desired + CURR_ADV(current))<br/>で stop/start を最小限に"]
    E --> F
```

- 「プロファイルが空き（open）」とは、`profiles[active_profile].peer` が `BT_ADDR_LE_ANY`（全ゼロ）であることです。
- 本来はボンド済みホストに対しては **Directed Advertising**（特定アドレス宛）を使いたいところです。しかし、プライバシー（RPA）を使うホストで問題があるため、コメントアウトされ、**常に通常の接続可能アドバタイズ**になっています。
- `CURR_ADV(adv)` は `adv << 4` です。「目標状態 + 現在状態 × 16」を 1 つの整数にして `switch` で遷移を書く手法です。

### 3.4 プロファイル操作（`&bt` Behavior）

[`app/include/dt-bindings/zmk/bt.h`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/include/dt-bindings/zmk/bt.h) のコマンド番号と `ble.c` の関数の対応です。

| キーマップ記述 | 値 | ble.c の処理 |
|---|---|---|
| `&bt BT_CLR` | 0 | `zmk_ble_clear_bonds()`: アクティブプロファイルの相手を `bt_unpair()` し、アドレスを ANY に戻して保存 |
| `&bt BT_NXT` | 1 | `zmk_ble_prof_next()`: `(active_profile + 1) % ZMK_BLE_PROFILE_COUNT` |
| `&bt BT_PRV` | 2 | `zmk_ble_prof_prev()`: 剰余で 1 つ戻る |
| `&bt BT_SEL n` | 3 | `zmk_ble_prof_select(n)`: アクティブを n にし、保存してアドバタイズ更新 |
| `&bt BT_CLR_ALL` | 4 | `zmk_ble_clear_all_bonds()`: 全プロファイルを消去し、プロファイル 0 を選択 |
| `&bt BT_DISC n` | 5 | `zmk_ble_prof_disconnect(n)`: `BT_HCI_ERR_REMOTE_USER_TERM_CONN` で切断 |

本リポジトリのキーマップで使われているのは `BT_SEL 0–4` と `BT_CLR` です。

### 3.5 ペアリングとボンディング

```c
static bool pairing_allowed_for_current_profile(struct bt_conn *conn) {
    return zmk_ble_active_profile_is_open() ||
           (IS_ENABLED(CONFIG_BT_SMP_ALLOW_UNAUTH_OVERWRITE) &&
            bt_addr_le_cmp(zmk_ble_active_profile_addr(), bt_conn_get_dst(conn)) == 0);
}

static enum bt_security_err auth_pairing_accept(struct bt_conn *conn,
                                                const struct bt_conn_pairing_feat *const feat) {
    ...
    if (info.role == BT_CONN_ROLE_PERIPHERAL && !pairing_allowed_for_current_profile(conn)) {
        LOG_WRN("Rejecting pairing request to taken profile %d", active_profile);
        return BT_SECURITY_ERR_PAIR_NOT_ALLOWED;
    }
    return BT_SECURITY_ERR_SUCCESS;
};
```

- **使用中のプロファイルには、別のホストからペアリングできません**。「ペアリングできない」トラブルの多くはこれが原因です。空いているプロファイルに `BT_SEL` で切り替えるか、`BT_CLR` で空けます。
- `BT_SMP_ALLOW_UNAUTH_OVERWRITE` が有効なら、**同じアドレスのホスト**は使用中のプロファイルに再ペアリングできます（ホスト側でだけ鍵を消した場合の救済）。このオプションは、`ZMK_BLE_EXPERIMENTAL_SEC` から `imply` で有効になります。
- ペアリングが完了すると `auth_pairing_complete()` → `set_profile_address()` が呼ばれます。ここで `ble/profiles/N` が**即時** `settings_save_one()` されます（NVS への保存は [Step 16](./step16_storage_nvs_settings.md)）。
- 実際の鍵（LTK、IRK など）は ZMK ではなく **Zephyr の Bluetooth Host**（`subsys/bluetooth/host/keys.c` → `settings.c`）が `bt/keys/<addr><type>` として保存します。

**セキュリティ方式**: `app/Kconfig` の `config ZMK_BLE` は `select BT_SMP_SC_PAIR_ONLY` しています。このため **LE Secure Connections（LESC, ECDH P-256）のみ**を許可し、レガシーペアリングは拒否します。左 defconfig の `CONFIG_ZMK_BLE_PASSKEY_ENTRY=n` により、パスキー入力（キーボードで 6 桁を打つ方式）は無効です。I/O Capability は「入出力なし」相当になり、**Just Works** で LESC ペアリングします。

```mermaid
sequenceDiagram
    participant H as ホスト(PC)
    participant K as 左手(central/HID peripheral)
    K->>H: ADV_IND (37/38/39ch, 100–150ms)<br/>名前, Appearance 961, UUID 0x1812/0x180F
    H->>K: CONNECT_IND (接続パラメータ指定)
    Note over K: connected() → advertising_status=NONE<br/>update_advertising()
    H->>K: SMP Pairing Request
    K->>K: auth_pairing_accept()<br/>プロファイルが空き? 同一アドレス?
    K-->>H: Pairing Response (SC only, NoInputNoOutput)
    H-->>K: ECDH 公開鍵交換 → DHKey Check
    Note over H,K: LTK 生成・リンク暗号化 (Security L2)
    K-->>H: 鍵配布 (IRK 等)
    K->>K: auth_pairing_complete()<br/>set_profile_address() → settings "ble/profiles/N"
    H->>K: GATT 探索 (HID Service, Report Map 読み出し)
    H->>K: CCC へ 0x0001 書き込み (Notify 有効)
    K-->>H: Notification (キーボードレポート)
```

---

## 4. 本リポジトリの BLE 関連設定を読む

### 4.1 左手 defconfig

出典: [`config/boards/arm/adv360/adv360_left_defconfig`](../../config/boards/arm/adv360/adv360_left_defconfig)

| 設定 | 値 | 解説 |
|---|---|---|
| `CONFIG_BT_CTLR_TX_PWR_PLUS_8` | `y` | Controller の送信電力を **+8 dBm**（nRF52840 の最大）にする。到達距離と安定性が上がるが、送信時の電流は増える |
| `CONFIG_ZMK_BLE_EXPERIMENTAL_FEATURES` | `y` | `ZMK_BLE_EXPERIMENTAL_CONN` と `ZMK_BLE_EXPERIMENTAL_SEC` を有効にする（下記） |
| `CONFIG_ZMK_BLE_PASSKEY_ENTRY` | `n` | パスキー入力を無効にし、Just Works にする |
| `CONFIG_BT_BAS` | `n`（行末にコメントあり） | Battery Service を無効にする。ホストに電池残量が出ない |
| `CONFIG_BT_DIS_MANUF` | `"Kinesis Corporation"` | Device Information Service のメーカー名 |
| `#CONFIG_BT_PRIVACY=n` | コメントアウト | 無効化された試行の痕跡 |
| `#CONFIG_BT_GAP_PERIPHERAL_PREF_PARAMS=y` ほか | コメントアウト | 接続パラメータの希望値（MIN_INT=12, MAX_INT=24, LATENCY=30, TIMEOUT=600）。現在は**使われていない** |

> **注意（`CONFIG_BT_BAS=n #Set this to y...` の行末コメント）**: Kconfig の設定フラグメント（defconfig）は、行全体のコメントは `#` で書けます。しかし**行末コメントが正しく解釈されるかは、Kconfig 実装（Zephyr の kconfiglib）の仕様依存**です。kconfiglib は値の後ろの `#` 以降を無視することが多いですが、ビルドログに警告が出ていないか、`.config` に `# CONFIG_BT_BAS is not set` と出ているかを**要確認**です（[`bin/build.sh`](../../bin/build.sh) はビルド後に `.config` を表示します）。

### 4.2 `ZMK_BLE_EXPERIMENTAL_FEATURES` の中身

出典: [`app/Kconfig`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/Kconfig)

```
ZMK_BLE_EXPERIMENTAL_FEATURES
 ├─ select ZMK_BLE_EXPERIMENTAL_CONN
 │    └─ BT_CTLR_PHY_2M の既定を n に（接続安定性重視）
 └─ select ZMK_BLE_EXPERIMENTAL_SEC
      └─ imply BT_SMP_ALLOW_UNAUTH_OVERWRITE
           └─ imply ZMK_BLE_PASSKEY_ENTRY  ← 左 defconfig で明示的に n
```

`imply` は「既定で有効にするが、ユーザーが `n` にしてよい」という弱い依存です。このため `ZMK_BLE_PASSKEY_ENTRY=n` の上書きが効きます（[Step 07](./step07_zephyr_kconfig.md) 参照）。

### 4.3 接続パラメータ

左手が PC に接続されるとき、Peripheral が希望する接続パラメータ（PPCP: Peripheral Preferred Connection Parameters）の既定値は、`app/Kconfig` で次のとおりです。

| Kconfig | 既定値 | 実時間 |
|---|---|---|
| `BT_PERIPHERAL_PREF_MIN_INT` | 6 | 6 × 1.25 ms = **7.5 ms** |
| `BT_PERIPHERAL_PREF_MAX_INT` | 12 | 12 × 1.25 ms = **15 ms** |
| `BT_PERIPHERAL_PREF_LATENCY` | 30 | 最大 30 イベントのスキップ |
| `BT_PERIPHERAL_PREF_TIMEOUT` | 400 | 400 × 10 ms = **4 s** |

左 defconfig のコメントアウト部分（MIN 12 = 15 ms、MAX 24 = 30 ms、TIMEOUT 600 = 6 s）は、より省電力寄りの値を試した跡と考えられます（意図は推定）。

**レイテンシ（遅延）の考え方**: Peripheral Latency 30 では、データがないとき Peripheral は最大 30 イベント分スリープできます。キーを押すと、次の自分の Connection Event で即座に送れます。このため**入力遅延は「接続間隔」程度で済み、待機電力は大きく下がります**。最終的なパラメータは Central（PC）が決めるので、OS によって 7.5 ms〜30 ms 程度の差が出ます（ホスト依存、要実測）。

---

## 5. Kinesis フォークでの BLE 関連修正

フォークのコミット履歴（`gh api repos/refil/zmk/commits`）には、BLE の安定性に関する修正があります。主にスプリット通信（[Step 15](./step15_split_architecture.md)）の部分です。

| コミット | 内容 | 影響 |
|---|---|---|
| `62f5ad22` "fix(ble): Fix race condition causing lockup" | `central.c` の LED/バックライト送信で、ハンドル未取得（`update_led_handle == 0`）なら送信しない | 右手との接続直後、特性探索が終わる前に書き込んでロックアップする問題を回避 |
| `fa653463` "Fix connection lockups/issues" | 上記の `continue` を `return` に変更。`bt_conn_get_security(conn) < BT_SECURITY_L2` なら送らないチェックを追加 | 暗号化前の書き込み（`WRITE_ENCRYPT` 特性への書き込みは失敗する）を抑止 |

詳細なコードは Step 15 のコードリーディングで扱います。

---

## 6. コードリーディング: 起動から接続まで

`ble.c` の初期化は `SYS_INIT(zmk_ble_init, APPLICATION, CONFIG_ZMK_BLE_INIT_PRIORITY)`（既定 50）で走ります。

```c
static int zmk_ble_init(void) {
    int err = bt_enable(NULL);                       // (1)
    ...
#if IS_ENABLED(CONFIG_SETTINGS)
    settings_register(&profiles_handler);            // (2)
    k_work_init_delayable(&ble_save_work, ble_save_profile_work);
#else
    zmk_ble_complete_startup();
#endif
    return 0;
}

static struct settings_handler profiles_handler = {
    .name = "ble", .h_set = ble_profiles_handle_set, .h_commit = zmk_ble_complete_startup};
```

1. `bt_enable(NULL)`: Host と Controller を同期的に初期化します。コールバックが NULL なので、戻った時点で準備完了です。
2. `settings_register()`: `"ble"` サブツリーのハンドラを登録します。`main()` の `settings_load()`（[`app/src/main.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/main.c)）で次の処理が走ります。
   - 保存済みの `ble/profiles/N` と `ble/active_profile` が `h_set` で読み込まれます。
   - 全部読み終わると `h_commit` = `zmk_ble_complete_startup()` が呼ばれます。
3. `zmk_ble_complete_startup()` はコールバックを登録します（`bt_conn_cb_register`、`bt_conn_auth_cb_register`、`bt_conn_auth_info_cb_register`）。その後 `update_advertising()` でアドバタイズを開始します。

**なぜ settings の commit 後にアドバタイズするのか**: 保存済みのアクティブプロファイルを読む前にアドバタイズすると、プロファイルが空きかどうかを誤判定するからです。

`connected()` / `disconnected()` は `info.role != BT_CONN_ROLE_PERIPHERAL` のとき何もしません。左手は**同時に 2 つの役割**を持ちます。PC に対しては Peripheral、右手に対しては Central です。右手との接続は `split/bluetooth/central.c` が処理します。

```mermaid
flowchart LR
    subgraph Left["左手 nRF52840"]
        direction TB
        BLEc["ble.c<br/>(PC 向け: Peripheral ロール)"]
        HOG["hog.c<br/>HID Service"]
        CEN["split/bluetooth/central.c<br/>(右手向け: Central ロール)"]
        STACK["Zephyr BT Host + BT_CTLR"]
        BLEc --- STACK
        HOG --- STACK
        CEN --- STACK
    end
    PC1["PC/スマホ ×最大5<br/>(プロファイル0–4)"] <-->|"HOGP"| STACK
    R["右手<br/>(peripheral)"] <-->|"split サービス"| STACK
```

---

## 7. トラブルシューティング

| 症状 | 原因の候補 | 対処 |
|---|---|---|
| 新しい PC とペアリングできない | アクティブプロファイルが使用中（`PAIR_NOT_ALLOWED`） | `BT_SEL` で空きプロファイルへ移るか、`BT_CLR` |
| 以前つながっていた PC に再接続できない | PC 側だけ鍵を削除した／キーボード側だけ鍵を削除した | 両側の鍵を消して再ペアリング（キーボードは `BT_CLR`、PC は「デバイスの削除」） |
| どうしても直らない | NVS 内の鍵や設定の不整合 | `settings-reset.uf2` で設定領域を全消去（[Step 16](./step16_storage_nvs_settings.md)） |
| 入力がときどき遅れる/抜ける | 2.4 GHz の混雑、USB 3.0 ポートのノイズ、距離 | レシーバ位置の変更、USB 3.0 から離す |
| 電池残量が OS に出ない | `CONFIG_BT_BAS=n` | 仕様。必要なら `=y` にしてビルドし、電力と互換性を確認 |
| 右手が動かない（左手は動く） | スプリット接続の問題 | [Step 15](./step15_split_architecture.md) のトラブルシュート |

---

## 8. BLE スニッフィング（nRF Sniffer for Bluetooth LE + Wireshark）

### 8.1 準備するもの

- nRF52840 Dongle（PCA10059）または nRF52840 DK などのスニファ用ボード
- Nordic の **nRF Sniffer for Bluetooth LE** ファームウェアと Wireshark 用 extcap プラグイン
- Wireshark（3.x 以降）

### 8.2 手順の概略

1. スニファ用ボードに nRF Sniffer ファームウェアを書き込みます（Dongle は nRF Connect for Desktop の Programmer で書けます）。
2. Wireshark の extcap フォルダにプラグインを配置し、Python の依存パッケージ（`requirements.txt`）を入れます。
3. Wireshark を起動し、インタフェース「nRF Sniffer for Bluetooth LE」を選んでキャプチャを開始します。
4. デバイス一覧から `Adv360 Pro` を選ぶと、そのデバイスの接続に追従します。

### 8.3 何が見えるか / 見えないか

- **見える**:
  - `ADV_IND`（Flags、Appearance 0x03C1、UUID16 0x1812/0x180F、Complete Local Name "Adv360 Pro"）
  - `CONNECT_IND`（接続間隔・レイテンシ・タイムアウト・チャネルマップ）
  - SMP の Pairing Request/Response（`AuthReq` の SC ビット、IO Capability）
- **見えない**: LESC で暗号化された後の ATT パケット（HID レポートの中身）。LESC では受動的な盗聴で LTK を得られないためです。
  - デバッグ目的で見たいなら、Zephyr の `CONFIG_BT_USE_DEBUG_KEYS`（SC デバッグ鍵）を使う方法があります。**セキュリティを無効化する設定なので、検証用ビルド以外で使ってはいけません**。

### 8.4 便利な Wireshark 表示フィルタ

| フィルタ | 用途 |
|---|---|
| `btle.advertising_header.pdu_type == 0x00` | ADV_IND のみ |
| `btle.advertising_header.pdu_type == 0x05` | CONNECT_IND（接続パラメータを読む） |
| `btsmp` | ペアリング（SMP） |
| `btatt` | ATT（暗号化前のみ中身が見える） |
| `btle.control_opcode` | LL 制御 PDU（接続パラメータ更新、PHY 更新、暗号化開始など） |

---

## 図解: 1 打鍵が PC に届くまで（BLE 経路）

```mermaid
sequenceDiagram
    participant KS as kscan (左手)
    participant EM as イベントマネージャ
    participant HID as hid.c / endpoints.c
    participant HOG as hog.c (hog_work_q)
    participant LL as BT_CTLR Link Layer
    participant PC as ホスト
    KS->>EM: position_state_changed
    EM->>HID: keycode_state_changed → レポート更新
    HID->>HOG: zmk_hog_send_keyboard_report()<br/>k_msgq_put → k_work_submit
    HOG->>LL: bt_gatt_notify_cb(attrs[5])
    Note over LL: 次の Connection Event まで待つ<br/>(最大で接続間隔 1 回分)
    LL->>PC: LL Data PDU (暗号化済み ATT Handle Value Notification)
    PC-->>LL: ACK (次イベントの SN/NESN)
```

---

## ハンズオン

### 課題 1: ビルド後の BLE 設定を確認する

```bash
make left
grep -E 'CONFIG_BT_(CTLR_TX_PWR|BAS|SMP_SC_PAIR_ONLY|MAX_CONN|MAX_PAIRED|CTLR_PHY_2M|PERIPHERAL_PREF)' build/left/zephyr/.config
```

期待結果:
- `CONFIG_BT_CTLR_TX_PWR_PLUS_8=y`
- `CONFIG_BT_MAX_PAIRED=6`
- `CONFIG_BT_SMP_SC_PAIR_ONLY=y`
- `# CONFIG_BT_BAS is not set`
- `CONFIG_BT_PERIPHERAL_PREF_MIN_INT=6` など

コンテナ内でビルドする場合のパスは [Step 09](./step09_build_env_docker_ci.md) を参照してください。

### 課題 2: アドバタイズを観察する

スマホの BLE スキャナアプリ（nRF Connect for Mobile など）で `Adv360 Pro` を探し、次を確認します。

- Appearance が Keyboard（961）であること
- Service UUID に 0x1812 と 0x180F があること
- アドバタイズ間隔が 100〜150 ms 程度であること

キーボードを PC に接続中のプロファイルで使っているときは、アドバタイズは止まります。空きプロファイルを `BT_SEL` で選ぶと、アドバタイズが再開します。この変化も観察してください。

### 課題 3: プロファイルの挙動実験

1. `Mod` + `BT_SEL 2`（空きの想定）に切り替え、新しい端末とペアリングします。
2. `BT_SEL 0`（既存 PC）に戻し、既存 PC で入力できることを確認します。
3. 使用中のプロファイル 0 のまま、別の端末からペアリングを試みます。失敗することを確認します（`auth_pairing_accept` の拒否）。

### 課題 4（発展）: 送信電力の変更

左 defconfig の `CONFIG_BT_CTLR_TX_PWR_PLUS_8=y` を `CONFIG_BT_CTLR_TX_PWR_0=y` に変えてビルドします。到達距離と電池の持ちの変化を比べます。

- 必ず元に戻せるよう、git で差分を管理してください。
- 書き込み手順は [Step 19](./step19_bootloader_flashing.md) を参照してください。

### 課題 5（発展）: スニッフィング

8 章の手順で `CONNECT_IND` をキャプチャし、PC が選んだ接続間隔（`Interval` × 1.25 ms）、`Latency`、`Timeout` を読み取ります。Windows、macOS、iOS などで値がどう違うか比較してください。

---

## 理解度チェック

**Q1.** BLE のアドバタイズに使われるチャネル番号と、本ビルドの左手のアドバタイズ間隔はいくつか。

<details><summary>解答</summary>

チャネル 37（2402 MHz）、38（2426 MHz）、39（2480 MHz）。左手（`ble.c` の `ZMK_ADV_CONN_NAME`）は `BT_GAP_ADV_FAST_INT_MIN_2`〜`MAX_2` で、100〜150 ms 間隔です。
</details>

**Q2.** プロファイルが 0–4 の 5 個になる理由を Kconfig から説明せよ。

<details><summary>解答</summary>

split central では `Kconfig.defaults` により `BT_MAX_PAIRED=6` です。そこから右手用の `ZMK_SPLIT_BLE_CENTRAL_PERIPHERALS=1` を引いた値が `ZMK_BLE_PROFILE_COUNT` になるため、6 − 1 = 5 個です。
</details>

**Q3.** 使用中のプロファイルに別の PC からペアリングしようとすると、どの関数で何が返されるか。例外的に許可されるのはどんな場合か。

<details><summary>解答</summary>

`auth_pairing_accept()` が `BT_SECURITY_ERR_PAIR_NOT_ALLOWED` を返します。例外は `CONFIG_BT_SMP_ALLOW_UNAUTH_OVERWRITE` が有効（本ビルドは `ZMK_BLE_EXPERIMENTAL_SEC` の imply で有効）で、かつ接続元アドレスがプロファイルに登録済みのアドレスと一致する場合です（同じホストの再ペアリング）。
</details>

**Q4.** `hog.c` で `bt_gatt_notify_cb()` が `-EPERM` を返したとき、何をしているか。それはなぜ必要か。

<details><summary>解答</summary>

`bt_conn_set_security(conn, BT_SECURITY_L2)` で暗号化を要求します。HID の Input Report は `BT_GATT_PERM_READ_ENCRYPT` で、CCC も暗号化必須です。このため、暗号化されていないリンクでは通知できないからです。
</details>

**Q5.** 左 defconfig の `CONFIG_BT_BAS=n` の影響と、アドバタイズデータとの食い違いを説明せよ。

<details><summary>解答</summary>

Battery Service（0x180F）が GATT に存在しないため、OS に電池残量が表示されません。それでも `ble.c` の `zmk_ble_ad[]` には UUID16 0x180F が載ったままなので、「広告上は BAS がある」状態です。接続後の GATT 探索で無いことがわかるため、通常は大きな問題にはなりません。
</details>

---

## 参考資料

- ZMK フォーク: [`app/src/ble.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/ble.c)、[`app/src/hog.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/hog.c)、[`app/src/behaviors/behavior_bt.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/behaviors/behavior_bt.c)、[`app/Kconfig`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/Kconfig)
- Zephyr: [`subsys/bluetooth/host/keys.c`](https://github.com/zmkfirmware/zephyr/blob/v3.5.0%2Bzmk-fixes/subsys/bluetooth/host/keys.c)、[`subsys/bluetooth/host/settings.c`](https://github.com/zmkfirmware/zephyr/blob/v3.5.0%2Bzmk-fixes/subsys/bluetooth/host/settings.c)、[`include/zephyr/bluetooth/gap.h`](https://github.com/zmkfirmware/zephyr/blob/v3.5.0%2Bzmk-fixes/include/zephyr/bluetooth/gap.h)
- 本リポジトリ: [`adv360_left_defconfig`](../../config/boards/arm/adv360/adv360_left_defconfig)、[`Kconfig.defconfig`](../../config/boards/arm/adv360/Kconfig.defconfig)、[`adv360.keymap`](../../config/adv360.keymap)
- ZMK ドキュメント: [Bluetooth Behavior](https://zmk.dev/docs/keymaps/behaviors/bluetooth)、[Bluetooth 設定](https://zmk.dev/docs/config/bluetooth)、[Connection トラブルシュート](https://zmk.dev/docs/troubleshooting/connection-issues)
- Zephyr ドキュメント: [Bluetooth](https://docs.zephyrproject.org/3.5.0/connectivity/bluetooth/index.html)
- Bluetooth SIG: [HID over GATT Profile](https://www.bluetooth.com/specifications/specs/hid-over-gatt-profile-1-0/)
- Nordic: [nRF Sniffer for Bluetooth LE](https://www.nordicsemi.com/Products/Development-tools/nRF-Sniffer-for-Bluetooth-LE)

## 次のステップ

- [Step 15: 左右スプリット通信と Kinesis の拡張](./step15_split_architecture.md) へ進み、左手が「もう 1 つの BLE 接続」で右手とどう話しているかを学びます。
