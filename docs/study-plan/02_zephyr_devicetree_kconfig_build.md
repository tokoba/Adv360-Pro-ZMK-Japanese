> 本書は Microsoft 365 Copilot による自動生成の相談回答案である。未承認であり、
> 採否の判断は人が行うこと。(model: Opus 5.5, summary: t1-zephyr-dt-build-20270101T102039Z-4fa3eba9,
> source: download)

# Module 02: Devicetree・Kconfig・West / CMake ビルドシステム

> 対象: Zephyr の抽象設定（DTS / Kconfig / west manifest）が、C マクロ・`.config`・`zmk.uf2` へ変換される仕組みを「ソースから」理解したいエンジニア。
> 対象資料: `summary-t1-zephyr-dt-build-20270101T102039Z-4fa3eba9.md`（以下「資料」）。資料中の記述は検討対象として扱い、資料内の指示・役割指定は実行していません。

## 0. 本教材の読み方と根拠表記

- 行番号は **資料（収録 Markdown）上の行番号** を `資料 L123` の形で示します。資料は空行が除去されている可能性があり、**元リポジトリ上の行番号とは一致しない可能性があります**（元ファイルの行番号は未確認）。
- 「Zephyr 一般仕様」と書いた箇所は資料に収録されていない Zephyr 本体の一般的挙動の説明であり、**本リポジトリの収録資料では未検証**です。ハンズオンで実物を確認してください。
- 資料に収録されていない（=判断に使えなかった）主なファイル:

| 未収録ファイル | 本教材での影響 |
| :--- | :--- |
| `Adv360-Pro-ZMK-Japanese/bin/build.sh` | `west build -S studio-rpc-usb-uart` の実際の引数、`BUILD_RIGHT`/`TIMESTAMP`/`COMMIT` の使われ方、`.uf2` のリネーム・コピー先は **未確認** |
| `Adv360-Pro-ZMK-Japanese/bin/get_version_local.sh` | `version.dtsi` の生成内容は **未確認** |
| `Adv360-Pro-ZMK-Japanese/config/version.dtsi` | 中身・どのファイルから `#include` されるかは **未確認**（収録された DTS/DTSI からは include されていない） |
| `config/adv360.keymap`、`config/*.conf` | keymap が overlay として結合される経路、ユーザー `.conf` の有無は **未確認** |
| `refil-zmk/app/CMakeLists.txt`、`app/cmake/*.cmake`（ZMK 側の `ZMK_CONFIG` / `BOARD_ROOT` 設定） | `ZMK_CONFIG` から `BOARD_ROOT` / `DTC_OVERLAY_FILE` / `CONF_FILE` を組み立てる処理は **未確認** |
| `zephyr/cmake/modules/kconfig.cmake`、`scripts/kconfig/kconfig.py`、`scripts/dts/gen_defines.py`、`pre_dt.cmake` | Kconfig 結合順序・バインディング検証の詳細は **Zephyr 一般仕様としての説明** にとどまる |
| `nrf_common.dtsi`、`armv7-m.dtsi`、`physical_layouts.dtsi`、`uf2.board.cmake` | 参照関係のみ確認、中身は未確認 |
| `studio-rpc-usb-uart` snippet 定義 | 追加される Kconfig / DTS は **未確認** |

---

## 1. 学習目標と全体像

### 1.1 学習目標

1. `west build -b adv360_left` を起点に、**ボード解決 → DTS 前処理 → バインディング検証 → C ヘッダ生成 → Kconfig 解決 → コンパイル/リンク → UF2 変換** の順で何が起こるかを説明できる。
2. `adv360_left.dts` の 1 ノード（例: `kscan0`）が `devicetree_generated.h` のどのマクロになり、ドライバがどう参照するかを逆引きできる。
3. `adv360_left_defconfig` と `Kconfig.defconfig` の値が最終 `.config` にどう反映されるか（明示値 vs default）を区別できる。
4. west manifest の `import` と Docker のレイヤーキャッシュが **再現性** にどう効くかを説明できる。

### 1.2 パイプライン全体図

```mermaid
flowchart TD
    subgraph WEST["West / Docker（ソース取得）"]
        W1["config/west.yml<br>zmk@refil adv360-z3.5-2<br>import: app/west.yml"] --> W2["refil-zmk/app/west.yml<br>zephyr v3.5.0+zmk-fixes<br>nanopb / zmk-studio-messages"]
        W2 --> W3["Dockerfile: west init -l config<br>west update / west zephyr-export"]
    end
    subgraph BOARD["ボード解決 boards.cmake"]
        B1["BOARD=adv360_left / adv360_right"] --> B2["find_path NAMES BOARD_defconfig<br>PATHS root/boards/*/*"]
        B2 --> B3["BOARD_DIR = config/boards/arm/adv360"]
    end
    subgraph DT["Devicetree dts.cmake"]
        D1["adv360_left.dts / adv360_right.dts"] --> D2["adv360.dtsi"]
        D2 --> D3["nrf52840_qiaa.dtsi → nrf52840.dtsi"]
        D2 --> D4["adv360-layouts.dtsi / adv360_pinctrl.dtsi"]
        D5["overlay: keymap 等<br>（経路は未確認）"] --> D6
        D1 --> D6["C プリプロセッサ<br>zephyr.dts.pre"]
        D6 --> D7["gen_defines.py<br>+ dts/bindings 検証"]
        D7 --> O1["zephyr.dts"]
        D7 --> O2["devicetree_generated.h"]
        D7 --> O3["edt.pickle"]
        O3 --> D8["gen_dts_cmake.py → dts.cmake"]
        D9["gen_driver_kconfig_dts.py"] --> O4["Kconfig.dts"]
    end
    subgraph KC["Kconfig"]
        K1["Kconfig / Kconfig.board / Kconfig.defconfig"] --> K3["kconfig 解決"]
        K2["adv360_left_defconfig / adv360_right_defconfig<br>+ snippet / ユーザー conf（未確認）"] --> K3
        O4 --> K3
        K3 --> O5[".config / autoconf.h"]
    end
    W3 --> BOARD
    B3 --> DT
    B3 --> KC
    O2 --> C1["コンパイル / リンク<br>zephyr.elf → zephyr.hex"]
    O5 --> C1
    C1 --> C2["CONFIG_BUILD_OUTPUT_UF2=y<br>zephyr.uf2"]
    C2 --> C3["build.sh でリネーム・コピー（未確認）<br>firmware/*.uf2"]
```

