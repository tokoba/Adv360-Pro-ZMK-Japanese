# Step 03: Adv360 基板・ピン配置完全解析

> 前提: [Step 02](./step02_hardware_nrf52840.md) / 所要時間目安: 4〜5 時間 / 難易度: ★★★☆☆

## 学習目標

- 左右それぞれの **全 GPIO 割当て**（行 5 本・列 10 本・WS2812・PWM・EXT_POWER・SAADC・USB）を、ソースを根拠に表で示せる
- **col2row** のダイオード方向を電気回路として説明し、ZMK のスキャン手順・待機中の割込み方式との対応を説明できる
- **matrix transform**（20 列 × 5 行、右手 `col-offset = <10>`）により (行, 列) がキー位置 0〜75 に変換される仕組みを、具体的なキーで計算できる
- WS2812（SPI3 MOSI P0.20、3 灯）、バックライト（PWM0 P0.17）、LED 電源（P0.13）、バッテリ測定（AIN2 = P0.04、100 kΩ/100 kΩ）の回路上の意味を説明できる
- 回路図が **未公開** であるために断定できない事項を区別して扱える

---

## 1. 情報源と限界

Adv360 Pro の回路図・基板図は Kinesis から公開されていません。本ステップの根拠は次のソフトウェア記述だけです。

| 情報源 | 分かること |
|---|---|
| [`config/boards/arm/adv360/adv360_left.dts`](../../config/boards/arm/adv360/adv360_left.dts) | 左手の行・列 GPIO、ダイオード方向 |
| [`config/boards/arm/adv360/adv360_right.dts`](../../config/boards/arm/adv360/adv360_right.dts) | 右手の行・列 GPIO、`col-offset` |
| [`config/boards/arm/adv360/adv360.dtsi`](../../config/boards/arm/adv360/adv360.dtsi) | 左右共通：transform、EXT_POWER、vbatt、PWM、SPI3/WS2812、パーティション |
| [`config/boards/arm/adv360/adv360_pinctrl.dtsi`](../../config/boards/arm/adv360/adv360_pinctrl.dtsi) | SPI3 MOSI と PWM0 出力のピン |
| [`config/boards/arm/adv360/adv360-layouts.dtsi`](../../config/boards/arm/adv360/adv360-layouts.dtsi) | 物理的なキー位置・サイズ・回転 |
| [`assets/key-positions.md`](../../assets/key-positions.md) | キー位置番号の早見表 |
| nRF52840 Product Specification | ピンの特別機能（AIN、XL1/XL2、NFC など） |

**ファームウェアが触るピンは確実に分かるが、その先の部品（抵抗値の一部、トランジスタ、充電 IC、LED の型番と物理位置）は推定にとどまる** という前提で読んでください。

---

## 2. キーマトリクス

### 2.1 左手（`adv360_left.dts`）

```c
kscan0: kscan {
    compatible = "zmk,kscan-gpio-matrix";
    wakeup-source;
    diode-direction = "col2row";
    row-gpios
        = <&gpio1 11 (GPIO_ACTIVE_HIGH | GPIO_PULL_DOWN)>
        , <&gpio1 15 (GPIO_ACTIVE_HIGH | GPIO_PULL_DOWN)>
        , <&gpio0 3 (GPIO_ACTIVE_HIGH | GPIO_PULL_DOWN)>
        , <&gpio1 14 (GPIO_ACTIVE_HIGH | GPIO_PULL_DOWN)>
        , <&gpio1 12 (GPIO_ACTIVE_HIGH | GPIO_PULL_DOWN)>
        ;
    col-gpios
        = <&gpio0 25 GPIO_ACTIVE_HIGH>
        , <&gpio0 11 GPIO_ACTIVE_HIGH>
        , <&gpio0 2 GPIO_ACTIVE_HIGH>
        , <&gpio0 28 GPIO_ACTIVE_HIGH>
        , <&gpio0 29 GPIO_ACTIVE_HIGH>
        , <&gpio0 30 GPIO_ACTIVE_HIGH>
        , <&gpio0 31 GPIO_ACTIVE_HIGH>
        , <&gpio1 9 GPIO_ACTIVE_HIGH>
        , <&gpio0 12 GPIO_ACTIVE_HIGH>
        , <&gpio0 7 GPIO_ACTIVE_HIGH>
        ;
};
```

### 2.2 右手（`adv360_right.dts`）

```c
kscan0: kscan {
    compatible = "zmk,kscan-gpio-matrix";
    wakeup-source;
    diode-direction = "col2row";
    row-gpios
        = <&gpio0 19 (GPIO_ACTIVE_HIGH | GPIO_PULL_DOWN)>
        , <&gpio0 5 (GPIO_ACTIVE_HIGH | GPIO_PULL_DOWN)>
        , <&gpio0 31 (GPIO_ACTIVE_HIGH | GPIO_PULL_DOWN)>
        , <&gpio0 30 (GPIO_ACTIVE_HIGH | GPIO_PULL_DOWN)>
        , <&gpio0 29 (GPIO_ACTIVE_HIGH | GPIO_PULL_DOWN)>
        ;
    col-gpios
        = <&gpio0  12 GPIO_ACTIVE_HIGH>
        , <&gpio1  9 GPIO_ACTIVE_HIGH>
        , <&gpio0  7 GPIO_ACTIVE_HIGH>
        , <&gpio1  11 GPIO_ACTIVE_HIGH>
        , <&gpio1  10 GPIO_ACTIVE_HIGH>
        , <&gpio1  13 GPIO_ACTIVE_HIGH>
        , <&gpio1  15 GPIO_ACTIVE_HIGH>
        , <&gpio0 3 GPIO_ACTIVE_HIGH>
        , <&gpio0 2 GPIO_ACTIVE_HIGH>
        , <&gpio0 28 GPIO_ACTIVE_HIGH>
        ;
};

&matrix_transform0 {
        col-offset = <10>;
    };
```

