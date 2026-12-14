# Step 21: ZMK Studio — リアルタイムキーマップ編集の内部構造

> 前提: [Step12](./step12_zmk_keymap_behaviors.md) / [Step13](./step13_usb_hid.md) / [Step16](./step16_storage_nvs_settings.md)  
> 所要時間目安: 3〜4 時間  
> 難易度: ★★★★☆

**ZMK Studio** は、再ビルドや再書き込みなしで、PC のブラウザやアプリからキーマップを書き換えられる仕組みです。

このリポジトリの「Clique」版ビルドは、Studio に対応しています。README_JA では、GUI での編集手段として ZMK Studio を案内しています。

このステップでは、次の内容をファームウェア側のソースから読み解きます。

- PC とキーボードがどう通信するか（RPC、フレーミング、protobuf）
- 安全のためのロック機構
- 物理レイアウト情報
- 変更が NVS のどこに保存されるか
- 「Restore Stock Settings」で何が起きるか

---

## 学習目標

1. Legacy ビルドと Clique（Studio）ビルドの違いを、CI 定義と Kconfig から説明できる。
2. Studio RPC の層構造（トランスポート → フレーミング → nanopb の protobuf → サブシステムのハンドラ）を図示できる。
3. `&studio_unlock` とロック状態（SECURED / UNSECURED ハンドラ、アイドルタイムアウト）を説明できる。
4. `adv360-layouts.dtsi` の `key_physical_attrs`（w, h, x, y, rot, rx, ry）を読める。
5. キーマップの変更が settings の `keymap/l/<layer>/<pos>` に保存されることと、`.keymap` との優先関係を説明できる。
6. `status = "reserved"` のレイヤーと、`ZMK_BEHAVIOR_LOCAL_ID_TYPE_CRC16` の役割を説明できる。
7. `config/keymap.json` / `info.json` / `keymap_default_adv360_ja.json` が何のためのファイルかを判断できる。

---

## 1. Legacy ビルドと Clique ビルド

[`.github/workflows/build.yml`](../../.github/workflows/build.yml) には、2 つのジョブがあります。

| 項目 | Build (Legacy) | Build (Clique) |
|------|---------------|----------------|
| 左のビルドコマンド | `west build … -b adv360_left -- -DZMK_CONFIG=…` | `west build … -b adv360_left -S studio-rpc-usb-uart -- -DZMK_CONFIG=… -DCONFIG_ZMK_STUDIO=y` |
| 右のビルドコマンド | 同じ | 同じ（**Studio なし**） |
| バージョン文字列 | `get_version.sh $branch $commit` | `get_version.sh $branch $commit clique` |
| 成果物 | `firmware-no-clique` | `firmware-clique` |

ローカルの `make`（[`Makefile`](../../Makefile) → [`bin/build.sh`](../../bin/build.sh)）は、**Clique 版の構成だけ**をビルドします。

```bash
west build -s zmk/app -p -d build/left -b adv360_left -S studio-rpc-usb-uart -- -DZMK_CONFIG="${PWD}/config" -DCONFIG_ZMK_STUDIO=y
```

Studio が必要なのは**左（central）だけ**です。キーマップは central にしかないためです（[Step15](./step15_split_architecture.md)）。

"Clique" の意味について:

- CHANGELOG の 2/6/2025 の項に "add changes to support Kinesis Clique" とあります。
- "clique" は `get_version.sh` の第 3 引数として、バージョンマクロ（`Mod + V` で入力される文字列）の末尾に付きます。
  - 形式は `日付-ブランチ先頭4文字-短縮コミットハッシュ-clique` です（Legacy 版では末尾が `.`）。
  - `&kp A` は Shift を伴わないため、英字は小文字で入力されます。例: `20250607-v3.0-<hash>-clique`。
- Clique は Kinesis 製品群のブランド名と考えられますが、詳細な定義は**未公開**です。

---

## 2. Kconfig: Studio を有効にすると何が入るか

ファイル: [`app/src/studio/Kconfig`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/studio/Kconfig)

```kconfig
menuconfig ZMK_STUDIO
    bool "Studio Support"
    select ZMK_STUDIO_RPC if !ZMK_SPLIT || ZMK_SPLIT_ROLE_CENTRAL
    select PM_DEVICE # Needed for physical layout switching

menuconfig ZMK_STUDIO_RPC
    bool "Remote Procedure Calls (RPC)"
    select NANOPB
    # These two save stack size
    imply NANOPB_NO_ERRMSG
    imply NANOPB_WITHOUT_64BIT
    imply NANOPB_NO_ENCODE_SIZE_CHECK
    imply ZMK_STUDIO_LOCKING if !ARCH_POSIX
    select CBPRINTF_LIBC_SUBSTS if ARCH_POSIX
    select SETTINGS
    select ZMK_BEHAVIOR_METADATA
    select ZMK_BEHAVIOR_LOCAL_IDS
    select RING_BUFFER
    select ZMK_KEYMAP_SETTINGS_STORAGE
    select ZMK_KEYMAP_LAYER_REORDERING
```

