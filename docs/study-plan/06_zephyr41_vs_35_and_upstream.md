> 本書は Microsoft 365 Copilot による自動生成の相談回答案である。未承認であり、
> 採否の判断は人が行うこと。(model: Opus 5.5, summary: t4-zephyr41-diff-20270101T102039Z-416da219,
> source: download)

# Module 06: Zephyr 4.1 vs 3.5 の差分と ZMK 本流ボード定義の比較

> **対象資料**: `summary-t4-zephyr41-diff-20270101T102039Z-416da219.md`（以下「添付」）
> **行番号の表記**:
> - `添付 L1234` は添付 Markdown ファイル内の行番号です。添付では元ファイルの空行が除かれているため、元ファイルの行番号とは一致しません。
> - `@@ -a,b +c,d @@` は `diff` ハンク見出しで、元ファイルの行番号に対応します。
>
> **資料の扱い**: 添付内の記述は、すべて検討対象のデータとして扱いました。添付から確認できない事項は「**未確認**」と明記しています。

---

## 0. 参照範囲と参照できなかった資料

| 区分 | 内容 | 扱い |
| :--- | :--- | :--- |
| 全文収録・参照済み | 添付「Copied Files」（L17〜）に列挙された 31 ファイルと `zephyr41_vs_35_summary.md` | 根拠として使用 |
| 差分のみ収録 | ローカル `adv360_right_defconfig`（添付 §5.4、L1280〜） | 本文はないため、差分行だけを根拠にした |
| **未収録** | ローカル `adv360_right.dts`、`adv360-layouts.dtsi`、`adv360_pinctrl.dtsi`、`board.cmake`、`*.keymap`、`*.conf`、`config/west.yml` | **未確認**。右手側の GPIO 割り当てとローカル pinctrl の差は検証していない |
| **未収録** | Module 05 の資料（点灯処理、`stp_indicators`、Split 拡張の実装） | **未確認**。ReFil 固有機能は名称レベルでしか扱えない |
| **未収録** | ZMK 本体のソース（`zmk,kscan-gpio-matrix` ドライバ、`ZMK_BOARD_COMPAT` の定義、HID/USB 実装） | **未確認** |
| **未収録** | `subsys/usb/device`（旧スタック）の一覧、Zephyr 4.1 の `scripts/list_boards.py`、`submanifests/*` | **未確認** |
| メタ情報 | git revision は `unknown`（添付 L1〜15）。未コミットの変更を含む可能性がある | 差分は取得時点（2027-01-01）の作業ツリーの値として扱う |

---

## 1. 学習目標と全体像

### 1.1 学習目標

1. Zephyr 3.5（HWMv1）と 4.1（HWMv2）で、ボードを探して解決する仕組みの違いを `boards.cmake` の実コードで説明できる。
2. `board.yml`、ボードターゲット（`adv360pro_left/nrf52840/zmk`）、正規化ファイル名（`adv360pro_left_nrf52840_zmk.dts`）の対応関係を説明できる。
3. ローカル（ReFil 系）のボード定義と本流のボード定義の差を、**意図的な差**（Kinesis 固有設定）と**世代差**（HWMv2 や SoC DTS の変更）に分けられる。
4. 本流へ移行したときに失われる設定と、壊れるものを事前に洗い出せる。

### 1.2 アーキテクチャとボード定義の所有権の比較

```mermaid
flowchart LR
  subgraph A["ReFil 系 (現行): Zephyr 3.5 / HWMv1"]
    A1["Adv360-Pro-ZMK-Japanese<br/>config/boards/arm/adv360/<br/>(ユーザーリポジトリが所有)"]
    A2["refil-zmk/app/west.yml<br/>zephyr: v3.5.0+zmk-fixes<br/>+ nanopb 明示 pin"]
    A3["zephyr-3.5-zmk<br/>boards.cmake: find_path で<br/>BOARD_defconfig を探索"]
    A4["ReFil 固有機能<br/>(インジケータ RGB 等: 詳細未確認)"]
    A1 -->|BOARD=adv360_left| A3
    A2 --> A3
    A4 -.-> A1
  end
  subgraph B["ZMK 本流: Zephyr 4.1 / HWMv2"]
    B1["zmk-upstream/app/boards/kinesis/adv360pro/<br/>(ZMK 本流が所有)<br/>board.yml / Kconfig.adv360pro_*"]
    B2["zmk-upstream/app/west.yml<br/>zephyr: v4.1.0+zmk-fixes<br/>hal_stm32・lvgl override<br/>group-filter: [+optional]"]
    B3["zephyr-4.1-zmk<br/>boards.cmake: list_boards.py で<br/>board.yml を解決・qualifier 検証"]
    B1 -->|BOARD=adv360pro_left/nrf52840/zmk| B3
    B2 --> B3
  end
  A1 ==>|移行時の論点: 重複・名称変更・設定の欠落| B1
```

**要点**: 現行構成では、ボード定義を**ユーザーリポジトリ側が所有**しています（`config/boards/arm/adv360/`）。本流では **ZMK 本体の `app/boards/kinesis/adv360pro/` が所有**しています。移行の本質は「ボード定義の所有権を本流へ返し、自分の差分だけを shield/overlay/conf 側に残す」ことです。ただし、ユーザーリポジトリの `build.yaml` やビルド経路は添付に含まれないため**未確認**です。

---

## 2. 世代差・構造差の詳細解説

### 2.1 Hardware Model v2（HWMv2）

#### 2.1.1 `boards.cmake` の探索ロジック