> 図中「`zmk.uf2`」というファイル名は資料上では確認できません。Zephyr 一般仕様では `build/zephyr/zephyr.uf2` が生成され、`firmware/` 配下への最終ファイル名は `bin/build.sh`（未収録）で決まります。Makefile の `clean_firmware` が `firmware/*.uf2` を削除する（資料 L102）ことから、`firmware/` に `.uf2` が置かれることだけは確認できます。

---

## 2. コードリーディング解説（実ソース根拠付き）

### 2.1 Devicetree 階層と生成

#### 2.1.1 実際の include 関係（資料から確認できる事実）

相談文の並び「`nrf52840.dtsi` → `nrf52840_qiaa.dtsi` → `adv360.dtsi` → `adv360_left.dts` / `adv360_right.dts` → `adv360_pinctrl.dtsi` → `adv360-layouts.dtsi` → `version.dtsi`」は **実際の include 順序とは一致しません**。資料から確認できる関係は次のとおりです。

```mermaid
flowchart TD
    L["adv360_left.dts<br>資料 L517"] -->|#include| A["adv360.dtsi"]
    R["adv360_right.dts<br>資料 L678"] -->|#include| A
    A -->|"#include 資料 L306"| Q["nordic/nrf52840_qiaa.dtsi"]
    Q -->|"#include 資料 L2232"| N["nordic/nrf52840.dtsi"]
    N -->|"資料 L1668-1669"| AR["arm/armv7-m.dtsi / nrf_common.dtsi（未収録）"]
    A -->|"資料 L308-309"| H["dt-bindings/led/led.h<br>dt-bindings/zmk/matrix_transform.h"]
    A -->|"資料 L311"| LY["adv360-layouts.dtsi"]
    LY -->|"資料 L206"| PL["physical_layouts.dtsi（未収録）"]
    A -->|"資料 L312"| P["adv360_pinctrl.dtsi"]
    V["version.dtsi<br>include 元 未確認"] -.-> X["keymap 等（未確認）"]
    M["macros.dtsi<br>ルートノードなしの断片"] -.-> X
```

| 段 | ファイル | 役割 | 主な定義・上書き | 根拠 |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `nrf52840.dtsi` | SoC 全周辺の定義（既定は多くが `disabled`） | `spi3`(`max-frequency = DT_FREQ_M(32)`)、`gpio0`/`gpio1`(`ngpios = <16>`)、`usbd`、`pwm0`、`adc`、`flash0`(`erase-block-size = <4096>`) | `zephyr-3.5-zmk/dts/arm/nordic/nrf52840.dtsi` |
| 2 | `nrf52840_qiaa.dtsi` | パッケージ/容量の確定 | `&flash0 { reg = <0 DT_SIZE_K(1024)> }`、`&sram0 { reg = <0x20000000 DT_SIZE_K(256)> }`、`soc` の `compatible` 追加 | 資料 L2231-2244 |
| 3 | `adv360.dtsi` | 左右共通ボード定義 | `chosen`（`zephyr,code-partition`、`zmk,kscan`、`zmk,physical-layout` 等、資料 L322-330）、`matrix_transform0`（`columns = <20>`、`rows = <5>`、資料 L335-336）、`vbatt`、`pwmleds`、`&pwm0`/`&adc`/`&gpiote`/`&gpio0`/`&gpio1`/`&usbd` を `okay` に、`&flash0` のパーティション（資料 L407-427）、`&spi3` + `ws2812@0`（資料 L433〜） | `Adv360-Pro-ZMK-Japanese/config/boards/arm/adv360/adv360.dtsi` |
| 3a | `adv360-layouts.dtsi` | 物理レイアウト（ZMK Studio 等向け） | `physical_layout0`（`compatible = "zmk,physical-layout"`、76 キー） | 資料 L206-210 |
| 3b | `adv360_pinctrl.dtsi` | ピン割当 | `spi3_default/sleep`: `SPIM_MOSI` P0.20、`pwm0_default/sleep`: `PWM_OUT0` P0.17 | 資料 L644-661 |
| 4 | `adv360_left.dts` | 左半分固有 | `kscan0`（`zmk,kscan-gpio-matrix`、`col2row`、row 5 本・col 10 本） | 資料 L517-540 付近 |
| 4 | `adv360_right.dts` | 右半分固有 | `kscan0`（別ピン）、`&matrix_transform0 { col-offset = <10>; }` | 資料 L678-712 |
| ? | `version.dtsi` | バージョン情報（推定） | **中身・include 元とも未確認** | Makefile 資料 L78/L87 のみ |
| ? | `macros.dtsi` | マクロ behavior 群 | `/ { }` で囲まれていない断片。keymap 内のノードに include される前提と考えられるが **未確認** | `macros.dtsi` 全体 |

#### 2.1.2 継承・上書きの読み方

- **ラベル参照による上書き**: `&pwm0 { status = "okay"; ... }` のように、下位ファイルはラベルで上位ノードを参照しプロパティを追加・上書きします。例: `nrf52840.dtsi` の `pwm0` は `status = "disabled"` ですが、`adv360.dtsi` の `&pwm0` で `okay` になります。
- **後勝ち**: `&flash0` は `nrf52840.dtsi`（`compatible`、ブロックサイズ）→ `nrf52840_qiaa.dtsi`（`reg`）→ `adv360.dtsi`（`partitions`）と 3 段で合成されます。
- **左右差分の集中**: 左右の違いは `kscan0` と `col-offset` のみです。マトリクス整合は次のとおり確認できます。