### 2.3 行・列ピン対応表

`row-gpios` の **並び順がそのまま行番号**、`col-gpios` の並び順が（右手は offset 前の）列番号です。

**行（入力、プルダウン、アクティブ High）**

| 行 | 左手ピン | 右手ピン | 物理的な段（transform から） |
|---|---|---|---|
| row 0 | P1.11 | P0.19 | 最下段（矢印キー段）＋親指下段 |
| row 1 | P1.15 | P0.05 | 下から 2 段目（Shift 段）＋親指中段 |
| row 2 | P0.03 | P0.31 | ホーム段（A/S/D/F 段）＋親指上段 |
| row 3 | P1.14 | P0.30 | 上から 2 段目（Q/W/E 段） |
| row 4 | P1.12 | P0.29 | 最上段（数字段） |

> 行 0 が **最下段**、行 4 が **最上段** です。transform の `map` が `RC(4,…)` から書き始めているのはこのためです。

**列（出力、アクティブ High）**

| ローカル列 | 左手ピン | transform 列（左） | 右手ピン | transform 列（右 = ローカル + 10） |
|---|---|---|---|---|
| col 0 | P0.25 | 0 | P0.12 | 10 |
| col 1 | P0.11 | 1 | P1.09 | 11 |
| col 2 | P0.02 | 2 | P0.07 | 12 |
| col 3 | P0.28 | 3 | P1.11 | 13 |
| col 4 | P0.29 | 4 | P1.10 | 14 |
| col 5 | P0.30 | 5 | P1.13 | 15 |
| col 6 | P0.31 | 6 | P1.15 | 16 |
| col 7 | P1.09 | 7 | P0.03 | 17 |
| col 8 | P0.12 | 8 | P0.02 | 18 |
| col 9 | P0.07 | 9 | P0.28 | 19 |

### 2.4 左右で同じピンが「違う役割」になっている

左右を比べると、同じ GPIO 番号が片方では行、もう片方では列になっています。

| ピン | 左手 | 右手 |
|---|---|---|
| P0.02 | col 2 | col 8 |
| P0.03 | **row 2** | col 7 |
| P0.07 | col 9 | col 2 |
| P0.12 | col 8 | col 0 |
| P0.28 | col 3 | col 9 |
| P0.29 / P0.30 / P0.31 | col 4 / 5 / 6 | **row 4 / 3 / 2** |
| P1.09 | col 7 | col 1 |
| P1.11 | **row 0** | col 3 |
| P1.15 | **row 1** | col 6 |

> **推定**: 左右のキーウェル基板が鏡像配置で、メイン基板（MCU 側）の同じコネクタピンに異なる信号が載っている、あるいは左右で別設計の基板である、などが考えられますが、回路図がないため **確認できません**。ソフトウェア上は「左右で別の dts を使う」ことで吸収されています。

### 2.5 マトリクスに使われていないピン

両手ともマトリクスに使っていない P0 ピンのうち、意味が推定できるもの:

| ピン | 根拠 | 推定用途 |
|---|---|---|
| P0.00 / P0.01 | nRF52840 の XL1/XL2 | 32.768 kHz 水晶（`K32SRC_XTAL`） |
| P0.04 | AIN2、`io-channels = <&adc 2>` | バッテリ分圧 |
| P0.13 | `EXT_POWER` の `control-gpios` | LED 電源スイッチ |
| P0.17 | `PWM_OUT0` | バックライト |
| P0.20 | `SPIM_MOSI` | WS2812 データ |
| P0.09 / P0.10 | NFC1/NFC2 | 不使用（推定） |
| P0.18 | nRESET 候補 | 不明（物理リセットボタンの接続先は **未公開**） |

---

## 3. ダイオード方向 col2row の電気的意味

### 3.1 回路

`diode-direction = "col2row"` は「**電流が列（col）から行（row）へ流れる向きにダイオードが入っている**」ことを意味します。ダイオードのアノードが列側、カソードが行側です。

```text
             列 j（出力）                     列 j+1（出力）
               │                                │
   P0.xx ──────┤                                ├──────
               │                                │
             [SW i,j]                         [SW i,j+1]
               │                                │
              ─┴─ ▲ アノード                    ─┴─
              \ /  ダイオード                   \ /
              ─┬─ ▼ カソード                    ─┬─
               │                                │
 行 i（入力） ─┴────────────────────────────────┴───────●── nRF52840 GPIO
                                                         │
                                                       [内蔵プルダウン]
                                                         │
                                                        GND
```

- 行ピンは `GPIO_PULL_DOWN` で **普段は Low**。
- 列 j だけを High にしたとき、スイッチ (i, j) が押されていれば `列 j → スイッチ → ダイオード → 行 i` と電流が流れ、行 i が **High** になります。
- 行のフラグが `GPIO_ACTIVE_HIGH` なのはこのためです。

### 3.2 なぜダイオードが必要か（ゴースト防止）

ダイオードがないと、3 つのキー (A, B, C) が L 字に押されたとき、列 → A → 行 → B → 別の列 → C → 別の行 という「裏回り」の経路ができ、押していない 4 つ目のキーが押されたように見えます（**ゴースト**）。
ダイオードは逆方向の電流を止めるので、この経路が成立しません。これにより任意の同時押し（NKRO）を正しく検出できます。