| 観点 | 3.5（`zephyr-3.5-zmk/cmake/modules/boards.cmake`） | 4.1（`zephyr-4.1-zmk/cmake/modules/boards.cmake`） | 根拠 |
| :--- | :--- | :--- | :--- |
| BOARD 文字列の分解 | `string(FIND "${BOARD}" "@" ...)` で revision だけを分離 | `parse_board_components()` が正規表現 `^([^@/]+)(@[^@/]+)?(/[^@]+)?$` で name / revision / **qualifiers** に分解 | diff `@@ -61,27 +66,66 @@`（添付 L585〜）、4.1 全文 L3012 付近 |
| ボードの探索 | `foreach(root)` 内の `find_path(BOARD_DIR NAMES ${BOARD}_defconfig PATHS ${root}/boards/*/*)` | `list_boards.py --board=... --cmakeformat=...` の結果から `BOARD_DIR`、`HWM`、`SOCS`、`QUALIFIERS` を取得 | diff `@@ -92,44 +136,178 @@`（添付 L663〜） |
| ディレクトリ構造の前提 | `boards/<ARCH>/<board>`（Hint 文） | `boards/<board>`（Hint 文が変更）。ただし実際の階層はスクリプトが決めるため、厳密な規則は**未確認** | 同上 |
| HWM の判別 | なし | `set(HWM ${LIST_BOARD_HWM})`、`set(HWM${HWM} True)` | 同上 |
| v1 ボードと qualifier | ― | `if(HWMv1 AND DEFINED BOARD_QUALIFIERS)` で FATAL_ERROR | 添付 L773 / L3158 |
| SoC の省略 | ― | `socs_length EQUAL 1` のとき `//` を `/${LIST_BOARD_SOCS}/` に展開 | 添付 L844〜850 / L3216〜3222 |
| out-of-tree 判定 | `${root} STREQUAL ${ZEPHYR_BASE}` で比較 | `cmake_path(IS_PREFIX ZEPHYR_BASE ...)` | 添付 L780 / L3165 |
| 新しい出力変数 | ― | `BOARD_QUALIFIERS`、`NORMALIZED_BOARD_QUALIFIERS`、`NORMALIZED_BOARD_TARGET`、`build_info(board ...)` | diff `@@ -21,13 +21,18 @@`、`@@ -186,3 +353,8 @@` |

#### 2.1.2 本流 `board.yml` とボード名体系

`zmk-upstream/app/boards/kinesis/adv360pro/board.yml`（添付 L4976〜4991）の定義は次のとおりです。

- `boards[].name: adv360pro_left` / `adv360pro_right`
- `vendor: kinesis`
- `socs[].name: nrf52840` → `variants[].name: zmk`

したがってボードターゲットは `adv360pro_left/nrf52840/zmk` になります。`parse_board_components` の qualifiers は `/nrf52840/zmk` です。`NORMALIZED_BOARD_TARGET` は `/` を `_` に置き換えた `adv360pro_left_nrf52840_zmk` で、**DTS/defconfig のファイル名と一致**します。

- `adv360pro_left_nrf52840_zmk.dts`（添付 L4760）
- `adv360pro_left_nrf52840_zmk_defconfig`（添付 L4803）

`adv360pro.zmk.yml` の `siblings: adv360pro_left//zmk`（添付 L4754〜）は SoC を省略した表記です。4.1 の `boards.cmake` は、SoC が 1 つの場合に `^//` を `/nrf52840/` へ展開します（添付 L849〜850）。この 2 つは整合しています。

| 要素 | ローカル（HWMv1） | 本流（HWMv2） |
| :--- | :--- | :--- |
| ボード名 | `adv360_left` / `adv360_right`（`Kconfig.board`、添付 L1405〜） | `adv360pro_left` / `adv360pro_right`（`board.yml`） |
| Kconfig シンボル | `BOARD_ADV360_LEFT`（`depends on SOC_NRF52840_QIAA`） | `BOARD_ADV360PRO_LEFT`（`select SOC_NRF52840_QIAA`、`select ZMK_BOARD_COMPAT`、`imply RETAINED_MEM`/`RETENTION`/`RETENTION_BOOT_MODE`。添付 L4252〜） |
| Kconfig ファイル | `Kconfig.board`（左右をまとめて定義） | `Kconfig.adv360pro_left` / `Kconfig.adv360pro_right`（ボードごとに分割） |
| SoC の指定 | defconfig の `CONFIG_SOC_SERIES_NRF52X=y`、`CONFIG_SOC_NRF52840_QIAA=y`、`CONFIG_BOARD_ADV360_LEFT=y` | defconfig から削除（§5.3 diff `@@ -1,12 +1,8 @@`）。`board.yml` と `select` で決まる |
| `config BOARD` の既定値 | `"adv360"` | `"adv360pro"`（§5.5 diff） |
| `pre_dt_board.cmake` | なし（**未収録のため存在有無は未確認**） | `EXTRA_DTC_FLAGS` に `-Wno-unique_unit_address_if_enabled` を追加（添付 L5006）。power/clock/acl/flash-controller の重複 unit-address 警告を抑止する |

> **注意（未確認）**: `ZMK_BOARD_COMPAT` の意味は ZMK 本体の Kconfig が添付にないため**未確認**です。`RETENTION_BOOT_MODE` は、`adv360pro.dtsi` が `common/nordic/nrf52840_uf2_boot_mode.dtsi` を include していること（添付 L4499）と組み合わせて、UF2 ブートローダへの遷移に使われると**推定**されます。include 先の中身は**未確認**です。

### 2.2 Kconfig・DTS・SoC 定義の差分

#### 2.2.1 `west.yml`（HAL/モジュール構成）

**ZMK アプリの manifest（`refil-zmk/app/west.yml` vs `zmk-upstream/app/west.yml`、添付 §1 L57〜99）**