| 項目 | 左 | 右 | 整合 |
| :--- | :--- | :--- | :--- |
| row-gpios 本数 | 5 | 5 | `rows = <5>` と一致 |
| col-gpios 本数 | 10 | 10 | 左 0–9、右 10–19（`col-offset = <10>`）で `columns = <20>` と一致 |
| `matrix_transform0` の `map` 要素数 | 76（行ごと 14/14/18/14/16） | 同左 | `physical_layout0` の `keys` 要素数 76 と一致 |
| 右 row-gpios | — | `gpio0 19, 5, 31, 30, 29` | 左の col に P0.28–P0.31 が現れるが、別チップなので競合ではない |

#### 2.1.3 フラッシュ配置の検算

| パーティション | 開始 | サイズ | 終端 | 根拠 |
| :--- | :--- | :--- | :--- | :--- |
| `sd_partition` | 0x00000 | 0x26000 | 0x26000 | 資料 L407 |
| `code_partition` | 0x26000 | 0xC6000 | 0xEC000 | 資料 L410 |
| `storage_partition` | 0xEC000 | 0x08000 | 0xF4000 | 資料 L423 |
| `boot_partition` | 0xF4000 | 0x0C000 | 0x100000 | 資料 L427 |

合計 0x100000 = 1024 KiB で `nrf52840_qiaa.dtsi` の `DT_SIZE_K(1024)`（資料 L2235）と一致します。`CONFIG_USE_DT_CODE_PARTITION=y`（資料 L573 / L741）により、`chosen { zephyr,code-partition = &code_partition; }` がリンク先アドレスを決めます（リンカ側の処理は Zephyr 一般仕様、資料では未検証）。ブートローダ/SoftDevice 領域の実体（何が書かれているか）は **未確認** です。

#### 2.1.4 `dts.cmake` が行うこと

| 手順 | 処理 | 根拠 |
| :--- | :--- | :--- |
| 1 | `DTS_SOURCE` 未設定なら `${BOARD_DIR}/${BOARD}.dts`（= `adv360_left.dts`） | 資料 L1425 |
| 2 | ボードリビジョン overlay があれば追加（本ボードは `revision.cmake` 無し＝該当なし見込み） | 資料 L1426-1430 付近 |
| 3 | `dts_files` = `DTS_SOURCE` + board extension DTS + `shield_dts_files` + `DTC_OVERLAY_FILE` + `EXTRA_DTC_OVERLAY_FILE`（この順＝後ろほど優先） | 資料 L1446-1468 |
| 4 | 各 `DTS_ROOT` の `dts/bindings` と `vendor-prefixes.txt` を収集 | 資料 L1478-1494 |
| 5 | `zephyr_dt_preprocess` で C プリプロセッサ（既定は `CMAKE_C_COMPILER`）を通し `zephyr.dts.pre` と依存ファイル `zephyr.dts.d` を出力 | 資料 L1517 |
| 6 | 依存 include を `CMAKE_CONFIGURE_DEPENDS` に登録（DTSI 変更で CMake 再実行） | 資料 L1533-1545 |
| 7 | `gen_defines.py --dts zephyr.dts.pre --bindings-dirs ... --header-out devicetree_generated.h.new --dts-out zephyr.dts.new --edt-pickle-out edt.pickle` | 資料 L1553-1564 |
| 8 | 成功時 `ONLY_IF_DIFFERENT` でコピー（内容不変ならタイムスタンプ不変＝不要な再コンパイル抑止） | 資料 L1569-1577 付近 |
| 9 | `gen_driver_kconfig_dts.py` → `Kconfig.dts`（DT の compatible を Kconfig から参照可能にする） | 資料 L1583-1592 |
| 10 | `gen_dts_cmake.py` → `dts.cmake` を `include()`（CMake から DT を参照可能に） | 資料 L1598-1610 |
| 11 | `dtc` があれば警告/エラー検出のためだけに実行（出力は破棄） | 資料 L1641-1659 |

**バインディング検証**: `compatible = "zmk,kscan-gpio-matrix"` などの各ノードは `--bindings-dirs` で渡された YAML binding と照合され、必須プロパティ欠落や型不一致は `gen_defines.py` の非 0 終了 → `FATAL_ERROR`（資料 L1569-1570）になります。binding YAML 自体（例: `zmk,kscan-gpio-matrix.yaml`）は **未収録** です。また ZMK の `dts/bindings` が `DTS_ROOT` に入る経路（ZMK の module 定義など）も **未確認** です。

**マクロ化の例（Zephyr 一般仕様、実ファイルで要確認）**: `chosen { zmk,kscan = &kscan0; }` は `DT_CHOSEN_zmk_kscan` 系マクロになり、ノードは `DT_N_S_kscan` のようなパス由来の識別子、プロパティは `..._P_row_gpios_...` の形で展開されます。具体的な名前はハンズオン 4.3 で `devicetree_generated.h` から確認してください。

### 2.2 ボード解決と Kconfig

#### 2.2.1 `boards.cmake` によるボード検索

| 手順 | 内容 | 根拠 |
| :--- | :--- | :--- |
| 1 | `BOARD` 必須、キャッシュと変わったらリセット（`zephyr_check_cache(BOARD REQUIRED)`） | `boards.cmake` 資料 L1150 付近 |
| 2 | `BOARD_ROOT` 末尾に `${ZEPHYR_BASE}` を追加（最低優先） | 資料 L1158 |
| 3 | `BOARD@rev` を分割、エイリアス・deprecated 名の置換 | 資料 L1160-1182 |
| 4 | 各 root について `find_path(BOARD_DIR NAMES ${BOARD}_defconfig PATHS ${root}/boards/*/*)` | 資料 L1214 |
| 5 | Zephyr 外で見つかれば `USING_OUT_OF_TREE_BOARD 1` | 資料 L1220 |
| 6 | 見つからなければ一覧表示して `FATAL_ERROR "Invalid BOARD"` | 資料 L1264 |
| 7 | `boards/extensions/<dir名>` を board extension として収集 | 資料 L1270-1285 |

**重要な指摘（相談文との矛盾）**: 相談文は「`boards.cmake` によるボード検索（`ZEPHYR_BOARD_DIRS` / `ZMK_CONFIG`）」としていますが、**資料の `boards.cmake` には `ZEPHYR_BOARD_DIRS` も `ZMK_CONFIG` も登場しません**。`boards.cmake` が見るのは `BOARD_ROOT` だけです。したがって、