> 物理的なダイオードの実装形態（SMD かスイッチ内蔵か等）は回路図非公開のため **未確認** です。`diode-direction` が指定されていることから、ダイオードが存在することは確実です。

### 3.3 ZMK のスキャン手順（col2row の場合）

`zmk/app/module/drivers/kscan/kscan_gpio_matrix.c` は、col2row では **列 = 出力、行 = 入力** として扱います。

```c
static int state_index_io(const struct kscan_matrix_config *config, const int input_idx,
                          const int output_idx) {
    return (config->diode_direction == KSCAN_ROW2COL)
               ? state_index_rc(config, output_idx, input_idx)
               : state_index_rc(config, input_idx, output_idx);   // col2row: 入力=行, 出力=列
}
```

スキャン本体（抜粋、コメントは筆者）:

```c
static int kscan_matrix_read(const struct device *dev) {
    ...
    for (int i = 0; i < config->outputs.len; i++) {          // 列を 1 本ずつ
        const struct kscan_gpio *out_gpio = &config->outputs.gpios[i];
        int err = gpio_pin_set_dt(&out_gpio->spec, 1);        // 列 i を High
        ...
        for (int j = 0; j < data->inputs.len; j++) {          // 行 5 本を読む
            const struct kscan_gpio *in_gpio = &data->inputs.gpios[j];
            const int index = state_index_io(config, in_gpio->index, out_gpio->index);
            const int active = kscan_gpio_pin_get(in_gpio, &state);
            ...
            zmk_debounce_update(&data->matrix_state[index], active, config->debounce_scan_period_ms,
                                &config->debounce_config);
        }
        err = gpio_pin_set_dt(&out_gpio->spec, 0);            // 列 i を Low に戻す
        ...
    }
```

片手あたり 10 列 × 5 行 = 50 交点をスキャンしますが、実際にキーがあるのは 38 交点です（4 章）。

### 3.4 待機中は「全列 High + 行のレベル割込み」

キーが 1 つも押されていないとき、ZMK は CPU でポーリングせず、割込みを待ちます。

```c
static int kscan_matrix_interrupt_enable(const struct device *dev) {
    int err = kscan_matrix_interrupt_configure(dev, GPIO_INT_LEVEL_ACTIVE);  // 行 = High レベルで割込み
    ...
    // While interrupts are enabled, set all outputs active so a pressed key
    // will trigger an interrupt.
    return kscan_matrix_set_all_outputs(dev, 1);                            // 全列 High
}
```

```text
 待機中:  全列 = High ──► どのキーが押されても、どれかの行が High ──► GPIO SENSE ──► 割込み
 割込み後: 割込み無効化・全列 Low ──► 1 列ずつスキャン（1ms 周期）──► 全キー解放で待機に戻る
```

- 行ピンのレベル割込みは nRF52840 の **GPIO SENSE / GPIOTE PORT イベント** で実装されます（Step 02 の 4.3）。
- `wakeup-source;` プロパティは、ZMK のディープスリープ（`CONFIG_ZMK_SLEEP`）を有効にしたとき、この kscan デバイスを System OFF からの **復帰要因として残す** ための印です。本リポジトリの defconfig は `CONFIG_ZMK_SLEEP` を設定していない（ZMK Kconfig 上の既定は無効）ため、ディープスリープとの関係は Step 17 で扱います。

### 3.5 デバウンスとスキャン周期（このビルドの既定値）

`adv360_*.dts` の kscan ノードは debounce 関連プロパティを書いていないので、バインディング `zmk/app/module/dts/bindings/kscan/zmk,kscan-gpio-matrix.yaml` の既定値が使われます。

| プロパティ | 既定値 | 意味 |
|---|---|---|
| `debounce-press-ms` | 5 | 押下確定までの時間 |
| `debounce-release-ms` | 5 | 解放確定までの時間 |
| `debounce-scan-period-ms` | 1 | キーが押されている間のスキャン周期 |
| `poll-period-ms` | 10 | ポーリングモード時の周期（このビルドは割込みモードなので不使用） |

---

## 4. Matrix transform: (行, 列) → キー位置

### 4.1 定義

```c
// adv360.dtsi
matrix_transform0: keymap_transform_0 {
    compatible = "zmk,matrix-transform";
    columns = <20>;
    rows = <5>;
    map = <
RC(4,0) RC(4,1) RC(4,2) RC(4,3) RC(4,4) RC(4,5) RC(4,6)                     RC(4,13) RC(4,14) RC(4,15) RC(4,16) RC(4,17) RC(4,18) RC(4,19)
RC(3,0) RC(3,1) RC(3,2) RC(3,3) RC(3,4) RC(3,5) RC(3,6)                     RC(3,13) RC(3,14) RC(3,15) RC(3,16) RC(3,17) RC(3,18) RC(3,19)
RC(2,0) RC(2,1) RC(2,2) RC(2,3) RC(2,4) RC(2,5) RC(2,6) RC(2,8) RC(2,9) RC(2,10) RC(2,11) RC(2,13) RC(2,14) RC(2,15) RC(2,16) RC(2,17) RC(2,18) RC(2,19)
RC(1,0) RC(1,1) RC(1,2) RC(1,3) RC(1,4) RC(1,5)                 RC(1,9) RC(1,10)                   RC(1,14) RC(1,15) RC(1,16) RC(1,17) RC(1,18) RC(1,19)
RC(0,0) RC(0,1) RC(0,2) RC(0,3) RC(0,4)                 RC(0,7) RC(0,8) RC(0,9) RC(0,10) RC(0,11) RC(0,12)          RC(0,15) RC(0,16) RC(0,17) RC(0,18) RC(0,19)
    >;
};
```

