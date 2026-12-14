# Step 07: Zephyr Kconfig ― defconfig を 1 行ずつ読む

> 前提: [Step 06](step06_zephyr_devicetree.md) で Devicetree が「ハードウェアの事実」を記述することを理解していること。[Step 05](step05_zephyr_kernel.md) で Zephyr のサブシステム（スレッド、ワークキュー、ドライバー）の概要を把握していること。

---

## 学習目標

1. Kconfig 言語の基本要素（`config`、型、`default`、`depends on`、`select`、`imply`、`if`/`endif`、`choice`、`menuconfig`）を読める。
2. Adv360 のビルドで **どの Kconfig ファイルがどの順で読まれ、どの値が勝つか** を説明できる。
3. `adv360_left_defconfig` / `adv360_right_defconfig` の **全行** について、そのシンボルの定義場所と意味を説明できる。
4. 左右の defconfig の違いと、その理由を説明できる。
5. `Kconfig.board` / `Kconfig.defconfig` / `Kconfig`（`BOARD_ENABLE_DCDC`）の役割を説明できる。
6. Kinesis フォーク独自の Kconfig シンボルを列挙できる。
7. `config/adv360.conf` などのユーザー設定ファイルを追加して、ボード定義を変えずに設定を上書きできる。
8. 生成された `.config` と `autoconf.h` を確認できる。

---

## 1. Kconfig とは

Kconfig は Linux カーネル由来の **ビルド時設定システム** です。Zephyr はこれを Python 実装の Kconfiglib で処理します。

- **DT**（Step 06）: 「ボード上に WS2812 が SPI3 に繋がっている」
- **Kconfig**: 「RGB アンダーグロー機能をファームウェアに組み込む。起動時のエフェクトは 4」

Kconfig の結果は C のマクロ `CONFIG_XXX` になり、`#if IS_ENABLED(CONFIG_ZMK_RGB_UNDERGLOW)` のように **コンパイル対象そのものを切り替えます**。CMake も `if(CONFIG_ZMK_RGB_UNDERGLOW)` でソースファイルの追加を判断します。使わない機能はバイナリに入らないため、Flash 1MB / RAM 256KB の nRF52840 でも多機能なファームウェアを収められます。

---

## 2. Kconfig 言語の基本

### 2.1 シンボル定義

```kconfig
config ZMK_RGB_UNDERGLOW_EFF_START
    int "RGB underglow start effect int value related to the effect enum list"
    range 0 5
    default 0
```

| 要素 | 意味 |
|------|------|
| `config NAME` | シンボル `NAME` を定義（C では `CONFIG_NAME`） |
| 型 | `bool` / `tristate` / `int` / `hex` / `string` |
| `"プロンプト"` | menuconfig に表示される説明。**プロンプトが無いシンボルはユーザーが直接設定できない**（default や select でのみ値が決まる） |
| `range a b` | 取りうる範囲（int / hex） |
| `default 値 [if 条件]` | 既定値。複数ある場合は **最初に条件を満たしたもの** が使われる |
| `help` | ヘルプテキスト |

### 2.2 依存関係

| 構文 | 意味 | 例（ZMK） |
|------|------|-----------|
| `depends on X` | X が有効でなければこのシンボルは無効（設定しても n になる） | `ZMK_USB` は `depends on (!ZMK_SPLIT \|\| (ZMK_SPLIT && ZMK_SPLIT_ROLE_CENTRAL))` |
| `select Y` | このシンボルが有効なら **Y を強制的に有効化**（Y の依存は無視される） | `ZMK_RGB_UNDERGLOW` は `select LED_STRIP` |
| `imply Y` | Y の **既定値を有効** にするが、ユーザーが `n` にすれば無効にできる | `ZMK_BLE` は `imply ZMK_BATTERY_REPORTING` |
| `if X ... endif` | 中のシンボルすべてに `depends on X` を付ける | `if ZMK_RGB_UNDERGLOW ... endif` |
| `menuconfig X` | `config` と同じだが、menuconfig で配下をサブメニューとして表示 | `menuconfig ZMK_BLE` |
| `choice ... endchoice` | 複数の bool から **1 つだけ** を選ぶ | `choice ZMK_HID_REPORT_TYPE`（HKRO / NKRO） |

> 💡 `select` は強力ですが危険です。選択された側の `depends on` を無視するため、依存が満たされないまま有効になることがあります。Kconfig の作法では「ユーザーに見えるシンボルを `select` しない」ことが推奨されています。

### 2.3 同じシンボルの複数定義

Kconfig では **同じシンボルを複数のファイルで定義** できます。プロパティ（`default` など）は追加され、`default` は **ファイルが読み込まれた順で最初に条件を満たしたもの** が勝ちます。ボードの `Kconfig.defconfig` は、この性質を使って型やプロンプトを書かずに `default` だけを追加します。

```kconfig
# config/boards/arm/adv360/Kconfig.defconfig（抜粋）
config ZMK_KEYBOARD_NAME
    default "Adv360 Pro"
```

### 2.4 設定ファイル（`*_defconfig` / `*.conf`）の書式

```text
CONFIG_ZMK_RGB_UNDERGLOW=y
CONFIG_ZMK_RGB_UNDERGLOW_EFF_START=4
CONFIG_USB_DEVICE_MANUFACTURER="Kinesis Corporation"
# CONFIG_BT_PRIVACY is not set   ← n を意味する伝統的な書式
#CONFIG_BT_PRIVACY=n             ← ただのコメント（無効化ではない）
```

`defconfig` も `.conf` も同じ書式で、**シンボル定義ではなく値の割り当て** です。

---

## 3. Adv360 のビルドで読まれる Kconfig ファイル

### 3.1 シンボル定義（Kconfig ツリー）の読み込み順