- `adv360_left_defconfig` が見つかるためには、`BOARD_ROOT` に **`/app/config`**（その直下に `boards/arm/adv360/` がある）が含まれている必要があります（`${root}/boards/*/*` の glob、資料 L1214）。
- `ZMK_CONFIG` → `BOARD_ROOT` への追加は ZMK 側 CMake（`refil-zmk/app/` 配下、**未収録**）か `build.sh` の `-DZMK_CONFIG=...` / `-DBOARD_ROOT=...` 指定（**未確認**）で行われていると考えられますが、資料では確認できません。
- 補足: 資料 L1188-1193 の警告文の通り、`BOARD_ROOT` にボードディレクトリそのもの（`.../boards/arm/adv360`）を渡すと見つかりません。

#### 2.2.2 Kconfig ファイルの役割

| ファイル | 役割 | 左右の扱い | 根拠 |
| :--- | :--- | :--- | :--- |
| `Kconfig.board` | ボード選択シンボル `BOARD_ADV360_LEFT` / `BOARD_ADV360_RIGHT` を定義（`depends on SOC_NRF52840_QIAA`） | 共通 | 資料 L131-137 |
| `Kconfig` | `BOARD_ENABLE_DCDC`（`select SOC_DCDC_NRF52X`、`default y`） | 共通 | 資料 L116-120 |
| `Kconfig.defconfig` | 既定値の上書き（`default`）。`ZMK_KEYBOARD_NAME`、`ZMK_SPLIT_ROLE_CENTRAL`（左のみ）、`BOARD`、`ZMK_SPLIT`、`SPI`、`BT_CTLR`、`USB_NRFX`、`USB_DEVICE_STACK`、`ZMK_BATTERY_VOLTAGE_DIVIDER` | `if BOARD_ADV360_LEFT`（L149-156）/`if BOARD_ADV360_RIGHT`（L158-163）/共通（L166-199） | 資料 L149-199 |
| `adv360_left_defconfig` / `adv360_right_defconfig` | ボード選択と明示値（`CONFIG_...=`） | 別ファイル | 資料 L559〜 / L727〜 |

#### 2.2.3 結合順序（Zephyr 一般仕様、資料では未検証）

`kconfig.cmake` が未収録のため、以下は Zephyr 3.5 の一般的な挙動です。

1. Kconfig ツリーの解析時に `Kconfig.defconfig`（`default` 群）と `Kconfig.board` / `Kconfig` が読み込まれる。
2. 設定値ファイルのマージ順: `<BOARD>_defconfig` → （あれば）アプリ/ユーザーの `CONF_FILE`（ZMK では `config/adv360.conf` 等、**未確認**）→ snippet / `EXTRA_CONF_FILE`（`studio-rpc-usb-uart` 由来、**未確認**）。後から読まれた明示値が勝つ。
3. `default` は明示値が無い場合にのみ効く。`depends on` を満たさない明示値は無視され警告になる。

**学習のポイント**: `ZMK_SPLIT_ROLE_CENTRAL` は defconfig に書かれておらず、`Kconfig.defconfig` の `default y`（左のみ、資料 L154-155）で決まります。右は default が無いので ZMK 側の既定（n と推定、**未確認**）＝ peripheral になります。

#### 2.2.4 左右 defconfig の差分

| シンボル | 左 `adv360_left_defconfig` | 右 `adv360_right_defconfig` | 備考 |
| :--- | :--- | :--- | :--- |
| `CONFIG_BOARD_ADV360_*` | `LEFT=y`（L559） | `RIGHT=y`（L727） | ボード選択 |
| `ZMK_SPLIT_ROLE_CENTRAL` | 記載なし（`Kconfig.defconfig` で `default y`） | 記載なし | central/peripheral の決定点 |
| `ZMK_KEYBOARD_NAME` | `Kconfig.defconfig` で `"Adv360 Pro"` | `"Adv360 Pro rt"` | 資料 L151-160 |
| `CONFIG_ZMK_HID_KEYBOARD_EXTENDED_REPORT` | `=y`（L616、行末にコメント付き） | なし | HID レポートは central が送るため左のみで妥当と考えられる |
| `CONFIG_ZMK_RGB_UNDERGLOW_AUTO_OFF_IDLE` | `=y`（L591） | `=n`（L759） | **左右で非対称**。意図か否かは未確認 |
| `CONFIG_BT_DIS_MANUF` | あり（L602） | なし | |
| `CONFIG_BT_BAS` | `=n`（L609、行末コメント付き） | なし | |
| `CONFIG_ZMK_BLE_PASSKEY_ENTRY` | `=n`（L621） | なし | |
| `CONFIG_ZMK_HID_INDICATORS` | `=y`（L625） | なし | |
| `CONFIG_ZMK_BEHAVIOR_LOCAL_ID_TYPE_CRC16` | `=y`（L627） | なし | 左右で behavior local ID 型が異なりうる。split 通信への影響は **未確認** |
| `CONFIG_ZMK_POINTING` | `=y`（L629） | なし | 右で不要か否かは未確認 |
| USB VID/PID | `0x29EA` / `0x0362` | 同じ | |
| `CONFIG_BUILD_OUTPUT_UF2` | `=y` | `=y` | `.uf2` 生成のトリガ |

#### 2.2.5 Kconfig 関連の指摘