（空白は読みやすく詰めています。原文は桁揃えされています）

- `RC(row, col)` は `zmk/app/include/dt-bindings/zmk/matrix_transform.h` で `#define RC(row, col) (((row) << 8) + (col))` と定義される 16 bit 値。
- **`map` 内の出現順がキー位置番号（0 始まり）** になります。全部で 76 個。
- `columns = <20>` は左右合わせた論理列数。左手 0〜9、右手 10〜19。

### 4.2 右手の `col-offset = <10>`

右手は自分のローカル列 0〜9 しか知りません。`zmk/app/src/matrix_transform.c` は、kscan から来た (row, column) に offset を足してから map を引きます。

```c
int32_t zmk_matrix_transform_row_column_to_position(zmk_matrix_transform_t mt, uint32_t row,
                                                    uint32_t column) {
    column += mt->col_offset;
    row += mt->row_offset;
    ...
```

例: 右手のローカル (row 2, col 9) = ピン P0.31（行）× P0.28（列）
→ column = 9 + 10 = 19 → `RC(2,19)` → map 内の順番 45 → **キー位置 45**（Base レイヤーでは `&kp SINGLE_QUOTE`）。

> 右手は matrix transform を **自分側で** 適用し、キー位置番号を BLE で左手に送ります（Step 15）。そのため左右で同じ transform を共有しつつ、右手だけ offset を持つ構造になっています。

### 4.3 全 76 キーの対応表

Base レイヤー（`config/adv360.keymap` の `default_layer`）の binding と合わせて示します。

**左手（38 キー）**

| 位置 | RC | 行ピン | 列ピン | Base |
|---|---|---|---|---|
| 0–6 | RC(4,0)〜RC(4,6) | P1.12 | P0.25, P0.11, P0.02, P0.28, P0.29, P0.30, P0.31 | `GRAVE` `N1`〜`N5` `&tog 1` |
| 14–20 | RC(3,0)〜RC(3,6) | P1.14 | 同上 | `TAB` `Q` `W` `E` `R` `T` `&none` |
| 28–34 | RC(2,0)〜RC(2,6) | P0.03 | 同上 | `CAPS` `A` `S` `D` `F` `G` `&none` |
| 35 | RC(2,8) | P0.03 | P0.12 | `LCTRL`（親指） |
| 36 | RC(2,9) | P0.03 | P0.07 | `LALT`（親指） |
| 46–51 | RC(1,0)〜RC(1,5) | P1.15 | P0.25〜P0.30 | `LSHFT` `Z` `X` `C` `V` `B` |
| 52 | RC(1,9) | P1.15 | P0.07 | `INT2`（親指） |
| 60–64 | RC(0,0)〜RC(0,4) | P1.11 | P0.25〜P0.29 | `&mo 2` `ESC` `INT3` `LEFT` `RIGHT` |
| 65 | RC(0,7) | P1.11 | P1.09 | `BSPC`（親指） |
| 66 | RC(0,8) | P1.11 | P0.12 | `DEL`（親指） |
| 67 | RC(0,9) | P1.11 | P0.07 | `INT4`（親指） |

**右手（38 キー、RC の列は offset 後）**

| 位置 | RC | 行ピン | 列ピン | Base |
|---|---|---|---|---|
| 7–13 | RC(4,13)〜RC(4,19) | P0.29 | P1.11, P1.10, P1.13, P1.15, P0.03, P0.02, P0.28 | `&mo 3` `N6`〜`N0` `MINUS` |
| 21–27 | RC(3,13)〜RC(3,19) | P0.30 | 同上 | `&none` `Y` `U` `I` `O` `P` `LEFT_BRACKET` |
| 37 | RC(2,10) | P0.31 | P0.12 | `LGUI`（親指） |
| 38 | RC(2,11) | P0.31 | P1.09 | `RCTRL`（親指） |
| 39–45 | RC(2,13)〜RC(2,19) | P0.31 | P1.11〜P0.28 | `&none` `H` `J` `K` `L` `SEMICOLON` `SINGLE_QUOTE` |
| 53 | RC(1,10) | P0.05 | P0.12 | `INT1`（親指） |
| 54–59 | RC(1,14)〜RC(1,19) | P0.05 | P1.10〜P0.28 | `N` `M` `COMMA` `DOT` `FSLH` `RSHFT` |
| 68 | RC(0,10) | P0.19 | P0.12 | `INT5`（親指） |
| 69 | RC(0,11) | P0.19 | P1.09 | `ENTER`（親指） |
| 70 | RC(0,12) | P0.19 | P0.07 | `SPACE`（親指） |
| 71–75 | RC(0,15)〜RC(0,19) | P0.19 | P1.13, P1.15, P0.03, P0.02, P0.28 | `UP` `DOWN` `RIGHT_BRACKET` `NON_US_HASH` `&mo 2` |

この番号は [`assets/key-positions.md`](../../assets/key-positions.md) の `KEYS_L` / `THUMBS_LEFT` / `KEYS_R` / `THUMBS_RIGHT` と一致します。

### 4.4 マトリクス上の「空き交点」

10 × 5 = 50 交点中、使用は 38。左手で使われていない交点は次のとおりです。

```text
左手  col: 0 1 2 3 4 5 6 7 8 9
row 4      ● ● ● ● ● ● ● · · ·
row 3      ● ● ● ● ● ● ● · · ·
row 2      ● ● ● ● ● ● ● · ● ●     ← 8,9 は親指上段（Ctrl/Alt）
row 1      ● ● ● ● ● ● · · · ●     ← 9 は親指中段
row 0      ● ● ● ● ● · · ● ● ●     ← 7,8,9 は親指下段
```

