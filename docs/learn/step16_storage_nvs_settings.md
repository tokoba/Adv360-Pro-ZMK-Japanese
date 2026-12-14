# Step 16: Flash パーティション / NVS / Settings（永続化の仕組み）

> 前提: [Step 02](./step02_hardware_nrf52840.md)（nRF52840 のメモリ）/ [Step 06](./step06_zephyr_devicetree.md)（Devicetree）/ [Step 14](./step14_ble_wireless.md)・[Step 15](./step15_split_architecture.md)（ボンドとアドレスのピン留め）
> 所要時間目安: 4 時間
> 難易度: ★★★★☆

## 学習目標

- Adv360 Pro の 1 MB 内蔵 Flash がどう区切られているか（SoftDevice 領域、アプリ、ストレージ、ブートローダ）を、`adv360.dtsi` から図示できる
- nRF52840 の Flash（NVMC）の制約である「ページ単位消去」「ワード単位書き込み」「書き換え回数の上限」を説明できる
- Zephyr の **NVS**（Non-Volatile Storage）のセクタ・ATE・ガベージコレクションの仕組みを説明できる
- Zephyr の **Settings** サブシステムが、NVS の上に「名前付きキー/値」をどう実現しているかを説明できる
- ZMK（Kinesis フォーク）が**実際に何を保存し、何を保存しないか**を、キー名レベルで列挙できる
- `settings-reset.uf2` が何をするファームウェアかを、ZMK のソースから説明できる

---

## 1. 1 MB Flash のパーティションマップ

### 1.1 定義の出典

出典: [`config/boards/arm/adv360/adv360.dtsi`](../../config/boards/arm/adv360/adv360.dtsi)

```dts
&flash0 {
    partitions {
        compatible = "fixed-partitions";
        #address-cells = <1>;
        #size-cells = <1>;

        sd_partition: partition@0 {
            reg = <0x00000000 0x00026000>;
        };
        code_partition: partition@26000 {
            reg = <0x00026000 0x000c6000>;
        };

        /*
         * The flash starting at 0x000ec000 and ending at
         * 0x000f3fff is reserved for use by the application.
         */

        /*
         * Storage partition will be used by FCB/LittleFS/NVS
         * if enabled.
         */
        storage_partition: partition@ec000 {
            reg = <0x000ec000 0x00008000>;
        };

        boot_partition: partition@f4000 {
            reg = <0x000f4000 0x0000c000>;
        };
    };
};
```

（`&flash0 { partitions { ... } }` の中身を抜粋しています。`label` プロパティは付いておらず、ノードラベル `sd_partition` などで参照されます。）

### 1.2 図解

```text
 0x0010_0000 ┌───────────────────────────────┐ 1 MB の終端
             │ boot_partition   (48 KB)      │ Adafruit nRF52 UF2 ブートローダ
 0x000F_4000 ├───────────────────────────────┤
             │ storage_partition (32 KB)     │ ← NVS / Settings（本 Step の主役）
 0x000E_C000 ├───────────────────────────────┤   8 セクタ × 4 KB
             │                               │
             │ code_partition   (792 KB)     │ ← ZMK アプリ（Zephyr + BLE コントローラ込み）
             │                               │   UF2 はここに書き込まれる
 0x0002_6000 ├───────────────────────────────┤
             │ sd_partition     (152 KB)     │ ← 「SoftDevice 用」の予約領域
 0x0000_0000 └───────────────────────────────┘    （ZMK は SoftDevice を使わない）
```

| パーティション | 開始 | サイズ | 計算 |
|---|---|---|---|
| sd_partition | 0x00000 | 0x26000 | 152 KB |
| code_partition | 0x26000 | 0xC6000 | 792 KB |
| storage_partition | 0xEC000 | 0x8000 | **32 KB** |
| boot_partition | 0xF4000 | 0xC000 | 48 KB |

ポイント:

- ZMK は Zephyr のオープンソース BLE コントローラ（`BT_CTLR`）を使い、Nordic の SoftDevice を使いません（[Step 14](./step14_ble_wireless.md)）。それでも先頭 152 KB を予約しているのは、**Adafruit nRF52 ブートローダが SoftDevice 配置を前提にした Flash レイアウト**だからです（アプリは 0x26000 から始まる、という約束）。これは一般的な nice!nano 系ボードと同じ配置です。
- `code_partition` は devicetree の `chosen { zephyr,code-partition = &code_partition; }` でアプリの配置先に指定されます（`adv360.dtsi`）。UF2 ファイルのブロックはこの範囲のアドレスを持ちます。
- `storage_partition` は `settings_nvs.c` が既定で開く Flash 領域です（後述）。