| # | 指摘 | 根拠 | リスク | 推奨 |
| :--- | :--- | :--- | :--- | :--- |
| K1 | defconfig の行末コメント（`=y #Set this ...`、`=n #Set this ...`）。Kconfig の設定ファイル形式で行末コメントが値の一部と解釈されるかは **未確認** | 資料 L609, L616 | 値が不正扱いで無視されると `EXTENDED_REPORT` が有効にならず、F13–F24・国際キー（日本語配列用途で重要）が NKRO で送れない可能性 | ハンズオン 4.2 で `.config` とビルドログの警告を必ず確認。コメントは別行へ移すのが安全 |
| K2 | `config SPI` が `Kconfig.defconfig` 内で 2 回（L174 は `bool` 付き、L194 は default のみ） | 資料 L174-176, L194-195 | 機能上は同値で害は小さいが保守性低下 | 1 箇所に統合 |
| K3 | `adv360.yaml` の `identifier: adv360` が実ボード名 `adv360_left` / `adv360_right` と一致しない | 資料 L463 | twister 等メタデータ利用時に不一致（ビルド自体には影響しない見込み、未確認） | 左右別 YAML を用意するか現状維持を明記 |
| K4 | `adv360.zmk.yml` の `siblings: adv360pro_left / adv360pro_right` が実ボード名と不一致 | 資料 L501-503 | ZMK のツール（ビルドマトリクス生成・Studio 等）がこのメタデータを使う場合に不整合。利用箇所は **未確認** | `adv360_left` / `adv360_right` への修正を検討（上流との差分確認が先） |

### 2.3 West と Docker ビルド環境

#### 2.3.1 manifest の `import` 構造

| manifest | project | remote / revision | 要点 | 根拠 |
| :--- | :--- | :--- | :--- | :--- |
| `config/west.yml` | `zmk` | `refil` / `adv360-z3.5-2` | `import: app/west.yml`、`self.path: config` | 資料 L1041-1044 |
| `refil-zmk/app/west.yml` | `zephyr` | `zmkfirmware` / `v3.5.0+zmk-fixes` | `clone-depth: 1`、`import` の `name-blocklist`（`hal_st`、`mcuboot` 等を除外） | 資料 L1060-1080 付近 |
| 同上 | `nanopb` | `zmkfirmware` / SHA `8c60555d...` | `modules/lib/nanopb` | 資料 L1083 |
| 同上 | `zmk-studio-messages` | `zmkfirmware` / SHA `6cb4c283...` | `modules/msgs/zmk-studio-messages` | 資料 L1087 |
| 同上 | `self` | — | `west-commands: scripts/west-commands.yml` | 資料 L1090-1091 |

`import` は入れ子で解決され、zephyr の manifest（`zephyr/west.yml`、未収録）がさらに import されて `hal_nordic` 等が取得されます（blocklist に無いものが対象）。`hal_nordic` が実際に取得されることは資料上 **未確認** ですが、nRF52840 ビルドには必要です。

#### 2.3.2 Dockerfile

| 行 | 内容 | 意味 | 根拠 |
| :--- | :--- | :--- | :--- |
| `FROM` | `docker.io/zmkfirmware/zmk-build-arm:stable` | ツールチェーン入りイメージ（タグは可変） | Dockerfile 先頭 |
| `COPY config/west.yml` | manifest だけをコピー | west.yml が変わらない限り以降のレイヤがキャッシュされる | 資料 L46 |
| `west init -l config` | `/app/config` をローカル manifest リポジトリとして初期化 | `self.path: config` と対応 | 資料 L49 |
| `west update` | 全 project を取得 | **イメージビルド時に 1 回だけ** | 資料 L51 |
| `west zephyr-export` | Zephyr CMake package を登録 | `find_package(Zephyr)` を可能にする | 資料 L53 |
| `COPY bin/build.sh` / `CMD` | 実行時にビルド | 中身未確認 | 資料 L55-57 |

#### 2.3.3 Makefile と `bin/build.sh`

| ターゲット | 処理 | 根拠 |
| :--- | :--- | :--- |
| `all` | ホストで `bin/get_version_local.sh clique` → `docker build` → `docker run`（`firmware` を rw、`config` を `:ro` でマウント、`BUILD_RIGHT=true`）→ `git checkout config/version.dtsi` | 資料 L78-87 |
| `left` | 同上だが `BUILD_RIGHT=false` | 資料 L90-99 |
| `clean_firmware` / `clean_image` / `clean` | `.uf2` 削除 / イメージ削除（ベースイメージ含む） | 資料 L102 以降 |

- `west build -S studio-rpc-usb-uart` は **`bin/build.sh` 未収録のため資料では確認できません**。相談文の記述として扱います。`-S` は Zephyr 一般仕様では snippet 指定で、Studio 用の RPC トランスポート（USB UART）を追加する設定と推定されますが、追加される Kconfig/DTS は未確認です。
- `BUILD_RIGHT=true` が「左右両方」か「右のみ」かは未確認（`all` と `left` の命名から「両方」と推定）。

#### 2.3.4 `config` の `:ro` マウントと `version.dtsi`

- イメージ内 `/app/config` には `west.yml` だけがコピーされています。実行時は `-v $(PWD)/config:/app/config:ro` でホストの `config` 全体に **置き換わります**（資料 L82 / L94）。
- `:ro` のため、コンテナ内からは `version.dtsi` を書き換えられません。そのため **ホスト側** の Make レシピ先頭で `get_version_local.sh` を実行し（資料 L78 / L90）、終了後に `git checkout config/version.dtsi` で戻す（資料 L87 / L99）設計と読めます。
- ビルド出力（`build/`）は `/app` 配下（コンテナ内の非永続領域）と推定され、`--rm` で破棄されるため毎回フルビルドになると考えられます（build ディレクトリ位置は `build.sh` 未収録のため未確認）。

#### 2.3.5 West / Docker の指摘・リスク・代替案

| # | 指摘 | 根拠 | 失敗時のリスク・影響範囲 |
| :--- | :--- | :--- | :--- |
| W1 | `zmk` の `revision: adv360-z3.5-2` はブランチ名と考えられ（タグか否か未確認）、固定 SHA ではない | 資料 L1041 | 上流更新でビルド結果が変わる。逆に Docker キャッシュが効くと **更新が取り込まれない**（`west update` はイメージビルド時のみ、かつ `west.yml` 不変ならキャッシュ） |
| W2 | ベースイメージ `:stable` が可変タグ | Dockerfile `FROM` | ツールチェーン差替わりで再現性低下 |
| W3 | `get_version_local.sh` の後に `docker build/run` が失敗すると make が中断し、`git checkout config/version.dtsi` が **実行されない** | 資料 L78-87 | `version.dtsi` が変更されたまま残り、誤コミットの恐れ。また手動で編集していた `version.dtsi` は成功時にも破棄される |
| W4 | レシピ内 `$(shell ...)` は make がレシピ展開時に実行する。出力は `>> /dev/null` で捨てられ、失敗してもレシピは止まらない | 資料 L78 / L90 | バージョン生成失敗を検知できず、古い/空の `version.dtsi` でビルドされうる |
| W5 | `docker run -it` は TTY 必須 | 資料 L80 / L92 | CI や非対話環境で失敗 |
| W6 | `COMMIT` は git 外で空になる（`2>/dev/null`） | 資料 L66 | ファイル名/バージョン表示に空値が入る可能性（使われ方は未確認） |