```text
右手  local col: 0 1 2 3 4 5 6 7 8 9   (transform 列 = +10)
row 4            · · · ● ● ● ● ● ● ●
row 3            · · · ● ● ● ● ● ● ●
row 2            ● ● · ● ● ● ● ● ● ●   ← 0,1 は親指上段
row 1            ● · · · ● ● ● ● ● ●   ← 0 は親指中段
row 0            ● ● ● · · ● ● ● ● ●   ← 0,1,2 は親指下段
```

> **注意**: 空き交点にスイッチが物理的に存在しない、とまでは断定できません（配線だけ用意されている可能性もある）。少なくとも **ファームウェアは空き交点のイベントをキー位置に変換しない**（`zmk_matrix_transform_row_column_to_position` が負値を返し、無視される）ことは確かです。

---

## 5. 物理レイアウト（`adv360-layouts.dtsi`）

ZMK Studio がキーボードの絵を描くための情報です。単位は 1/100 キー幅（100 = 1u）、回転は 1/100 度です。

```c
physical_layout0: physical_layout_0 {
    compatible = "zmk,physical-layout";
    display-name = "Default";
    keys  //                     w   h    x    y     rot    rx    ry
        = <&key_physical_attrs 125 100    0   25       0     0     0>   // 位置 0（1.25u 幅）
        ...
        , <&key_physical_attrs 100 100  675  400    1500   525   400>  // 位置 35（親指、+15°）
        ...
        , <&key_physical_attrs 100 200  575  500    1500   525   400>  // 位置 65 BSPC（2u 高）
        , <&key_physical_attrs 100 200  675  500    1500   525   400>  // 位置 66 DEL（2u 高）
        , <&key_physical_attrs 100 100  775  600    1500   525   400>  // 位置 67
        , <&key_physical_attrs 100 100  925  600 (-1500)  1275   400>  // 位置 68（右親指、-15°）
        , <&key_physical_attrs 100 200 1025  500 (-1500)  1275   400>  // 位置 69 ENTER
        , <&key_physical_attrs 100 200 1125  500 (-1500)  1275   400>  // 位置 70 SPACE
        ...
```

- 左親指クラスタは (5.25u, 4u) を中心に **+15°**、右親指は (12.75u, 4u) を中心に **-15°** 回転。
- 親指下段の BSPC / DEL / ENTER / SPACE は **縦 2u** のキー。
- `adv360.dtsi` の `&physical_layout0 { transform = <&matrix_transform0>; };` で、物理レイアウトとマトリクス変換が結び付けられ、`chosen { zmk,physical-layout = &physical_layout0; }` で既定に選ばれます。

```text
 ┌──┬──┬──┬──┬──┬──┬──┐                         ┌──┬──┬──┬──┬──┬──┬──┐
 │ 0│ 1│ 2│ 3│ 4│ 5│ 6│                         │ 7│ 8│ 9│10│11│12│13│
 ├──┼──┼──┼──┼──┼──┼──┤                         ├──┼──┼──┼──┼──┼──┼──┤
 │14│15│16│17│18│19│20│                         │21│22│23│24│25│26│27│
 ├──┼──┼──┼──┼──┼──┼──┤  ┌──┬──┐   ┌──┬──┐     ├──┼──┼──┼──┼──┼──┼──┤
 │28│29│30│31│32│33│34│  │35│36│   │37│38│     │39│40│41│42│43│44│45│
 ├──┼──┼──┼──┼──┼──┼──┘  └──┼──┤   ├──┼──┘     └──┼──┼──┼──┼──┼──┼──┤
 │46│47│48│49│50│51│   ┌──┬──┤52│   │53├──┬──┐     │54│55│56│57│58│59│
 ├──┼──┼──┼──┼──┼──┘   │  │  ├──┤   ├──┤  │  │     └──┼──┼──┼──┼──┼──┤
 │60│61│62│63│64│      │65│66│67│   │68│69│70│        │71│72│73│74│75│
 └──┴──┴──┴──┴──┘      └──┴──┴──┘   └──┴──┴──┘        └──┴──┴──┴──┴──┘
                       （親指クラスタは実際には ±15° 傾いている）
```

---

## 6. LED・電源・アナログ周り

### 6.1 WS2812 ステータス LED（SPI3、P0.20、3 灯）

```c
// adv360_pinctrl.dtsi
spi3_default: spi3_default {
    group1 {
        psels = <NRF_PSEL(SPIM_MOSI, 0, 20)>;
    };
};
spi3_sleep: spi3_sleep {
    group1 {
        psels = <NRF_PSEL(SPIM_MOSI, 0, 20)>;
        low-power-enable;
    };
};
```

```c
// adv360.dtsi
led_strip: ws2812@0 {
    compatible = "worldsemi,ws2812-spi";
    reg = <0>;
    spi-max-frequency = <4000000>;
    chain-length = <3>; /* number of LEDs */
    spi-one-frame = <0x70>;
    spi-zero-frame = <0x40>;
    color-mapping = <LED_COLOR_ID_GREEN
               LED_COLOR_ID_RED
               LED_COLOR_ID_BLUE>;
};
```

**SPI で WS2812 波形を作る仕組み**

WS2812 は 1 本の信号線で、High 時間の長短によって 0 / 1 を表します。SPI を 4 MHz（1 ビット 250 ns）で動かし、WS2812 の 1 ビットを SPI の 1 バイトで表現します。