### 1.3 RAM

nRF52840 の SRAM は **256 KB**（0x2000_0000 から）です（Zephyr `dts/arm/nordic/nrf52840.dtsi` の `sram0`）。Settings は値を RAM 上の変数（`profiles[]`、`state` など）に読み込んで使います。Flash は「電源断後も残す」ためだけに使います。

---

## 2. nRF52840 の Flash（NVMC）の性質

出典: Zephyr [`dts/arm/nordic/nrf52840.dtsi`](https://github.com/zmkfirmware/zephyr/blob/v3.5.0%2Bzmk-fixes/dts/arm/nordic/nrf52840.dtsi)、[`drivers/flash/soc_flash_nrf.c`](https://github.com/zmkfirmware/zephyr/blob/v3.5.0%2Bzmk-fixes/drivers/flash/soc_flash_nrf.c)、nRF52840 Product Specification（NVMC 章）

```dts
flash0: flash@0 {
    compatible = "soc-nv-flash";
    erase-block-size = <4096>;
    write-block-size = <4>;
};
```

| 性質 | 値 | 意味 |
|---|---|---|
| 消去単位 | **4096 byte（1 ページ）** | 消去するとページ全体が `0xFF` になる |
| 書き込み単位 | **4 byte（1 ワード）** | 1 → 0 方向にしか変えられない。0 → 1 には消去が必要 |
| 消去後の値 | `0xFF` | `soc_flash_nrf.c` の `erase_value = 0xff` |
| 書き換え耐性 | 約 10,000 回 / ページ | nRF52840 PS の NVMC 仕様（endurance）。**データシート記載値であり、実使用寿命は条件で変わる** |

### 2.1 BLE と Flash の同居（Radio Sync）

Flash の消去中（1 ページ数十 ms 程度）は CPU がバスで待たされ、BLE の無線タイミングを外す恐れがあります。`soc_flash_nrf.c` には `CONFIG_SOC_FLASH_NRF_RADIO_SYNC_TICKER` の実装があります。これは BLE コントローラのスケジューラ（ticker）と協調し、**無線イベントの隙間に Flash 操作を分割して実行する**仕組みです。キー入力中に設定保存が走っても接続が切れにくいのはこのためです。

> 消去時間の具体値は nRF52840 PS の NVMC 電気的特性を参照してください（本文では概算）。

---

## 3. Zephyr NVS の設計

### 3.1 なぜファイルシステムではなく NVS か

キーボードが保存するのは「数バイト〜数十バイトの値」が数十個程度です。ファイルシステムは不要で、**ID（16 bit）→ データ**の単純なキーバリューストアで足ります。Zephyr の NVS はこの用途向けに、**消去回数を均等化（ウェアレベリング）**しながら追記型で書き込みます。

両方の defconfig に次の設定があります（[`adv360_left_defconfig`](../../config/boards/arm/adv360/adv360_left_defconfig)、[`adv360_right_defconfig`](../../config/boards/arm/adv360/adv360_right_defconfig)）。

```kconfig
CONFIG_NVS=y
CONFIG_SETTINGS_NVS=y
CONFIG_FLASH=y
CONFIG_FLASH_PAGE_LAYOUT=y
CONFIG_FLASH_MAP=y
```

### 3.2 セクタと ATE

出典: [`subsys/fs/nvs/nvs_priv.h`](https://github.com/zmkfirmware/zephyr/blob/v3.5.0%2Bzmk-fixes/subsys/fs/nvs/nvs_priv.h)

```c
struct nvs_ate {
	uint16_t id;	/* data id */
	uint16_t offset;	/* data offset within sector */
	uint16_t len;	/* data len within sector */
	uint8_t part;	/* part of a multipart data - future extension */
	uint8_t crc8;	/* crc8 check of the entry */
} __packed;
```

- **ATE**（Allocation Table Entry）は 8 byte で、「ID がいくつのデータが、セクタ内のどこに何 byte あるか」を表します。
- 1 セクタの中で、**データは先頭から上へ、ATE は末尾から下へ**伸びます。
- NVS 内のアドレスは 32 bit で、`(セクタ番号 << 16) | セクタ内オフセット` です（`ADDR_SECT_SHIFT 16`）。

```text
 1 セクタ (4096 byte)
 ┌──────────────────────────────────────────────┐ offset 0
 │ data#1 │ data#2 │ data#3 │ →→ (data_wra)      │
 │                                              │
 │              空き（0xFF）                     │
 │                                              │
 │                    (ate_wra) ←← │ ATE#3 │ATE#2│
 │ ATE#1 │ gc_done ATE │ close ATE（未書込=0xFF）│ offset 4096
 └──────────────────────────────────────────────┘
   ATE#n = {id, offset, len, part, crc8}
```

本ビルドでは、Settings の Kconfig 既定値 `SETTINGS_NVS_SECTOR_SIZE_MULT=1` と `SETTINGS_NVS_SECTOR_COUNT=8` により、**4 KB × 8 セクタ = 32 KB** になります。これは `storage_partition` のサイズと一致します。`settings_nvs.c` の `settings_backend_init()` は、Flash のページサイズとパーティションサイズからセクタ数を計算します。

### 3.3 書き込み（nvs_write）: 同一値ならスキップ

出典: [`subsys/fs/nvs/nvs.c`](https://github.com/zmkfirmware/zephyr/blob/v3.5.0%2Bzmk-fixes/subsys/fs/nvs/nvs.c) の `nvs_write()`

```c
	/* The maximum data size is sector size - 4 ate
	 * where: 1 ate for data, 1 ate for sector close, 1 ate for gc done,
	 * and 1 ate to always allow a delete.
	 */
	if ((len > (fs->sector_size - 4 * ate_size)) ||
	    ((len > 0) && (data == NULL))) {
		return -EINVAL;
	}
	...
	if (prev_found) {
		...
		} else if (len == wlk_ate.len) {
			/* do not try to compare if lengths are not equal */
			/* compare the data and if equal return 0 */
			rc = nvs_flash_block_cmp(fs, rd_addr, data, len);
			if (rc <= 0) {
				return rc;
			}
		}
	} else {
		/* skip delete entry for non-existing entry */
		if (len == 0) {
			return 0;
		}
	}
```

| 処理 | 解説 |
|---|---|
| 最大長チェック | 1 エントリは「セクタサイズ − ATE 4 個分」まで。4096 − 32 = 4064 byte |
| 最新の同 ID エントリを探す | ATE を新しい順にたどる |
| **長さと中身が同じなら `return 0`** | Flash に**何も書かない**。同じ値の保存を繰り返しても Flash は減らない |
| 存在しない ID の削除 | 何もしない |

この「同一値スキップ」は、ZMK のように同じ状態を何度も `settings_save_one()` するアプリにとって重要な寿命対策です。

### 3.4 セクタが満杯になったら: クローズと GC

空きが足りないとき、`nvs_write()` は次の手順を最大 `sector_count` 回繰り返します（`nvs_sector_close()` / `nvs_gc()`）。

```mermaid
flowchart TD
    A[nvs_write: 空き不足] --> B["nvs_sector_close()<br/>現セクタ末尾に close ATE (id=0xFFFF) を書く"]
    B --> C[次のセクタへ移動]
    C --> D["nvs_gc()<br/>さらに次の（最も古い）セクタから<br/>まだ有効な最新エントリだけをコピー"]
    D --> E[gc_done ATE を書く]
    E --> F[古いセクタを消去 → 空きセクタに]
    F --> G{空きが足りた?}
    G -- yes --> H[データ + ATE を書き込み]
    G -- no, 全セクタ GC 済み --> I[-ENOSPC]
```

- セクタを**リング状に順番に使う**ので、特定のページだけが消去されることはありません。これが NVS のウェアレベリングです。
- 常に 1 セクタは空き（GC のコピー先）として確保されます。そのため 32 KB 全部を使えるわけではありません。実際の容量は「7 セクタ分 − ATE などのオーバーヘッド」です。

### 3.5 寿命の目安（推定）

簡単な見積もり方法を示します。数値は**仮定に基づく推定**です。

- 1 回の保存で消費する容量 ≈ データ長（4 byte 境界に切り上げ）+ ATE 8 byte。Settings は名前と値で 2 エントリ使う（次節）が、名前が既存なら値だけを書く。
- 例: `backlight/state`（2 byte → 4 byte）の保存 1 回 ≈ 4 + 8 = 12 byte。
- 4 KB セクタは約 340 回の保存で満杯になり、GC が 1 ページを消去します。8 ページのリングなので、各ページの消去は全体で「約 340 × 8 回の保存に 1 回」です。
- 10,000 回耐性 × 約 2,700 保存/周 ≈ **約 2,700 万回の保存**に耐える計算です（他のエントリのコピー分は無視）。
- さらに ZMK は保存を 29.5 秒デバウンスするので（第 6 節）、通常の使い方で Flash 寿命が問題になることはまずありません。

---

## 4. Settings サブシステム

### 4.1 名前空間と API

Settings は `"subtree/key/subkey"` という**文字列の名前**で値を管理します。

| API | 役割 |
|---|---|
| `settings_subsys_init()` | バックエンド（NVS）を初期化 |
| `settings_load()` | 保存済みの全エントリを読み、名前の先頭（subtree）に対応するハンドラの `h_set` を呼ぶ。最後に全ハンドラの `h_commit` を呼ぶ |
| `settings_load_subtree("keymap")` | 指定した subtree だけ読み直す |
| `settings_save_one(name, value, len)` | 1 エントリを保存（即時に NVS へ書く） |
| `settings_delete(name)` | 削除（長さ 0 の書き込み） |
| `SETTINGS_STATIC_HANDLER_DEFINE(...)` | リンク時にハンドラを静的登録 |
| `settings_register(&handler)` | 実行時にハンドラを動的登録 |

ZMK の起動処理は次のとおりです（[`app/src/main.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/main.c)）。

```c
#if IS_ENABLED(CONFIG_SETTINGS)
    settings_subsys_init();
    settings_load();
#endif
```

`settings_load()` の時点で、`ble.c`、`backlight.c`、`keymap.c` などが RAM 上の状態を復元します。

### 4.2 Settings を NVS に載せる方法（settings_nvs.c）

出典: [`subsys/settings/src/settings_nvs.c`](https://github.com/zmkfirmware/zephyr/blob/v3.5.0%2Bzmk-fixes/subsys/settings/src/settings_nvs.c)

NVS は 16 bit の ID しか扱えません。そこで Settings は **1 つの設定を 2 つの NVS エントリ**で表します。

```text
 NVS ID              中身
 ─────────────────────────────────────────────
 0x8000 (NVS_NAMECNT_ID)   最後に使った name_id
 0x8001                    "ble/active_profile"    ← 名前
 0xC001 (=0x8001+0x4000)   01 00 00 00 ...         ← 値
 0x8002                    "backlight/state"
 0xC002                    14 01
 ...
```

| 定数 | 値 | 意味 |
|---|---|---|
| `NVS_NAMECNT_ID` | 0x8000 | 名前 ID のカウンタ |
| 名前 ID | 0x8001 〜 | 名前文字列を保存 |
| `NVS_NAME_ID_OFFSET` | 0x4000 | 値の ID = 名前 ID + 0x4000 |

- **保存**: 名前の一覧から同じ名前を探します。あれば、その値 ID に上書きします（NVS 上では追記）。無ければ新しい名前 ID を割り当てます。ID を使い切ると `-ENOMEM` です。
- **削除**: 値を NULL または長さ 0 で保存すると、名前と値の両方を削除します。
- **読み込み**: ID を上から下へ走査し、名前と値の組を `h_set` に渡します。書きかけ（名前だけ残っている等）のエントリは掃除します。
- オプションの `CONFIG_SETTINGS_NVS_NAME_CACHE` で、名前検索を高速化できます。

### 4.3 ハンドラの例: backlight.c

出典: [`app/src/backlight.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/backlight.c)

```c
static int backlight_settings_load_cb(const char *name, size_t len, settings_read_cb read_cb,
                                      void *cb_arg) {
    const char *next;
    if (settings_name_steq(name, "state", &next) && !next) {
        if (len != sizeof(state)) {
            return -EINVAL;
        }

        int rc = read_cb(cb_arg, &state, sizeof(state));
        if (rc >= 0) {
            rc = zmk_backlight_update();
        }

        return MIN(rc, 0);
    }
    return -ENOENT;
}

SETTINGS_STATIC_HANDLER_DEFINE(backlight, "backlight", NULL, backlight_settings_load_cb, NULL,
                               NULL);

static void backlight_save_work_handler(struct k_work *work) {
    settings_save_one("backlight/state", &state, sizeof(state));
}
```

| 行 | 解説 |
|---|---|
| `SETTINGS_STATIC_HANDLER_DEFINE(backlight, "backlight", ...)` | `backlight/` で始まる名前を、このハンドラが受け持つ |
| `name` | subtree を除いた残り（ここでは `"state"`） |
| `len != sizeof(state)` | 構造体のサイズが変わった古いデータは読まない（ファーム更新時の安全策） |
| `read_cb(cb_arg, &state, ...)` | NVS から RAM の `state`（`struct backlight_state { uint8_t brightness; bool on; }`）へコピー |
| `zmk_backlight_update()` | 読んだ値を PWM に反映。central なら右手へも送る |
| `backlight_save_work_handler` | `k_work_delayable` から呼ばれる遅延保存（デバウンス） |

---

## 5. ZMK（本フォーク）が保存するもの・しないもの

### 5.1 保存するもの

フォーク全体を `settings_save_one` / `SETTINGS_STATIC_HANDLER_DEFINE` / `settings_register` で検索した結果です。

| キー | 保存元 | 内容 | 保存タイミング | 左/右 |
|---|---|---|---|---|
| `ble/profiles/<0-4>` | `ble.c` 110 行 | プロファイル名 + 接続先アドレス（`struct zmk_ble_profile`） | ペアリング確定時に**即時** | 左 |
| `ble/active_profile` | `ble.c` 253 行 | 選択中プロファイル番号 | **デバウンス**（`ble_save_work`） | 左 |
| `ble/peripheral_addresses/<n>` | `ble.c` 385 行 | 右手のアドレス（ピン留め） | 初回接続時に即時 | 左 |
| `bt/keys/<addr>...`、`bt/id`、`bt/irk`、`bt/ccc/...`、`bt/sc`、`bt/cf`、`bt/hash`、`bt/name` など | Zephyr `subsys/bluetooth/host/{keys,settings,gatt}.c` | LTK/IRK 等のボンド情報、自分の ID アドレス、CCC 購読状態 | ペアリング・CCC 変更時 | 左右 |
| `backlight/state` | `backlight.c` 100 行 | 輝度と ON/OFF | デバウンス | **左右**（右は左からの受信時） |
| `endpoints/preferred` | `endpoints.c` 37 行 | USB/BLE の優先出力先 | デバウンス（`endpoints_save_work`） | 左 |
| `physical_layouts/selected` | `physical_layouts.c` 349 行 | 物理レイアウト選択（Studio） | 選択変更時 | 左 |
| `keymap/l/<layer>/<pos>` | `keymap.c` 511 行 | Studio で変更したバインディング | Studio の「保存」時 | 左 |
| `keymap/layer_order` | `keymap.c` 527 行 | レイヤー順序 | 同上 | 左 |
| `keymap/l_n/<layer>` | `keymap.c` 543 行 | レイヤー名 | 同上 | 左 |
| `behavior/local_id/<id>` | `behavior.c` 372 行 | behavior のローカル ID 表 | `ZMK_BEHAVIOR_LOCAL_ID_TYPE_SETTINGS_TABLE` のときのみ | （本ビルドは既定の CRC16 方式で**未使用**と推定） |

補足:

- `split/bluetooth/central.c` と `peripheral.c` は `settings_register()` でハンドラ（名前 `"ble_central"` / `"ble_peripheral"`）を登録します。ただし**値は保存しません**。目的は `h_commit` で「Settings の読み込み完了後に BLE を開始する」ことです（例: `peripheral.c` の `.h_commit = zmk_peripheral_ble_complete_startup`）。ボンド情報を読み込む前にアドバタイズを始めると、directed 広告の相手が分からないためです。
- Studio は左手だけで有効です（`bin/build.sh` が左のみ `-DCONFIG_ZMK_STUDIO=y` を付ける）。そのため keymap の保存は左手だけで起こります（[Step 21](./step21_zmk_studio.md)）。

### 5.2 保存しないもの（フォークの変更）

| 機能 | 本家 ZMK | 本フォーク | 根拠 |
|---|---|---|---|
| RGB アンダーグロー状態 | `rgb/underglow/state` を保存 | **保存しない**（`zmk_rgb_underglow_save_state(void) { return 0; }`、`rgb_underglow.c` 461 行） | コミット 790d7623 |
| 外部電源（ext_power）状態 | `ext_power/state` を保存 | **保存しない**（`ext_power_save_state(void) { return 0; }`、`ext_power_generic.c` 33 行） | コミット 0c1fe74b |

> **注意**: このため RGB の ON/OFF やエフェクトは**再起動で defconfig の初期値に戻ります**（`CONFIG_ZMK_RGB_UNDERGLOW_ON_START=y`、`EFF_START=4` = Kinesis エフェクト）。一方、バックライトの輝度は保存されます。「RGB を消したのに再起動で点く」のはバグではなく、この仕様によるものです。

### 5.3 デバウンス（保存の遅延）

出典: [`app/Kconfig`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/Kconfig)

```kconfig
config ZMK_SETTINGS_SAVE_DEBOUNCE
    int "Milliseconds to debounce settings saves"
    default 29500
```

- 本家 ZMK の既定は 60000 ms です。このフォークは **29500 ms** です。
- 例えば `ble.c` は次のように実装されています。

```c
static int ble_save_profile(void) {
#if IS_ENABLED(CONFIG_SETTINGS)
    return k_work_reschedule(&ble_save_work, K_MSEC(CONFIG_ZMK_SETTINGS_SAVE_DEBOUNCE));
#else
    return 0;
#endif
}
```

`k_work_reschedule()` は、すでに予約済みなら**タイマーを延長**します。つまり、BL_INC を 10 回連打しても、最後の操作から 29.5 秒後に 1 回だけ書かれます。

```mermaid
sequenceDiagram
    participant U as ユーザー
    participant B as backlight.c
    participant W as k_work_delayable
    participant N as NVS (Flash)
    U->>B: BL_INC
    B->>W: reschedule(29.5s)
    U->>B: BL_INC (5秒後)
    B->>W: reschedule(29.5s) ← タイマー延長
    Note over W: 最後の操作から 29.5 秒
    W->>N: settings_save_one("backlight/state")
    Note over N: 同じ値なら nvs_write が<br/>書き込みをスキップ
```

**実用上の注意**: 設定を変えてから **30 秒以内に電源を切る/リセットする**と、その変更は失われます。

---

## 6. settings-reset.uf2 と設定の消去

### 6.1 消去の実装

出典: [`app/src/settings/reset_settings_nvs.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/settings/reset_settings_nvs.c)

```c
int zmk_settings_erase(void) {
    LOG_INF("Erasing settings flash partition");

    const struct flash_area *fa;
    int rc = flash_area_open(SETTINGS_PARTITION, &fa);
    ...
    rc = flash_area_erase(fa, 0, fa->fa_size);
    ...
    flash_area_close(fa);

    return rc;
}
```

- `SETTINGS_PARTITION` は `zephyr,settings-partition` が chosen に無ければ `storage_partition` です。
- **パーティション全体（32 KB = 8 ページ）を消去**します。ボンド、プロファイル、右手アドレス、バックライト、Studio のキーマップなど、すべてが消えます。

`reset_settings_on_start.c` は次のとおりです。

```c
SYS_INIT(zmk_settings_erase, POST_KERNEL, CONFIG_ZMK_SETTINGS_RESET_ON_START_INIT_PRIORITY);
```

`CONFIG_ZMK_SETTINGS_RESET_ON_START=y` のビルドでは、**起動のたびに**、アプリが Settings を使う前に消去します（優先度の既定は 60）。

### 6.2 settings_reset シールド

ZMK には `app/boards/shields/settings_reset/` という専用シールドがあります。

```kconfig
# settings_reset.conf
CONFIG_SETTINGS=y
CONFIG_ZMK_SETTINGS_RESET_ON_START=y
# Disable BLE so splits don't try to re-pair until normal firmware is flashed.
CONFIG_ZMK_BLE=n
```

本リポジトリのルートにある [`settings-reset.uf2`](../../settings-reset.uf2) は、このシールドで Adv360 ボード向けにビルドしたものと考えられます（**推定**: UF2 の中身は本リポジトリのビルドスクリプトでは生成されていません）。

- BLE を無効にしているので、消去後に左右が中途半端に再ペアリングすることはありません。
- 通常ファームを書き戻すまで、キーボードとしては動作しません。

### 6.3 リセット手順と理由

```mermaid
flowchart LR
    A[左右つながらない /<br/>ペアリング不調] --> B[左: settings-reset.uf2]
    A --> C[右: settings-reset.uf2]
    B --> D[左: 通常ファーム left.uf2]
    C --> E[右: 通常ファーム right.uf2]
    D --> F[両方同時に起動 → 左右が再ボンド]
    E --> F
    F --> G[PC 側の古いペアリング情報も削除して再ペア]
```

- **両方**消す理由: 左は右のアドレスをピン留めし、右は左のボンドを 1 件だけ持ちます（[Step 15](./step15_split_architecture.md)）。片方だけ消すと、もう片方の古い情報と食い違います。
- Mod レイヤーの `BT_CLR`（`&bt BT_CLR`）は**選択中のプロファイル（PC 側）のボンドだけ**を消します。左右間のボンドは消しません（[Step 14](./step14_ble_wireless.md)）。
- `&sys_reset` は単なる再起動で、設定は消しません。`settings_reset` シールドのキーマップには `&sys_reset` だけが置かれています。

---

## 7. Studio のキーマップ永続化

[Step 21](./step21_zmk_studio.md) で詳しく扱います。ここでは保存の仕組みだけを押さえます。

- Studio で変更したバインディングは、まず RAM 上で「変更あり」として追跡されます。Studio の **Save** 操作で `zmk_keymap_save_changes()` が呼ばれ、変更されたものだけが `keymap/l/<layer>/<pos>` に保存されます。
- 起動時は `settings_load()` で、`.keymap` からコンパイルされた**既定値の上に**保存値が上書きされます。
- このため **`.keymap` を編集して書き込んでも、Studio で保存済みの位置には反映されません**（CLAUDE.md の注意点「ZMK Studio でキーマップを編集した場合、`.keymap` ファイルの変更は無効になる」の正体）。
- Studio の「Restore Stock Settings」は `zmk_keymap_reset_settings()` を呼び、`keymap/layer_order`、`keymap/l_n/*`、`keymap/l/*/*` を `settings_delete()` します（`keymap.c` 638–662 行）。

---

## ハンズオン

### 課題 1: パーティションの計算

`adv360.dtsi` の 4 つのパーティションについて、開始アドレス + サイズ = 次の開始アドレスになっていることを確かめてください。また、最後が 0x100000（1 MB）で終わることを電卓で確かめてください。

### 課題 2: 生成物で確認

```bash
make
grep -E 'CONFIG_(NVS|SETTINGS|SETTINGS_NVS|SETTINGS_NVS_SECTOR_COUNT|SETTINGS_NVS_SECTOR_SIZE_MULT|ZMK_SETTINGS_SAVE_DEBOUNCE)=' build/left/zephyr/.config
grep -A4 'storage_partition' build/left/zephyr/zephyr.dts
```

期待結果は `CONFIG_SETTINGS_NVS_SECTOR_COUNT=8` と `CONFIG_ZMK_SETTINGS_SAVE_DEBOUNCE=29500` です。`build/` のパスは環境によって異なる場合があります（[Step 09](./step09_build_env_docker_ci.md)）。

### 課題 3: 保存キーの棚卸し

ZMK フォークを clone し、次を実行して第 5.1 節の表と照合してください。

```bash
git grep -n -E 'settings_save_one|SETTINGS_STATIC_HANDLER_DEFINE|settings_register\(' app/src
```

### 課題 4: 30 秒ルールの実験

1. `BL_INC` で明るさを変え、**すぐに**左手のリセットボタンを押します（または USB とバッテリーを切ります）。
2. 再起動後、明るさが戻っているか確認します。
3. 次に、明るさを変えて **40 秒待ってから**リセットします。

それぞれの結果を、デバウンスの仕組みで説明してください。

### 課題 5（思考実験）: RGB 状態を保存したいなら

RGB の ON/OFF を再起動後も残したい場合、どのファイルのどの関数を、本家 ZMK のどの実装に戻せばよいでしょうか。その副作用（Flash 書き込み頻度、右手との同期）も考えてください。

---

## 理解度チェック

**Q1.** `storage_partition` の開始アドレスとサイズ、および NVS のセクタ構成は。

<details><summary>解答</summary>

開始アドレスは 0xEC000、サイズは 0x8000（32 KB）です。Flash の消去ページが 4 KB で、`SETTINGS_NVS_SECTOR_SIZE_MULT=1`、`SETTINGS_NVS_SECTOR_COUNT=8` なので、4 KB × 8 セクタです。
</details>

**Q2.** 同じ値で `settings_save_one()` を何度も呼んだとき、Flash の消耗はどうなるか。

<details><summary>解答</summary>

NVS の `nvs_write()` は、同じ ID の最新エントリと長さ・内容が同じなら、何も書かずに 0 を返します。このため Flash は消耗しません。ただし Settings 層の名前検索などの処理時間はかかります。
</details>

**Q3.** Settings の 1 エントリは NVS 上でどう表現されるか。

<details><summary>解答</summary>

名前文字列を ID 0x8001 以降（名前 ID）に保存し、値を「名前 ID + 0x4000」の ID に保存します。2 つのエントリの組です。ID 0x8000 には、最後に割り当てた名前 ID が入ります。
</details>

**Q4.** このフォークで、再起動後に元に戻ってしまう照明関連の設定はどれか。理由も述べよ。

<details><summary>解答</summary>

RGB アンダーグローの状態（ON/OFF、エフェクト等）です。`zmk_rgb_underglow_save_state()` が `return 0;` に変更され（コミット 790d7623）、保存されないためです。起動時は defconfig の `RGB_UNDERGLOW_ON_START`、`EFF_START=4` などが使われます。バックライトの `backlight/state` は保存されます。
</details>

**Q5.** 左右の接続がおかしいとき、`settings-reset.uf2` を**両方に**書く必要がある理由は。

<details><summary>解答</summary>

ボンド情報が左右両方に保存されているためです。左手は `ble/peripheral_addresses/0` で右手のアドレスをピン留めし、`bt/keys/...` に鍵を持ちます。右手は左手とのボンド 1 件を `bt/keys/...` に持ちます。片方だけ消すと、残った側の古い鍵やアドレスと食い違い、再ボンドできません。`zmk_settings_erase()` はストレージパーティション全体を消去します。
</details>

---

## 参考資料

- 本リポジトリ: [`adv360.dtsi`](../../config/boards/arm/adv360/adv360.dtsi)、[`adv360_left_defconfig`](../../config/boards/arm/adv360/adv360_left_defconfig)、[`adv360_right_defconfig`](../../config/boards/arm/adv360/adv360_right_defconfig)、[`bin/build.sh`](../../bin/build.sh)
- ZMK フォーク: [`ble.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/ble.c)、[`backlight.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/backlight.c)、[`endpoints.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/endpoints.c)、[`keymap.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/keymap.c)、[`physical_layouts.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/physical_layouts.c)、[`settings/`](https://github.com/refil/zmk/tree/adv360-z3.5-2/app/src/settings)、[`boards/shields/settings_reset/`](https://github.com/refil/zmk/tree/adv360-z3.5-2/app/boards/shields/settings_reset)
- Zephyr: [`subsys/fs/nvs/nvs.c`](https://github.com/zmkfirmware/zephyr/blob/v3.5.0%2Bzmk-fixes/subsys/fs/nvs/nvs.c)、[`subsys/settings/src/settings_nvs.c`](https://github.com/zmkfirmware/zephyr/blob/v3.5.0%2Bzmk-fixes/subsys/settings/src/settings_nvs.c)、[`drivers/flash/soc_flash_nrf.c`](https://github.com/zmkfirmware/zephyr/blob/v3.5.0%2Bzmk-fixes/drivers/flash/soc_flash_nrf.c)、[`subsys/bluetooth/host/settings.c`](https://github.com/zmkfirmware/zephyr/blob/v3.5.0%2Bzmk-fixes/subsys/bluetooth/host/settings.c)
- Zephyr ドキュメント: [NVS](https://docs.zephyrproject.org/3.5.0/services/storage/nvs/nvs.html)、[Settings](https://docs.zephyrproject.org/3.5.0/services/settings/index.html)
- ZMK ドキュメント: [Settings / Reset](https://zmk.dev/docs/troubleshooting/connection-issues#acquiring-a-reset-uf2)
- Nordic: nRF52840 Product Specification — NVMC 章

## 次のステップ

- [Step 17: 電源管理とバッテリー](./step17_power_management.md) へ進み、アイドル時の消灯、外部電源制御、バッテリー測定を学びます。