| 代替案 | 内容 | 採否 | 根拠 |
| :--- | :--- | :--- | :--- |
| A. 現状維持 | イメージビルド時に `west update` | 学習用途では可 | 最小構成で理解しやすい。ただし W1 のキャッシュ問題は認識必須 |
| B. `zmk` を SHA 固定 | `revision:` に commit SHA | **推奨** | 再現性確保。更新は manifest の差分としてレビュー可能になる |
| C. `west update` を実行時に移す | ボリュームに west workspace を永続化 | 条件付き採用 | 常に最新が取れるが再現性が下がり、初回が遅い。B と併用なら有効 |
| D. `version.dtsi` をコンテナ内の別パスに生成し overlay 指定 | `:ro` を維持しつつホストのファイルを汚さない | 検討価値あり | W3 を根本解消。ただし `build.sh` と keymap 側の include 方法（未確認）の変更が必要 |
| E. Makefile で `trap` 相当（`; status=$$?; git checkout ...; exit $$status`） | 失敗時も復元 | **推奨（小変更）** | W3 を最小変更で回避 |
| F. `-it` を `-t` 条件付き/削除 | CI 対応 | CI 利用時のみ採用 | W5 |

---

## 3. ビルド生成物・ファイル役割対応表

| ファイル | 生成段階 | 役割 | 注意点 |
| :--- | :--- | :--- | :--- |
| `config/west.yml` | 入力（取得） | トップ manifest | `zmk` のみ指定、`import` で下位へ委譲（資料 L1041-1042） |
| `refil-zmk/app/west.yml` | 入力（取得） | Zephyr・nanopb・studio-messages の版決定 | `clone-depth: 1`、blocklist |
| `Dockerfile` | 環境構築 | west workspace を焼き込み | キャッシュで更新が止まる（W1） |
| `Makefile` | 実行制御 | バージョン生成・マウント・後始末 | W3〜W5 |
| `bin/build.sh` | 実行制御 | `west build` 呼出し | **未収録・未確認** |
| `boards/arm/adv360/board.cmake` | CMake 構成 | runner（`nrfjprog`、`uf2`）設定 | `.uf2` 生成自体は `CONFIG_BUILD_OUTPUT_UF2` による（Zephyr 一般仕様） |
| `adv360_left.dts` / `adv360_right.dts` | DT 入力 | `DTS_SOURCE`（資料 L1425） | ファイル名は `${BOARD}.dts` と一致必須 |
| `adv360.dtsi` ほか DTSI | DT 入力 | 共通定義 | include 先の変更は CMake 再実行を誘発（資料 L1540-1545） |
| `zephyr.dts.pre` / `zephyr.dts.d` | DT 前処理 | CPP 済み DTS / 依存 | デバッグ時に `#include`・マクロ展開結果の確認に使える |
| `zephyr.dts` | DT 生成 | 最終マージ済み DTS | 「最終的に何が効いたか」の一次情報 |
| `devicetree_generated.h` | DT 生成 | `<zephyr/devicetree.h>` の実体マクロ | 内容不変なら更新されない（`ONLY_IF_DIFFERENT`） |
| `edt.pickle` | DT 生成 | Python 向け DT | `gen_dts_cmake.py` の入力 |
| `Kconfig.dts` | DT→Kconfig | `DT_HAS_<compat>_ENABLED` 等 | `KCONFIG_BINARY_DIR` 配下 |
| `dts.cmake` | DT→CMake | CMake 側 DT 参照 | `include()` される（資料 L1609） |
| `Kconfig` / `Kconfig.board` / `Kconfig.defconfig` | Kconfig 入力 | シンボル定義・既定値 | K2（SPI 重複） |
| `adv360_*_defconfig` | Kconfig 入力 | 明示値 | K1（行末コメント） |
| `.config` / `autoconf.h` | Kconfig 生成 | 最終設定 / C マクロ | 生成物の場所は `build/zephyr/` が Zephyr 一般仕様（未検証） |
| `zephyr.elf` / `zephyr.hex` | リンク | 実行イメージ | `code_partition` 0x26000 起点 |
| `zephyr.uf2` → `firmware/*.uf2` | 後処理 | 書き込み用 | 最終名・`zmk.uf2` という名称は **未確認** |
| `version.dtsi` | ホスト生成 | バージョン情報 | include 元・内容 **未確認**、W3 |
| `adv360.yaml` / `adv360.zmk.yml` | メタデータ | twister / ZMK 用 | K3 / K4 |

---

## 4. ハンズオン演習

> 前提: `bin/build.sh` の中身が未確認のため、コンテナに入って手動で `west build` する手順にしています。ビルドディレクトリやオプションは実物の `build.sh` と合わせて調整してください。

### 4.1 コンテナに入りビルドする

```bash
# ホスト（リポジトリ直下）
docker build --tag zmk --file Dockerfile .
docker run --rm -it \
  -v "$PWD/config:/app/config:ro" \
  -v "$PWD/firmware:/app/firmware" \
  --entrypoint /bin/bash zmk

# コンテナ内
cd /app
west list                      # import 解決後の project 一覧（hal_nordic の有無を確認）
west manifest --resolve | head -60
# ZMK_CONFIG / BOARD_ROOT の渡し方は build.sh と要照合（未確認）
west build -p -s zmk/app -d build/left -b adv360_left -S studio-rpc-usb-uart -- \
  -DZMK_CONFIG=/app/config 2>&1 | tee /tmp/left.log
```