```text
WS2812 "1" = spi-one-frame  0x70 = 0111 0000
             ┌───────────┐
          ───┘           └───────────────────     High 3×250ns = 750ns / Low 5×250ns = 1250ns
          (先頭ビットは 0 なので最初の 250ns は Low)

WS2812 "0" = spi-zero-frame 0x40 = 0100 0000
             ┌───┐
          ───┘   └───────────────────────────     High 1×250ns = 250ns / Low 6×250ns = 1500ns 以上
```

- 1 LED あたり 24 ビット（G, R, B 各 8 ビット。`color-mapping` の順 = GRB）→ SPI 24 バイト。
- 3 灯で 72 バイトを EasyDMA で一気に送信（`drivers/led_strip/ws2812_spi.c`）。送信後、`reset-delay`（DT 未指定のためバインディング既定値）だけ待ってラッチ。
- `chain-length = <3>` なので **左右それぞれ 3 灯**。Kinesis フォークは、これをレイヤー / BT プロファイル / Caps Lock などのインジケータとして使います（Step 18）。
- SCK / MISO / CS は pinctrl に書かれておらず、MOSI だけを使う「波形発生器」としての利用です。

> **未公開**: 3 灯がキーボード上のどこにどの順で並んでいるか（データの流れる順）は回路図非公開です。Kinesis のマニュアルにはインジケータ LED の意味は書かれていますが、配線順は **要実機確認**（Step 18 のハンズオンで 1 灯ずつ点灯させて確認できます）。

### 6.2 バックライト（PWM0、P0.17）

```c
// adv360_pinctrl.dtsi
pwm0_default: pwm0_default {
    group1 {
        psels = <NRF_PSEL(PWM_OUT0, 0, 17)>;
    };
};
```

```c
// adv360.dtsi
backlight: pwmleds {
    compatible = "pwm-leds";
    pwm_led_0 {
        pwms = <&pwm0 0 10000 PWM_POLARITY_NORMAL>;
    };
};
...
&pwm0 {
    status = "okay";
    pinctrl-0 = <&pwm0_default>;
    pinctrl-1 = <&pwm0_sleep>;
    pinctrl-names = "default", "sleep";
};
```

- PWM0 チャネル 0 → P0.17、周期 10 µs（100 kHz）、正論理（デューティ比が大きいほど ON 時間が長い）。
- `chosen { zmk,backlight = &backlight; }` により ZMK の `backlight.c` がこのデバイスを使用。
- defconfig: `CONFIG_ZMK_BACKLIGHT_BRT_START=20`（起動時輝度 20%）、`CONFIG_ZMK_BACKLIGHT_AUTO_OFF_IDLE=y`。

> **推定**: 白色 LED 群は多数あるため GPIO で直接駆動はできず、P0.17 は MOSFET やトランジスタ、あるいは LED ドライバのゲート / イネーブルに接続されていると考えられます。素子の種類と LED 数は **未公開** です。

### 6.3 LED 電源制御（EXT_POWER、P0.13）

```c
// adv360.dtsi
EXT_POWER {
        compatible = "zmk,ext-power-generic";
        control-gpios = <&gpio0 13 GPIO_ACTIVE_HIGH>;
    };
```

- P0.13 を High にすると外部電源が ON。
- defconfig の `CONFIG_ZMK_RGB_UNDERGLOW_EXT_POWER=y` により、`rgb_underglow.c` は RGB を消すとき `ext_power_disable()`、点けるとき `ext_power_enable()` を呼びます。

```c
// zmk/app/src/rgb_underglow.c
static const struct device *const ext_power = DEVICE_DT_GET(DT_INST(0, zmk_ext_power_generic));
```

- WS2812 は消灯（全 0）していても 1 灯あたり待機電流を消費するため、LED の電源そのものを切ることで電池を節約します。
- ノード名が大文字の `EXT_POWER` なのは、ZMK の `behavior_ext_power.c` が `device_get_binding("EXT_POWER")` で **名前検索** するためです。Zephyr 3.5 ではデバイス名は `DEVICE_DT_NAME(node_id)` = `label` プロパティ、なければノード名（`DT_NODE_FULL_NAME`）になります（Step 05）。

> **未公開**: EXT_POWER が WS2812 だけを切るのか、バックライト系も含むのかは回路図がないため不明です。ソフトウェア上は RGB アンダーグロー側だけが EXT_POWER を操作しています。

### 6.4 バッテリ電圧測定（SAADC AIN2 = P0.04、100 kΩ / 100 kΩ）

```c
// adv360.dtsi
vbatt: vbatt {
    compatible = "zmk,battery-voltage-divider";
    io-channels = <&adc 2>;
    output-ohms = <100000>;
    full-ohms = <(100000 + 100000)>;
};
```

```text
 VBAT（Li-ion 3.0〜4.2V）
   │
  [R1 100kΩ]          full-ohms   = R1 + R2 = 200kΩ
   │                   output-ohms = R2      = 100kΩ
   ├──────────────► P0.04 / AIN2 ──► SAADC（gain 1/6, ref 0.6V → 0〜3.6V）
   │
  [R2 100kΩ]
   │
  GND
```

- 測定電圧 = VBAT × 100k / 200k = **VBAT / 2**。満充電 4.2 V でも AIN2 は 2.1 V で、SAADC のフルスケール 3.6 V に収まる。
- ZMK の換算（`battery_voltage_divider.c`）:

```c
uint16_t millivolts = val * (uint64_t)drv_cfg->full_ohm / drv_cfg->output_ohm;  // AIN の mV × 2
uint8_t percent = lithium_ion_mv_to_pct(millivolts);
```

- `lithium_ion_mv_to_pct()`（`battery_common.c`）は 4200 mV 以上を 100%、3450 mV 以下を 0%、その間を `bat_mv * 2 / 15 - 459` で直線近似します。

