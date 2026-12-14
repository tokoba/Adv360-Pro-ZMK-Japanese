# Step 13: USB HID ― レポートディスクリプタと日本語キーの届き方

> 前提: [Step12](./step12_zmk_keymap_behaviors.md)（キーマップとビヘイビア） / 所要時間目安: 4時間 / 難易度: ★★★★☆

## 学習目標

- Zephyr 3.5 の**旧 USB デバイススタック**（`usb_dc_nrfx` + HID クラス）と、ZMK の `usb.c` / `usb_hid.c` の役割分担を説明できる
- `app/include/zmk/hid.h` のレポートディスクリプタを 1 行ずつ読み、キーボード・LED・Consumer・マウスの各レポートのバイト構成を書ける
- 6KRO（boot / HKRO）と NKRO ビットマップの違い、そして **`CONFIG_ZMK_HID_KEYBOARD_EXTENDED_REPORT` がないと INT1〜INT5 が送れない理由**をコードで説明できる
- `endpoints.c` が USB と BLE のどちらに送るかを決めるロジックを説明できる
- VID/PID・HID usage（INT1〜5 = 0x87〜0x8B、LANG1〜5 = 0x90〜0x94）を実機のディスクリプタダンプで確認できる

---

## 1. 概念: USB HID のおさらい

USB HID（Human Interface Device）クラスでは、デバイスがホストに対して次の 2 つを提供します。

1. **レポートディスクリプタ**: 「これから送るデータは、何ビット目が何の意味か」を記述した表です。ホストは接続時に一度だけ読み込みます。
2. **レポート**: 実際の状態データです。キーボードの場合は Interrupt IN エンドポイントで送られ、ホストは `bInterval` ごとにポーリングします。

```
ホスト (Windows/macOS/Linux)                 デバイス (Adv360 左モジュール)
  ── GET_DESCRIPTOR(Device) ───────────────▶  VID=0x29EA PID=0x0362
  ── GET_DESCRIPTOR(Configuration) ────────▶  Interface: HID, EP 0x81 IN
  ── SET_CONFIGURATION ─────────────────────▶  USB_DC_CONFIGURED
  ── GET_DESCRIPTOR(HID Report) ───────────▶  zmk_hid_report_desc[]
  ◀── Interrupt IN (1ms 毎ポーリング) ───────  [01 mods 00 bitmap…]（22 バイト）
  ── SET_REPORT(Output, ID=1) ──────────────▶  LED: CapsLock/Kana など
```

HID は「**キーの位置（usage ID）**」を送るのであって、「文字」を送るわけではありません。usage ID を文字に変換するのは、OS のキーボードレイアウト（US/JIS）です（[Step12](./step12_zmk_keymap_behaviors.md) 8 章）。

---

## 2. 仕組み: Zephyr 3.5 の USB スタック

### 2.1 レイヤー構成

```
┌──────────────────────────────────────────────────────┐
│ ZMK: hid.c（レポートを作る）/ endpoints.c（送信先選択）│
├──────────────────────────────────────────────────────┤
│ ZMK: usb_hid.c（HID デバイス登録・送信）/ usb.c（状態監視）│
├──────────────────────────────────────────────────────┤
│ Zephyr: subsys/usb/device/class/hid/core.c            │ ← HID クラス
│ Zephyr: subsys/usb/device/usb_device.c                │ ← 旧デバイススタック
├──────────────────────────────────────────────────────┤
│ Zephyr: drivers/usb/device/usb_dc_nrfx.c              │ ← nRF52840 USBD ドライバ
├──────────────────────────────────────────────────────┤
│ nrfx: nrfx_usbd.c → ハードウェア USBD ペリフェラル     │
└──────────────────────────────────────────────────────┘
```

Zephyr 3.5 には、新しい "device_next"（UDC）スタックもあります。しかし ZMK は、`app/Kconfig` で `select USB_DEVICE_STACK`（旧スタック）を使っています。

```kconfig
config ZMK_USB
    bool "USB"
    depends on (!ZMK_SPLIT || (ZMK_SPLIT && ZMK_SPLIT_ROLE_CENTRAL))
    select USB
    select USB_DEVICE_STACK
    select USB_DEVICE_HID

if ZMK_USB
config USB_NUMOF_EP_WRITE_RETRIES
    default 10
config USB_HID_POLL_INTERVAL_MS
    default 1
```

