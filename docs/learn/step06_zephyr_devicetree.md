# Step 06: Zephyr Devicetree 入門 ― Adv360 のハードウェア記述を読む

> 前提: [Step 02](step02_hardware_nrf52840.md)・[Step 03](step03_hardware_adv360_board.md) で nRF52840 のペリフェラルと Adv360 Pro のピン割り当てを、[Step 05](step05_zephyr_kernel.md) で Zephyr のデバイスモデルの概要を把握していること。C のプリプロセッサ（`#include` / `#define`）の基本を知っていること。

---

## 学習目標

このステップを終えると、次のことができるようになります。

1. Devicetree（以下 DT）の構文（ノード、ラベル、プロパティ、セル、phandle、`&label { }` による上書き）を読み書きできる。
2. `compatible` 文字列から **binding（YAML）** を探し、プロパティの意味と型を調べられる。
3. `chosen` ノードが ZMK のどのソースコードから参照されているかを説明できる。
4. `config/boards/arm/adv360/` 配下の `.dts` / `.dtsi` を 1 行ずつ説明できる。
5. `config/adv360.keymap` が **DT オーバーレイとして** ボードの DT と合成される仕組みを説明できる。
6. DT が最終的に `devicetree_generated.h` の C マクロになり、ドライバーが `DT_CHOSEN()` や `DT_INST_FOREACH_STATUS_OKAY()` で利用する流れを説明できる。
7. ビルド後の `build/left/zephyr/zephyr.dts` を開いて「最終的に何が有効になったか」を確認できる。

---

## 1. Devicetree とは何か

Devicetree は「**このボードにはどんなハードウェアがあり、どう繋がっているか**」をコードと分離して記述するためのデータ言語です。Linux カーネル由来の仕組みで、Zephyr は **ビルド時にだけ** DT を処理します（Linux のように実行時に DTB を読むのではありません）。

| 観点 | Linux | Zephyr / ZMK |
|------|-------|--------------|
| 処理タイミング | 起動時にブートローダーが DTB を渡す | **ビルド時**に Python スクリプトが C ヘッダーへ変換 |
| 実行時のコスト | パース処理が必要 | ゼロ（すべて定数マクロ） |
| 変更方法 | DTB 差し替え | 再ビルドが必要 |

つまり ZMK では「`.dts` を書き換える → 再ビルド → `.uf2` を書き込む」で初めて反映されます。

### 1.1 Zephyr における DT の役割分担

```mermaid
flowchart LR
    A[".dts / .dtsi / .overlay / .keymap<br/>（何がどこにあるか）"] --> C[ビルド時処理<br/>cpp + gen_defines.py]
    B["bindings (*.yaml)<br/>（プロパティの型と意味）"] --> C
    C --> D["devicetree_generated.h<br/>（C マクロ）"]
    C --> E["zephyr.dts<br/>（最終形・確認用）"]
    C --> F["Kconfig.dts<br/>DT_HAS_xxx_ENABLED"]
    D --> G["ドライバー / ZMK ソース<br/>DT_CHOSEN, DT_INST_..."]
    F --> H["Kconfig（Step 07）"]
```

- **DT ソース**: 「何が、どのアドレス・ピンにあるか」
- **binding**: 「そのノードにはどのプロパティが必要で、型は何か」
- **Kconfig**（[Step 07](step07_zephyr_kconfig.md)）: 「どの機能をソフトウェアとして組み込むか」

DT と Kconfig は役割が違います。DT は **ハードウェアの事実**、Kconfig は **ソフトウェアの選択** です。

---

## 2. DT 構文の基本

### 2.1 ノードとプロパティ

```dts
/dts-v1/;                         // DT ソースのバージョン宣言

/ {                               // ルートノード
    model = "Adv360";             // 文字列プロパティ
    compatible = "kinesis,adv360";

    vbatt: vbatt {                // ラベル vbatt: ノード名 vbatt
        compatible = "zmk,battery-voltage-divider";
        io-channels = <&adc 2>;   // phandle + 1 セル
        output-ohms = <100000>;   // 32bit セル配列（要素 1 個）
    };
};
```

| 要素 | 書式 | 例（このリポジトリ） |
|------|------|------------------------|
| ノード | `name@unit-address { ... };` | `partition@26000 { ... };` |
| ラベル | `label: name { ... };` | `code_partition: partition@26000` |
| 文字列 | `"..."` | `diode-direction = "col2row";` |
| セル配列 | `< ... >`（32bit 整数の並び） | `reg = <0x00026000 0x000c6000>;` |
| phandle | `&label`（`< >` 内） | `io-channels = <&adc 2>;` |
| phandle 単体 | `&label`（`< >` 外、パス参照） | `zmk,kscan = &kscan0;`（chosen） |
| 真偽（存在のみ） | `prop;` | `wakeup-source;` / `low-power-enable;` |
| 複数値 | `,` 区切り | `pinctrl-names = "default", "sleep";` |

### 2.2 `&label { ... }` ― 既存ノードへの追記・上書き

DT の重要な特徴は、**既に定義されたノードに後から追記できる** ことです。

```dts
&gpio0 {
    status = "okay";
};
```

これは「`nrf52840.dtsi` で定義された `gpio0` ノードの `status` を `okay` に上書きする」という意味です。同じプロパティを複数回書いた場合は **後に書いた方が勝ちます**。この性質を使って、SoC 共通 → ボード → キーマップ（オーバーレイ）の順に設定を積み重ねます。

### 2.3 `#xxx-cells` とセルの数え方

phandle の後ろに何個の数値が続くかは、参照される側の `#xxx-cells` で決まります。

| 参照先 | 定義（nrf52840.dtsi など） | 使用例 | 意味 |
|--------|----------------------------|--------|------|
| `&adc` | `#io-channel-cells = <1>;` | `<&adc 2>` | ADC チャンネル 2 |
| `&gpio0` | `#gpio-cells = <2>;` | `<&gpio0 13 GPIO_ACTIVE_HIGH>` | ピン番号 + フラグ |
| `&pwm0` | `#pwm-cells = <3>;` | `<&pwm0 0 10000 PWM_POLARITY_NORMAL>` | チャンネル, 周期[ns], フラグ |
| `&key_physical_attrs` | `#key-cells = <7>;` | `<&key_physical_attrs 125 100 0 25 0 0 0>` | w h x y rot rx ry |
| `&kp`（ビヘイビア） | `#binding-cells = <1>;` | `&kp A` | キーコード 1 個 |