> **注意**: `R1`/`R2` の値は DTS の `output-ohms` / `full-ohms` から読み取った **設計値** で、実際の抵抗値・分圧回路の常時接続の有無（`power-gpios` がないので常時接続と推定）は回路図で確認できません。分圧回路は常に VBAT / 200 kΩ ≈ 20 µA を流し続けると推定されます。
>
> また `CONFIG_BT_BAS=n`（左手 defconfig）なので、測定値は BLE の Battery Service としてホストには通知されません（Step 17）。

### 6.5 USB

```c
zephyr_udc0: &usbd {
    status = "okay";
};
```

- nRF52840 の USB D+/D- は専用ピン（GPIO 番号を持たない）で、pinctrl 設定は不要です。
- defconfig: `CONFIG_USB_DEVICE_VID=0x29EA`、`CONFIG_USB_DEVICE_PID=0x0362`、`CONFIG_USB_DEVICE_MANUFACTURER="Kinesis Corporation"`。
- 左右とも USB-C を持ち、どちらも USB HID として動作し得ますが、通常 PC に HID を出すのは central（左手）です（Step 13）。

> **未公開**: USB-C 端子からバッテリへの充電回路（充電 IC の型番、充電電流、充電状態 LED の有無）。ファームウェアは充電状態を読んでいません（そのような GPIO 定義が DTS にない）。

---

## 7. 不明・未公開事項のまとめ

| 事項 | 状態 | 調べ方の候補 |
|---|---|---|
| 搭載モジュール / アンテナ | 未公開（FCC 情報からの推測はあるが要確認） | 分解・FCC ID 検索 |
| SWD（デバッグ）パッドの位置 | 未公開 | 分解・導通確認（Step 20） |
| 物理リセットボタンの接続先 | 未公開（マニュアルに位置記載あり） | 分解 |
| 充電 IC の型番・充電電流 | 未公開 | 分解 |
| 電源モード（Normal / High voltage）、REG0 出力 | 未公開 | UICR.REGOUT0 を読む（SWD 必要） |
| DC/DC 用インダクタ | `BOARD_ENABLE_DCDC=y` から存在を推定 | 分解 |
| 32.768 kHz / 32 MHz 水晶 | `K32SRC_XTAL` と RADIO/USB の要件から存在を推定 | 分解 |
| WS2812 3 灯の物理位置・チェーン順 | 未公開 | 1 灯ずつ点灯（Step 18） |
| バックライト LED の数・駆動素子 | 未公開 | 分解 |
| EXT_POWER が切る範囲 | 未公開 | テスタで P0.13 と LED 電源を測定 |
| マトリクス空き交点の配線 | 未公開 | 分解 |

---

## 8. コードリーディング: kscan ノード 1 行ずつ

```c
kscan0: kscan {                                    // ラベル kscan0（chosen で参照される）
    compatible = "zmk,kscan-gpio-matrix";          // ZMK の GPIO マトリクスドライバを選択
    wakeup-source;                                 // ディープスリープからの復帰要因に指定
    diode-direction = "col2row";                   // 電流は 列→行（列=出力, 行=入力）
    row-gpios
        = <&gpio1 11 (GPIO_ACTIVE_HIGH | GPIO_PULL_DOWN)>   // 行0: P1.11, High で押下, 内蔵プルダウン
        ...
    col-gpios
        = <&gpio0 25 GPIO_ACTIVE_HIGH>             // 列0: P0.25, High で駆動
        ...
};
```

```c
chosen {
    ...
    zmk,kscan = &kscan0;                           // ZMK に「この kscan を使え」と指示
    zmk,physical-layout = &physical_layout0;       // 物理レイアウト（transform 付き）
};
```

---

## 図解: 片手の信号ブロック図

```mermaid
flowchart LR
    subgraph MCU["nRF52840"]
        GPIOo["GPIO 出力 x10<br/>（列）"]
        GPIOi["GPIO 入力 x5<br/>（行, pull-down）"]
        SPI3["SPIM3 MOSI P0.20"]
        PWM0["PWM0 OUT0 P0.17"]
        GP13["GPIO P0.13"]
        AIN2["SAADC AIN2 P0.04"]
        USBD["USBD D+/D-"]
    end
    GPIOo --> MAT["キーマトリクス 38 キー<br/>（col2row ダイオード）"] --> GPIOi
    SPI3 --> WS["WS2812 x3"]
    GP13 --> SW["LED 電源スイッチ（推定）"] --> WS
    PWM0 --> DRV["駆動素子（推定）"] --> BL["白色バックライト"]
    BAT["Li-ion"] --> DIV["100k/100k 分圧"] --> AIN2
    USBC["USB-C"] --> USBD
    USBC --> CHG["充電回路（未公開）"] --> BAT
```

---

## ハンズオン

### ハンズオン 1: 生成された Devicetree で GPIO を確認

```bash
west build -s zmk/app -p -d build/right -b adv360_right -- -DZMK_CONFIG="$(pwd)/config"
grep -n -A30 "kscan {" build/right/zephyr/zephyr.dts
grep -n "col-offset" build/right/zephyr/zephyr.dts
```

**期待結果**: 右手の `row-gpios` が `&gpio0 0x13 ...`（0x13 = 19）から始まり、`col-offset = < 0xa >;` が見える（数値は 16 進表記になる）。

### ハンズオン 2: キー位置を手計算する

次の物理キーのキー位置番号を、行ピン・列ピンから求めてください。

1. 左手 P0.03（行）× P0.07（列）
2. 右手 P0.05（行）× P0.28（列）
3. 右手 P0.19（行）× P0.12（列）