| 依存機能 | 役割 |
|---------|------|
| `NANOPB` | 組み込み向けの Protocol Buffers 実装 |
| `ZMK_BEHAVIOR_METADATA` | ビヘイビアの表示名やパラメータ候補を Studio に伝える |
| `ZMK_BEHAVIOR_LOCAL_IDS` | ビヘイビアを短い数値 ID で識別する（§6） |
| `ZMK_KEYMAP_SETTINGS_STORAGE` | キーマップを RAM に置き、settings に保存する |
| `ZMK_KEYMAP_LAYER_REORDERING` | レイヤーの並べ替え、追加、削除 |
| `ZMK_STUDIO_LOCKING`（imply） | ロック機構 |

### 2.1 トランスポート

```kconfig
config ZMK_STUDIO_TRANSPORT_UART
    bool "Serial"
    select SERIAL
    select RING_BUFFER
    default y if ZMK_USB || ARCH_POSIX

config ZMK_STUDIO_TRANSPORT_BLE
    bool "BLE (GATT)"
    select RING_BUFFER
    select BT_USER_DATA_LEN_UPDATE
    depends on ZMK_BLE
    default y
```

- USB（シリアル）トランスポートも BLE トランスポートも、既定で有効です。
- BLE 経由の Studio は、Web Bluetooth に対応したブラウザで使えます。動作するかは**要実機確認**です。

### 2.2 スニペット `studio-rpc-usb-uart`

```yaml
name: studio-rpc-usb-uart
append:
  DTS_EXTRA_CPPFLAGS: -DZMK_BEHAVIORS_KEEP_ALL
  EXTRA_DTC_OVERLAY_FILE: studio-rpc-usb-uart.overlay
  EXTRA_CONF_FILE: studio-rpc-usb-uart.conf
```

```dts
/ {
    chosen {
        zmk,studio-rpc-uart = &snippet_studio_rpc_usb_uart;
    };
};

&zephyr_udc0 {
    snippet_studio_rpc_usb_uart: snippet_studio_rpc_usb_uart {
        compatible = "zephyr,cdc-acm-uart";
    };
};
```

ポイントは `-DZMK_BEHAVIORS_KEEP_ALL` です。`app/include/dt-bindings/zmk/behaviors.h` に、次の定義があります。

```c
#define ZMK_BEHAVIOR_OMIT(_name)                                                                   \
    !(defined(ZMK_BEHAVIORS_KEEP_##_name) ||                                                       \
      (defined(ZMK_BEHAVIORS_KEEP_ALL) && !defined(ZMK_BEHAVIORS_OMIT_##_name)))
```

通常のビルドでは、キーマップから参照されていないビヘイビアは DT から省かれ、フラッシュを節約します。しかし Studio では、ユーザーが**後から任意のビヘイビアを割り当てる**可能性があります。そのため、すべてのビヘイビアを残します。

---

## 3. RPC の層構造

```mermaid
flowchart TB
    subgraph PC[PC: ZMK Studio (Web/App)]
      UI[UI] --> TSC[ts client<br/>zmk-studio-ts-client]
    end
    TSC -- USB CDC ACM (仮想シリアル) / BLE GATT --> T
    subgraph FW[左ファームウェア app/src/studio]
      T[uart_rpc_transport.c / gatt_rpc_transport.c] --> F[msg_framing.c<br/>SOF 0xAB / ESC 0xAC / EOF 0xAD]
      F --> R[rpc.c<br/>nanopb decode zmk_studio_Request]
      R --> L{lock check<br/>SECURED?}
      L -- OK --> S1[core_subsystem.c]
      L -- OK --> S2[behavior_subsystem.c]
      L -- OK --> S3[keymap_subsystem.c]
      L -- locked --> E[UNLOCK_REQUIRED エラー]
      S3 --> K[keymap.c<br/>zmk_keymap_set_layer_binding_at_idx 等]
      K --> NV[(settings / NVS)]
    end
```

### 3.1 フレーミング

ファイル: `app/src/studio/msg_framing.h`

```c
#define FRAMING_SOF 0xAB
#define FRAMING_ESC 0xAC
#define FRAMING_EOF 0xAD
```

シリアルはバイト列が連続して流れるだけなので、メッセージの境界を区切る必要があります。

- フレームは `SOF ... EOF` で囲みます。
- データ中に 0xAB〜0xAD が現れたら、直前に `ESC` を置いてエスケープします（SLIP に似た方式）。
- 状態は `IDLE → AWAITING_DATA → (ESCAPED) → EOF / ERR` と遷移します。