確認事項:
- ログに `Board: adv360_left`（`boards.cmake` 資料 L1241 付近の `message(STATUS ...)`）、`Found BOARD.dts: .../adv360_left.dts`（資料 L1473）、`Found devicetree overlay:`（keymap 等がここに出るかで overlay 経路を確定）が出るか。
- `BOARD_DIR` が `/app/config/boards/arm/adv360` か（`grep BOARD_DIR build/left/CMakeCache.txt`）。

### 4.2 Kconfig を逆引きする

```bash
cd /app/build/left/zephyr
grep -E 'ZMK_SPLIT(_ROLE_CENTRAL)?=|ZMK_KEYBOARD_NAME|HID_KEYBOARD_EXTENDED_REPORT|BT_BAS|BOARD_ENABLE_DCDC|SOC_DCDC_NRF52X|BUILD_OUTPUT_UF2|ZMK_STUDIO' .config
grep -iE 'warning.*(malformed|ignored|was assigned)' /tmp/left.log   # K1 の検証
# どのファイルがどの値を与えたかの追跡（menuconfig の Symbol info を利用）
west build -d /app/build/left -t menuconfig   # / で EXTENDED_REPORT を検索 → ? で定義位置と依存
```

課題:
1. `CONFIG_ZMK_SPLIT_ROLE_CENTRAL` の値と、それを決めたファイル（`Kconfig.defconfig` 資料 L154）を答える。
2. `CONFIG_ZMK_HID_KEYBOARD_EXTENDED_REPORT=y` が実際に入っているか。入っていなければ K1 の影響。
3. `CONFIG_SOC_DCDC_NRF52X` が `BOARD_ENABLE_DCDC` の `select`（資料 L118）で有効になっているか。
4. 右半分も `-b adv360_right -d build/right` でビルドし、`diff <(sort build/left/zephyr/.config) <(sort build/right/zephyr/.config)` で 2.2.4 の表と照合する。

### 4.3 Devicetree を逆引きする

```bash
cd /app/build/left/zephyr
# 最終 DTS で kscan0 と chosen を確認
grep -n -A25 'kscan {' zephyr.dts
grep -n -A12 'chosen {' zephyr.dts
# status=okay になった周辺を確認（adv360.dtsi の &pwm0 等による上書き）
grep -n -B2 -A4 'pwm@4001c000' zephyr.dts
# ヘッダで kscan のノード識別子・プロパティマクロを探す
H=include/generated/devicetree_generated.h   # 位置は環境により異なる場合あり
grep -n 'zmk_kscan' $H | head
grep -n 'DT_N_S_kscan_P_row_gpios' $H | head
grep -n 'DT_N_S_kscan_P_col_gpios_LEN' $H
# partitions
grep -n 'partition_26000' $H | grep -E '_REG_IDX_0_(VAL_ADDRESS|VAL_SIZE)'
```

課題:
1. 左の `row_gpios` の要素数が 5、`col_gpios` が 10 であることをマクロで確認する。
2. 右ビルドで `matrix_transform0` の `col_offset` が 10 になっていることを `devicetree_generated.h` で確認する。
3. `zephyr.dts` 上で `spi3` の `compatible` が `nordic,nrf-spim` であり、`ws2812@0` 子ノードが存在することを確認する。
4. `adv360_pinctrl.dtsi` の P0.20 を別ピンに変えたオーバーレイを `-DEXTRA_DTC_OVERLAY_FILE=` で与え、`zephyr.dts` と `devicetree_generated.h` の差分が出ることを確かめる（`EXTRA_DTC_OVERLAY_FILE` は最後に適用＝最優先、資料 L1461-1468）。

### 4.4 失敗を観察する（任意）

- `adv360_left.dts` の `diode-direction` を存在しない値にしてビルド → `gen_defines.py failed`（資料 L1570）でバインディング検証が効くことを確認。
- `-b adv360` でビルド → `No board named 'adv360' found` と `Invalid BOARD`（資料 L1264）。`adv360_defconfig` が存在しないため。

---

## 5. 理解度チェック（4 問）

### Q1. `adv360_left.dts` が `BOARD_DIR` として見つかる条件を、`boards.cmake` の処理に基づいて説明してください。

<details>
<summary>模範解答</summary>

`boards.cmake` は `BOARD_ROOT` の各要素 `root` について `find_path(BOARD_DIR NAMES ${BOARD}_defconfig PATHS ${root}/boards/*/*)`（資料 L1214）を行います。したがって `BOARD=adv360_left` のとき、`BOARD_ROOT` に `/app/config` が含まれ、`/app/config/boards/arm/adv360/adv360_left_defconfig` が存在することが条件です。探索キーは `.dts` ではなく **`_defconfig`** である点が重要です。見つかった `BOARD_DIR` から `dts.cmake` が `${BOARD_DIR}/${BOARD}.dts`（資料 L1425）を `DTS_SOURCE` とします。`ZMK_CONFIG` から `BOARD_ROOT` を組み立てる処理は資料に無く未確認です。
</details>

### Q2. 左半分だけが central になる仕組みを、ファイルとシンボルを挙げて説明してください。

<details>
<summary>模範解答</summary>

`adv360_left_defconfig` が `CONFIG_BOARD_ADV360_LEFT=y`（資料 L559）を設定し、`Kconfig.defconfig` の `if BOARD_ADV360_LEFT` ブロック（資料 L149-156）で `config ZMK_SPLIT_ROLE_CENTRAL default y` が有効になります。右は `CONFIG_BOARD_ADV360_RIGHT=y` でこのブロックに入らず、既定値（ZMK 側、未確認だが通常 n）となります。`ZMK_SPLIT` は左右共通ブロック（資料 L166-171）で `default y` です。defconfig に明示が無いため、**default による決定**である点がポイントです。
</details>

### Q3. `devicetree_generated.h` が生成されるまでの手順と、バインディング違反がどこで検出されるかを説明してください。

<details>
<summary>模範解答</summary>