- **`ZMK_USB` はセントラル（左）でしか有効にできません**。右モジュールを USB に接続しても、充電されるだけで HID デバイスとしては認識されないと考えられます（推定・要実機確認。USB ログを有効にしたビルドは除く）。
- Zephyr の既定値では `USB_HID_POLL_INTERVAL_MS` が 9 ですが、ZMK は **1ms** に上書きしています。Full-Speed の Interrupt エンドポイントでは、`bInterval=1` が最速（1kHz）です。
- `HID_INTERRUPT_EP_MPS`（エンドポイントの最大パケットサイズ）は Zephyr の既定値 16 のままです。このボードのキーボードレポート（22 バイト、後述）は 16 を超えるため、2 パケットに分けて送られると推定されます（`usb_dc_nrfx.c` 側の分割処理。**推定・要実機確認**。USB アナライザで確認できます）。

### 2.2 nRF USBD ドライバ（`usb_dc_nrfx.c`）

[`drivers/usb/device/usb_dc_nrfx.c`](https://github.com/zmkfirmware/zephyr/blob/v3.5.0%2Bzmk-fixes/drivers/usb/device/usb_dc_nrfx.c) は `DT_DRV_COMPAT nordic_nrf_usbd` のドライバです。`usb_dc_ep_write()` は、前の書き込みが完了していなければ `-EAGAIN` を返します。旧スタックの `usb_write()` は、`CONFIG_USB_NUMOF_EP_WRITE_RETRIES` 回（ZMK では 10 回）まで再試行します。

### 2.3 Zephyr HID クラス（`core.c`）

[`subsys/usb/device/class/hid/core.c`](https://github.com/zmkfirmware/zephyr/blob/v3.5.0%2Bzmk-fixes/subsys/usb/device/class/hid/core.c) では、次のことが行われます。

- インターフェースディスクリプタを作ります。`bInterfaceClass=0x03`（HID）、`bInterfaceSubClass` は boot プロトコル有効時に 1、それ以外は 0 です。
- `hid_int_ep_write()` は、構成済み（configured）かつサスペンドしていない場合だけ `usb_write()` を呼びます。そうでなければ `-EAGAIN` を返します。
- `GET_REPORT` / `SET_REPORT` / `SET_PROTOCOL` などのクラスリクエストは、ZMK が登録した `hid_ops` のコールバックに渡されます。

デバイス名は `CONFIG_USB_HID_DEVICE_NAME`（既定 `"HID"`）に `_0` を付けた `"HID_0"` です。

---

## 3. 仕組み: ZMK の `usb.c` と `usb_hid.c`

### 3.1 `usb.c`: USB 状態の監視

```c
void usb_status_cb(enum usb_dc_status_code status, const uint8_t *params) {
    if (status == USB_DC_SOF) { return; }     // 1ms 毎に来るので無視
    usb_status = status;
    if (zmk_usb_get_conn_state() == ZMK_USB_CONN_HID) {
        is_configured |= usb_status == USB_DC_CONFIGURED;
    } else {
        is_configured = false;
    }
    k_work_submit(&usb_status_notifier_work);  // → raise_zmk_usb_conn_state_changed
};
```

| `usb_dc_status_code` | `zmk_usb_conn_state` |
|----------------------|----------------------|
| SUSPEND / CONFIGURED / RESUME / CLEAR_HALT / SOF | `ZMK_USB_CONN_HID` |
| DISCONNECTED / UNKNOWN | `ZMK_USB_CONN_NONE` |
| その他（RESET / CONNECTED / ERROR …） | `ZMK_USB_CONN_POWERED`（給電のみ） |

`zmk_usb_is_hid_ready()` は「HID 状態であり、かつ一度 CONFIGURED になった」ときに真になります。`usb_conn_state_changed` イベントは、endpoints（送信先の切り替え）、activity（スリープの抑制）、バッテリー表示などが購読しています。
初期化は `SYS_INIT(zmk_usb_init, APPLICATION, CONFIG_ZMK_USB_INIT_PRIORITY=94)` で、ここで `usb_enable(usb_status_cb)` を呼びます。

### 3.2 `usb_hid.c`: HID デバイスの登録と送信

```c
static int zmk_usb_hid_init(void) {
    hid_dev = device_get_binding("HID_0");
    usb_hid_register_device(hid_dev, zmk_hid_report_desc, sizeof(zmk_hid_report_desc), &ops);
#if IS_ENABLED(CONFIG_ZMK_USB_BOOT)
    usb_hid_set_proto_code(hid_dev, HID_BOOT_IFACE_CODE_KEYBOARD);
#endif
    usb_hid_init(hid_dev);
    return 0;
}
SYS_INIT(zmk_usb_hid_init, APPLICATION, CONFIG_ZMK_USB_HID_INIT_PRIORITY);   // 95
```

送信処理は次のとおりです。

```c
static int zmk_usb_hid_send_report(const uint8_t *report, size_t len) {
    switch (zmk_usb_get_status()) {
    case USB_DC_SUSPEND:
        return usb_wakeup_request();          // ホストを起こす（このレポート自体は送らない）
    case USB_DC_ERROR: case USB_DC_RESET: case USB_DC_DISCONNECTED: case USB_DC_UNKNOWN:
        return -ENODEV;
    default:
        k_sem_take(&hid_sem, K_MSEC(30));     // 前回の IN 転送完了（in_ready_cb）を最大 30ms 待つ
        int err = hid_int_ep_write(hid_dev, report, len, NULL);
        if (err) { k_sem_give(&hid_sem); }
        return err;
    }
}
```

- PC がスリープ（USB サスペンド）中にキーを押すと、**リモートウェイクアップ**を要求します。そのキーの押下自体は送られません（推定。ウェイク後の次のキー操作から入力されます）。
- `hid_sem` は「前の転送が終わったら give する」セマフォです。キーを連打しても、転送中のレポートを上書きしないようにしています。

`hid_ops` のコールバックは次のとおりです。

| コールバック | 動作 |
|--------------|------|
| `int_in_ready` | `k_sem_give(&hid_sem)` |
| `get_report` | INPUT の ID 1（キーボード）または ID 2（Consumer）の現在の状態を返す。FEATURE はスムーズスクロール有効時のみ |
| `set_report` | OUTPUT の ID 1 = LED レポート。長さが `sizeof(struct zmk_hid_led_report)`（2 バイト）であれば `zmk_hid_indicators_process_report()` |
| `protocol_change` | `CONFIG_ZMK_USB_BOOT` 有効時のみ（このボードでは無効） |

---

## 4. 仕組み: レポートディスクリプタ（`hid.h`）

[`app/include/zmk/hid.h`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/include/zmk/hid.h) の `zmk_hid_report_desc[]` を、このボードの設定（左の defconfig）で展開すると次のようになります。

```
CONFIG_ZMK_HID_REPORT_TYPE_NKRO=y
CONFIG_ZMK_HID_KEYBOARD_EXTENDED_REPORT=y   # フォーク独自 → NKRO_EXTENDED_REPORT を select
CONFIG_ZMK_HID_CONSUMER_REPORT_USAGES_BASIC=y
CONFIG_ZMK_HID_INDICATORS=y
CONFIG_ZMK_POINTING=y
（CONFIG_ZMK_USB_BOOT は未設定）
```

### 4.1 キーボード（Report ID 1）

```c
HID_USAGE_PAGE(HID_USAGE_GEN_DESKTOP), HID_USAGE(HID_USAGE_GD_KEYBOARD),
HID_COLLECTION(HID_COLLECTION_APPLICATION),
  HID_REPORT_ID(0x01),
  // 修飾キー 8bit（LeftControl 0xE0 〜 Right GUI 0xE7）
  HID_USAGE_PAGE(HID_USAGE_KEY), HID_USAGE_MIN8(0xE0), HID_USAGE_MAX8(0xE7),
  HID_LOGICAL_MIN8(0), HID_LOGICAL_MAX8(1), HID_REPORT_SIZE(1), HID_REPORT_COUNT(8),
  HID_INPUT(Data,Var,Abs),
  // 予約 1 バイト
  HID_REPORT_SIZE(8), HID_REPORT_COUNT(1), HID_INPUT(Const,Var,Abs),
  // ── CONFIG_ZMK_HID_INDICATORS ──
  HID_USAGE_PAGE(HID_USAGE_LED), HID_USAGE_MIN8(NUM_LOCK=1), HID_USAGE_MAX8(KANA=5),
  HID_REPORT_SIZE(1), HID_REPORT_COUNT(5), HID_OUTPUT(Data,Var,Abs),
  HID_REPORT_SIZE(3), HID_REPORT_COUNT(1), HID_OUTPUT(Const,Var,Abs),
  // ── NKRO ビットマップ ──
  HID_USAGE_PAGE(HID_USAGE_KEY),
  HID_LOGICAL_MIN8(0), HID_LOGICAL_MAX8(1),
  HID_USAGE_MIN8(0x00), HID_USAGE_MAX8(ZMK_HID_KEYBOARD_NKRO_MAX_USAGE),
  HID_REPORT_SIZE(1), HID_REPORT_COUNT(ZMK_HID_KEYBOARD_NKRO_MAX_USAGE + 1),
  HID_INPUT(Data,Var,Abs),
HID_END_COLLECTION,
```

`ZMK_HID_KEYBOARD_NKRO_MAX_USAGE` の決め方は次のとおりです。

```c
#if IS_ENABLED(CONFIG_ZMK_HID_KEYBOARD_NKRO_EXTENDED_REPORT)
#define ZMK_HID_KEYBOARD_NKRO_MAX_USAGE HID_USAGE_KEY_KEYBOARD_LANG8      // 0x97
#else
#define ZMK_HID_KEYBOARD_NKRO_MAX_USAGE HID_USAGE_KEY_KEYPAD_EQUAL        // 0x67
#endif
```

構造体は次のようになっています。

```c
struct zmk_hid_keyboard_report_body {
    zmk_mod_flags_t modifiers;                                       // 1
    uint8_t _reserved;                                               // 1
    uint8_t keys[DIV_ROUND_UP(ZMK_HID_KEYBOARD_NKRO_MAX_USAGE + 1, 8)];
} __packed;
struct zmk_hid_keyboard_report { uint8_t report_id; struct zmk_hid_keyboard_report_body body; } __packed;
```

| 設定 | 最大 usage | bitmap のバイト数 | レポート全体（ID 込み） |
|------|-----------|-------------------|------------------------|
| NKRO（EXTENDED なし） | 0x67 (Keypad =) | ⌈104/8⌉ = 13 | 1+1+1+13 = **16** |
| **NKRO + EXTENDED（このボード）** | 0x97 (LANG8) | ⌈152/8⌉ = 19 | 1+1+1+19 = **22** |
| HKRO（6 キー） | 0xFF | 6（配列） | 1+1+1+6 = 9 |
| Boot（`ZMK_USB_BOOT`） | – | 6（配列） | 8（ID なし） |

### 4.2 なぜ EXTENDED が日本語キーに必須なのか

`hid.c` の NKRO 版 `select_keyboard_usage()` は次のようになっています。

```c
static inline int select_keyboard_usage(zmk_key_t usage) {
    if (usage > ZMK_HID_KEYBOARD_NKRO_MAX_USAGE) {
        return -EINVAL;
    }
    ...
    TOGGLE_KEYBOARD(usage, 1);   // WRITE_BIT(keyboard_report.body.keys[usage / 8], usage % 8, 1)
```

INT1〜INT5（0x87〜0x8B）は 0x67 より大きいので、EXTENDED がないと **`-EINVAL` になり、ビットが立たず、何も送られません**。F13〜F24（0x68〜0x73）、LANG1〜8（0x90〜0x97）も同じです。

> 注意: Kconfig のヘルプには「**Android とは現状互換性がなく、入力されなくなる**」（`Please note this is not compatible with Android currently and you will get no input`）と書かれています。Android 端末で使う場合は、EXTENDED を外したビルドが必要になります（その場合、INT 系のキーは使えません）。

> 注意: CLAUDE.md には「NKRO 有効化: `CONFIG_ZMK_HID_KEYBOARD_EXTENDED_REPORT=y`」と書かれていますが、NKRO を有効にしているのは `CONFIG_ZMK_HID_REPORT_TYPE_NKRO=y` です。`ZMK_HID_KEYBOARD_EXTENDED_REPORT` は**フォーク独自**のシンボルで、upstream の `ZMK_HID_KEYBOARD_NKRO_EXTENDED_REPORT` を select するためのラッパーです。

### 4.3 LED（出力レポート、Report ID 1）

ホストから SET_REPORT で送られてくる 1 バイトのビットは、次のとおりです。

| bit | usage（LED page 0x08） | 意味 | Kinesis の LED |
|----:|------------------------|------|----------------|
| 0 | 0x01 Num Lock | NumLock | 右モジュール `pixels[2]` |
| 1 | 0x02 Caps Lock | CapsLock | 左モジュール `pixels[0]` |
| 2 | 0x03 Scroll Lock | ScrollLock | 右モジュール `pixels[1]` |
| 3 | 0x04 Compose | – | – |
| 4 | 0x05 Kana | かなロック（JIS のかな入力 LED） | なし |

`hid_indicators.c` は、この値をエンドポイント（USB / BLE プロファイル）ごとに保存し、`hid_indicators_changed` を発行します。それを `rgb_underglow.c` が受け取って LED を点灯させます（[Step18](./step18_lighting_kinesis.md)）。

### 4.4 Consumer（Report ID 2）

`CONFIG_ZMK_HID_CONSUMER_REPORT_USAGES_BASIC=y` の場合、8bit の配列で `CONFIG_ZMK_HID_CONSUMER_REPORT_SIZE`（既定 6）個の usage を送ります（usage 0x00〜0xFF）。音量 `C_VOL_UP`（0xE9）などは範囲内ですが、0x100 以上の AL/AC 系（例: `C_AL_CALCULATOR` 0x192）は送れません。必要なら `..._USAGES_FULL`（16bit、〜0xFFF）に変更します。レポートのサイズは 1+6 = **7 バイト**です。

### 4.5 マウス（Report ID 3、`CONFIG_ZMK_POINTING=y`）

```c
struct zmk_hid_mouse_report_body {
    zmk_mouse_button_flags_t buttons;   // 5 ボタン + 3bit パディング
    int16_t d_x;  int16_t d_y;          // 相対移動
    int16_t d_scroll_y;                 // Wheel
    int16_t d_scroll_x;                 // AC Pan（Consumer page）
} __packed;
```

レポートのサイズは 1+1+8 = **10 バイト**です。`macros.dtsi` の `Double_Click`（`&mkp MB1`）を使うと、このレポートが送られます。コメントにある "Some OSes ignore pointer devices without X/Y data." のとおり、ボタンしか使わない場合でも X/Y を記述しています。

---

## 5. 仕組み: エンドポイント選択（USB か BLE か）

[`app/src/endpoints.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/endpoints.c) の処理は次のとおりです。

```c
static enum zmk_transport get_selected_transport(void) {
    if (is_ble_ready()) {
        if (is_usb_ready()) {
            return preferred_transport;    // 両方使える → 優先設定（初期値 USB）
        }
        return ZMK_TRANSPORT_BLE;
    }
    if (is_usb_ready()) {
        return ZMK_TRANSPORT_USB;
    }
    return DEFAULT_TRANSPORT;              // どちらも未接続 → BLE（ZMK_BLE 有効時）
}
```

- `preferred_transport` は `&out OUT_USB` / `&out OUT_BLE` で変更でき、設定 `endpoints/preferred` に保存されます。ただし、**このキーマップには `&out` がありません**。そのため初期値の USB のまま（または Studio などで以前に保存された値）になり、USB ケーブルでデータ接続している間は USB が優先されます。
- 切り替えるときは、古いエンドポイントへ「全キーを離した」レポートを送ってから切り替えます（キーが押されたままになるのを防ぐため）。
- BLE の場合は `zmk_hog_send_keyboard_report(&report->body)` のように**body だけ**を渡します。BLE HOG では Report ID を GATT の Report Reference ディスクリプタで表すためです（[Step14](./step14_ble_wireless.md)）。

---

## 6. 実物: このボードの USB ID と日本語キーの usage

### 6.1 USB ID

| 項目 | ZMK の既定値 | このボード（`adv360_left_defconfig`） |
|------|-------------|--------------------------------------|
| VID | 0x1D50（`app/Kconfig` の `USB_DEVICE_VID` 既定値） | **0x29EA**（Kinesis） |
| PID | 0x615E | **0x0362** |
| Manufacturer | "ZMK Project" | **"Kinesis Corporation"** |
| Product | `ZMK_KEYBOARD_NAME` | **"Adv360 Pro"**（`Kconfig.defconfig`） |

### 6.2 日本語関連の HID usage（Keyboard page 0x07）

| usage | ZMK 名（別名） | JIS キー | Windows（JIS ドライバ） | macOS（JIS 配列選択時） | Linux（jp106 / xkb） |
|------:|---------------|----------|------------------------|------------------------|---------------------|
| 0x87 | INT1 (INT_RO) | ろ \\ _ | \\ _ | \_（＼）※ | `AB11`（backslash/underscore） |
| 0x88 | INT2 (INT_KATAKANAHIRAGANA) | カタカナ/ひらがな | IME かな切り替え | （要実機確認） | Hiragana_Katakana |
| 0x89 | INT3 (INT_YEN) | ¥ \| | ¥ \| | ¥ \| | `AE13`（yen/bar） |
| 0x8A | INT4 (INT_HENKAN) | 変換 | 変換（再変換・IME ON） | （要実機確認） | Henkan |
| 0x8B | INT5 (INT_MUHENKAN) | 無変換 | 無変換 | （要実機確認） | Muhenkan |
| 0x90 | LANG1 | かな（Mac） | ハングル/英数（韓国語用） | **かな** | Hangul |
| 0x91 | LANG2 | 英数（Mac） | 漢字（韓国語用） | **英数** | Hangul_Hanja |
| 0x92 | LANG3 | カタカナ | – | – | Katakana |
| 0x93 | LANG4 | ひらがな | – | – | Hiragana |
| 0x94 | LANG5 | 半角/全角 | – | – | Zenkaku_Hankaku |
| 0x35 | GRAVE | 半角/全角 | **半角/全角** | （JIS 配列では無視される場合あり） | Zenkaku_Hankaku |
| 0x39 | CAPS | 英数 | 英数（Shift で CapsLock） | Caps Lock | Eisu_toggle / Caps |

※ macOS / Linux の列は、一般的な HID → OS キーコード対応表から推定したものです。**すべて要実機確認**です。特に macOS では、IME の切り替えに LANG1/LANG2（Mac の「かな」「英数」キー）を使うのが一般的です。このキーマップには LANG1/LANG2 が含まれていないので、macOS で日本語入力を切り替えるには、OS 側でショートカットを設定するか、キーマップに `&kp LANG1` / `&kp LANG2` を追加する必要があります（後者は EXTENDED により送信可能です）。

---

## コードリーディング

### 課題 A: レポートのバイト列を手で組み立てる

**左手で `Shift` を押しながら INT1（position 53、右手）を押した**ときの、USB キーボードレポート（22 バイト）を書いてみましょう。

<details><summary>解答</summary>

- byte0: Report ID = `0x01`
- byte1: modifiers = Left Shift = bit1 → `0x02`
- byte2: reserved `0x00`
- byte3〜21: bitmap。usage 0x87 = 135 → keys[135/8 = 16] の bit (135%8 = 7) → `keys[16] = 0x80`。keys[0] は byte3 にあたるので、keys[16] は **byte19**

```
01 02 00  00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 80 00 00
```
JIS 配列の OS では `_`（アンダースコア）が入力されます。
</details>

### 課題 B: `hid_int_ep_write` の呼び出し条件

`core.c` の `hid_int_ep_write()` を読み、`hid_ep_data` の `configured` / `suspended` を確認している箇所を見つけてください。

### 課題 C: BLE と USB でディスクリプタが共通であること

[`app/src/hog.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/hog.c) の Report Map 特性が `zmk_hid_report_desc` を返していることを確認してください。USB と BLE で**同じ**ディスクリプタが使われています。

---

## 図解

### シーケンス: 接続から最初のキー入力まで

```mermaid
sequenceDiagram
    participant H as ホスト PC
    participant D as usb_dc_nrfx
    participant S as Zephyr USB stack / HID core
    participant U as ZMK usb.c
    participant UH as ZMK usb_hid.c
    participant E as endpoints.c
    Note over UH,S: SYS_INIT APPLICATION 94: usb_enable / 95: usb_hid_register_device + usb_hid_init
    H->>D: バスリセット
    D->>U: USB_DC_RESET → POWERED
    H->>S: GET_DESCRIPTOR (Device/Config/String)
    H->>S: SET_CONFIGURATION(1)
    S->>U: USB_DC_CONFIGURED → is_configured = true
    U->>E: usb_conn_state_changed (HID)
    E->>E: get_selected_transport() → USB
    H->>S: GET_DESCRIPTOR (HID Report) → zmk_hid_report_desc
    H->>UH: SET_REPORT(Output ID1) = LED 状態
    UH->>E: zmk_hid_indicators_process_report
    Note over H,D: 以後、1ms ごとに Interrupt IN をポーリング
    E->>UH: zmk_usb_hid_send_keyboard_report()
    UH->>S: hid_int_ep_write(22 バイト)
    S->>D: usb_write → usb_dc_ep_write
    D-->>H: IN トランザクション
    D->>UH: in_ready_cb → k_sem_give
```

### レポートのレイアウト

```
Keyboard (ID 1, 22 bytes)
┌────┬────┬────┬──────────────────────────────── 19 bytes ───────────────────────────────┐
│ 01 │mods│ 00 │ bit0=usage0x00 … bit151=usage0x97 (INT1=bit135, LANG1=bit144, LANG8=bit151) │
└────┴────┴────┴─────────────────────────────────────────────────────────────────────────┘
LED out (ID 1, 2 bytes)   : [01][ - - - Kana Compose Scroll Caps Num ]
Consumer (ID 2, 7 bytes)  : [02][u0][u1][u2][u3][u4][u5]
Mouse (ID 3, 10 bytes)    : [03][btn][dx L H][dy L H][wheel L H][pan L H]
```

---

## ハンズオン

> ディスクリプタのダンプは**読み取りのみ**の操作です。ファームウェアを書き換える必要はありません。

### ハンズオン 1: Linux で `lsusb -v`

```bash
lsusb -d 29ea:0362 -v 2>/dev/null | less
```

確認するポイントは次のとおりです。
- `idVendor 0x29ea`、`idProduct 0x0362`、`iManufacturer Kinesis Corporation`、`iProduct Adv360 Pro`
- `bInterfaceClass 3 Human Interface Device`、`bInterfaceSubClass 0 No Subclass`（boot プロトコルが無効なため 0）
- `bEndpointAddress 0x81 EP 1 IN`、`wMaxPacketSize 0x0010 1x 16 bytes`、`bInterval 1`
- `Report Descriptors: ** UNAVAILABLE **` と表示される場合は、`sudo` を付けるか、次のハンズオン 2 の方法を使います
- Studio を有効にしたビルドの場合は、CDC ACM のインターフェース（`bInterfaceClass 2 Communications` と `10 CDC Data`）も表示されます（要実機確認）

### ハンズオン 2: Linux で hid-tools / usbhid-dump

```bash
pip install hid-tools
# レポートディスクリプタを解読
sudo hid-decode /sys/class/hidraw/hidrawN/device/report_descriptor
# 実際のレポートを監視（キーを押す）
sudo hid-recorder /dev/hidrawN
# あるいは
sudo usbhid-dump -d 29ea:0362 -e stream
```

`Usage Maximum (151)`（0x97）と `Report Count (152)` が表示されれば、EXTENDED が有効です。INT1 を押したときに、課題 A のバイト列（byte19 = 0x80）が表示されることを確認してください。

### ハンズオン 3: Windows で USB Device Tree Viewer

1. Uwe Sieber 氏の "USB Device Tree Viewer"（UsbTreeView.exe）を入手して起動します。
2. "Adv360 Pro" を選択し、Device Descriptor / Configuration Descriptor / HID Report Descriptor を確認します（HID Report Descriptor は、ツールのバージョンによっては表示されない場合があります）。
3. デバイスマネージャー → キーボード → プロパティ → 詳細 → 「ハードウェア ID」に `HID\VID_29EA&PID_0362&...` と表示されることも確認してください。

### ハンズオン 4: OS 側で日本語キーを確認する

- **Windows**: 設定 → 時刻と言語 → 言語 → 日本語 → キーボードレイアウトを「日本語キーボード (106/109 キー)」にします。メモ帳で position 53/62 を押し、`\`（環境によっては `＼`）と `¥` が入力されることを確認します。
- **Linux**: `xev` または `wev`（Wayland）を実行して position 52/67/68 を押し、`Hiragana_Katakana` / `Henkan_Mode` / `Muhenkan` の keysym が出ることを確認します（`setxkbmap jp` が前提）。
- **macOS**: 「キーボード」設定で配列を JIS にして、Karabiner-EventViewer で各キーの usage を確認します（要実機確認）。

---

## 理解度チェック

**Q1.** このボードのキーボード入力レポートは何バイトですか。また、その内訳を答えてください。

<details><summary>解答</summary>

**22 バイト**です。Report ID 1 + 修飾キー 1 + 予約 1 + NKRO ビットマップ 19 です（最大 usage 0x97 → 152 ビット → 19 バイト）。
</details>

**Q2.** `CONFIG_ZMK_HID_KEYBOARD_EXTENDED_REPORT` を削除してビルドすると、`&kp INT1` を押したときにどうなりますか。コードを根拠に答えてください。

<details><summary>解答</summary>

`ZMK_HID_KEYBOARD_NKRO_MAX_USAGE` が 0x67 になります。`select_keyboard_usage(0x87)` は `usage > 0x67` なので `-EINVAL` を返し、ビットが立ちません。その結果、**何も入力されません**（ディスクリプタ上にもその usage が存在しません）。
</details>

**Q3.** USB と BLE の両方に接続しているとき、どちらにレポートが送られますか。このキーマップで切り替えることはできますか。

<details><summary>解答</summary>

`get_selected_transport()` は、両方が使える場合 `preferred_transport` を返します。初期値は USB です。このキーマップには `&out` がないので、キーで切り替えることはできません（保存済みの設定が BLE なら BLE になります）。
</details>

**Q4.** PC がスリープ中に、キーを押すと何が起きますか。

<details><summary>解答</summary>

USB の状態が `USB_DC_SUSPEND` なので、`zmk_usb_hid_send_report()` は `usb_wakeup_request()` を呼んで**リモートウェイクアップ**を要求します。そのレポート自体は送られません（ホスト側でリモートウェイクアップが許可されている必要があります）。
</details>

**Q5.** macOS で「かな」「英数」に相当する HID usage は何ですか。このキーマップでそれらを送ることはできますか。

<details><summary>解答</summary>

LANG1（0x90）が「かな」、LANG2（0x91）が「英数」です。このキーマップには含まれていませんが、EXTENDED が有効（最大 0x97）なので、`&kp LANG1` / `&kp LANG2` を追加すれば送ることができます。
</details>

---

## 参考資料

- [app/include/zmk/hid.h](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/include/zmk/hid.h)、[app/src/hid.c](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/hid.c)
- [app/src/usb.c](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/usb.c)、[app/src/usb_hid.c](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/usb_hid.c)、[app/src/endpoints.c](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/endpoints.c)、[app/src/hid_indicators.c](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/hid_indicators.c)、[app/src/hog.c](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/hog.c)
- [app/Kconfig](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/Kconfig)（HID / USB メニュー）
- Zephyr: [subsys/usb/device/class/hid/core.c](https://github.com/zmkfirmware/zephyr/blob/v3.5.0%2Bzmk-fixes/subsys/usb/device/class/hid/core.c)、[subsys/usb/device/class/hid/Kconfig](https://github.com/zmkfirmware/zephyr/blob/v3.5.0%2Bzmk-fixes/subsys/usb/device/class/hid/Kconfig)、[drivers/usb/device/usb_dc_nrfx.c](https://github.com/zmkfirmware/zephyr/blob/v3.5.0%2Bzmk-fixes/drivers/usb/device/usb_dc_nrfx.c)
- このリポジトリ: [adv360_left_defconfig](../../config/boards/arm/adv360/adv360_left_defconfig)、[Kconfig.defconfig](../../config/boards/arm/adv360/Kconfig.defconfig)
- USB-IF: [Device Class Definition for HID 1.11](https://www.usb.org/sites/default/files/hid1_11.pdf)、[HID Usage Tables](https://usb.org/document-library/hid-usage-tables-15)
- ツール: [hid-tools](https://gitlab.freedesktop.org/libevdev/hid-tools)、[USB Device Tree Viewer](https://www.uwe-sieber.de/usbtreeview_e.html)

---

## 次のステップ

USB で送られるレポートと、まったく同じディスクリプタが BLE（HID over GATT）でも使われます。次は、ワイヤレス接続の仕組みを学びます。
→ [Step 14: BLE ワイヤレス](./step14_ble_wireless.md)