### 2.4 C プリプロセッサによる `#include` と `#define`

DT ソースは DT コンパイラにかける前に **C プリプロセッサ（cpp）** を通ります。そのため次が使えます。

- `#include <nordic/nrf52840_qiaa.dtsi>` ― 山括弧は DTS_ROOT 配下の include パスから探す
- `#include "adv360.dtsi"` ― ダブルクォートは **インクルード元ファイルと同じディレクトリ** を先に探す
- `#define` マクロ（例: `RC(row,col)`、`GPIO_ACTIVE_HIGH`、`NRF_PSEL(...)`）
- 括弧付きの算術式（例: `full-ohms = <(100000 + 100000)>;`）

Zephyr の `cmake/modules/dts.cmake` は、C コンパイラを `-x assembler-with-cpp -nostdinc -D__DTS__ -E` で呼び出し、各ソースを `-include` で連結して前処理します（[dts.cmake](https://github.com/zmkfirmware/zephyr/blob/v3.5.0%2Bzmk-fixes/cmake/modules/dts.cmake)、[extensions.cmake の `zephyr_dt_preprocess`](https://github.com/zmkfirmware/zephyr/blob/v3.5.0%2Bzmk-fixes/cmake/modules/extensions.cmake)）。include パスは各 DTS_ROOT について `include`、`include/zephyr`、`dts/common`、`dts/<ARCH>`、`dts` が追加されます（[pre_dt.cmake](https://github.com/zmkfirmware/zephyr/blob/v3.5.0%2Bzmk-fixes/cmake/modules/pre_dt.cmake)）。

> 💡 `__DTS__` が定義されるため、ヘッダー側で `#ifndef __DTS__` を使って C 専用部分を除外できます。

---

## 3. binding ― `compatible` からプロパティの意味を調べる

`compatible = "vendor,device"` は「このノードはどの binding（スキーマ）に従うか」を示します。binding は YAML で、ファイル名が `compatible` と一致します。

| compatible | binding の場所 |
|-----------|----------------|
| `zmk,kscan-gpio-matrix` | [app/module/dts/bindings/kscan/zmk,kscan-gpio-matrix.yaml](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/module/dts/bindings/kscan/zmk%2Ckscan-gpio-matrix.yaml) |
| `zmk,battery-voltage-divider` | [app/module/dts/bindings/sensor/zmk,battery-voltage-divider.yaml](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/module/dts/bindings/sensor/zmk%2Cbattery-voltage-divider.yaml) |
| `zmk,matrix-transform` | [app/dts/bindings/zmk,matrix-transform.yaml](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/dts/bindings/zmk%2Cmatrix-transform.yaml) |
| `zmk,physical-layout` | [app/dts/bindings/zmk,physical-layout.yaml](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/dts/bindings/zmk%2Cphysical-layout.yaml) |
| `zmk,key-physical-attrs` | [app/dts/bindings/zmk,key-physical-attrs.yaml](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/dts/bindings/zmk%2Ckey-physical-attrs.yaml) |
| `zmk,ext-power-generic` | [app/dts/bindings/zmk,ext-power-generic.yaml](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/dts/bindings/zmk%2Cext-power-generic.yaml) |
| `zmk,keymap` | [app/dts/bindings/zmk,keymap.yaml](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/dts/bindings/zmk%2Ckeymap.yaml) |
| `worldsemi,ws2812-spi` | [zephyr dts/bindings/led_strip/worldsemi,ws2812-spi.yaml](https://github.com/zmkfirmware/zephyr/blob/v3.5.0%2Bzmk-fixes/dts/bindings/led_strip/worldsemi%2Cws2812-spi.yaml) |
| `pwm-leds` | [zephyr dts/bindings/led/pwm-leds.yaml](https://github.com/zmkfirmware/zephyr/blob/v3.5.0%2Bzmk-fixes/dts/bindings/led/pwm-leds.yaml) |
| `fixed-partitions` | [zephyr dts/bindings/mtd/fixed-partitions.yaml](https://github.com/zmkfirmware/zephyr/blob/v3.5.0%2Bzmk-fixes/dts/bindings/mtd/fixed-partitions.yaml) |
| `nordic,nrf-spim` | [zephyr dts/bindings/spi/nordic,nrf-spim.yaml](https://github.com/zmkfirmware/zephyr/blob/v3.5.0%2Bzmk-fixes/dts/bindings/spi/nordic%2Cnrf-spim.yaml) |

例として `zmk,kscan-gpio-matrix.yaml` に定義されているプロパティ（このフォークのソースより）:

| プロパティ | 型 | デフォルト | Adv360 での値 |
|-----------|----|-----------|---------------|
| `row-gpios` | phandle-array | 必須 | 5 本 |
| `col-gpios` | phandle-array | 必須 | 10 本 |
| `debounce-press-ms` | int | 5 | 未指定 |
| `debounce-release-ms` | int | 5 | 未指定 |
| `debounce-scan-period-ms` | int | 1 | 未指定 |
| `poll-period-ms` | int | 10 | 未指定 |
| `diode-direction` | string（enum） | `row2col` | `"col2row"` |

> ⚠️ 注意: このフォークでは Kconfig `ZMK_KSCAN_DEBOUNCE_PRESS_MS` / `..._RELEASE_MS` のデフォルトが upstream の `-1` から `15` に変更されています（`app/module/drivers/kscan/Kconfig`）。Kconfig の値が 0 以上なら DT の値より優先されるため、Adv360 の実効デバウンスは 15ms です（Kinesis パッチ由来。詳細は [Step 07](step07_zephyr_kconfig.md)）。

binding に存在しないプロパティを書くと、通常はビルド時にエラーまたは警告になります。プロパティ名を間違えたときは、まず binding を開くのが最短ルートです。

---

## 4. `chosen` ノード ― ソフトウェアに「どれを使うか」を教える

同じ種類のデバイスが複数あり得る場合、ソフトウェアは「どれを使うか」を `chosen` で教えてもらいます。

```dts
chosen {
    zephyr,code-partition = &code_partition;
    zmk,kscan = &kscan0;
    zmk,underglow = &led_strip;
};
```

| chosen プロパティ | 指す先 | 使用しているソース |
|-------------------|--------|-------------------|
| `zephyr,code-partition` | `&code_partition` | Zephyr のリンカー設定（`CONFIG_USE_DT_CODE_PARTITION=y` のとき、アプリをこのパーティションに配置） |
| `zephyr,sram` | `&sram0` | Zephyr のリンカー（RAM 配置） |
| `zephyr,flash` | `&flash0` | Zephyr のリンカー（Flash 配置） |
| `zmk,kscan` | `&kscan0` | [`include/zmk/matrix.h:11`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/include/zmk/matrix.h#L11) `ZMK_MATRIX_NODE_ID DT_CHOSEN(zmk_kscan)` |
| `zmk,backlight` | `&backlight` | [`src/backlight.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/backlight.c#L31-L39) `BUILD_ASSERT(DT_HAS_CHOSEN(zmk_backlight), ...)` |
| `zmk,battery` | `&vbatt` | [`src/battery.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/battery.c#L29-L30) |
| `zmk,physical-layout` | `&physical_layout0` | [`src/physical_layouts.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/physical_layouts.c) |
| `zmk,underglow` | `&led_strip` | [`src/rgb_underglow.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/rgb_underglow.c#L42-L48) |
| `zmk,studio-rpc-uart` | スニペットが追加 | [`src/studio/uart_rpc_transport.c:19`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/studio/uart_rpc_transport.c#L19)（Step 08 参照） |

プロパティ名の `,` と `-` は、C マクロでは `_` に変換されます（`zmk,kscan` → `zmk_kscan`）。

---

## 5. `status` と pinctrl

### 5.1 `status = "okay"`

SoC の `.dtsi` は、すべてのペリフェラルを定義したうえで `status = "disabled"` にしています。ボード側で使うものだけ `okay` にします。

```text
nrf52840.dtsi（Zephyr）               adv360.dtsi（このリポジトリ）
--------------------------------      -------------------------------
gpiote@40006000  status=disabled  →   &gpiote { status = "okay"; }
adc@40007000     status=disabled  →   &adc    { status = "okay"; }
pwm@4001c000     status=disabled  →   &pwm0   { status = "okay"; ... }
usbd@40027000    status=disabled  →   zephyr_udc0: &usbd { status = "okay"; }
spi@4002f000     status=disabled  →   &spi3   { status = "okay"; ... }
gpio@50000000    status=disabled  →   &gpio0  { status = "okay"; }
gpio@50000300    status=disabled  →   &gpio1  { status = "okay"; }
```

`okay` でないノードのドライバーは **インスタンス化されません**（後述の `DT_INST_FOREACH_STATUS_OKAY` の対象外）。キーマップの `extra1` などにある `status = "reserved";` も同じ仕組みを利用しています。ZMK の `keymap.c` は、`CONFIG_ZMK_STUDIO` が無効なら `DT_INST_FOREACH_CHILD_STATUS_OKAY_SEP` で **okay のレイヤーだけ** を取り込み、有効なら `DT_INST_FOREACH_CHILD_SEP` で **reserved を含む全レイヤー** を取り込みます。つまり reserved レイヤーは、ZMK Studio から後で使えるようにするための「空き枠」です（[keymap.c 75〜79 行目](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/keymap.c#L75-L79)）。

### 5.2 pinctrl（ピン多重化）

nRF52840 はほぼすべてのペリフェラル信号を任意のピンに割り当てられます。その割り当てを記述するのが pinctrl です。

```dts
&pinctrl {
    spi3_default: spi3_default {
        group1 {
            psels = <NRF_PSEL(SPIM_MOSI, 0, 20)>;
        };
    };
};
```

`NRF_PSEL(fun, port, pin)` は Zephyr の `dt-bindings/pinctrl/nrf-pinctrl.h` で定義されたマクロで、

```text
NRF_PSEL(fun, port, pin) = ((port*32 + pin) & 0x7F) | ((NRF_FUN_<fun> & 0xFFFF) << 16)
```

と 32bit 値にパックされます。計算例:

| 記述 | NRF_FUN 値 | ピン番号 | 結果 |
|------|-----------|---------|------|
| `NRF_PSEL(SPIM_MOSI, 0, 20)` | 5 | 20 (0x14) | `0x00050014` |
| `NRF_PSEL(PWM_OUT0, 0, 17)` | 22 (0x16) | 17 (0x11) | `0x00160011` |

デバイス側は `pinctrl-0`（default 状態）と `pinctrl-1`（sleep 状態）を、`pinctrl-names` の順序で対応付けます。

---

## 6. コードリーディング: ボード DT を 1 行ずつ読む

ボード定義は次の 5 ファイルです。

```text
config/boards/arm/adv360/
├── adv360_left.dts      ← 左手ボードのエントリポイント（BOARD=adv360_left）
├── adv360_right.dts     ← 右手ボードのエントリポイント（BOARD=adv360_right）
├── adv360.dtsi          ← 左右共通
├── adv360_pinctrl.dtsi  ← ピン割り当て
└── adv360-layouts.dtsi  ← 物理レイアウト（ZMK Studio 用）
```

Zephyr は `BOARD_DIR/${BOARD}.dts` を DT のソースとして使います（`dts.cmake` の `DTS_SOURCE`）。

### 6.1 `adv360.dtsi`（[ソース](../../config/boards/arm/adv360/adv360.dtsi)）

#### 1〜15 行目: ヘッダーと include

```dts
/dts-v1/;
#include <nordic/nrf52840_qiaa.dtsi>

#include <dt-bindings/led/led.h>
#include <dt-bindings/zmk/matrix_transform.h>

#include "adv360-layouts.dtsi"
#include "adv360_pinctrl.dtsi"
```

| 行 | 内容 | 説明 |
|----|------|------|
| 8 | `/dts-v1/;` | DT ソース形式 v1 の宣言。必ず先頭に 1 回 |
| 9 | `nrf52840_qiaa.dtsi` | Zephyr の SoC 定義。内部で `nrf52840.dtsi`（全ペリフェラル）を include し、Flash 1024KB・SRAM 256KB を設定 |
| 11 | `led.h` | `LED_COLOR_ID_GREEN` などの定数 |
| 12 | `matrix_transform.h` | `RC(row,col)` マクロ。`((row) << 8) + (col)` |
| 14 | `adv360-layouts.dtsi` | `physical_layout0` を定義（後述） |
| 15 | `adv360_pinctrl.dtsi` | `spi3_default` などを定義 |

`#include "..."` の 2 つは同じディレクトリから読まれます。

#### 17〜19 行目: 物理レイアウトに変換表を紐付け

```dts
&physical_layout0 {
    transform = <&matrix_transform0>;
};
```

`physical_layout0` は 14 行目で include 済みのため `&` で参照できます。一方 `matrix_transform0` はこの後（36 行目）で定義されますが、DT コンパイラはファイル全体を読み終えてから phandle を解決するため、**前方参照は問題ありません**。

#### 21〜34 行目: ルートノードと chosen

```dts
/ {
    model = "Adv360";
    compatible = "kinesis,adv360";

    chosen {
        zephyr,code-partition = &code_partition;
        zephyr,sram = &sram0;
        zephyr,flash = &flash0;
        zmk,kscan = &kscan0;
        zmk,backlight = &backlight;
        zmk,battery = &vbatt;
        zmk,physical-layout = &physical_layout0;
        zmk,underglow = &led_strip;
    };
```

- `model` / `compatible`: ボード全体の識別情報。upstream ZMK の `adv360pro` ボードでは `"Adv360 Pro"` / `"kinesis,adv360pro"` です。このリポジトリは Kinesis の旧来のボード名 `adv360` を使用しています。
- `zmk,kscan = &kscan0;`: `kscan0` はこのファイルではなく `adv360_left.dts` / `adv360_right.dts` で定義されています。`.dtsi` 単体では解決できず、`.dts` から include されて初めて成立する点に注意してください。

#### 36〜50 行目: マトリクス変換

```dts
matrix_transform0: keymap_transform_0 {
    compatible = "zmk,matrix-transform";
    columns = <20>;
    rows = <5>;
    map = <
        RC(4,0) RC(4,1) ... RC(4,19)
        ...
    >;
};
```

- `columns = <20>` / `rows = <5>`: 左右合わせた論理マトリクスは 5 行 × 20 列。
- `map`: キーマップの `bindings` の **n 番目のキー** が、マトリクスの **どの (row, col)** に対応するかを列挙します。合計 76 要素（行ごとに 14 / 14 / 18 / 14 / 16 個）で、キーマップの各レイヤーも 76 個のバインディングを持つ必要があります。
- `map` の 1 行目（キーマップの最上段＝数字キーの行に対応）が `RC(4,…)` で始まることから、物理的な最上段は kscan の row 4 として読まれていることが分かります（`row-gpios` の 5 番目のピン。配線の詳細は [Step 03](step03_hardware_adv360_board.md)）。

#### 51〜54 行目: 外部電源制御

```dts
EXT_POWER {
    compatible = "zmk,ext-power-generic";
    control-gpios = <&gpio0 13 GPIO_ACTIVE_HIGH>;
};
```

P0.13 を High にすると LED などへの外部電源が ON になります。upstream の同じファイルには「ユーザー設定を保持するためノード名は元の `EXT_POWER` に合わせる必要がある」というコメントがあります（ZMK は設定保存キーにデバイス名を使うため）。ラベルが無いのは、ZMK の ext_power ドライバーが compatible で探すからです。

#### 56〜61 行目: バッテリー電圧測定

```dts
vbatt: vbatt {
    compatible = "zmk,battery-voltage-divider";
    io-channels = <&adc 2>;
    output-ohms = <100000>;
    full-ohms = <(100000 + 100000)>;
};
```

- `io-channels = <&adc 2>`: SAADC のチャンネル 2。ZMK の `battery_voltage_divider.c` は `SAADC_CH_PSELP_PSELP_AnalogInput0 + channel` で入力を選ぶため、**AIN2** を測ります。
- 分圧比: 測定値 × `full-ohms / output-ohms` = 測定値 × 2 が電池電圧（mV）。抵抗値 100kΩ+100kΩ は DT の記述であり、実基板の部品値は **要実機確認** です。

#### 63〜68 行目: バックライト（PWM LED）

```dts
backlight: pwmleds {
    compatible = "pwm-leds";
    pwm_led_0 {
        pwms = <&pwm0 0 10000 PWM_POLARITY_NORMAL>;
    };
};
```

`&pwm0` のチャンネル 0、周期 10000ns（= 100kHz）。チャンネル 0 が出力されるピンは pinctrl で P0.17 に割り当てられています。

#### 72〜97 行目: ペリフェラルを有効化

`&pwm0`、`&adc`、`&gpiote`、`&gpio0`、`&gpio1` を `okay` にしています。`&pwm0` には pinctrl の default / sleep 状態も指定しています。

```dts
zephyr_udc0: &usbd {
    status = "okay";
};
```

この書き方は **既存ノードに新しいラベル `zephyr_udc0` を追加** しています。Zephyr の USB サンプルや ZMK Studio のスニペット（`studio-rpc-usb-uart.overlay`）は `&zephyr_udc0` に CDC-ACM UART を子ノードとして追加するため、このラベルが必要です（[Step 08](step08_west_build_system.md)）。

#### 100〜134 行目: Flash パーティション

| ラベル | 開始 | サイズ | 用途 |
|-------|------|-------|------|
| `sd_partition` | 0x00000 | 0x26000 (152KB) | SoftDevice 領域（Adafruit nRF52 ブートローダーの配置慣例に合わせた予約） |
| `code_partition` | 0x26000 | 0xC6000 (792KB) | ZMK アプリ本体（`chosen` の `zephyr,code-partition`） |
| `storage_partition` | 0xEC000 | 0x8000 (32KB) | 設定保存（NVS）。Zephyr の `settings_nvs` は `zephyr,settings-partition` が無ければ `storage_partition` ラベルを使う |
| `boot_partition` | 0xF4000 | 0xC000 (48KB) | UF2 ブートローダー |

合計 0x26000 + 0xC6000 + 0x8000 + 0xC000 = 0x100000 = 1MB で、nRF52840 の Flash 全体です。ZMK は SoftDevice を使わず Zephyr 独自の BLE コントローラーを使いますが、ブートローダーがこのレイアウトを前提にしているため 0x26000 から配置します（ブートローダー内部の詳細は **未公開**、[Step 19](step19_bootloader_flashing.md) 参照）。

#### 136〜159 行目: RGB LED（WS2812 を SPI で駆動）

```dts
&spi3 {
    compatible = "nordic,nrf-spim";
    status = "okay";
    pinctrl-0 = <&spi3_default>;
    pinctrl-1 = <&spi3_sleep>;
    pinctrl-names = "default", "sleep";

    led_strip: ws2812@0 {
        compatible = "worldsemi,ws2812-spi";
        reg = <0>;
        spi-max-frequency = <4000000>;
        chain-length = <3>; /* number of LEDs */
        spi-one-frame = <0x70>;
        spi-zero-frame = <0x40>;
        color-mapping = <LED_COLOR_ID_GREEN LED_COLOR_ID_RED LED_COLOR_ID_BLUE>;
    };
};
```

- WS2812 は独自のシリアルプロトコルです。SPI を 4MHz で動かし、1 ビットを SPI の 8 ビット（1 バイト）で表現します。`0x70`（`01110000`）が "1"、`0x40`（`01000000`）が "0" の波形になります。
- `chain-length = <3>`: 各半分の LED は 3 個（レイヤー / 状態インジケーター）。
- `color-mapping`: WS2812 は GRB 順で受け取るため、G→R→B の順に並べます。
- `reg = <0>`: SPI のチップセレクト 0 番。WS2812 は CS を使いませんが、SPI 子ノードとして必須です。

### 6.2 `adv360_pinctrl.dtsi`（[ソース](../../config/boards/arm/adv360/adv360_pinctrl.dtsi)）

| 行 | ラベル | 内容 |
|----|-------|------|
| 7〜11 | `spi3_default` | SPIM の MOSI を P0.20 に割り当て（WS2812 のデータ線） |
| 13〜18 | `spi3_sleep` | 同じピン + `low-power-enable`（スリープ時は入力・切断状態に） |
| 19〜23 | `pwm0_default` | PWM の OUT0 を P0.17 に割り当て（バックライト） |
| 24〜29 | `pwm0_sleep` | 同じピン + `low-power-enable` |

SCK や MISO を割り当てていないのは、WS2812 の駆動には MOSI だけで十分だからです。

### 6.3 `adv360-layouts.dtsi`（[ソース](../../config/boards/arm/adv360/adv360-layouts.dtsi)）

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
            ;
    };
};
```

- 1 行目の `physical_layouts.dtsi`（ZMK の `app/dts/`）で `key_physical_attrs`（`compatible = "zmk,key-physical-attrs"`, `#key-cells = <7>`）が定義されます。
- 各キーは 7 セル: 幅 `w`、高さ `h`、位置 `x` / `y`、回転 `rot`、回転中心 `rx` / `ry`。単位は 1 キー = 100（`rot` は 1/100 度）。
- 9〜84 行目の 76 エントリは `map` の 76 要素と同じ順序です。親指キーは `rot = 1500`（15°）や `-1500` で傾けられ、`h = 200` の縦長キーもあります。
- この情報は **ZMK Studio の画面にキー配列を描くため** に使われます。`physical_layouts.c` は ZMK Studio が有効な場合に `keys` を持つ物理レイアウトを要求します（`BUILD_ASSERT`）。

### 6.4 `adv360_left.dts`（[ソース](../../config/boards/arm/adv360/adv360_left.dts)）

```dts
#include "adv360.dtsi"

/{
    kscan0: kscan {
        compatible = "zmk,kscan-gpio-matrix";
        wakeup-source;
        diode-direction = "col2row";
        row-gpios
            = <&gpio1 11 (GPIO_ACTIVE_HIGH | GPIO_PULL_DOWN)>
            , ...
            ;
        col-gpios
            = <&gpio0 25 GPIO_ACTIVE_HIGH>
            , ...
            ;
    };
};
```

| 項目 | 値 | 意味 |
|------|----|------|
| `wakeup-source` | （存在のみ） | このデバイスがスリープからの復帰要因になれる |
| `diode-direction` | `"col2row"` | 電流が列→行に流れる。ZMK は **列を出力として駆動し、行を入力として読む** |
| `row-gpios`（入力） | P1.11, P1.15, P0.03, P1.14, P1.12 | `GPIO_PULL_DOWN`（= `1 << 5`）で通常 Low、押下中だけ High |
| `col-gpios`（出力） | P0.25, P0.11, P0.02, P0.28, P0.29, P0.30, P0.31, P1.09, P0.12, P0.07 | `GPIO_ACTIVE_HIGH`（= 0）で High が「アクティブ」 |

### 6.5 `adv360_right.dts`（[ソース](../../config/boards/arm/adv360/adv360_right.dts)）

| 項目 | 値 |
|------|----|
| `row-gpios` | P0.19, P0.05, P0.31, P0.30, P0.29 |
| `col-gpios` | P0.12, P1.09, P0.07, P1.11, P1.10, P1.13, P1.15, P0.03, P0.02, P0.28 |

左とピン番号が重なって見えますが、左右は **別々の nRF52840** なので問題ありません。末尾に左とは異なる記述があります。

```dts
&matrix_transform0 {
        col-offset = <10>;
    };
```

右手側の kscan は列 0〜9 を報告しますが、`col-offset = <10>` によって変換表上の列 10〜19 として扱われます。これにより、左右で **同じ `map`（`adv360.dtsi`）を共有** できます。

```text
           左手 MCU                           右手 MCU
     kscan col 0..9                      kscan col 0..9
            │                                   │ + col-offset 10
            ▼                                   ▼
  matrix col 0 ─────── 9  |  matrix col 10 ─────── 19
  ◀────────── matrix_transform0 (rows=5, columns=20) ──────────▶
```

---

## 7. `.keymap` も Devicetree である

`config/adv360.keymap` は「キーマップ専用の言語」ではなく、**DT オーバーレイ** です。

### 7.1 キーマップファイルの探索

ZMK の `app/keymap-module/modules/modules.cmake` は、`ZMK_CONFIG`（= `config/`）とボードディレクトリから `${BOARD}.keymap`、`${BOARD_DIR_NAME}.keymap` を探します。左手ビルド（`BOARD=adv360_left`）では `config/adv360_left.keymap` が最初に見つかり、`DTC_OVERLAY_FILE` に設定されます（詳細は [Step 08](step08_west_build_system.md)）。

`config/adv360_left.keymap` と `adv360_right.keymap` の中身は、実は 1 行だけです。

```c
#include "adv360.keymap"
```

> ⚠️ 注意: CLAUDE.md は `adv360_left.keymap` / `adv360_right.keymap` を「左側 / 右側キーボード用キーマップ」と説明していますが、実体は共通の `adv360.keymap` を読み込むだけのラッパーです。さらに、スプリット構成の ZMK ではキーマップを評価するのは **セントラル（左手）だけ** です。右手はキー位置をセントラルに送るだけなので、キー割り当てを変えるときに右手を書き換える必要は通常ありません。

### 7.2 合成順序

```mermaid
flowchart TD
    A["nrf52840.dtsi / nrf52840_qiaa.dtsi<br/>(Zephyr SoC)"] --> B["adv360.dtsi"]
    L["adv360-layouts.dtsi<br/>(+ physical_layouts.dtsi)"] --> B
    P["adv360_pinctrl.dtsi"] --> B
    B --> C["adv360_left.dts<br/>(DTS_SOURCE)"]
    C --> D["config/adv360_left.keymap<br/>(DTC_OVERLAY_FILE)"]
    K["config/adv360.keymap<br/>+ behaviors.dtsi<br/>+ macros.dtsi / version.dtsi"] --> D
    D --> E["studio-rpc-usb-uart.overlay<br/>(EXTRA_DTC_OVERLAY_FILE, 左のみ)"]
    E --> F["build/left/zephyr/zephyr.dts.pre<br/>→ zephyr.dts"]
```

Zephyr の `dts.cmake` は `DTS_SOURCE`、ボード拡張、シールド、`DTC_OVERLAY_FILE`、`EXTRA_DTC_OVERLAY_FILE` の順にファイルを並べ、**後ろのファイルが前のファイルを上書き** します。

### 7.3 `adv360.keymap` の DT としての構造

```dts
#include <behaviors.dtsi>          // &kp, &mo, &bt などのビヘイビアノード
#include <dt-bindings/zmk/keys.h> // A, B, INT1 ... の数値定義
...
/ {
    behaviors {
      #include "macros.dtsi"      // ← config/macros.dtsi
      #include "version.dtsi"     // ← config/version.dtsi（ビルド時生成）

      hm: homerow_mods {
          compatible = "zmk,behavior-hold-tap";
          #binding-cells = <2>;
          ...
      };
    };

    keymap {
        compatible = "zmk,keymap";
        default_layer { display-name = "Base"; bindings = < ... >; };
        ...
        extra1 { display-name = "Red"; status = "reserved"; };
    };
};
```

ポイント:

1. `#include <behaviors.dtsi>` は ZMK の `app/dts/behaviors.dtsi` で、`kp: key_press { compatible = "zmk,behavior-key-press"; #binding-cells = <1>; }` のような **ビヘイビアノード** をまとめて定義します。
2. `bindings = < &kp A &mo 1 ... >` は phandle 配列です。`&kp` の後ろに 1 セル、`&mt` の後ろに 2 セル、という数え方は各ビヘイビアの `#binding-cells` で決まります（binding YAML の `zero_param.yaml` / `one_param.yaml` / `two_param.yaml`）。
3. `behaviors { #include "macros.dtsi" }` のように **ノードの内側** で include すると、そのファイルの内容がそのままノードの子として展開されます。`#include "..."` はインクルード元（`config/adv360.keymap`）と同じディレクトリを優先するため、`config/macros.dtsi` が使われます（ボードディレクトリにある `config/boards/arm/adv360/macros.dtsi` ではありません）。
4. ビヘイビアは `/omit-if-no-ref/` で「参照されなければ削除」になっています。左手ビルドで使われるスニペット `studio-rpc-usb-uart` は `-DZMK_BEHAVIORS_KEEP_ALL` を追加し、ZMK Studio から後で割り当てられるよう全ビヘイビアを残します。
5. `homerow_mods` の `label` と `quick_tap_ms` は、このフォークの binding では **非推奨（deprecated）** プロパティです。動作はしますが、新しく書くなら `quick-tap-ms` を使います。

---

## 8. DT から C マクロへ

### 8.1 生成物

| ファイル | 内容 |
|---------|------|
| `build/left/zephyr/zephyr.dts.pre` | cpp で前処理後の DT（マクロ展開済み） |
| `build/left/zephyr/zephyr.dts` | すべてマージされた最終 DT（**人間が確認するならこれ**） |
| `build/left/zephyr/include/generated/devicetree_generated.h` | C マクロ（数千行） |
| `build/left/zephyr/edt.pickle` | Python 用の中間データ |
| `build/left/zephyr/dts.cmake` | CMake から DT を参照するための情報 |
| `build/left/Kconfig/Kconfig.dts` | `DT_HAS_<COMPAT>_ENABLED` などの Kconfig シンボル（`gen_driver_kconfig_dts.py` が生成） |

（`Kconfig.dts` の正確な出力パスはビルドディレクトリ構成に依存します。`build/left` 配下を `Kconfig.dts` で検索してください。）

### 8.2 主要マクロ

Zephyr の [`include/zephyr/devicetree.h`](https://github.com/zmkfirmware/zephyr/blob/v3.5.0%2Bzmk-fixes/include/zephyr/devicetree.h) の定義（簡略化）:

| マクロ | 定義 | 使い方 |
|-------|------|-------|
| `DT_CHOSEN(prop)` | `DT_CAT(DT_CHOSEN_, prop)` | `DT_CHOSEN(zmk_kscan)` → kscan0 のノード ID |
| `DT_HAS_CHOSEN(prop)` | `IS_ENABLED(DT_CHOSEN_##prop##_EXISTS)` | chosen があるか |
| `DT_NODELABEL(label)` | `DT_CAT(DT_N_NODELABEL_, label)` | `DT_NODELABEL(led_strip)` |
| `DT_PROP(node, prop)` | `DT_CAT3(node, _P_, prop)` | `DT_PROP(node, chain_length)` → `3` |
| `DT_INST_FOREACH_STATUS_OKAY(fn)` | `DT_DRV_COMPAT` に一致し `okay` な全インスタンスで `fn(n)` を展開 | ドライバー定義 |

### 8.3 ドライバー側の例: kscan GPIO マトリクス

ZMK の [`app/module/drivers/kscan/kscan_gpio_matrix.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/module/drivers/kscan/kscan_gpio_matrix.c):

```c
#define DT_DRV_COMPAT zmk_kscan_gpio_matrix      // 23 行目
...
#define KSCAN_MATRIX_INIT(n) ... DEVICE_DT_INST_DEFINE(n, ...);
...
DT_INST_FOREACH_STATUS_OKAY(KSCAN_MATRIX_INIT);  // 539 行目
```

```mermaid
sequenceDiagram
    participant DTS as adv360_left.dts
    participant GEN as gen_defines.py
    participant H as devicetree_generated.h
    participant DRV as kscan_gpio_matrix.c
    DTS->>GEN: kscan0 { compatible="zmk,kscan-gpio-matrix"; status=okay(既定) }
    GEN->>H: DT_FOREACH_OKAY_INST_zmk_kscan_gpio_matrix(fn) = fn(0)
    GEN->>H: DT_CHOSEN_zmk_kscan = (kscan0 のノード ID)
    DRV->>H: DT_INST_FOREACH_STATUS_OKAY(KSCAN_MATRIX_INIT)
    H-->>DRV: KSCAN_MATRIX_INIT(0) に展開
    DRV->>DRV: DEVICE_DT_INST_DEFINE(0, ...) → デバイス実体が 1 つ生成
```

`kscan0` には `status` プロパティがありませんが、**`status` が無いノードは `okay` とみなされます**。

生成マクロ名の一例（命名規則に基づく。実際の名前は生成ファイルで確認してください）:

```c
#define DT_CHOSEN_zmk_kscan  DT_N_S_kscan
#define DT_CHOSEN_zmk_kscan_EXISTS 1
#define DT_N_S_kscan_P_diode_direction "col2row"
```

ノード `/kscan` は `DT_N_S_kscan`（`N` = ノード、`S` = スラッシュ）のように、パスを機械的に変換した名前になります。

### 8.4 DT から Kconfig への橋渡し

`Kconfig.dts` には `DT_HAS_ZMK_KSCAN_GPIO_MATRIX_ENABLED` のようなシンボルが生成され、Kconfig 側で `$(dt_compat_enabled,...)` 関数が使えます。例: ZMK の `module/drivers/sensor/battery/Kconfig` では

```kconfig
config ZMK_BATTERY_VOLTAGE_DIVIDER
    default $(dt_compat_enabled,zmk,battery-voltage-divider)
    select ADC
```

のように、**DT に該当ノードがあれば自動で有効化** されます（[Step 07](step07_zephyr_kconfig.md)）。

---

## 9. 図解: Adv360 の DT ノードツリー（左手、主要部分のみ）

```text
/ (model="Adv360", compatible="kinesis,adv360")
├── chosen
│   ├── zephyr,code-partition ──▶ &code_partition
│   ├── zmk,kscan            ──▶ &kscan0
│   ├── zmk,underglow        ──▶ &led_strip
│   ├── zmk,backlight        ──▶ &backlight
│   ├── zmk,battery          ──▶ &vbatt
│   ├── zmk,physical-layout  ──▶ &physical_layout0
│   └── zmk,studio-rpc-uart  ──▶ (スニペット由来, 左のみ)
├── kscan0: kscan                (zmk,kscan-gpio-matrix)
├── matrix_transform0: keymap_transform_0 (zmk,matrix-transform)
├── physical_layout0: physical_layout_0   (zmk,physical-layout)
├── EXT_POWER                    (zmk,ext-power-generic) ─ gpio0 13
├── vbatt                        (zmk,battery-voltage-divider) ─ adc ch2
├── backlight: pwmleds           (pwm-leds) ─ pwm0 ch0
├── behaviors                    (keymap 由来: macro_ver, hm, ...)
├── keymap                       (zmk,keymap: Base/Kp/Fn/Mod/extra1-4)
└── soc
    ├── gpio0 / gpio1 / gpiote / adc / pwm0   status="okay"
    ├── usbd (zephyr_udc0)                     status="okay"
    │   └── (cdc-acm-uart, スニペット由来, 左のみ)
    ├── spi3 (nordic,nrf-spim)                 status="okay"
    │   └── led_strip: ws2812@0 (worldsemi,ws2812-spi)
    ├── pin-controller (pinctrl)
    │   └── spi3_default / spi3_sleep / pwm0_default / pwm0_sleep
    └── flash-controller
        └── flash0
            └── partitions (fixed-partitions)
                ├── sd_partition      @0x0
                ├── code_partition    @0x26000
                ├── storage_partition @0xec000
                └── boot_partition    @0xf4000
```

> 💡 upstream ZMK の `adv360pro` ボードには `pre_dt_board.cmake` があり、`-Wno-unique_unit_address_if_enabled` を DTC に渡して nRF52840 の重複ユニットアドレス警告を抑制しています。このリポジトリのボードディレクトリにはこのファイルが無いため、ビルドログに DTC の警告が出ることがありますが、通常は無害です（警告の有無は **要確認**）。

---

## 10. ハンズオン

### 10.1 最終 DT を読む

1. [Step 09](step09_build_env_docker_ci.md) の方法で一度ビルドします。`make` を使う場合、ビルドディレクトリはコンテナ内に作られ `--rm` で消えるため、次のように `bin/build.sh` を一時的に変更するか、コンテナに入って手動でビルドします。

   ```bash
   docker run --rm -it -v "$PWD/config:/app/config:ro" zmk bash
   # コンテナ内
   west build -s zmk/app -d build/left -b adv360_left -- -DZMK_CONFIG=/app/config
   less build/left/zephyr/zephyr.dts
   ```

2. `zephyr.dts` 内で次を検索し、値を確認してください。
   - `chosen {` の中身
   - `kscan {` の `row-gpios`（phandle が `<&gpio1 0xb 0x21>` のように数値化されている）
   - `keymap {` の `bindings`（`&kp` の後ろの数値は HID 使用コード）

   `0x21` は `GPIO_ACTIVE_HIGH (0) | GPIO_PULL_DOWN (0x20)` です。

### 10.2 生成マクロを探す

```bash
grep -n "DT_CHOSEN_zmk_" build/left/zephyr/include/generated/devicetree_generated.h
grep -n "chain_length" build/left/zephyr/include/generated/devicetree_generated.h | head
```

### 10.3 右手の `col-offset` を確認

```bash
west build -s zmk/app -d build/right -b adv360_right -- -DZMK_CONFIG=/app/config
grep -n "col-offset" build/right/zephyr/zephyr.dts
```

左手の `zephyr.dts` には `col-offset` が無いことも確認してください。

### 10.4 （発展）LED の個数を変えてみる思考実験

`chain-length = <3>;` を `<4>;` にするとビルドは通りますが、実機に 4 個目の LED は存在しません。DT は「ハードウェアの事実」を書く場所であり、**実物と違う値を書いても誰も止めてくれない** ことを確認してください（書き込みは推奨しません）。

---

## 11. 理解度チェック

**Q1.** `adv360.dtsi` で `zmk,kscan = &kscan0;` と書かれていますが、`kscan0` は同じファイルに定義されていません。なぜビルドが通るのですか？

<details><summary>解答</summary>

`adv360.dtsi` は単体ではコンパイルされず、`adv360_left.dts` / `adv360_right.dts` から `#include` されます。各 `.dts` が `kscan0: kscan { ... }` を定義しているため、最終的な DT では参照が解決されます。また DT コンパイラはファイル全体を読み終えてから phandle を解決するため、定義が参照より後にあっても問題ありません。

</details>

**Q2.** 右手ボードでは `RC(4,13)` のような列 10 以上の位置をどうやって報告していますか？

<details><summary>解答</summary>

右手の kscan は列 0〜9 しか持ちませんが、`adv360_right.dts` の `&matrix_transform0 { col-offset = <10>; };` によって、変換表上では列 10〜19 として扱われます。これにより左右で同じ `map` を共有できます。

</details>

**Q3.** `NRF_PSEL(PWM_OUT0, 0, 17)` は何を意味し、どのデバイスで使われていますか？

<details><summary>解答</summary>

PWM の出力 0 を P0.17 に割り当てる pinctrl 指定です。`pwm0_default` / `pwm0_sleep` で使われ、`&pwm0` の `pinctrl-0` / `pinctrl-1` から参照されます。`backlight: pwmleds` の `pwms = <&pwm0 0 ...>` がチャンネル 0 を使うため、バックライトの PWM 信号が P0.17 から出力されます。

</details>

**Q4.** `config/adv360.keymap` に書いた `#include "macros.dtsi"` は、`config/macros.dtsi` と `config/boards/arm/adv360/macros.dtsi` のどちらを読み込みますか？理由も答えてください。

<details><summary>解答</summary>

`config/macros.dtsi` です。C プリプロセッサの `#include "..."` は、まずインクルード元ファイル（`config/adv360.keymap`）と同じディレクトリを探すためです。

</details>

**Q5.** `kscan_gpio_matrix.c` の `DT_INST_FOREACH_STATUS_OKAY(KSCAN_MATRIX_INIT)` は Adv360 の左手ビルドで何回展開されますか？`kscan0` に `status` が書かれていない点も考慮してください。

<details><summary>解答</summary>

1 回（インスタンス 0）です。`compatible = "zmk,kscan-gpio-matrix"` のノードは `kscan0` だけで、`status` プロパティが無いノードは `okay` とみなされるためです。

</details>

---

## 12. 参考資料

- Zephyr Devicetree ガイド: <https://docs.zephyrproject.org/3.5.0/build/dts/index.html>
- Zephyr DT bindings の書き方: <https://docs.zephyrproject.org/3.5.0/build/dts/bindings.html>
- Zephyr DT API（`DT_CHOSEN` など）: <https://docs.zephyrproject.org/3.5.0/build/dts/api/api.html>
- Zephyr nRF pinctrl: <https://docs.zephyrproject.org/3.5.0/hardware/pinctrl/index.html>
- ZMK ドキュメント（キーマップ・物理レイアウト）: <https://zmk.dev/docs/keymaps> / <https://zmk.dev/docs/development/hardware-integration/physical-layouts>
- ZMK フォーク: <https://github.com/refil/zmk/tree/adv360-z3.5-2/app/dts>
- Zephyr `nrf52840.dtsi`: <https://github.com/zmkfirmware/zephyr/blob/v3.5.0%2Bzmk-fixes/dts/arm/nordic/nrf52840.dtsi>
- Zephyr `dts.cmake`: <https://github.com/zmkfirmware/zephyr/blob/v3.5.0%2Bzmk-fixes/cmake/modules/dts.cmake>
- このリポジトリのボード定義: [config/boards/arm/adv360/](../../config/boards/arm/adv360/)
- キーマップ: [config/adv360.keymap](../../config/adv360.keymap)

---

## 次のステップ

DT で「ハードウェアに何があるか」を記述できました。次は「そのうちどの機能をソフトウェアとして組み込むか」を決める **Kconfig** を学びます。

👉 [Step 07: Zephyr Kconfig ― defconfig を 1 行ずつ読む](step07_zephyr_kconfig.md)