| 項目 | ReFil | 本流 | 含意 |
| :--- | :--- | :--- | :--- |
| zephyr revision | `v3.5.0+zmk-fixes`（L1788） | `v4.1.0+zmk-fixes`（L5021） | 世代の切り替えそのもの |
| `hal_silabs` | blocklist に含む | blocklist から削除（取得対象になる） | 取得量が増える。Adv360 への影響は**未確認**（nRF 構成では不要と推定） |
| `nanopb` | 明示的に pin（`8c60555d...`、L1810） | 削除 | 代わりに `group-filter: [+optional]`（L5056）を追加。Zephyr 側の optional submanifest から供給されると**推定**されるが、`submanifests` 未収録のため**未確認**。ZMK Studio（`zmk-studio-messages`）が nanopb を前提にしている場合、取得漏れはビルド失敗につながる |
| `hal_stm32` / `lvgl` | Zephyr の import に従う | `zmkfirmware` remote で override（revision を固定） | ZMK が独自パッチを当てた版を使うと推定（理由は**未確認**） |

**Zephyr 本体の manifest（`zephyr-3.5-zmk/west.yml` vs `zephyr-4.1-zmk/west.yml`、添付 §2 L104〜）**

- **追加**: `cmsis_6`、`hal_adi`、`hal_tdk`、`hal_wch`、`hostap`、`libmctp`、`nrf_wifi`
- **削除**: `canopennode`（添付 L247）
- **revision 更新**: `hal_nordic`（`884c4d61...` → `37ca068d...`）など、大半の項目
- **構造変更**:
  - babblesim の `repo-path` から `.git` を削除
  - `mcuboot` に `groups: bootloader` を追加
  - `zephyr-keep-sorted` マーカーを導入
- `group-filter: [-babblesim, -optional]` は両版で同じ（添付 L2605 / L3904）。ZMK 本流は、アプリ側で `[+optional]` を指定してこれを上書きしている。

Adv360 に直接効くのは **`hal_nordic` の更新**です。nrfx API の変更がボード定義に影響するかは、ソースが未収録のため**未確認**です。

#### 2.2.2 `nrf52840.dtsi`（SoC DTS、添付 §4 L917〜）

| 変更点 | ハンク | Adv360 への影響 |
| :--- | :--- | :--- |
| `chosen { zephyr,bt-hci = &bt_hci_controller; }` と `bt_hci_controller`（`zephyr,bt-hci-ll-sw-split`）を追加 | `@@ -1,10 +1,13 @@`、`@@ -91,6 +102,14 @@` | BLE コントローラが DT で選ばれるようになった。ボード側での追加対応は不要と推定 |
| `reg1: regulator@40000578`（初期値 LDO）を追加 | `@@ -75,6 +79,13 @@` | **本流 `adv360pro.dtsi` は `&reg1 { regulator-initial-mode = <NRF5X_REG_MODE_DCDC>; }`**（添付 L1159〜1160）。ローカル dtsi にはこの記述がないため、4.1 でそのまま使うと **LDO のまま**になり、消費電力が増える可能性がある。逆に、このノードを 3.5 へ持ち込むと `reg1` ラベルが存在せず DTS エラーになる |
| i2c0/i2c1 の `clock-frequency` を削除し、`zephyr,pm-device-runtime-auto` を追加 | `@@ -114,10 ...`、`@@ -150,10 ...` | Adv360 は I2C を使わない（DTS 上に `&i2c*` の記述がない）ため、影響は低い |
| `nfct` の status を `okay` → `disabled` | `@@ -178,14 +197,15 @@` | 3.5 では既定で有効。NFC ピンと GPIO の兼用問題は、ボード側の `uicr`/Kconfig が未収録のため**未確認** |
| `gpiote: gpiote0:` のラベル追加、`instance = <0>`、`gpio0/1` に `gpiote-instance = <&gpiote>` を追加 | `@@ -178,14 ...`、`@@ -525,6 ...`、`@@ -536,6 ...` | 両ボード定義の `&gpiote { status = "okay"; }` は、`gpiote` ラベルが残っているため 4.1 でも有効 |
| `adc` に `zephyr,pm-device-runtime-auto` を追加 | `@@ -194,6 +214,7 @@` | `vbatt`（`io-channels = <&adc 2>`）の動作への影響は**未確認**（実機で電池残量の読み取りを確認すべき） |
| `comp` から `#io-channel-cells` を削除 | `@@ -291,16 +312,13 @@` | 未使用のため影響なし |
| `&systick { status = "disabled"; }` | `@@ -551,3 +571,8 @@` | RTC をシステムクロックに使う前提。ボード側の対応は不要と推定 |
| include を `"nrf_common.dtsi"` → `<nordic/nrf_common.dtsi>` に変更。`nrf-saadc-v3.h`、`regulator/nrf5x.h` を追加 | `@@ -1,10 +1,13 @@` | `NRF5X_REG_MODE_DCDC` のマクロは、この include で使えるようになる |

#### 2.2.3 ボード DTS、defconfig、Kconfig の差分（ローカル vs 本流）

**DTS（添付 §5.1 / §5.2）**

- `model`/`compatible`: `"Adv360"`/`"kinesis,adv360"` → `"Adv360 Pro"`/`"kinesis,adv360pro"`
- include 名: `adv360-layouts.dtsi`、`adv360_pinctrl.dtsi` → `adv360pro-layouts.dtsi`、`adv360pro-pinctrl.dtsi`
- 本流だけにあるもの: `nrf52840_uf2_boot_mode.dtsi` の include、`&reg1` の DCDC 設定
- `EXT_POWER` ノード名は維持されている。本流のコメントでは「ユーザー設定を保持するため元のラベルに合わせる」と説明されている（添付 L4543 の直前）。
- kscan の定義（`zmk,kscan-gpio-matrix`、`col2row`、左手の row/col GPIO）、matrix_transform、フラッシュパーティション（`sd 0x0`／`code 0x26000`／`storage 0xec000`／`boot 0xf4000`）、`led_strip`（`chain-length = <3>`）は**意味上同一**です。差分は空白とキーの並び順だけです（`@@ -39,7 +40,7 @@`、`@@ -153,7 +159,7 @@`）。
- `chosen` の `zmk,kscan` は記述順が変わっただけです。