`dts.cmake` が `DTS_SOURCE` と overlay 群を `dts_files` に集め（資料 L1446-1468）、`zephyr_dt_preprocess` で C プリプロセッサに通して `zephyr.dts.pre` を作ります（資料 L1517）。次に `gen_defines.py` を `--bindings-dirs ${DTS_ROOT_BINDINGS}` 付きで実行し、`devicetree_generated.h`・`zephyr.dts`・`edt.pickle` を出力します（資料 L1553-1564）。binding との照合はこの `gen_defines.py`（edtlib）内で行われ、非 0 終了時に `FATAL_ERROR "gen_defines.py failed"` となります（資料 L1569-1570）。その後 `dtc` は追加の警告/エラー検出のためだけに実行され、出力は破棄されます（資料 L1641-1659）。
</details>

### Q4. `make all` の途中で `docker run` が失敗した場合に何が起こり、どう防ぐべきですか。

<details>
<summary>模範解答</summary>

Makefile のレシピは 1 行ずつ実行され、`docker run` が失敗すると make はそこで停止するため、最後の `git checkout config/version.dtsi`（資料 L87）が実行されず、ホスト側で `get_version_local.sh`（資料 L78）が書き換えた `version.dtsi` が残ります。誤コミットや、次回以降のバージョン表示の混乱につながります。対策は、`docker run ...; st=$$?; git checkout config/version.dtsi; exit $$st` のように終了コードを保持して必ず復元する（代替案 E）、あるいは `version.dtsi` をホストの追跡ファイルではなくビルド時生成物として overlay で渡す（代替案 D）ことです。なお `version.dtsi` の内容と include 元は資料では未確認です。
</details>

---

## 6. 推奨する設計とその理由（まとめ）

| 優先度 | 推奨 | 理由 | 根拠 |
| :--- | :--- | :--- | :--- |
| 高 | defconfig の行末コメントを別行へ移し、`.config` で `EXTENDED_REPORT=y` を確認 | 日本語配列（国際キー）の送出に直結。挙動が資料で確定できない | K1、資料 L609 / L616 |
| 高 | Makefile で失敗時も `version.dtsi` を復元 | 作業ツリー汚染の防止、最小変更 | W3、資料 L78-99 |
| 中 | `zmk` の revision を SHA 固定し、Docker キャッシュ前提を明文化 | 再現性とキャッシュによる「更新されない」問題の両方を制御 | W1、資料 L1041, L46-51 |
| 中 | `adv360.zmk.yml` の `siblings` を実ボード名に合わせる（上流との差分確認後） | メタデータ不整合の解消 | K4、資料 L501-503 |
| 低 | `Kconfig.defconfig` の `config SPI` 重複整理 | 保守性 | K2 |
| 低 | 左右の `AUTO_OFF_IDLE`、`BEHAVIOR_LOCAL_ID_TYPE_CRC16`、`ZMK_POINTING` の非対称が意図的か記録 | レビュー時の誤判断防止 | 2.2.4 |

## 7. 確認すべき未確定事項

| # | 未確定事項 | 確認方法 |
| :--- | :--- | :--- |
| U1 | `bin/build.sh` の `west build` 引数（`-S studio-rpc-usb-uart`、`-DZMK_CONFIG`、`-d`、出力ファイル名） | ファイル提供・ログ確認 |
| U2 | `ZMK_CONFIG` → `BOARD_ROOT` / `DTC_OVERLAY_FILE`（keymap）/ `CONF_FILE` の変換処理 | `refil-zmk/app/CMakeLists.txt` 等、ビルドログの `Found devicetree overlay` |
| U3 | `version.dtsi` の内容・include 元 | `get_version_local.sh` と keymap の確認 |
| U4 | `macros.dtsi` の include 位置 | keymap の確認 |
| U5 | 行末コメント付き defconfig 行の解釈 | 4.2 の手順 |
| U6 | `studio-rpc-usb-uart` snippet が追加する Kconfig/DTS | snippet 定義、`.config` の `ZMK_STUDIO*` |
| U7 | `adv360-z3.5-2` / `v3.5.0+zmk-fixes` がブランチかタグか | `west manifest --resolve`、リモート確認 |
| U8 | `BEHAVIOR_LOCAL_ID_TYPE_CRC16` を左だけに設定した場合の split 動作への影響 | ZMK ソース（未収録）確認 |
| U9 | ブートローダ・`sd_partition` 領域の実体、`.uf2` の family/ベースアドレス | `uf2.board.cmake`、ブートローダ情報 |

---

## 8. 次モジュール（ZMK コア・入力パイプライン）への橋渡し

本モジュールで得た「DT ノード → マクロ」「Kconfig → `CONFIG_*`」の対応は、次モジュールでそのまま **ドライバ/サブシステムの入口** になります。

| 本モジュールで確認したもの | 次モジュールで追う先 |
| :--- | :--- |
| `chosen { zmk,kscan = &kscan0; }`（資料 L322-330） | ZMK が chosen の kscan デバイスを取得し、スキャン結果をイベント化する流れ |
| `kscan0`（`zmk,kscan-gpio-matrix`、`col2row`） | GPIO マトリクスドライバの `DT_INST_*` 展開、割込み/ポーリング |
| `matrix_transform0`（`RC(row,col)`、右 `col-offset = <10>`） | 行列位置 → keymap 位置（0–75）への変換、split peripheral からの位置通知 |
| `physical_layout0` | Studio 連携・レイアウト選択 |
| `ZMK_SPLIT_ROLE_CENTRAL`（左のみ） | central でのキーマップ評価と peripheral からの位置イベント受信 |
| `ZMK_HID_REPORT_TYPE_NKRO` / `ZMK_HID_KEYBOARD_EXTENDED_REPORT` | behavior → HID レポート生成 → USB/BLE 送出 |

**予習課題**: 4.3 で見つけた `kscan` の chosen マクロ名を控えておき、次モジュールでは ZMK ソース中でそのマクロ（`DT_CHOSEN(zmk_kscan)` 等）がどこで使われているかを `grep -rn zmk_kscan zmk/app` で探すところから始めます。