<details><summary>答え</summary>

1. 左 row 2 × col 9 → RC(2,9) → 位置 36（`LALT`）
2. 右 row 1 × local col 9 → RC(1,19) → 位置 59（`RSHFT`）
3. 右 row 0 × local col 0 → RC(0,10) → 位置 68（`INT5`）

</details>

### ハンズオン 3: USB ログでスキャンイベントを見る

`zmk-usb-logging` snippet を付けてビルドし（Step 20 で詳述）、シリアルターミナルで `Sending event at` を観察します。

```bash
west build -s zmk/app -p -d build/left -b adv360_left -S zmk-usb-logging -- -DZMK_CONFIG="$(pwd)/config"
# 書き込み後、/dev/ttyACM0 などを 115200bps で開く
```

**期待結果**: キーを押すと `Sending event at 2,9 state on` を含む行（`kscan_gpio_matrix.c` の `LOG_DBG`。ログレベルが DBG のとき出力）（ローカル row,col）が出る。右手のキーは左手のログには kscan イベントとしては現れず、split 経由の位置イベントとして現れる。

### ハンズオン 4: バッテリ電圧の換算を検算

AIN2 で 1850 mV が得られたとき、バッテリ電圧とパーセントを計算してください。

<details><summary>答え</summary>

VBAT = 1850 × 200000 / 100000 = 3700 mV。% = 3700 × 2 / 15 − 459 = 493.33… − 459 → 整数演算で 3700*2/15 = 493、493 − 459 = **34%**。

</details>

### ハンズオン 5（実機・任意）: EXT_POWER の挙動観察

キーマップの Mod レイヤーなどにある RGB トグル（`&rgb_ug RGB_TOG`）で LED を消灯・点灯し、テスタで P0.13 相当の信号や LED 電源を測れる人は測定してみましょう（分解を伴うため自己責任。保証に影響する可能性があります）。

---

## 理解度チェック

**Q1.** `diode-direction = "col2row"` のとき、ZMK はどちらを出力・どちらを入力として扱いますか？ 行ピンに `GPIO_PULL_DOWN` が付いている理由も答えてください。

<details><summary>解答</summary>

列が出力、行が入力。列を High にして押されたキーのダイオード経由で行が High になるのを読むので、押されていないときに行を確実に Low に保つためプルダウンが必要。

</details>

**Q2.** 右手のローカル (row 3, col 4) はキー位置何番ですか？

<details><summary>解答</summary>

col 4 + offset 10 = 14 → RC(3,14)。map の 2 行目は RC(3,0)〜RC(3,6)（位置 14〜20）、RC(3,13)〜RC(3,19)（位置 21〜27）なので、RC(3,14) は **位置 22**（Base では `Y`）。

</details>

**Q3.** 待機中にキーを押したことを、CPU をポーリングさせずに検出できるのはなぜですか？

<details><summary>解答</summary>

ZMK は待機中に全列を High にし、行ピンにレベル割込み（`GPIO_INT_LEVEL_ACTIVE`）を設定する。どのキーが押されてもいずれかの行が High になり、nRF52840 の GPIO SENSE → GPIOTE PORT イベントで割込みが発生する。その後スキャンモードに移る。

</details>

**Q4.** WS2812 の 1 灯分のデータは SPI で何バイトになり、3 灯では何バイトですか？ その根拠となるプロパティを挙げてください。

<details><summary>解答</summary>

1 灯 = 3 色 × 8 ビット = 24 ビット、WS2812 の 1 ビットを SPI 1 バイト（`spi-one-frame` / `spi-zero-frame` の 8 ビット）で表すので 24 バイト。`chain-length = <3>` なので 72 バイト。

</details>

**Q5.** 次のうち、ソフトウェア記述から **確実に言える** ものはどれですか？ (a) バッテリ分圧比は 1/2 として計算されている (b) 充電 IC は特定の型番である (c) WS2812 は左右各 3 灯として駆動されている (d) SWD パッドは基板裏にある

<details><summary>解答</summary>

(a) と (c)。(a) は `output-ohms`/`full-ohms`、(c) は `chain-length = <3>` から確実。(b)(d) は回路図非公開のため断定できない。

</details>

---

## 参考資料

- ZMK kscan GPIO matrix ドライバ: https://github.com/refil/zmk/blob/adv360-z3.5-2/app/module/drivers/kscan/kscan_gpio_matrix.c
- ZMK kscan バインディング: https://github.com/refil/zmk/blob/adv360-z3.5-2/app/module/dts/bindings/kscan/zmk%2Ckscan-gpio-matrix.yaml
- ZMK matrix transform: https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/matrix_transform.c
- ZMK ドキュメント（キースキャン / matrix transform）: https://zmk.dev/docs/development/hardware-integration/
- Zephyr WS2812 SPI ドライバ: https://github.com/zmkfirmware/zephyr/blob/v3.5.0%2Bzmk-fixes/drivers/led_strip/ws2812_spi.c
- ZMK バッテリドライバ: https://github.com/refil/zmk/blob/adv360-z3.5-2/app/module/drivers/sensor/battery/battery_voltage_divider.c
- キーマトリクスとゴーストの解説（一般）: https://www.dribin.org/dave/keyboard/one_html/
- nRF52840 Pin assignments（Product Specification）: https://docs.nordicsemi.com/bundle/ps_nrf52840/page/pin.html

## 次のステップ

- [Step 04: RTOS 基礎](./step04_rtos_fundamentals.md) — ハードウェアを動かすソフトウェアの土台、RTOS の考え方を学びます。