ZMK は `KCONFIG_ROOT` を `zmk/app/Kconfig` にしています。このファイルの末尾（[app/Kconfig 713〜731 行目付近](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/Kconfig)）は次のようになっています。

```kconfig
# This loads ZMK's internal board and shield Kconfigs
rsource "boards/Kconfig"
rsource "boards/shields/*/Kconfig.defconfig"
rsource "boards/shields/*/Kconfig.shield"

# This loads custom shields defconfigs (from BOARD_ROOT)
# Duplicated from Kconfig.zephyr
osource "$(KCONFIG_BINARY_DIR)/Kconfig.shield.defconfig"

source "$(BOARD_DIR)/Kconfig.defconfig"

# This loads board and shield Kconfigs found under zmk-config/config/
osource "$(ZMK_CONFIG)/boards/shields/*/Kconfig.defconfig"
osource "$(ZMK_CONFIG)/boards/shields/*/Kconfig.shield"

# This loads ZMK's sensible defaults
rsource "Kconfig.defaults"

source "Kconfig.zephyr"
```

`$(BOARD_DIR)` は `config/boards/arm/adv360` です（[Step 08](step08_west_build_system.md) で説明する `BOARD_ROOT` の仕組みで見つかります）。

```mermaid
flowchart TD
    A["zmk/app/Kconfig<br/>ZMK のシンボル定義本体"] --> B["$(BOARD_DIR)/Kconfig.defconfig<br/>（このリポジトリ）ボード既定値"]
    B --> C["zmk/app/Kconfig.defaults<br/>ZMK の既定値"]
    C --> D["zephyr/Kconfig.zephyr"]
    D --> E["boards/Kconfig<br/>→ $(BOARD_DIR)/Kconfig.board<br/>→ $(BOARD_DIR)/Kconfig（BOARD_ENABLE_DCDC）"]
    D --> F["soc/arm/nordic_nrf/...<br/>drivers/... subsys/...<br/>Zephyr 全体のシンボル"]
    D --> G["Kconfig.dts<br/>DT_HAS_xxx_ENABLED"]
```

`default` は「先に読まれたものが勝つ」ため、**ボードの `Kconfig.defconfig` は ZMK の `Kconfig.defaults` や Zephyr 側の default より優先** されます。

### 3.2 値の割り当て（設定ファイル）のマージ順