### 3.2 protobuf（nanopb）

ZMK の [`app/west.yml`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/west.yml) は、Zephyr に加えて次の 2 つのリポジトリを取り込みます。

```yaml
    - name: nanopb
      revision: 8c60555d6277a0360c876bd85d491fc4fb0cd74a
      path: modules/lib/nanopb
      remote: zmkfirmware
    - name: zmk-studio-messages
      revision: 6cb4c283e76209d59c45fbcb218800cd19e9339d
      path: modules/msgs/zmk-studio-messages
      remote: zmkfirmware
```

- `zmk-studio-messages` は、`.proto` ファイル（`core`、`behaviors`、`keymap`、`meta` など）の定義リポジトリです。
- ビルド時に nanopb がこれを C の構造体とエンコーダ・デコーダに変換します。
- PC 側の Studio も同じ `.proto` から TypeScript のコードを生成します。そのため、両者は**同じスキーマ**で通信できます。

### 3.3 サブシステムとハンドラの登録

ハンドラは、リンカセクション（`zephyr_linker_sources(...)`、`zmk-rpc-subsystems.ld` など）を使った**静的登録テーブル**で管理されます。

```c
/* core_subsystem.c */
ZMK_RPC_SUBSYSTEM(core)
ZMK_RPC_SUBSYSTEM_HANDLER(core, get_device_info, ZMK_STUDIO_RPC_HANDLER_UNSECURED);
ZMK_RPC_SUBSYSTEM_HANDLER(core, get_lock_state, ZMK_STUDIO_RPC_HANDLER_UNSECURED);
ZMK_RPC_SUBSYSTEM_HANDLER(core, reset_settings, ZMK_STUDIO_RPC_HANDLER_SECURED);

/* keymap_subsystem.c */
ZMK_RPC_SUBSYSTEM_HANDLER(keymap, get_keymap, ZMK_STUDIO_RPC_HANDLER_SECURED);
ZMK_RPC_SUBSYSTEM_HANDLER(keymap, set_layer_binding, ZMK_STUDIO_RPC_HANDLER_SECURED);
ZMK_RPC_SUBSYSTEM_HANDLER(keymap, check_unsaved_changes, ZMK_STUDIO_RPC_HANDLER_SECURED);
ZMK_RPC_SUBSYSTEM_HANDLER(keymap, save_changes, ZMK_STUDIO_RPC_HANDLER_SECURED);
ZMK_RPC_SUBSYSTEM_HANDLER(keymap, discard_changes, ZMK_STUDIO_RPC_HANDLER_SECURED);
ZMK_RPC_SUBSYSTEM_HANDLER(keymap, get_physical_layouts, ZMK_STUDIO_RPC_HANDLER_SECURED);
ZMK_RPC_SUBSYSTEM_HANDLER(keymap, set_active_physical_layout, ZMK_STUDIO_RPC_HANDLER_SECURED);
ZMK_RPC_SUBSYSTEM_HANDLER(keymap, move_layer, ZMK_STUDIO_RPC_HANDLER_SECURED);
ZMK_RPC_SUBSYSTEM_HANDLER(keymap, add_layer, ZMK_STUDIO_RPC_HANDLER_SECURED);
ZMK_RPC_SUBSYSTEM_HANDLER(keymap, remove_layer, ZMK_STUDIO_RPC_HANDLER_SECURED);
ZMK_RPC_SUBSYSTEM_HANDLER(keymap, restore_layer, ZMK_STUDIO_RPC_HANDLER_SECURED);
ZMK_RPC_SUBSYSTEM_HANDLER(keymap, set_layer_props, ZMK_STUDIO_RPC_HANDLER_SECURED);

/* behavior_subsystem.c */
ZMK_RPC_SUBSYSTEM_HANDLER(behaviors, list_all_behaviors, ZMK_STUDIO_RPC_HANDLER_UNSECURED);
ZMK_RPC_SUBSYSTEM_HANDLER(behaviors, get_behavior_details, ZMK_STUDIO_RPC_HANDLER_SECURED);
```

`STRUCT_SECTION_*` で配置するこの方式は、Zephyr の `SYS_INIT` や ZMK のイベントリスナー（[Step10](./step10_zmk_architecture.md)）と同じ「**コンパイル時プラグイン登録**」パターンです。

### 3.4 ディスパッチとロックチェック