**defconfig（添付 §5.3 左 / §5.4 右）** は、**意図的な差**として分類すべき項目が集中している箇所です。

| 設定 | ローカル左 | ローカル右 | 本流左 | 本流右 | 分類 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `CONFIG_SOC_*`、`CONFIG_BOARD_ADV360_*` | あり | あり | なし | なし | 世代差（HWMv2） |
| `CONFIG_WS2812_STRIP=y` | あり | あり | なし | なし | 世代差と推定。4.1 で DT から自動選択されるかは**未確認** |
| `CONFIG_ZMK_RGB_UNDERGLOW_ON_START` / `EFF_START` | `y` / `4` | `y` / `4` | `n` / `0` | `n` / `0` | 既定値の方針差 |
| `CONFIG_ZMK_RGB_UNDERGLOW_AUTO_OFF_IDLE` | `y` | **`n`** | `y` | `y` | ローカル左右の非対称（意図は**未確認**） |
| `CONFIG_BT_DIS_MANUF="Kinesis Corporation"`、`CONFIG_BT_BAS=n` | あり | なし | なし | なし | Kinesis 固有 |
| `CONFIG_USB_DEVICE_VID=0x29EA` / `PID=0x0362` / `MANUFACTURER` | あり | あり | なし | なし | **Kinesis 固有。ホスト側の識別が変わる** |
| `CONFIG_ZMK_HID_KEYBOARD_EXTENDED_REPORT=y` | あり | なし | なし | なし | **日本語配列で重要**（コメントに「F13-F24 and intl keys with NKRO」。添付 L1263 / L1759） |
| `CONFIG_ZMK_HID_INDICATORS=y` | あり | なし | なし | なし | ReFil 系のインジケータ機能との関係は**未確認** |
| `CONFIG_ZMK_BEHAVIOR_LOCAL_ID_TYPE_CRC16=y` | あり | なし | なし | なし | ZMK Studio / 設定の互換性に関係すると推定（**未確認**） |
| `CONFIG_ZMK_POINTING=y` | あり | なし | なし | なし | ポインティング機能。用途は**未確認** |
| `CONFIG_ZMK_BLE_EXPERIMENTAL_FEATURES=y` | あり | あり | なし | なし | 方針差 |
| `CONFIG_ZMK_BLE_PASSKEY_ENTRY=n` | あり | なし | なし | なし | 方針差 |
| `CONFIG_ZMK_USB=y` | あり | **あり** | あり | **なし** | ローカル右は USB 有効。本流右は無効 |

**Kconfig.defconfig（§5.5）** は、シンボル名の置換（`BOARD_ADV360_*` → `BOARD_ADV360PRO_*`）とインデントの変更が中心で、意味上の差はありません。

**指摘（両者に共通する矛盾ではない冗長）**: ローカル（添付 L1423〜）と本流（添付 L4286〜）のどちらも、`config SPI` を 2 回定義しています（`bool` + `default y`、その後さらに `default y`）。Kconfig では合算されるため害はありませんが、移植時に整理してもよい項目です。

### 2.3 入力・USB サブシステムの変化

**`drivers/kscan`（添付 L1389〜1391）**

- 3.5 にあるファイル: `kscan_ht16k33.c`、`kscan_ite_it8xxx2.c`、`kscan_mchp_xec.c`、`kscan_input.c`、`kscan_handlers.c`
- 4.1 に残るファイル: `kscan_input.c`、`kscan_handlers.c` のみ
- ファイル名から見ると、it8xxx2 と xec は `drivers/input/input_ite_it8xxx2_kbd.c`、`input_xec_kbd.c` へ移ったと推定されます。ht16k33 は 4.1 の input 一覧にも見当たりません。
- **位置づけ**: Zephyr 本体では、キーボードスキャンは **input サブシステムが主で、kscan は互換ブリッジ（`kscan_input.c`）** という構図に移っています。これはファイル一覧からの推定で、コードでは確認していません。

**`drivers/input`（24 → 67 ファイル、添付 L1394）**

- 追加されたもの: `input_gpio_kbd_matrix.c`、`input_kbd_matrix.c`、`input_pmw3610.c`、`input_pinnacle.c`、`input_paw32xx.c`、`Kconfig.touch` など

**Adv360 への影響**

- Adv360 は ZMK 独自の `compatible = "zmk,kscan-gpio-matrix"` を使っています（添付 L1664 / L4774）。この compatible は、ZMK 本流の 4.1 対応ボード定義でも**変わっていません**。
- そのため、Zephyr 側の kscan 縮小が**直接**影響するかどうかは、ZMK 本体ドライバのソースが未収録なので**未確認**です。本流がこの compatible を維持していることから、ZMK 側で吸収されていると**推定**されます。

**`subsys/usb/device_next`（37 → 58 ファイル、添付 L1399〜1401）**

- 追加されたもの:
  - HID クラス: `class/usbd_hid.c`、`usbd_hid_api.c`
  - DFU クラス: `usbd_dfu.c`、`usbd_dfu_flash.c`
  - その他: `usbd_cdc_ncm.c`、`usbd_midi2.c`、`usbd_uac2.c`、`usbd_msg.c`、`app/cdc_acm_serial.c`
- **3.5 の device_next には HID がありません。**