Zephyr の [`cmake/modules/kconfig.cmake`](https://github.com/zmkfirmware/zephyr/blob/v3.5.0%2Bzmk-fixes/cmake/modules/kconfig.cmake) は、次の順で設定ファイルを結合します。**後のファイルが前のファイルを上書き** します。

```cmake
set(
  merge_config_files
  ${BOARD_DEFCONFIG}              # 1. config/boards/arm/adv360/adv360_left_defconfig
  ${BOARD_REVISION_CONFIG}        # 2. （リビジョンなし）
  ${board_extension_conf_files}   # 3. （なし）
  ${CONF_FILE_AS_LIST}            # 4. zmk/app/prj.conf
  ${shield_conf_files}            # 5. ZMK が見つけた config/*.conf（後述）
  ${EXTRA_CONF_FILE_AS_LIST}      # 6. スニペットの .conf（左手の studio-rpc-usb-uart.conf）
  ${EXTRA_KCONFIG_OPTIONS_FILE}   # 7. コマンドラインの -DCONFIG_XXX=...
  ${config_files}                 # 8. ビルドディレクトリ直下の *.conf
)
```

| 優先度 | ソース | Adv360 での実体 |
|-------|--------|-----------------|
| 低 | Kconfig の `default` | `app/Kconfig`、`Kconfig.defconfig`、`Kconfig.defaults` |
| ↓ | ボード defconfig | `config/boards/arm/adv360/adv360_left_defconfig` |
| ↓ | アプリの prj.conf | `zmk/app/prj.conf`（`CONFIG_APPLICATION_DEFINED_SYSCALL=y` のみ） |
| ↓ | ユーザー設定 | `config/adv360.conf`、`config/adv360_left.conf`、`config/default.conf`（**このリポジトリには無い**） |
| ↓ | スニペット | `studio-rpc-usb-uart.conf`（左手のみ） |
| 高 | コマンドライン | `-DCONFIG_ZMK_STUDIO=y`（左手のみ、`bin/build.sh`） |

> ⚠️ 注意: `select` は割り当てより強く、`depends on` は割り当てより強い、という点を忘れないでください。`.conf` に `y` と書いても、依存が満たされなければ値は `n` になり、Zephyr の `kconfig.py` は **警告を出してビルドを続行** します。逆に、定義されていないシンボルへの割り当て（タイプミスなど）は **エラー** です。

### 3.3 出力

| ファイル | 内容 |
|---------|------|
| `build/left/zephyr/.config` | 最終的な全シンボルの値（数千行） |
| `build/left/zephyr/include/generated/autoconf.h` | `#define CONFIG_ZMK_RGB_UNDERGLOW 1` などの C マクロ |

`bool` で `n` のシンボルは `autoconf.h` に **出力されません**。そのため C コードでは `#ifdef` や `IS_ENABLED()` で判定します。

```c
/* autoconf.h の例（形式） */
#define CONFIG_ZMK_KEYBOARD_NAME "Adv360 Pro"
#define CONFIG_ZMK_RGB_UNDERGLOW 1
#define CONFIG_ZMK_RGB_UNDERGLOW_EFF_START 4
#define CONFIG_USB_DEVICE_VID 0x29EA
```

---

## 4. ボード Kconfig ファイル

### 4.1 `Kconfig.board`（[ソース](../../config/boards/arm/adv360/Kconfig.board)）

```kconfig
config BOARD_ADV360_LEFT
    bool "adv360_left"
    depends on SOC_NRF52840_QIAA

config BOARD_ADV360_RIGHT
    bool "adv360_right"
    depends on SOC_NRF52840_QIAA
```

Zephyr の `boards/Kconfig` は `choice "Board Selection"` の中でこのファイルを読み込みます。defconfig の `CONFIG_BOARD_ADV360_LEFT=y` で左手が選ばれます。SoC が nRF52840 QIAA であることが前提条件です。

### 4.2 `Kconfig`（[ソース](../../config/boards/arm/adv360/Kconfig)）

```kconfig
config BOARD_ENABLE_DCDC
    bool "Enable DCDC mode"
    select SOC_DCDC_NRF52X
    default y
    depends on BOARD_ADV360_LEFT || BOARD_ADV360_RIGHT
```

- nRF52840 の内部電源レギュレーターを LDO ではなく **DC/DC コンバーター** で動かす設定です。DC/DC は効率が良く、電池駆動時の消費電流を減らせます。
- `select SOC_DCDC_NRF52X` は Zephyr の [`soc/arm/nordic_nrf/nrf52/Kconfig.soc`](https://github.com/zmkfirmware/zephyr/blob/v3.5.0%2Bzmk-fixes/soc/arm/nordic_nrf/nrf52/Kconfig.soc) で定義されたシンボルを有効化します。
- DC/DC モードは基板に外付けインダクターが実装されていることが前提です。Adv360 Pro の基板にそれが実装されていることはこの設定から **推定** できますが、回路図は **未公開** です。

### 4.3 `Kconfig.defconfig`（[ソース](../../config/boards/arm/adv360/Kconfig.defconfig)）

```kconfig
if BOARD_ADV360_LEFT
config ZMK_KEYBOARD_NAME
    default "Adv360 Pro"
config ZMK_SPLIT_ROLE_CENTRAL
    default y
endif

if BOARD_ADV360_RIGHT
config ZMK_KEYBOARD_NAME
    default "Adv360 Pro rt"
endif

if BOARD_ADV360_LEFT || BOARD_ADV360_RIGHT
config BOARD
    default "adv360"
config ZMK_SPLIT
    default y
config SPI
    bool
    default y
config BT_CTLR
    default BT
if USB
config USB_NRFX
    default y
config USB_DEVICE_STACK
    default y
endif # USB
config ZMK_BATTERY_VOLTAGE_DIVIDER
    default y
config SPI
    default y
endif
```

| シンボル | 値 | 意味 |
|---------|----|------|
| `ZMK_KEYBOARD_NAME` | 左 `"Adv360 Pro"` / 右 `"Adv360 Pro rt"` | BLE のデバイス名と USB の製品名（`app/Kconfig` で `BT_DEVICE_NAME` と `USB_DEVICE_PRODUCT` の default になる）。ホスト PC には左手の名前が見える |
| `ZMK_SPLIT_ROLE_CENTRAL` | 左だけ `y` | **左手がセントラル**（ホストと通信しキーマップを処理）、右手がペリフェラル |
| `BOARD` | `"adv360"` | ボード名文字列 |
| `ZMK_SPLIT` | `y` | スプリットキーボード |
| `SPI` | `y`（2 回定義） | WS2812 を SPI で駆動するため。2 回目は冗長だが無害 |
| `BT_CTLR` | `BT` に追従 | Zephyr 内蔵の BLE コントローラーを使う |
| `USB_NRFX`, `USB_DEVICE_STACK` | `USB` が有効なら `y` | nRF の USB ドライバー |
| `ZMK_BATTERY_VOLTAGE_DIVIDER` | `y` | DT の `vbatt` ノードを使う電池電圧ドライバー |

> 💡 `ZMK_BATTERY_VOLTAGE_DIVIDER` は ZMK 側でも `default $(dt_compat_enabled,zmk,battery-voltage-divider)` と定義されており、DT にノードがあれば自動で有効になります（[Step 06](step06_zephyr_devicetree.md) の DT→Kconfig 連携）。ボードでの `default y` は念のための指定です。

upstream ZMK の `adv360pro` ボードの `Kconfig.defconfig` も、シンボル名（`BOARD_ADV360PRO_LEFT` など）以外は同じ内容です。

---

## 5. コードリーディング: `adv360_left_defconfig` を 1 行ずつ

ソース: [config/boards/arm/adv360/adv360_left_defconfig](../../config/boards/arm/adv360/adv360_left_defconfig)（78 行）

定義場所の略記: **ZMK** = `refil/zmk@adv360-z3.5-2` の `app/`、**Z** = `zmkfirmware/zephyr@v3.5.0+zmk-fixes`。

### 5.1 SoC とボード（6〜8 行目）

| 行 | 設定 | 定義 | 説明 |
|----|------|------|------|
| 6 | `CONFIG_SOC_SERIES_NRF52X=y` | Z `soc/arm/nordic_nrf/nrf52/Kconfig.series` | nRF52 シリーズ |
| 7 | `CONFIG_SOC_NRF52840_QIAA=y` | Z `soc/arm/nordic_nrf/nrf52/Kconfig.soc` | nRF52840（QIAA パッケージ） |
| 8 | `CONFIG_BOARD_ADV360_LEFT=y` | `Kconfig.board`（このリポジトリ） | 左手ボードを選択 |

### 5.2 MPU・GPIO・SPI（10〜19 行目）

| 行 | 設定 | 定義 | 説明 |
|----|------|------|------|
| 11 | `CONFIG_ARM_MPU=y` | Z `arch/arm/core/mpu/Kconfig` | Cortex-M4 のメモリ保護ユニットを使う |
| 14 | `CONFIG_GPIO=y` | Z `drivers/gpio/Kconfig` | GPIO ドライバー（kscan に必須） |
| 17 | `CONFIG_PINCTRL=y` | Z `drivers/pinctrl/Kconfig` | DT の pinctrl を使ったピン設定 |
| 18 | `CONFIG_SPI=y` | Z `drivers/spi/Kconfig` | SPI ドライバー（WS2812 用） |
| 19 | `CONFIG_SPI_NRFX=y` | Z `drivers/spi/Kconfig.nrfx` | nRF の SPI(M) 実装 |

### 5.3 Flash 書き込み（21〜28 行目）

| 行 | 設定 | 定義 | 説明 |
|----|------|------|------|
| 22 | `CONFIG_USE_DT_CODE_PARTITION=y` | Z `Kconfig.zephyr` | アプリを DT の `zephyr,code-partition`（0x26000〜）にリンクする。**これが無いと 0x0 にリンクされブートローダー経由で動かない** |
| 23 | `CONFIG_MPU_ALLOW_FLASH_WRITE=y` | Z `arch/arm/core/mpu/Kconfig` | MPU が Flash を書き込み禁止にしないようにする（設定保存に必要） |
| 24 | `CONFIG_NVS=y` | Z `subsys/fs/nvs/Kconfig` | Non-Volatile Storage（Flash 上の Key-Value ストア） |
| 25 | `CONFIG_SETTINGS_NVS=y` | Z `subsys/settings/Kconfig` | settings サブシステムのバックエンドに NVS を使う（DT の `storage_partition`） |
| 26 | `CONFIG_FLASH=y` | Z `drivers/flash/Kconfig` | Flash ドライバー |
| 27 | `CONFIG_FLASH_PAGE_LAYOUT=y` | Z `drivers/flash/Kconfig` | ページレイアウト API（NVS が使用） |
| 28 | `CONFIG_FLASH_MAP=y` | Z `subsys/storage/flash_map/Kconfig` | DT のパーティションを ID で扱う API |

BLE のペアリング情報、RGB/バックライトの状態、ZMK Studio で変更したキーマップはここに保存されます（[Step 16](step16_storage_nvs_settings.md)）。

### 5.4 32kHz クロック（30〜32 行目）

| 行 | 設定 | 定義 | 説明 |
|----|------|------|------|
| 31 | `CONFIG_CLOCK_CONTROL_NRF_K32SRC_XTAL=y` | Z `drivers/clock_control/Kconfig.nrf` | 低速クロック源に外付け 32.768kHz 水晶を使う |
| 32 | `CONFIG_CLOCK_CONTROL_NRF_K32SRC_150PPM=y` | 同上 | 水晶の精度を 150ppm と申告する（BLE のタイミング余裕の計算に使われる） |

外付け水晶の実装はこの設定から **推定** されるもので、部品の仕様は **未公開** です。

### 5.5 RGB LED（34〜40 行目）

| 行 | 設定 | 定義 | 説明 |
|----|------|------|------|
| 35 | `CONFIG_WS2812_STRIP=y` | Z `drivers/led_strip/Kconfig.ws2812` | WS2812 LED ストリップドライバー（DT の `worldsemi,ws2812-spi`） |
| 36 | `CONFIG_ZMK_RGB_UNDERGLOW=y` | ZMK `Kconfig`（`menuconfig ZMK_RGB_UNDERGLOW`） | RGB アンダーグロー機能。`select LED_STRIP`。Kinesis パッチではこれが有効なとき `behavior_stp_indicators.c` もビルドされる |
| 37 | `CONFIG_ZMK_RGB_UNDERGLOW_EXT_POWER=y` | ZMK `Kconfig` | RGB の ON/OFF 時に外部電源（DT の `EXT_POWER`, P0.13）も連動させる |
| 38 | `CONFIG_ZMK_RGB_UNDERGLOW_ON_START=y` | ZMK `Kconfig` | 起動時に ON |
| 39 | `CONFIG_ZMK_RGB_UNDERGLOW_EFF_START=4` | ZMK `Kconfig`（フォークで `range 0 5`） | 起動時のエフェクト番号。upstream の範囲は 0〜3 だが、Kinesis フォークはインジケーター用エフェクトを追加して 0〜5 に拡張している。`rgb_underglow.c` の enum では 0=SOLID, 1=BREATHE, 2=SPECTRUM, 3=SWIRL, **4=KINESIS**, 5=BATTERY（6=TEST）で、Adv360 は起動時に Kinesis 独自のインジケーター表示エフェクトを使う（[Step 18](step18_lighting_kinesis.md)） |
| 40 | `CONFIG_ZMK_RGB_UNDERGLOW_AUTO_OFF_IDLE=y` | ZMK `Kconfig` | アイドル時に消灯 |

### 5.6 バックライト（42〜47 行目）

| 行 | 設定 | 定義 | 説明 |
|----|------|------|------|
| 43 | `CONFIG_PWM=y` | Z `drivers/pwm/Kconfig` | PWM ドライバー |
| 44 | `CONFIG_LED_PWM=y` | Z `drivers/led/Kconfig.pwm` | DT の `pwm-leds` を LED API で扱う |
| 45 | `CONFIG_ZMK_BACKLIGHT=y` | ZMK `Kconfig`（`menuconfig ZMK_BACKLIGHT`） | バックライト機能。DT の `zmk,backlight` chosen が必須 |
| 46 | `CONFIG_ZMK_BACKLIGHT_BRT_START=20` | ZMK `Kconfig`（`range 1 100`） | 起動時の明るさ 20% |
| 47 | `CONFIG_ZMK_BACKLIGHT_AUTO_OFF_IDLE=y` | ZMK `Kconfig` | アイドル時に消灯 |

### 5.7 Bluetooth（49〜58 行目）

| 行 | 設定 | 定義 | 説明 |
|----|------|------|------|
| 50 | `CONFIG_BT_CTLR_TX_PWR_PLUS_8=y` | Z `subsys/bluetooth/controller/Kconfig` | 送信出力を +8dBm（nRF52840 の最大値）に |
| 51 | `CONFIG_BT_DIS_MANUF="Kinesis Corporation"` | Z（Device Information Service）、ZMK `Kconfig` が default `"ZMK Project"` を追加 | BLE の DIS で報告するメーカー名 |
| 52〜57 | `#CONFIG_BT_PRIVACY=n` など | — | **コメントアウトされており効果なし**。接続パラメーターの調整候補として残されたもの |
| 58 | `CONFIG_BT_BAS=n #Set this to y ...` | Z `subsys/bluetooth/services/Kconfig.bas` | BLE Battery Service を無効化 |

行 58 の背景: `ZMK_BLE` は `imply ZMK_BATTERY_REPORTING`、`ZMK_BATTERY_REPORTING` は `imply BT_BAS if ZMK_BLE` です。何もしなければ BAS は有効になりますが、`imply` なので `n` で打ち消せます。Kinesis は既定で BLE 経由の電池残量通知を無効にしています（理由は **未公開**）。

> 💡 行 58 や 65 のように **値の後ろにコメントを書く** のは本来の Kconfig 書式ではありません。Kconfiglib は bool 値の先頭文字（`y` / `n`）だけを見るため偶然動いていますが、`int` や `string` で同じことをするとエラーや予期しない値になります。自分で `.conf` を書くときはコメントを別の行にしてください。

### 5.8 USB と HID（60〜67 行目）

| 行 | 設定 | 定義 | 説明 |
|----|------|------|------|
| 61 | `CONFIG_USB_DEVICE_VID=0x29EA` | Z `subsys/usb/device/Kconfig`、ZMK が default `0x1D50` | USB ベンダー ID（Kinesis） |
| 62 | `CONFIG_USB_DEVICE_PID=0x0362` | 同上、ZMK default `0x615E` | USB プロダクト ID |
| 63 | `CONFIG_USB_DEVICE_MANUFACTURER="Kinesis Corporation"` | 同上 | USB のメーカー文字列 |
| 64 | `CONFIG_ZMK_HID_REPORT_TYPE_NKRO=y` | ZMK `Kconfig`（`choice ZMK_HID_REPORT_TYPE`） | **N キーロールオーバー**。既定の HKRO（6 キー）ではなく、全キーをビットマップで送る |
| 65 | `CONFIG_ZMK_HID_KEYBOARD_EXTENDED_REPORT=y #...` | ZMK `Kconfig`（**Kinesis 追加**） | `select ZMK_HID_KEYBOARD_NKRO_EXTENDED_REPORT`。NKRO の使用範囲を広げ **F13〜F24 と INTL1〜9** を送れるようにする |
| 66 | `CONFIG_ZMK_HID_CONSUMER_REPORT_USAGES_BASIC=y` | ZMK `Kconfig`（choice） | メディアキーなどの Consumer 使用コードを互換性の高い範囲に限定 |
| 67 | `CONFIG_BUILD_OUTPUT_UF2=y` | Z `Kconfig.zephyr` | `zmk.uf2` を生成（`UF2_FAMILY_ID` の既定は nRF52840 なら `0xada52840`） |

> ⚠️ 注意（CLAUDE.md の誤り）: CLAUDE.md は「NKRO 有効化: `CONFIG_ZMK_HID_KEYBOARD_EXTENDED_REPORT=y`」と書いていますが、NKRO を有効にしているのは 64 行目の `CONFIG_ZMK_HID_REPORT_TYPE_NKRO=y` です。`ZMK_HID_KEYBOARD_EXTENDED_REPORT` は NKRO の **報告範囲を拡張** するだけで、`depends on ZMK_HID_REPORT_TYPE_NKRO` の子シンボルを選択します。
>
> **日本語配列にとっての意味**: `INT1`〜`INT5` は HID 使用コード 0x87〜0x8B、`LANG5` は 0x94 です。ZMK の `include/zmk/hid.h` では、NKRO レポートの最大使用コードが既定で `HID_USAGE_KEY_KEYPAD_EQUAL`（0x67）、拡張時は `HID_USAGE_KEY_KEYBOARD_LANG8`（0x97）です。つまり 65 行目が `y` でないと、NKRO モードでは日本語キーが送られません。フォーク内の `app/boards/arm/adv360pro/adv360pro_left_defconfig` ではこの行が `=n` で、このリポジトリで `=y` に変更された最重要の差分です。なお ZMK の help には「Android では現在互換性がなく入力されない」とあります。

### 5.9 BLE 拡張と出力（69〜78 行目）

| 行 | 設定 | 定義 | 説明 |
|----|------|------|------|
| 69 | `CONFIG_ZMK_BLE_EXPERIMENTAL_FEATURES=y` | ZMK `Kconfig` | `select ZMK_BLE_EXPERIMENTAL_CONN` と `..._SEC`。CONN は `BT_CTLR_PHY_2M` を既定 `n` にし、SEC は `imply BT_SMP_ALLOW_UNAUTH_OVERWRITE` |
| 70 | `CONFIG_ZMK_BLE_PASSKEY_ENTRY=n` | ZMK `Kconfig` | `BT_SMP_ALLOW_UNAUTH_OVERWRITE` が `imply ZMK_BLE_PASSKEY_ENTRY` するため、それを明示的に打ち消す。ペアリング時にパスキー入力を要求しない |
| 72 | `CONFIG_ZMK_BLE=y` | ZMK `Kconfig`（`menuconfig ZMK_BLE`） | BLE HID 出力。`select BT`, `BT_SMP`, `BT_PERIPHERAL`, `BT_DIS` など |
| 73 | `CONFIG_ZMK_USB=y` | ZMK `Kconfig` | USB HID 出力。`select USB_DEVICE_STACK`, `USB_DEVICE_HID` |
| 74 | `CONFIG_ZMK_HID_INDICATORS=y` | ZMK `Kconfig` | ホストからの Caps/Num/Scroll Lock 状態を受信。Kinesis の LED インジケーター（`ZMK_RGB_UNDERGLOW_MOD_COLOR` の色）で使用 |
| 76 | `CONFIG_ZMK_BEHAVIOR_LOCAL_ID_TYPE_CRC16=y` | ZMK `Kconfig.behaviors` | ZMK Studio 用のビヘイビア ID を名前の CRC16 で生成（設定テーブル方式より Flash を節約） |
| 78 | `CONFIG_ZMK_POINTING=y` | ZMK `src/pointing/Kconfig` | ポインティング（マウスキー）機能。`select INPUT`。キーマップが `pointing.h` を include している |

行 76 の注意: `ZMK_BEHAVIOR_LOCAL_ID_TYPE_CRC16` は `if ZMK_BEHAVIOR_LOCAL_IDS` の中にあり、`ZMK_BEHAVIOR_LOCAL_IDS` は `ZMK_STUDIO_RPC` から `select` されます。したがって

- **ZMK Studio 有効ビルド**（ローカルの `make`、CI の Clique ジョブの左手）: choice の既定（`SETTINGS_TABLE`）の代わりに CRC16 が選ばれる。
- **ZMK Studio 無効ビルド**（CI の Legacy ジョブ）: 依存が満たされず **警告が出るだけで無視される**。

---

## 6. 左右の defconfig の違い

```bash
git diff --no-index config/boards/arm/adv360/adv360_left_defconfig config/boards/arm/adv360/adv360_right_defconfig
```

| 設定 | 左 | 右 | 理由 |
|------|----|----|------|
| `BOARD_ADV360_*` | LEFT | RIGHT | ボード選択 |
| `ZMK_RGB_UNDERGLOW_AUTO_OFF_IDLE` | `y` | `n` | 右手はアイドル判定をセントラルに依存するため、などが考えられるが理由は **未公開** |
| `BT_DIS_MANUF` | あり | なし | DIS はホストに見えるセントラル（左）にだけ意味がある |
| `BT_BAS=n` | あり | なし | 右手はホストに直接繋がらない |
| `ZMK_HID_KEYBOARD_EXTENDED_REPORT` | `y` | なし | HID レポートを作るのはセントラルのみ |
| `ZMK_BLE_PASSKEY_ENTRY=n` | あり | なし | ホストとのペアリングはセントラルのみ |
| `ZMK_HID_INDICATORS` | あり | なし | ホストからの LED 状態を受けるのはセントラル |
| `ZMK_BEHAVIOR_LOCAL_ID_TYPE_CRC16` | あり | なし | ZMK Studio はセントラルのみ |
| `ZMK_POINTING` | あり | なし | キーマップ処理はセントラルのみ |
| `BT_CTLR_TX_PWR_PLUS_8` | BT ブロック | Misc ブロック | 位置が違うだけで値は同じ |
| `ZMK_USB=y` | 有効 | **書いてあるが無効になる** | 下記 |

**右手の `CONFIG_ZMK_USB=y`**: `ZMK_USB` は `depends on (!ZMK_SPLIT || (ZMK_SPLIT && ZMK_SPLIT_ROLE_CENTRAL))` です。右手は `ZMK_SPLIT_ROLE_CENTRAL` が `n` なので依存が満たされず、`ZMK_USB` は `n` になります（ビルドログに警告）。右手を USB に挿しても USB HID キーボードとしては動作せず、充電と UF2 書き込み（ブートローダー）に使われます。

右手でも `ZMK_HID_REPORT_TYPE_NKRO=y` などが残っていますが、ZMK の `app/CMakeLists.txt` は HID やビヘイビアのソースを `!ZMK_SPLIT || ZMK_SPLIT_ROLE_CENTRAL` のときだけビルドするため、実害はありません。

```mermaid
flowchart LR
    subgraph L["左手（セントラル）"]
        L1[kscan] --> L2[keymap / behaviors]
        L2 --> L3[HID: NKRO + EXTENDED]
        L3 --> L4[USB / BLE → PC]
        L5[ZMK Studio RPC]
    end
    subgraph R["右手（ペリフェラル）"]
        R1[kscan] --> R2[split BLE peripheral]
    end
    R2 -- "キー位置イベント (BLE)" --> L2
```

---

## 7. Kinesis フォーク独自・変更済みの Kconfig シンボル

Kinesis パッチ（`refil/zmk@adv360-z3.5-2` と upstream の差分）で追加・変更された Kconfig:

| シンボル | ファイル | 内容 | upstream との差 |
|---------|---------|------|-----------------|
| `ZMK_HID_KEYBOARD_EXTENDED_REPORT` | `app/Kconfig` | NKRO 拡張を select するラッパー | 追加 |
| `ZMK_RGB_UNDERGLOW_BRT_SCALE` | `app/Kconfig` | `range 0 100`, `default 1`。`behavior_stp_indicators.c` で `BRT_SCALE / 250.` として LED 輝度の倍率に使用 | 追加 |
| `ZMK_RGB_UNDERGLOW_EFF_START` | `app/Kconfig` | `range 0 5`, `default 0` | 範囲拡張 |
| `ZMK_RGB_UNDERGLOW_MOD_COLOR` | `app/Kconfig` | `hex`, `range 0x000000 0xFFFFFF`, `default 0xFFFFFF`。Caps/Scroll/Num Lock インジケーターの色 | 追加 |
| `ZMK_BACKLIGHT_BRT_START` | `app/Kconfig` | `default 100` を追加 | 変更 |
| `ZMK_BACKLIGHT_BRT_SCALE` | `app/Kconfig` | `range 0 100`, `default 25` | 追加 |
| `ZMK_BEHAVIORS_QUEUE_SIZE` | `app/Kconfig` | `default 128` | upstream は 64 |
| `ZMK_SETTINGS_SAVE_DEBOUNCE` | `app/Kconfig` | `default 29500`（ms） | upstream は 60000 |
| `ZMK_KSCAN_DEBOUNCE_PRESS_MS` / `RELEASE_MS` | `app/module/drivers/kscan/Kconfig` | `default 15` | upstream は -1（DT の値を使う） |
| `ZMK_SPLIT_BLE_CENTRAL_SPLIT_LED_STACK_SIZE` / `_QUEUE_SIZE` | `app/src/split/bluetooth/Kconfig` | 512 / 5。左手から右手へ LED 状態を送るスレッド | 追加 |
| `ZMK_SPLIT_BLE_CENTRAL_SPLIT_BL_STACK_SIZE` / `_QUEUE_SIZE` | 同上 | 512 / 5。バックライト状態の同期 | 追加 |

> 💡 **レイヤーごとの LED 色や BT プロファイルの色は Kconfig ではありません**。`behavior_stp_indicators.c` の `static const struct led_rgb LAYER_COLORS[8]` などに直接書かれています（[Step 18](step18_lighting_kinesis.md)）。CLAUDE.md の「レイヤーカラー」の記述も、この C 配列を指していると読んでください。

---

## 8. ユーザー設定ファイル（`.conf`）を追加する

### 8.1 このリポジトリの現状

`config/` には `.conf` ファイルが **1 つもありません**。すべての設定はボードの defconfig で行われています。ボードの defconfig を直接書き換えることもできますが、upstream や Kinesis の更新を取り込むときに衝突しやすくなります。

### 8.2 ZMK が探す `.conf` ファイル

ZMK の [`app/keymap-module/modules/modules.cmake`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/keymap-module/modules/modules.cmake) は、`ZMK_CONFIG` ディレクトリから次のファイルを探し、**存在するものすべて** を `shield_conf_files` に追加します（[Step 08](step08_west_build_system.md)）。

| ファイル | 適用対象 |
|---------|---------|
| `config/adv360.conf` | 左右両方（`BOARD_DIR_NAME` = `adv360`） |
| `config/adv360_left.conf` | 左手のみ（`BOARD` = `adv360_left`） |
| `config/adv360_right.conf` | 右手のみ |
| `config/default.conf` | 左右両方 |

### 8.3 例: Caps Lock インジケーターを赤にし、BLE 電池通知を有効にする

`config/adv360_left.conf`（新規作成）:

```text
# Caps/Num/Scroll Lock インジケーターを赤に（Kinesis 独自シンボル）
CONFIG_ZMK_RGB_UNDERGLOW_MOD_COLOR=0xFF0000

# BLE Battery Service を有効にする（defconfig の =n を上書き）
CONFIG_BT_BAS=y
```

`.conf` は defconfig より後にマージされるため、defconfig の値を上書きできます。両手に効かせたい RGB 設定などは `config/adv360.conf` に書きます。

> ⚠️ 注意: `bin/build.sh` と CI は `config/` 全体をマウント・参照するため、新しい `.conf` は自動的に使われます。ただし **Docker イメージの再ビルドは不要** で、`make` で再ビルドするだけで反映されます（`config/` は実行時にボリュームとしてマウントされるため。[Step 09](step09_build_env_docker_ci.md)）。

---

## 9. 図解: 1 つのシンボルの値が決まるまで

`CONFIG_ZMK_RGB_UNDERGLOW_EFF_START`（左手、Studio 有効ビルド）の例:

```text
[定義]  zmk/app/Kconfig
          config ZMK_RGB_UNDERGLOW_EFF_START  int  range 0 5  default 0
          （if ZMK_RGB_UNDERGLOW の中 → ZMK_RGB_UNDERGLOW=y が前提）
[既定]  zmk/app/Kconfig.defaults           default 0
              │
              ▼
[割当1] adv360_left_defconfig              =4      ← 採用
[割当2] zmk/app/prj.conf                   （記述なし）
[割当3] config/adv360*.conf                （ファイルなし）
[割当4] studio-rpc-usb-uart.conf           （記述なし）
[割当5] -DCONFIG_...                        （なし）
              │
              ▼
.config:     CONFIG_ZMK_RGB_UNDERGLOW_EFF_START=4
autoconf.h:  #define CONFIG_ZMK_RGB_UNDERGLOW_EFF_START 4
```

---

## 10. ハンズオン

### 10.1 `.config` を確認する

`bin/build.sh` はビルド後に次のコマンドで `.config` からコメントを除いた内容を表示します。

```bash
grep -v -e "^#" -e "^$" build/left/zephyr/.config | sort
```

`make` を実行すると、このログが画面に流れます。次のシンボルの値を探してください。

- `CONFIG_ZMK_USB`（左は `y`）
- `CONFIG_ZMK_STUDIO`（ローカルビルドの左は `y`）
- `CONFIG_ZMK_BEHAVIOR_LOCAL_ID_TYPE_CRC16`
- `CONFIG_BT_BAS`（`.config` では `# CONFIG_BT_BAS is not set` となるため、上の grep では表示されない）

右手のログでは `CONFIG_ZMK_USB` が出てこないこと（= `n`）を確認してください。

### 10.2 menuconfig で依存関係を調べる

コンテナ内でビルドディレクトリを作った後:

```bash
west build -d build/left -t menuconfig
```

- `/` キーで `ZMK_USB` を検索し、`Depends on:` と `Selected by:` を確認する。
- `ZMK_HID_KEYBOARD_NKRO_EXTENDED_REPORT` を検索し、`Selected by: ZMK_HID_KEYBOARD_EXTENDED_REPORT` と表示されることを確認する。

GUI 版は `-t guiconfig` です。menuconfig で行った変更は `build/left/zephyr/.config` にだけ保存され、**pristine ビルド（`-p`）で消えます**。恒久化するには `.conf` に書きます。

### 10.3 依存違反の警告を見る

右手のビルドログで次のような警告を探してください（文言は Zephyr のバージョンで多少異なります）。

```text
warning: ZMK_USB (defined at ...) was assigned the value 'y' but got the value 'n'.
```

### 10.4 `.conf` を追加する

8.3 の `config/adv360_left.conf` を作成して `make left` を実行し、`.config` に `CONFIG_ZMK_RGB_UNDERGLOW_MOD_COLOR=0xff0000` と `CONFIG_BT_BAS=y` が入ることを確認します。確認後、不要ならファイルを削除してください。

---

## 11. 理解度チェック

**Q1.** `select` と `imply` の違いを、`ZMK_BATTERY_REPORTING` と `BT_BAS` の関係を例に説明してください。

<details><summary>解答</summary>

`select` は対象を強制的に有効化し、ユーザーは無効にできません（依存も無視されます）。`imply` は対象の既定値を有効にするだけで、ユーザーが `n` を割り当てれば無効にできます。`ZMK_BATTERY_REPORTING` は `imply BT_BAS if ZMK_BLE` なので、左手 defconfig の `CONFIG_BT_BAS=n` で BLE Battery Service を無効にできます。

</details>

**Q2.** 右手の defconfig に `CONFIG_ZMK_USB=y` と書いてあるのに、右手が USB キーボードとして動作しないのはなぜですか？

<details><summary>解答</summary>

`ZMK_USB` は `depends on (!ZMK_SPLIT || (ZMK_SPLIT && ZMK_SPLIT_ROLE_CENTRAL))` で、右手は `ZMK_SPLIT=y` かつ `ZMK_SPLIT_ROLE_CENTRAL=n` です。依存が満たされないため値は `n` になり、警告が出るだけでビルドは続行されます。

</details>

**Q3.** 日本語キー（INT1〜INT5）を NKRO モードで送るために必要な 2 つの設定は何ですか？CLAUDE.md の記述の誤りも指摘してください。

<details><summary>解答</summary>

`CONFIG_ZMK_HID_REPORT_TYPE_NKRO=y`（NKRO を選ぶ）と `CONFIG_ZMK_HID_KEYBOARD_EXTENDED_REPORT=y`（Kinesis 追加シンボルで、`ZMK_HID_KEYBOARD_NKRO_EXTENDED_REPORT` を select して F13〜F24・INTL1〜9 まで報告範囲を広げる）です。CLAUDE.md は `EXTENDED_REPORT` を「NKRO 有効化」と書いていますが、NKRO 自体は `ZMK_HID_REPORT_TYPE_NKRO` で有効になります。

</details>

**Q4.** 左右両方の起動時 RGB エフェクトを 0 に変えたいとき、ボードの defconfig を編集せずに済ませるにはどのファイルに何を書けばよいですか？また、それが defconfig より優先される理由は？

<details><summary>解答</summary>

`config/adv360.conf` を作成し `CONFIG_ZMK_RGB_UNDERGLOW_EFF_START=0` と書きます。ZMK の `modules.cmake` がこのファイルを `shield_conf_files` に追加し、Zephyr の `kconfig.cmake` は `BOARD_DEFCONFIG` → `CONF_FILE` → `shield_conf_files` の順でマージするため、後に来る `.conf` の値が勝ちます。

</details>

**Q5.** `CONFIG_ZMK_BEHAVIOR_LOCAL_ID_TYPE_CRC16=y` は CI の Legacy ジョブのビルドでどう扱われますか？

<details><summary>解答</summary>

このシンボルは `if ZMK_BEHAVIOR_LOCAL_IDS` の中にあり、`ZMK_BEHAVIOR_LOCAL_IDS` は `ZMK_STUDIO_RPC` から select されます。Legacy ジョブは `CONFIG_ZMK_STUDIO=y` を指定しないため依存が満たされず、割り当ては無視されて警告だけが出ます。

</details>

---

## 12. 参考資料

- Zephyr Kconfig ガイド: <https://docs.zephyrproject.org/3.5.0/build/kconfig/index.html>
- Kconfig 言語仕様: <https://www.kernel.org/doc/html/latest/kbuild/kconfig-language.html>
- Zephyr の設定ファイルの扱い: <https://docs.zephyrproject.org/3.5.0/build/kconfig/setting.html>
- ZMK 設定リファレンス: <https://zmk.dev/docs/config>
- ZMK フォークの Kconfig: <https://github.com/refil/zmk/blob/adv360-z3.5-2/app/Kconfig>
- ZMK フォークの Kconfig.defaults: <https://github.com/refil/zmk/blob/adv360-z3.5-2/app/Kconfig.defaults>
- ZMK Studio Kconfig: <https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/studio/Kconfig>
- Zephyr `kconfig.cmake`: <https://github.com/zmkfirmware/zephyr/blob/v3.5.0%2Bzmk-fixes/cmake/modules/kconfig.cmake>
- このリポジトリのボード Kconfig: [config/boards/arm/adv360/](../../config/boards/arm/adv360/)

---

## 次のステップ

DT と Kconfig という 2 つの入力が揃いました。次は、それらを集めて CMake・Ninja でファームウェアを作る **west** と ZMK のビルドシステムを学びます。

👉 [Step 08: west とビルドシステム](step08_west_build_system.md)