ファイル: [`app/src/studio/rpc.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/studio/rpc.c)

```c
        if (sub_handler->request_choice == which_req) {
            if (sub_handler->security == ZMK_STUDIO_RPC_HANDLER_SECURED &&
                zmk_studio_core_get_lock_state() != ZMK_STUDIO_CORE_LOCK_STATE_UNLOCKED) {
                return ZMK_RPC_RESPONSE(meta, simple_error,
                                        zmk_meta_ErrorConditions_UNLOCK_REQUIRED);
            }
            return sub_handler->func(req);
        }
...
static zmk_studio_Response handle_request(const zmk_studio_Request *req) {
    zmk_studio_core_reschedule_lock_timeout();
    ...
```

リクエストを受け取るたびに、`zmk_studio_core_reschedule_lock_timeout()` でアイドルタイマが延長されます。

RPC の処理は、専用スレッド（`ZMK_STUDIO_RPC_THREAD_STACK_SIZE` 既定 4096）で動きます。

---

## 4. ロックとアンロック

### 4.1 なぜロックが必要か

USB をつなぐだけでキーマップを書き換えられるとしたら、悪意あるソフトウェアがキーボードに任意のキー入力マクロを仕込めてしまいます。

そこで ZMK は、「**物理的にキーボードの前にいる人が特定のキーを押す**」ことを、書き換えの条件にしています。

### 4.2 `&studio_unlock`

[`config/adv360.keymap`](../../config/adv360.keymap) の Mod レイヤーでは、4 行目の先頭（左手の Shift 位置）に `&studio_unlock` があります。

```dts
&studio_unlock &none         &none         &none         &none         &none                  &none   &none   &none                  &bt BT_CLR       &none  &rgb_ug RGB_MEFS_CMD 5   &none ...
```

ビヘイビアの定義（`app/dts/behaviors/studio_unlock.dtsi`）は次のとおりです。

```dts
studio_unlock: studio_unlock {
    compatible = "zmk,behavior-studio-unlock";
    #binding-cells = <0>;
    display-name = "Studio Unlock";
};
```

```c
/* behavior_studio_unlock.c */
static int on_keymap_binding_pressed(struct zmk_behavior_binding *binding,
                                     struct zmk_behavior_binding_event event) {
    zmk_studio_core_unlock();
    return ZMK_BEHAVIOR_OPAQUE;
}
```

### 4.3 状態とタイムアウト

```c
/* core.c */
static enum zmk_studio_core_lock_state state = IS_ENABLED(CONFIG_ZMK_STUDIO_LOCKING)
                                                   ? ZMK_STUDIO_CORE_LOCK_STATE_LOCKED
                                                   : ZMK_STUDIO_CORE_LOCK_STATE_UNLOCKED;

void zmk_studio_core_unlock() {
    set_state(ZMK_STUDIO_CORE_LOCK_STATE_UNLOCKED);
    zmk_studio_core_reschedule_lock_timeout();
}
```

| Kconfig | 既定値 | 意味 |
|---------|-------|------|
| `ZMK_STUDIO_LOCK_IDLE_TIMEOUT_SEC` | 600 | RPC が 10 分間なければ自動的にロック |
| `ZMK_STUDIO_LOCK_ON_DISCONNECT` | y | Studio との接続が切れたらロック |

状態が変わると `zmk_studio_core_lock_state_changed` イベントが発行されます。PC 側には通知として届き、UI の「Unlock してください」表示が切り替わります。

```mermaid
stateDiagram-v2
    [*] --> Locked: 起動 (LOCKING 有効)
    Locked --> Unlocked: &studio_unlock 押下
    Unlocked --> Locked: 600 秒 RPC なし
    Unlocked --> Locked: 切断 (LOCK_ON_DISCONNECT)
    Unlocked --> Unlocked: RPC 受信 (タイマ延長)
```

---

## 5. 物理レイアウト

Studio はキーボードの絵を描くために、**キーの物理的な位置**を知る必要があります。この情報は [`adv360-layouts.dtsi`](../../config/boards/arm/adv360/adv360-layouts.dtsi) にあります。

```dts
#include <physical_layouts.dtsi>

/ {
    physical_layout0: physical_layout_0 {
        compatible = "zmk,physical-layout";
        display-name = "Default";

        keys  //                     w   h    x    y     rot    rx    ry
            = <&key_physical_attrs 125 100    0   25       0     0     0>
            , <&key_physical_attrs 100 100  125   25       0     0     0>
            ...
            , <&key_physical_attrs 100 100  625  200       0     0     0>
            , <&key_physical_attrs 100 100  675  400    1500   525   400>
            , <&key_physical_attrs 100 100  775  400    1500   525   400>
            , <&key_physical_attrs 100 100  925  400 (-1500)  1275   400>
            ...
            ;
    };
};
```

ZMK 本体の `app/dts/physical_layouts.dtsi` は、`key_physical_attrs` を `#key-cells = <7>` として定義しています。

| セル | 単位 | 例 | 意味 |
|------|------|----|------|
| w | 1/100 キー幅 | 125 | 幅 1.25u |
| h | 1/100 キー幅 | 200 | 高さ 2u（親指の縦長キー） |
| x, y | 1/100 キー幅 | 675, 400 | 左上の座標 |
| rot | 1/100 度 | 1500 / -1500 | 左右の親指クラスタを ±15° 回転 |
| rx, ry | 1/100 キー幅 | 525, 400 | 回転の中心 |

- キーの数は **76 個**です（DT のエントリ数、`info.json` のキー数、`keymap.json` の各レイヤーの要素数がいずれも 76 で一致）。
- [`adv360.dtsi`](../../config/boards/arm/adv360/adv360.dtsi) では `&physical_layout0 { transform = <&matrix_transform0>; };` として、マトリクス変換（[Step03](./step03_hardware_adv360_board.md)）を関連付けています。
- `chosen { zmk,physical-layout = &physical_layout0; }` も設定されています。

> 負の値を `(-1500)` のように括弧で囲むのは、Devicetree のセル配列の中で式を書くときの決まりです（[Step06](./step06_zephyr_devicetree.md)）。

---

## 6. ビヘイビアのローカル ID（CRC16）

Studio と NVS は、ビヘイビアをデバイス名の文字列ではなく、**16 ビットのローカル ID** で扱います。これで通信量と保存量を減らしています。

左の defconfig には `CONFIG_ZMK_BEHAVIOR_LOCAL_ID_TYPE_CRC16=y` があります。

```kconfig
# app/Kconfig.behaviors
config ZMK_BEHAVIOR_LOCAL_ID_TYPE_CRC16
    bool "CRC16 Hash"
    select CRC
    help
      Use the CRC16-ANSI hash of behavior device names to generate
      stable behavior local IDs. This saves on settings storage at
      the expense of (highly unlikely) risk of collisions.
```

```c
/* app/src/behavior.c */
static int behavior_local_id_init(void) {
    STRUCT_SECTION_FOREACH(zmk_behavior_local_id_map, item) {
        item->local_id = crc16_ansi(item->device->name, strlen(item->device->name));
    }
    return 0;
}
```

| 方式 | 長所 | 短所 |
|------|------|------|
| `SETTINGS_TABLE`（上流の既定） | 衝突しない | 名前と ID の対応表を settings に保存するので容量を使う |
| `CRC16`（Adv360 の左） | 保存不要。ファームウェアを更新しても名前が同じなら ID も同じ | ごくまれにハッシュが衝突する可能性がある |

CRC16 方式では、ファームウェアを更新しても、デバイス名（例: `"bootload"`、`"key_press"`）が変わらない限り、保存済みのキーマップが正しく復元されます。

---

## 7. キーマップの保存と「Restore Stock Settings」

### 7.1 RAM 上のキーマップ

ファイル: [`app/src/keymap.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/keymap.c)

```c
#define KEYMAP_VAR(_name, _opts)                                                                   \
    static _opts struct zmk_behavior_binding _name[ZMK_KEYMAP_LAYERS_LEN][ZMK_KEYMAP_LEN] = {      \
        COND_CODE_1(IS_ENABLED(CONFIG_ZMK_STUDIO),                                                 \
                    (DT_INST_FOREACH_CHILD_SEP(0, TRANSFORMED_LAYER, (, ))),                       \
                    (DT_INST_FOREACH_CHILD_STATUS_OKAY_SEP(0, TRANSFORMED_LAYER, (, ))))};

KEYMAP_VAR(zmk_keymap, COND_CODE_1(IS_ENABLED(CONFIG_ZMK_KEYMAP_SETTINGS_STORAGE), (), (const)))

#if IS_ENABLED(CONFIG_ZMK_KEYMAP_SETTINGS_STORAGE)

KEYMAP_VAR(zmk_stock_keymap, const)
```

Studio が有効な場合は、次のようになります。

1. **全レイヤー（`status = "reserved"` を含む）**がキーマップ配列に入ります。Studio なしの場合は `okay` のレイヤーだけです。
2. `zmk_keymap` は `const` が外れて **RAM 上の書き換え可能な配列**になります。
3. 元のキーマップは `zmk_stock_keymap`（フラッシュ上の const）として残ります。

### 7.2 settings キー

```c
#define LAYER_ORDER_SETTINGS_KEY "keymap/layer_order"
#define LAYER_NAME_SETTINGS_KEY "keymap/l_n/%d"
#define LAYER_BINDING_SETTINGS_KEY "keymap/l/%d/%d"
```

| キー | 内容 |
|------|------|
| `keymap/l/<layer_id>/<position>` | `{behavior_local_id, param1, param2}`。末尾の 0 のパラメータは省略して保存 |
| `keymap/l_n/<layer_id>` | レイヤー名 |
| `keymap/layer_order` | レイヤーの並び順（ID の配列） |

Studio で「Save」を押すと、`zmk_keymap_save_changes()` が**変更のあった位置だけ**を `settings_save_one()` で保存します（pending ビットマップで管理）。

起動時には、settings の読み込みで `.keymap` 由来の初期値が**上書き**されます。

> つまり README_JA にもあるとおり、「Studio で編集すると `.keymap` の変更は（Studio で上書きされた位置について）反映されなくなる」ということです。`.keymap` を編集して再ビルドしても、NVS 上の上書きが優先されます。

### 7.3 Restore Stock Settings

```c
/* core_subsystem.c */
zmk_studio_Response reset_settings(const zmk_studio_Request *req) {
    LOG_DBG("");
    ZMK_RPC_SUBSYSTEM_SETTINGS_RESET_FOREACH(sub) {
        int ret = sub->callback();
        ...
    }
    return CORE_RESPONSE(reset_settings, true);
}

/* keymap_subsystem.c */
static int keymap_settings_reset(void) { return zmk_keymap_reset_settings(); }
ZMK_RPC_SUBSYSTEM_SETTINGS_RESET(keymap, keymap_settings_reset);
```

`zmk_keymap_reset_settings()` は、`keymap/layer_order`、`keymap/l_n/*`、`keymap/l/*/*` を `settings_delete()` で削除します。

- **BLE のボンド情報やバックライトの設定は消えません**。
- これが `settings-reset.uf2`（storage 全体を消去。[Step19](./step19_bootloader_flashing.md)）との大きな違いです。

| 操作 | キーマップの上書き | BLE ボンド | バックライト |
|------|-----------------|-----------|-------------|
| Studio "Restore Stock Settings" | 消える | 残る | 残る |
| `settings-reset.uf2` | 消える | 消える | 消える |
| Studio "Discard" | 未保存の変更だけ破棄 | — | — |

---

## 8. 予約レイヤー（`status = "reserved"`）

```dts
extra1 {
    display-name = "Red";
    status = "reserved";
    bindings = < ... >;
};
```

`extra1`〜`extra4` の 4 つが予約レイヤーです。

- `zmk_keymap_add_layer()` は、レイヤー順の配列 `keymap_layer_orders` で `ZMK_KEYMAP_LAYER_ID_INVAL` になっている枠に、まだ使われていないレイヤー ID を割り当てます。
- 起動時は、`DT_INST_FOREACH_CHILD_STATUS_OKAY` で **okay のレイヤー（0〜3）だけ**が順序配列に入ります。
- 予約レイヤー（ID 4〜7）は、Studio の「Add Layer」で初めて有効になります。

```c
#define KEYMAP_LAYER_ORDER_INIT(n)                                                                 \
    keymap_layer_orders[i] = i;                                                                    \
    settings_layer_orders[i] = i;                                                                  \
    i++;

static void load_stock_keymap_layer_ordering() {
    int i = 0;
    DT_INST_FOREACH_CHILD_STATUS_OKAY(0, KEYMAP_LAYER_ORDER_INIT)
    while (i < ZMK_KEYMAP_LAYERS_LEN) {
        keymap_layer_orders[i] = ZMK_KEYMAP_LAYER_ID_INVAL;
        i++;
    }
}
```

Studio で追加できるレイヤーは最大 4 つです。つまり、**予約レイヤーの数が、Studio で追加できるレイヤーの上限**になります。

[Step18](./step18_lighting_kinesis.md) で見たように、LED のレイヤー色はレイヤーの index（表示順）で決まります。そのため、予約レイヤーを追加して 5 番目（index 4）に置けば赤、6 番目なら紫……と、`display-name` に付けられた色名と一致します。

---

## 9. `config/*.json` の正体

[`config/keymap.json`](../../config/keymap.json)、[`config/info.json`](../../config/info.json)、[`config/keymap_default_adv360_ja.json`](../../config/keymap_default_adv360_ja.json) を読むと、次のことが分かります。

| ファイル | 内容 | 推定される用途 |
|---------|------|----------------|
| `info.json` | `layouts.LAYOUT.layout[]` に `label` / `row` / `col` / `x` / `y` / `w` を 76 キー分 | Kinesis の Web GUI（[Adv360-Pro-GUI](https://kinesiscorporation.github.io/Adv360-Pro-GUI)）向けのキー配置（QMK の `info.json` に似た形式） |
| `keymap.json` | `layer_names: base, keypad, fn, mod` と、4 レイヤー × 76 個の ZMK バインド文字列 | 同じ GUI 用のキーマップデータ |
| `keymap_default_adv360_ja.json` | `keymap.json` とほぼ同じ。Base と Keypad の先頭キーだけが `&kp GRAVE` → `&kp LANG5` | 日本語版の既定キーマップとして作られた派生ファイル（推定） |

根拠:

- 英語版の [`README.md`](../../README.md) に "There is a web based GUI available for editing the keymap. It is available at https://kinesiscorporation.github.io/Adv360-Pro-GUI" とあります。
- [`UPGRADE.md`](../../UPGRADE.md) では、`keymap.json` と `adv360.keymap` を**両方**同じように修正するよう指示しています。

**重要な観察**: これらの JSON は、現在の [`adv360.keymap`](../../config/adv360.keymap) とは**同期していません**。

- `keymap.json` の Mod レイヤーの 4 行目先頭は `&none` ですが、`.keymap` では `&studio_unlock` です。
- `keymap.json` には `extra1`〜`extra4` がありません。
- **ビルドには使われません**。west / CMake が読むのは `.keymap` と DT と Kconfig だけです（[Step08](./step08_west_build_system.md)）。

ファームウェアの動作を決めるのはあくまで `.keymap` です。JSON は旧 GUI 時代の名残、または GUI 用の補助データと理解してください。現在の推奨 GUI は ZMK Studio です。

> **注意（CLAUDE.md の記述について）**: CLAUDE.md の「設定ファイル構造」は JSON ファイルに触れていません。また「ZMK Studio でキーマップを編集した場合、`.keymap` ファイルの変更は無効になる」とだけ書いています。より正確には、「**Studio で保存した上書きが NVS に存在する位置**について、`.keymap` の値が上書きされる」です。Restore Stock Settings で上書きを削除すれば、`.keymap` の内容に戻ります。

---

## 10. コードリーディング

| ファイル | ポイント |
|---------|---------|
| [`app/src/studio/Kconfig`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/studio/Kconfig) | 依存機能、トランスポート、ロック |
| [`app/src/studio/CMakeLists.txt`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/studio/CMakeLists.txt) | `zephyr_linker_sources` によるセクション登録 |
| [`app/src/studio/rpc.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/studio/rpc.c) | ディスパッチ、ロックチェック |
| [`app/src/studio/core.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/studio/core.c) | ロック状態、アイドルタイムアウト |
| [`app/src/studio/keymap_subsystem.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/studio/keymap_subsystem.c) | `set_layer_binding`、`get_physical_layouts` |
| [`app/src/studio/msg_framing.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/studio/msg_framing.c) | SOF / ESC / EOF の状態機械 |
| [`app/src/studio/uart_rpc_transport.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/studio/uart_rpc_transport.c) | `DT_CHOSEN(zmk_studio_rpc_uart)` |
| [`app/src/keymap.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/keymap.c) | `KEYMAP_VAR`、settings キー、`add_layer` |
| [`app/src/behavior.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/behavior.c) | ローカル ID |
| [`adv360-layouts.dtsi`](../../config/boards/arm/adv360/adv360-layouts.dtsi) | 物理レイアウト |

---

## 図解

### 「キーを書き換えて保存する」までの流れ

```mermaid
sequenceDiagram
    participant U as ユーザー
    participant S as Studio (PC)
    participant F as 左FW (rpc)
    participant K as keymap.c
    participant N as NVS
    S->>F: core.get_lock_state
    F-->>S: LOCKED
    U->>F: Mod + &studio_unlock
    F-->>S: notification: UNLOCKED
    S->>F: keymap.get_physical_layouts / get_keymap
    F-->>S: 76 keys attrs, layers, bindings (local_id)
    S->>F: behaviors.list_all_behaviors / get_behavior_details
    U->>S: キーをドラッグで変更
    S->>F: keymap.set_layer_binding(layer, pos, local_id, p1, p2)
    F->>K: RAM 上の zmk_keymap を更新, pending ビット set
    Note over K: 即座に新しいバインドで動作 (未保存)
    U->>S: Save
    S->>F: keymap.save_changes
    K->>N: settings_save_one("keymap/l/L/P", ...)
```

---

## ハンズオン

### 演習 1: Studio で接続する（要実機）

1. Clique 版のファームウェアを左に書き込み、USB で接続します。
2. ブラウザ（Chrome / Edge）で https://zmk.studio を開き、USB で接続します。
3. 「Locked」と表示されたら、Mod + `&studio_unlock` の位置のキーを押してアンロックします。
4. Base レイヤーの任意のキーを変更し、**Save せずに**動作を確認します。次に Discard して元に戻ることを確認します。

### 演習 2: 物理レイアウトを描いてみる（PC のみ）

`adv360-layouts.dtsi` から 76 行の `w h x y rot rx ry` を抜き出します。Python の matplotlib で回転を考慮した矩形を描き、親指クラスタが ±15° 傾いていることを確認してください。

```python
import re, math
import matplotlib.pyplot as plt
import matplotlib.patches as patches
src = open("config/boards/arm/adv360/adv360-layouts.dtsi").read()
rows = re.findall(r"key_physical_attrs\s+(\d+)\s+(\d+)\s+(\d+)\s+(\d+)\s+\(?(-?\d+)\)?\s+(\d+)\s+(\d+)", src)
fig, ax = plt.subplots(figsize=(14, 6))
for i, (w, h, x, y, r, rx, ry) in enumerate(map(lambda t: list(map(int, t)), rows)):
    rect = patches.Rectangle((x, y), w, h, fill=False)
    t = plt.matplotlib.transforms.Affine2D().rotate_deg_around(rx, ry, r / 100) + ax.transData
    rect.set_transform(t)
    ax.add_patch(rect)
    ax.text(x + w / 2, y + h / 2, str(i), transform=t, ha="center", va="center", fontsize=6)
ax.set_xlim(-50, 1900); ax.set_ylim(800, -50); ax.set_aspect("equal")
plt.savefig("layout.png")
```

`layout.png` は作業用のファイルです。コミットしないでください。

### 演習 3: JSON と .keymap の差分を調べる

`keymap.json` の 4 レイヤーと `adv360.keymap` の 4 レイヤーを、キー位置ごとに比較するスクリプトを書いてください。差異（`&studio_unlock` など）を一覧にします。

### 演習 4: Restore Stock Settings の範囲を確かめる（要実機）

1. Studio でキーを 1 つ変更して Save します。
2. "Restore Stock Settings" を実行します。
3. キーマップは元に戻るが、BLE のペアリングは残っていることを確認します。

---

## 理解度チェック

**Q1.** 右ユニット（peripheral）のビルドに `CONFIG_ZMK_STUDIO=y` を付けない理由は何ですか。

<details><summary>解答</summary>

キーマップの評価とビヘイビアの解決は、central（左）だけが行うからです。右はキー位置のイベントを送るだけで、キーマップを持ちません。

Kconfig でも、`ZMK_STUDIO_RPC` は `!ZMK_SPLIT || ZMK_SPLIT_ROLE_CENTRAL` のときだけ select されます。

</details>

**Q2.** ロックされた状態でも Studio が実行できる RPC を 3 つ挙げてください。

<details><summary>解答</summary>

`core.get_device_info`、`core.get_lock_state`、`behaviors.list_all_behaviors` の 3 つです。いずれも `ZMK_STUDIO_RPC_HANDLER_UNSECURED` として登録されています。

</details>

**Q3.** `studio-rpc-usb-uart` スニペットが `-DZMK_BEHAVIORS_KEEP_ALL` を付ける理由は何ですか。

<details><summary>解答</summary>

通常のビルドでは、キーマップから参照されていないビヘイビアのノードは省かれます（`ZMK_BEHAVIOR_OMIT`）。Studio ではユーザーが後から任意のビヘイビアを割り当てられるので、すべてのビヘイビアをファームウェアに残しておく必要があります。

</details>

**Q4.** `.keymap` を修正して再ビルド・再書き込みしたのに、あるキーだけ変更が反映されません。考えられる原因と対処法は何ですか。

<details><summary>解答</summary>

**原因**: 以前 Studio でそのキーを変更して保存したため、NVS に `keymap/l/<layer>/<pos>` の上書きが残っています。起動時にこの値が `.keymap` 由来の値を上書きします。

**対処**: Studio の "Restore Stock Settings"（キーマップの上書きだけを削除）を実行します。または `settings-reset.uf2` で storage 全体を消去します（この場合は再ペアリングが必要です）。

</details>

**Q5.** ビヘイビアのローカル ID に CRC16 を使う利点と欠点は何ですか。

<details><summary>解答</summary>

**利点**: デバイス名から ID を決定的に計算できるので、名前と ID の対応表を settings に保存する必要がなく、容量を節約できます。ファームウェアを更新しても、名前が同じなら ID は変わりません。

**欠点**: 異なる名前の CRC16 が衝突する可能性が、わずかに存在します。

</details>

---

## 参考資料

- [ZMK Studio 公式ドキュメント](https://zmk.dev/docs/features/studio)、[Physical Layouts](https://zmk.dev/docs/development/hardware-integration/physical-layouts)
- [zmkfirmware/zmk-studio-messages](https://github.com/zmkfirmware/zmk-studio-messages)（protobuf 定義）
- [zmkfirmware/zmk-studio](https://github.com/zmkfirmware/zmk-studio)（PC 側アプリ）
- [nanopb](https://jpa.kapsi.fi/nanopb/)
- リポジトリ: [`README_JA.md`](../../README_JA.md)、[`README.md`](../../README.md)、[`UPGRADE.md`](../../UPGRADE.md)

---

## 次のステップ

これで全体像がそろいました。最後のステップでは、ここまでの知識を総動員して、自分だけのカスタマイズとモジュール開発に挑戦します。

👉 [Step22: 総仕上げ — カスタマイズ実践](./step22_capstone_customization.md)