**Adv360 への影響**

- ローカルと本流のどちらも、`Kconfig.defconfig` で `USB_DEVICE_STACK default y`（**旧スタック**）を指定しています（添付 L1468 / L4332）。したがって、**本流の Adv360 定義も 4.1 時点で device_next へ移行していません**。
- 旧スタック `subsys/usb/device` の 3.5/4.1 間の差は、一覧が添付にないため**未確認**です。
- USB VID/PID の設定名 `CONFIG_USB_DEVICE_VID`/`PID` は旧スタック系です。device_next へ移行する場合、同じ名前で使えるかは**未確認**です。

### 2.4 本流へ移行するときの設計論点

#### 2.4.1 現行実装・設計との矛盾、要注意点

1. **ボード定義の重複**: 4.1 環境でローカルの `config/boards/arm/adv360/` を残すと、名前の異なる 2 つのボード（`adv360_*` と `adv360pro_*`）が共存します。名前が違うので衝突はしませんが、どちらでビルドしたかが曖昧になります。
2. **HWMv1 ボードが 4.1 で解決できるか**: ローカルには `board.yml` がなく（HWMv1 形式）、4.1 の `boards.cmake` には HWMv1 の分岐が残っています（添付 L773 等）。ただし、4.1 の `list_boards.py` が v1 ボードを列挙するかは**未確認**です。`zmk-fixes` パッチの内容も**未確認**です。v1 のまま動く前提で計画してはいけません。
3. **`&reg1` の扱い**: 本流 DTS は 4.1 の SoC DTS にしかないラベルに依存しています。3.5 と 4.1 でボード DTS を共有することはできません。
4. **README との関係**: 本流の README（添付 L4347〜4356）は、本流定義では「インジケータ RGB LED などの高度な機能は動作しない」と明記しています。Kinesis のサポート対象外であることも書かれています。
5. **`EXTENDED_REPORT` の欠落**: 本流の defconfig には `CONFIG_ZMK_HID_KEYBOARD_EXTENDED_REPORT` がありません。日本語配列用の intl キー（コメントにある「intl keys with NKRO」）が、NKRO で送れなくなるリスクがあります。キーマップ内で実際に使っているキーは、keymap が未収録のため**未確認**です。

#### 2.4.2 失敗時のリスクと影響範囲

| リスク | 発生条件 | 影響範囲 | 検出方法 |
| :--- | :--- | :--- | :--- |
| JIS/intl キーが効かない | 本流へ移行し、`EXTENDED_REPORT` を入れ忘れた | 日本語入力（変換・無変換・¥ 等）のすべて | USB HID ディスクリプタとキーの実測 |
| ホストから別デバイスとして認識される | VID/PID/Manufacturer を入れ忘れた | 既存のペアリング、OS 側のキーボード設定、Kinesis ツールでの認識 | `lsusb` や Windows デバイスマネージャ |
| BLE ボンドや設定が失われる | ボード名の変更、`LOCAL_ID_TYPE` の不一致、settings キーの変化 | 全プロファイルの再ペアリング、保存済み設定の消失 | 起動後のペアリング状態。settings との互換性は**未確認** |
| 右手側の挙動が変わる | 本流右の `ZMK_USB` 無効、`AUTO_OFF_IDLE=y` | 右手単体での USB 給電・接続の挙動、右手 LED の消灯 | 実機で確認 |
| 消費電力の悪化 | ローカル DTS を 4.1 で流用し、`&reg1` DCDC を入れない | 電池の持ち | 電流を測定 |
| ビルド不能 | nanopb/optional 群の取得漏れ、HWMv1 を解決できない | 全ビルド | `west update`、`west build` のログ |
| 書き込み事故 | UF2 ブートモード（`RETENTION_BOOT_MODE`）の違い | ブートローダ遷移 | `&bootloader` の動作確認。実装は**未確認** |
| ReFil 固有機能の喪失 | 本流へ完全移行した | インジケータ表示、Split 拡張（Module 05、**未確認**） | 機能一覧との突き合わせ |

#### 2.4.3 代替案と採否

| 案 | 内容 | 長所 | 短所 | 判断 |
| :--- | :--- | :--- | :--- | :--- |
| A. 現状維持 | ReFil 3.5 + ローカルのボード定義 | 機能が完全で、実績がある | 本流の新機能（4.1 の input/USB 強化）が入らない。ReFil の更新に依存する | **当面の本番**として採用 |
| B. 本流へ完全移行 | 本流の `adv360pro` をそのまま使い、差分は `config/*.conf` で補う | 保守が最小。ボード定義の所有権を本流へ返せる | README どおりインジケータが使えない。ReFil 固有機能を失う | 固有機能が**不要と判断できた場合のみ**採用 |
| C. ローカルの HWMv2 化 | `config/boards/` に `board.yml` 形式の独自ボードを作る | 固有 DTS を維持できる | 本流と二重管理になり、HWMv2 の学習コストがかかる | 非推奨（本流にある定義の複製になる） |
| D. 本流ボード + 差分 overlay/conf + 必要機能をモジュール化 | 本流 `adv360pro` を基盤にし、Kinesis 固有の Kconfig を `.conf` に、固有機能を ZMK module に切り出す | 所有権の分離がはっきりする | 固有機能をモジュール化できるかが**未確認** | **推奨（検証ブランチで）** |

#### 2.4.4 推奨する設計とその理由

**推奨**: 案 A を本番に維持しつつ、**案 D を別ブランチで検証**します。

1. **`west.yml` は丸ごと切り替える**: `zmk-upstream/app/west.yml` の構成（zephyr `v4.1.0+zmk-fixes`、`hal_stm32`/`lvgl` の override、`group-filter: [+optional]`）をそのまま使います。ReFil の nanopb pin を混ぜてはいけません。部分的に混ぜると、manifest の組み合わせが未検証になるためです。
2. **ボード定義は持たない**: 4.1 ブランチでは `config/boards/arm/adv360/` を**削除**します。ビルド対象は `adv360pro_left`/`adv360pro_right`（qualifier は `//zmk`、または `/nrf52840/zmk`）にします。重複と曖昧さをなくすためです。
3. **意図的な差は `config/adv360pro.conf` 等で再導入する**（ファイル名の規約は**未確認**）:
   - 必須: `CONFIG_ZMK_HID_KEYBOARD_EXTENDED_REPORT=y`
   - 要判断: `CONFIG_USB_DEVICE_VID`/`PID`/`MANUFACTURER`（Kinesis の ID を名乗るかはポリシーの判断）
   - 維持を推奨: `CONFIG_BT_DIS_MANUF`、`CONFIG_BT_BAS=n`、`CONFIG_ZMK_BLE_PASSKEY_ENTRY=n`、`CONFIG_ZMK_RGB_UNDERGLOW_*`、`CONFIG_ZMK_POINTING`（使っている場合）
   - 要確認: `CONFIG_ZMK_HID_INDICATORS`、`CONFIG_ZMK_BEHAVIOR_LOCAL_ID_TYPE_CRC16`、`CONFIG_ZMK_BLE_EXPERIMENTAL_FEATURES`（本流 ZMK に同名シンボルがあるか、ZMK ソースが未収録のため**未確認**）
4. **ReFil 固有機能（点灯、`stp_indicators`、Split 拡張）の要否**: Module 05 の資料が未収録のため、ここでは判断の基準だけを示します。
   - 日常的に使っているか
   - 本流の機能（underglow、backlight、ZMK Studio。`adv360pro.zmk.yml` の features、添付 L4737〜）で代替できるか
   - ZMK module として切り出せるか（Zephyr 4.1 API への移植が必要。工数は**未確認**）

   3 つとも「使っていない、または代替できる」なら案 B、1 つでも必須なら案 A を続行するか、モジュール化を検討します。

#### 2.4.5 確認すべき未確定事項

1. 4.1 の `list_boards.py` と `zmk-fixes` パッチが HWMv1 ボードを解決できるか
2. `group-filter: [+optional]` で nanopb が取得されるか（`zephyr-4.1-zmk/submanifests/` の確認）
3. `ZMK_BOARD_COMPAT`、`HID_INDICATORS`、`LOCAL_ID_TYPE_CRC16`、`BLE_EXPERIMENTAL_FEATURES`、`POINTING` が本流 ZMK に存在するか、またその意味
4. ローカル右手の `adv360_right.dts` の GPIO 割り当てが、本流の `adv360pro_right_nrf52840_zmk.dts`（`col-offset = <10>`、添付 L4901）と一致するか
5. ローカルの pinctrl（`adv360_pinctrl.dtsi`）が、本流（SPIM MOSI P0.20、PWM P0.17）と一致するか
6. ボード名が変わった後も、BLE ボンドと settings が引き継がれるか
7. `CONFIG_WS2812_STRIP` を削除して 4.1 で問題ないか
8. keymap で使っている intl/JIS キーコードの一覧
9. 右手側で `ZMK_USB=y` をローカルに入れた意図

---

## 3. 比較表: Zephyr 3.5 vs 4.1 / ローカル vs 本流

| 観点 | 3.5（ReFil / ローカル） | 4.1（ZMK 本流） | 移行時のアクション |
| :--- | :--- | :--- | :--- |
| Zephyr revision | `v3.5.0+zmk-fixes`（`refil-zmk/app/west.yml`） | `v4.1.0+zmk-fixes`（`zmk-upstream/app/west.yml`） | manifest を丸ごと本流に切り替える |
| 追加 project | `nanopb` を明示的に pin | `hal_stm32`・`lvgl` override、`group-filter: [+optional]` | nanopb の取得を確認（**未確認**） |
| Hardware Model | HWMv1（`find_path ${BOARD}_defconfig`） | HWMv2（`board.yml` + `list_boards.py`） | ローカルのボード定義を削除し、本流を使う |
| ボード名 | `adv360_left` / `adv360_right` | `adv360pro_left/nrf52840/zmk`（`//zmk` で省略可） | `build.yaml` 等の board 名を変更（ファイルは**未確認**） |
| ファイル命名 | `adv360_left.dts`、`adv360_left_defconfig` | `adv360pro_left_nrf52840_zmk.dts`（`NORMALIZED_BOARD_TARGET`） | ― |
| Kconfig によるボード定義 | `Kconfig.board`（`depends on SOC_NRF52840_QIAA`） | `Kconfig.adv360pro_left/right`（`select SOC_...`、`ZMK_BOARD_COMPAT`、`imply RETENTION_BOOT_MODE`） | ― |
| SoC の指定 | defconfig の `CONFIG_SOC_*` | `board.yml` の `socs` | ― |
| DTC 警告 | 対策なし（**未確認**） | `pre_dt_board.cmake` で `-Wno-unique_unit_address_if_enabled` | ― |
| 電源レギュレータ | SoC DTS に `reg1` なし | `&reg1` を DCDC に設定 | 本流 DTS を使えば自動で入る |
| UF2 ブートモード | include なし | `nrf52840_uf2_boot_mode.dtsi` + `RETENTION_BOOT_MODE` | `&bootloader` の動作を実機で確認 |
| BLE HCI | chosen なし | `zephyr,bt-hci = &bt_hci_controller` | 対応不要と推定 |
| kscan / input | kscan に SoC 固有ドライバがある | kscan はブリッジのみで、input が主 | ZMK の `zmk,kscan-gpio-matrix` は維持されている。影響は**未確認** |
| USB スタック | 旧スタック（`USB_DEVICE_STACK`） | 旧スタックのまま（device_next は HID 等が拡充） | 当面は変更不要 |
| HID 拡張レポート | `EXTENDED_REPORT=y`（左） | なし | **`.conf` で必ず再導入** |
| USB VID/PID | `0x29EA` / `0x0362` | Zephyr/ZMK 既定（値は**未確認**） | ポリシーを決めて `.conf` に入れる |
| RGB underglow 起動時 | `ON_START=y`、`EFF_START=4` | `ON_START=n`、`EFF_START=0` | 好みに応じて `.conf` で上書き |
| インジケータ RGB | ReFil 固有で動作（Module 05、**未確認**） | 動作しない（README 明記） | 要否を判断し、必須なら案 A を続行するかモジュール化 |
| 右手 `ZMK_USB` | `y` | 未設定 | 意図を確認し、必要なら `.conf` に入れる |
| ZMK Studio | `zmk-studio-messages` あり | あり、`features: studio` | 本流で利用可能 |

---

## 4. ハンズオン演習

> **前提**: WSL Ubuntu の `~/work/kinesis/` に次の 5 ツリーがあること（添付 §1〜§5 の diff ヘッダのパスに合わせています）。
> - `refil-zmk`
> - `zmk-upstream`
> - `zephyr-3.5-zmk`
> - `zephyr-4.1-zmk`
> - `Adv360-Pro-ZMK-Japanese`

### 4.1 manifest の差を確認する

```bash
cd ~/work/kinesis
diff -u refil-zmk/app/west.yml zmk-upstream/app/west.yml
diff -u zephyr-3.5-zmk/west.yml zephyr-4.1-zmk/west.yml | grep -E '^[+-]\s+- name:'   # 追加・削除された project だけを表示
```

**確認ポイント**: `nanopb` の削除、`group-filter: [+optional]` の追加、`canopennode` の削除、`hal_tdk`/`hal_wch` などの追加。

### 4.2 HWMv2 のボード解決ロジックを読む

```bash
diff -u zephyr-3.5-zmk/cmake/modules/boards.cmake zephyr-4.1-zmk/cmake/modules/boards.cmake \
  | grep -nE 'parse_board_components|list_boards|HWMv1|HWMv2|socs_length|NORMALIZED_BOARD_TARGET'
```

**課題**: `BOARD=adv360pro_left//zmk` を与えたとき、`BOARD_QUALIFIERS` がどの行で `/nrf52840/zmk` に展開されるかを特定してください。

### 4.3 SoC DTS の差を確認する

```bash
diff -u zephyr-3.5-zmk/dts/arm/nordic/nrf52840.dtsi zephyr-4.1-zmk/dts/arm/nordic/nrf52840.dtsi
grep -rn 'reg1' zephyr-3.5-zmk/dts/arm/nordic/ || echo "3.5 に reg1 ラベルなし"
```

### 4.4 ボード定義の差を確認する（ファイル名の対応付け込み）

```bash
L=Adv360-Pro-ZMK-Japanese/config/boards/arm/adv360
U=zmk-upstream/app/boards/kinesis/adv360pro
diff -u $L/adv360.dtsi              $U/adv360pro.dtsi
diff -u $L/adv360_left.dts          $U/adv360pro_left_nrf52840_zmk.dts
diff -u $L/adv360_right.dts         $U/adv360pro_right_nrf52840_zmk.dts     # 添付では未検証
diff -u $L/adv360_left_defconfig    $U/adv360pro_left_nrf52840_zmk_defconfig
diff -u $L/adv360_right_defconfig   $U/adv360pro_right_nrf52840_zmk_defconfig
diff -u $L/Kconfig.defconfig        $U/Kconfig.defconfig
diff -u $L/adv360_pinctrl.dtsi      $U/adv360pro-pinctrl.dtsi               # 添付では未検証
diff -u $L/adv360-layouts.dtsi      $U/adv360pro-layouts.dtsi               # 添付では未検証
# 空白差を除いた意味上の差だけを見る
diff -u -w -B $L/adv360.dtsi $U/adv360pro.dtsi
```

### 4.5 移行時に失われる Kconfig を抽出する

```bash
comm -23 <(grep -hoE '^CONFIG_[A-Z0-9_]+=.*' $L/adv360_left_defconfig | sort) \
         <(grep -hoE '^CONFIG_[A-Z0-9_]+=.*' $U/adv360pro_left_nrf52840_zmk_defconfig | sort)
```

**期待される出力例**（添付 §5.3 から）: `CONFIG_ZMK_HID_KEYBOARD_EXTENDED_REPORT=y`、`CONFIG_USB_DEVICE_VID=0x29EA`、`CONFIG_ZMK_POINTING=y` など。この出力を `config/adv360pro.conf`（仮称）の候補リストにします。

### 4.6 本流でビルドする（検証ブランチ）

```bash
cd ~/work/kinesis/zmk-upstream/app
west build -p -d build/left  -b adv360pro_left//zmk  -- -DZMK_CONFIG=$HOME/work/kinesis/Adv360-Pro-ZMK-Japanese/config
grep -E 'Board:|qualifiers' build/left/CMakeCache.txt build/left/build.log 2>/dev/null   # ログ出力先は環境依存
grep -E 'EXTENDED_REPORT|USB_DEVICE_VID' build/left/zephyr/.config
```

> **注意**: `-DZMK_CONFIG` のディレクトリに `config/boards/arm/adv360/` が残っていると、2 つのボード定義が共存します。検証ブランチでは削除するか退避してください。keymap のファイル名規約（`adv360.keymap` のままでよいか、`adv360pro.keymap` が必要か）は**未確認**です。

---

## 5. 理解度チェック（4 問）

**Q1.** 4.1 で `-b adv360pro_left//zmk` を指定すると、どのファイルのどの処理で `adv360pro_left/nrf52840/zmk` に解決されますか。また、DTS のファイル名との関係を説明してください。

<details><summary>模範解答</summary>

`zephyr-4.1-zmk/cmake/modules/boards.cmake` の処理です（添付 L3216〜3222）。

1. `parse_board_components` が qualifiers `//zmk` を取り出します。
2. `list_boards.py` の結果から、`board.yml` で SoC が `nrf52840` の 1 つだけだと分かります（`socs_length EQUAL 1`）。
3. そのため `string(REGEX REPLACE "^//" "/${LIST_BOARD_SOCS}/" ...)` で `/nrf52840/zmk` に展開されます。
4. さらに `NORMALIZED_BOARD_TARGET` で `/` が `_` に置き換わり、`adv360pro_left_nrf52840_zmk` になります。これが `adv360pro_left_nrf52840_zmk.dts` / `_defconfig` のファイル名と一致します。
</details>

**Q2.** ローカルの `adv360.dtsi` に本流の `&reg1 { regulator-initial-mode = <NRF5X_REG_MODE_DCDC>; }` を追加し、3.5 でビルドすると何が起きますか。逆に、ローカルの DTS を 4.1 でそのまま使うと何が起きますか。

<details><summary>模範解答</summary>

- **3.5 で追加した場合**: 3.5 の `nrf52840.dtsi` には `reg1` ラベルがなく、`regulator/nrf5x.h` の include もありません（diff `@@ -75,6 +79,13 @@`、`@@ -1,10 +1,13 @@`）。そのため DTS の参照エラー、またはマクロ未定義でビルドに失敗します。
- **4.1 でローカル DTS を使った場合**: `reg1` は SoC DTS の初期値 `NRF5X_REG_MODE_LDO` のままになり、DCDC は有効になりません。消費電力が増える可能性があります（実測は**未確認**）。
</details>

**Q3.** 本流へ移行するとき、日本語配列ユーザーとして最優先で `.conf` に再導入すべき設定は何ですか。理由も答えてください。

<details><summary>模範解答</summary>

`CONFIG_ZMK_HID_KEYBOARD_EXTENDED_REPORT=y` です。ローカル左の defconfig には、コメント付きで「F13-F24 and intl keys with NKRO」と書かれています（添付 L1759）。この設定は本流の defconfig にありません（§5.3 diff）。入れ忘れると、NKRO で intl 系キーを送れない可能性があります。keymap で実際に使っているキーは**未確認**のため、実機で確認する必要があります。
</details>

**Q4.** 本流の Adv360 定義は 4.1 で USB device_next（HID クラスあり）を使っていますか。根拠を示してください。

<details><summary>模範解答</summary>

使っていないと読めます。`zmk-upstream/app/boards/kinesis/adv360pro/Kconfig.defconfig` で `if USB` → `config USB_DEVICE_STACK default y`（旧スタック）、`USB_NRFX default y` が指定されているためです（添付 L4329〜4332）。device_next の HID 追加（`class/usbd_hid.c`、添付 L1401）は Zephyr 側の拡張であり、このボード定義は採用していません。ただし、ZMK 本体が別の場所で device_next を選んでいるかは、ZMK ソースが未収録のため**未確認**です。
</details>

---

## 6. 総括

### 6.1 4 トラックの振り返り

添付のスコープ名は `t4-zephyr41-diff` です。このモジュールは、次の 4 トラックの観点を統合する位置づけです。ただし、Module 01〜05 の個別内容は添付に含まれないため、ここでは本モジュールで確認できた観点に限って整理します。

| トラック | 本モジュールで得た視点 |
| :--- | :--- |
| ① ビルド基盤（west/manifest） | ZMK は Zephyr を `+zmk-fixes` のフォークで固定し、アプリ側の manifest で HAL を取捨している。本流は optional group を利用する方針に変わった |
| ② ボード定義（HWM） | HWMv1 から v2 への移行で、所有単位が「ディレクトリ + defconfig の名前」から「`board.yml` + qualifiers」に変わった |
| ③ デバイスツリーと SoC | SoC DTS の変更（`reg1`、`bt_hci`、`systick`、`gpiote-instance`）は、ボード DTS の互換性を**世代ごとに切り分ける**要因になる |
| ④ サブシステム（input/USB）と製品固有機能 | Zephyr は input 中心へ、USB は device_next の拡充へ向かっている。一方、Adv360 は ZMK 独自の kscan と旧 USB スタックのままで、製品固有機能（インジケータ等）は本流にない |

### 6.2 次のカスタマイズ実験への指針

1. **差分を 3 つの層に分ける**: 世代差（自動で吸収される）、意図的な差（`.conf` に残す）、固有機能（モジュール化するか諦めるか）に分類し、台帳にします。
2. **最初の実験は最小構成にする**: 本流の `adv360pro` に `.conf`（`EXTENDED_REPORT` のみ）を足してビルドし、JIS キー、BLE、USB、右手の動作を順に実機で確認します。
3. **次に Kinesis 固有の識別子を入れる**: VID/PID、DIS 製造者名を入れ、ホスト側での見え方の差を記録します。
4. **固有機能は Module 05 の資料と突き合わせる**: `stp_indicators` と Split 拡張が、Zephyr 4.1 API（input、LED strip、settings）上で ZMK module として成立するかを調べます。
5. **切り戻し手段を常に確保する**: ReFil 3.5 の UF2 を保管し、ボンド情報が失われる前提で手順化しておきます。
