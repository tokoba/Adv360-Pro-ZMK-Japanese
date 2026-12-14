# Step 02: nRF52840 SoC ― CPU / メモリマップ / 周辺機能 / クロック / 電源 / 無線

> 前提: [Step 01](./step01_overview.md) / 所要時間目安: 4〜6 時間 / 難易度: ★★★☆☆

## 学習目標

- nRF52840 の CPU コア（Arm Cortex-M4F）、Flash 1 MB / RAM 256 KB、NVIC、MPU の基本を説明できる
- nRF52840 のメモリマップ（Flash / FICR / UICR / RAM / APB / AHB / PPB）を描き、ペリフェラルのアドレスから IRQ 番号を導ける
- Adv360 Pro で使われるペリフェラル（GPIO P0/P1、GPIOTE、SPIM3、PWM0、SAADC、USBD、RADIO、RTC、TIMER、NVMC、POWER/CLOCK）と、その用途を対応付けられる
- 2 系統のクロック（HFCLK / LFCLK）と `CONFIG_CLOCK_CONTROL_NRF_K32SRC_XTAL` の意味、DCDC（REG0/REG1）と `BOARD_ENABLE_DCDC` の関係を説明できる
- Zephyr の `dts/arm/nordic/nrf52840.dtsi` が SoC をどう記述しているかを読み、ボード側 `adv360.dtsi` が何を「上書き」しているかを説明できる

---

## 1. nRF52840 とは

nRF52840 は Nordic Semiconductor 社の BLE / IEEE 802.15.4 / USB 対応マイコン（SoC: System on Chip）です。
1 チップに CPU・メモリ・2.4 GHz 無線・USB コントローラ・各種ペリフェラルを内蔵しており、ワイヤレスキーボードでは事実上の標準になっています。

### 1.1 主要スペック（Nordic 公式 Product Specification より）

| 項目 | 値 | 本プロジェクトとの関係 |
|---|---|---|
| CPU | Arm Cortex-M4F（FPU 付き）、最大 64 MHz | Zephyr / ZMK すべてがここで動く |
| Flash | 1 MB（1024 KB）、4 KB ページ | ブートローダ・アプリ・NVS（設定保存） |
| RAM | 256 KB | スタック・カーネルオブジェクト・BT バッファ |
| 無線 | 2.4 GHz、BLE 5（1M/2M/Coded PHY）、802.15.4、最大 +8 dBm | 左右間 / PC との BLE（`CONFIG_BT_CTLR_TX_PWR_PLUS_8=y`） |
| USB | USB 2.0 Full Speed（12 Mbps）デバイス | 有線 HID、ZMK Studio、ログ |
| GPIO | 48 本（P0.00–P0.31、P1.00–P1.15） | キーマトリクス、LED、電源制御 |
| 電源 | VDD 1.7–3.6 V、VDDH 2.5–5.5 V、内蔵 REG0/REG1（LDO または DC/DC） | Li-ion 電池駆動、DCDC で省電力化 |
| セキュリティ | Arm CryptoCell-310、AES ECB/CCM、RNG | BLE 暗号化、乱数 |
| パッケージ | QIAA（aQFN73）/ QFAA（QFN48）など | Adv360 は **QIAA**（`CONFIG_SOC_NRF52840_QIAA=y`） |

> 搭載モジュール（どの会社のモジュールか、アンテナ形状など）は Kinesis から回路図が公開されていないため、本教材では断定しません（FCC 登録情報などから推測する資料もありますが **要実機確認** です）。ソフトウェアから確実に言えるのは「nRF52840 QIAA である」ことだけです。

### 1.2 ソフトウェアから見た根拠

ボード定義の Kconfig と Devicetree がこれを宣言しています。

```kconfig
# config/boards/arm/adv360/adv360_left_defconfig（抜粋）
CONFIG_SOC_SERIES_NRF52X=y
CONFIG_SOC_NRF52840_QIAA=y
CONFIG_BOARD_ADV360_LEFT=y
```

```c
// config/boards/arm/adv360/adv360.dtsi（抜粋）
/dts-v1/;
#include <nordic/nrf52840_qiaa.dtsi>
```

`nrf52840_qiaa.dtsi`（Zephyr: `dts/arm/nordic/nrf52840_qiaa.dtsi`）はメモリサイズだけを決める薄いファイルです。

```c
#include <mem.h>
#include <nordic/nrf52840.dtsi>

&flash0 {
	reg = <0x00000000 DT_SIZE_K(1024)>;
};

&sram0 {
	reg = <0x20000000 DT_SIZE_K(256)>;
};
```

---

## 2. CPU コア: Arm Cortex-M4F

### 2.1 コアの特徴

| 機能 | 説明 | Zephyr での扱い |
|---|---|---|
| ARMv7E-M / Thumb-2 | 16/32 bit 混在命令、DSP 命令あり | GCC `-mcpu=cortex-m4` |
| FPU（単精度） | `F` の意味。float 演算をハードで実行 | Adv360 の defconfig では `CONFIG_FPU` を明示的に有効化していない（有効化すると FPU レジスタの保存コストが増える） |
| 2 本のスタックポインタ | MSP（割込み・カーネル）/ PSP（スレッド） | スレッドは PSP、ISR は MSP（`CONFIG_ISR_STACK_SIZE`） |
| NVIC | 割込みコントローラ。nRF52840 は優先度 3 bit（8 段階） | `&nvic { arm,num-irq-priority-bits = <3>; }` |
| SysTick | コア内蔵 24 bit タイマ | **nRF では無効化**、代わりに RTC1 を使う（後述） |
| PendSV / SVCall | コンテキストスイッチ用例外 | Zephyr のスレッド切替（Step 04/05） |
| MPU | 8 リージョンのメモリ保護 | `CONFIG_ARM_MPU=y` |
| DWT / ITM | サイクルカウンタ・トレース | デバッグ（Step 20） |

`nrf52840.dtsi` の CPU ノード:

```c
cpus {
	cpu@0 {
		device_type = "cpu";
		compatible = "arm,cortex-m4f";
		reg = <0>;
		itm: itm@e0000000 {
			compatible = "arm,armv7m-itm";
			reg = <0xe0000000 0x1000>;
			swo-ref-frequency = <32000000>;
		};
	};
};
...
&nvic {
	arm,num-irq-priority-bits = <3>;
};
```

- `arm,num-irq-priority-bits = <3>` → 割込み優先度は 0〜7 の 8 段階（0 が最高）。
- Zephyr Kconfig 側でも `NUM_IRQS` が定義されています（`soc/arm/nordic_nrf/nrf52/Kconfig.defconfig.nrf52840_QIAA` の `config NUM_IRQS default 48`）。

### 2.2 割込み優先度の既定値

`dts/arm/nordic/nrf_common.dtsi`:

```c
#ifndef NRF_DEFAULT_IRQ_PRIORITY
#define NRF_DEFAULT_IRQ_PRIORITY 1
#endif
```

ほとんどのペリフェラルは `interrupts = <N NRF_DEFAULT_IRQ_PRIORITY>` で優先度 1 です。
例外として GPIOTE は `interrupts = <6 5>`（優先度 5）と低めに設定されています。キー押下の検出は数 µs を争う処理ではないため、無線などを邪魔しない低い優先度で十分です。

> 補足: Zephyr の Arm Cortex-M ポートは、ゼロレイテンシ割込み（`CONFIG_ZERO_LATENCY_IRQS`）を使わない場合、最高優先度を SVC などの例外用に予約し、DTS で書いた優先度にオフセットを加えて NVIC に設定します。DTS の値はそのまま NVIC レジスタ値ではない点に注意してください（詳細は Step 04/05）。

### 2.3 MPU（Memory Protection Unit）

Cortex-M4 の MPU は 8 個のリージョンにアクセス属性（読み/書き/実行禁止）を設定できます。
Adv360 の両 defconfig は次を有効にしています。

```kconfig
# Enable MPU
CONFIG_ARM_MPU=y
...
CONFIG_MPU_ALLOW_FLASH_WRITE=y
```

- `CONFIG_ARM_MPU=y` … Zephyr が MPU を設定し、スタックガード（スタックオーバーフロー検出）などに使う
- `CONFIG_MPU_ALLOW_FLASH_WRITE=y` … Flash 領域を MPU 上で書込み可能にする。**NVS（設定保存）で Flash に書くため必須**（Step 16）

nRF52840 には Arm の MPU とは別に Nordic 独自の **ACL**（Flash のアクセス制御、`acl@4001e000`）と **MWU**（Memory Watch Unit、`mwu@40020000`）もありますが、Zephyr / ZMK では通常使いません。

---

## 3. メモリマップ

### 3.1 全体図

Cortex-M のアドレス空間 4 GB のうち、nRF52840 は以下を使います（Nordic Product Specification の Memory map を Devicetree の値で裏付けたもの）。

```text
0xFFFF_FFFF ┌─────────────────────────────────────┐
            │ (未使用)                              │
0xE010_0000 ├─────────────────────────────────────┤
            │ PPB: Private Peripheral Bus          │ NVIC, SCB, SysTick, MPU, DWT,
            │   ITM @0xE000_0000 (nrf52840.dtsi)   │ ITM（Cortex-M 共通）
0xE000_0000 ├─────────────────────────────────────┤
            │ (未使用)                              │
0x5000_0000 ├─────────────────────────────────────┤
            │ AHB ペリフェラル                       │ gpio0 @0x5000_0000
            │                                      │ gpio1 @0x5000_0300
            │                                      │ cryptocell @0x5002_A000
0x4000_0000 ├─────────────────────────────────────┤
            │ APB ペリフェラル（4 KB × ID）          │ CLOCK/POWER @0x4000_0000 (ID 0)
            │                                      │ RADIO @0x4000_1000 (ID 1)
            │                                      │ ... USBD @0x4002_7000 (ID 39)
            │                                      │ SPIM3 @0x4002_F000 (ID 47)
0x2004_0000 ├─────────────────────────────────────┤
            │ Data RAM 256 KB                      │ sram0 @0x2000_0000
0x2000_0000 ├─────────────────────────────────────┤
            │ XIP（QSPI 外部 Flash 窓）              │ qspi_mm @0x1200_0000（本機では未使用）
0x1200_0000 ├─────────────────────────────────────┤
            │ UICR @0x1000_1000                    │ ユーザー設定（ブートローダアドレス等）
            │ FICR @0x1000_0000                    │ 工場情報（デバイス ID, MAC 等）
0x1000_0000 ├─────────────────────────────────────┤
            │ Code RAM（Data RAM の実行用エイリアス） │ 0x0080_0000〜（データシート参照）
0x0080_0000 ├─────────────────────────────────────┤
            │ Flash 1 MB                           │ flash0 @0x0000_0000
0x0000_0000 └─────────────────────────────────────┘
```

### 3.2 Adv360 の Flash 内訳

Flash 1 MB をどう使うかは、ボード側 `adv360.dtsi` の `partitions` で決まります。

```c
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
        storage_partition: partition@ec000 {
            reg = <0x000ec000 0x00008000>;
        };
        boot_partition: partition@f4000 {
            reg = <0x000f4000 0x0000c000>;
        };
    };
};
```

| ラベル | 開始 | サイズ | 終了（含まない） | 用途 |
|---|---|---|---|---|
| `sd_partition` | 0x00000 | 0x26000（152 KB） | 0x26000 | MBR + SoftDevice 用に確保された領域（Adafruit ブートローダの前提。ZMK 自体は SoftDevice を使わない） |
| `code_partition` | 0x26000 | 0xC6000（792 KB） | 0xEC000 | **ZMK アプリ本体**（`chosen { zephyr,code-partition = &code_partition; }`） |
| `storage_partition` | 0xEC000 | 0x8000（32 KB = 8 ページ） | 0xF4000 | NVS（BLE ボンド、Studio キーマップ等） |
| `boot_partition` | 0xF4000 | 0xC000（48 KB） | 0x100000 | Adafruit nRF52 UF2 ブートローダ |

合計: 0x26000 + 0xC6000 + 0x8000 + 0xC000 = 0x100000（1 MB ちょうど）。

- `CONFIG_USE_DT_CODE_PARTITION=y` により、リンカは `code_partition` の先頭 0x26000 からアプリを配置します。
- 4 KB ページ単位なので、各境界がすべて 0x1000 の倍数になっていることを確認してください。
- 詳細は Step 16（NVS）と Step 19（ブートローダ）で扱います。

### 3.3 ペリフェラル ID と IRQ 番号の関係

nRF52 の APB ペリフェラルは **4 KB ごとに 1 つの ID** を持ち、**ID = IRQ 番号** です。

```text
IRQ 番号 = (ベースアドレス - 0x4000_0000) / 0x1000
```

| ノード（nrf52840.dtsi） | アドレス | 計算 | `interrupts` の第 1 セル |
|---|---|---|---|
| `clock: clock@40000000` / `power: power@40000000` | 0x40000000 | 0 | 0 |
| `radio: radio@40001000` | 0x40001000 | 1 | 1 |
| `gpiote: gpiote@40006000` | 0x40006000 | 6 | 6 |
| `adc: adc@40007000`（SAADC） | 0x40007000 | 7 | 7 |
| `rtc0: rtc@4000b000` | 0x4000B000 | 11 | 11 |
| `rtc1: rtc@40011000` | 0x40011000 | 17 | 17 |
| `pwm0: pwm@4001c000` | 0x4001C000 | 28 | 28 |
| `usbd: usbd@40027000` | 0x40027000 | 39 | 39 |
| `spi3: spi@4002f000` | 0x4002F000 | 47 | 47 |

同じアドレスに複数ノードがある（`clock`/`power`、`spi0`/`i2c0` @0x40003000、`acl`/`flash_controller` @0x4001E000）のは、nRF52 が **1 つのハードウェアブロックを排他的に別機能として使う**（共有 ID）設計だからです。同じ ID のペリフェラルは同時に 1 つしか有効にできません。

---

## 4. ペリフェラル詳細（Adv360 で使うもの）

### 4.1 一覧

| ペリフェラル | DT ノード | Adv360 での状態 | 用途 | Zephyr ドライバ |
|---|---|---|---|---|
| GPIO P0 | `gpio0` @0x50000000 | `okay`（adv360.dtsi） | マトリクス・制御ピン | `drivers/gpio/gpio_nrfx.c` |
| GPIO P1 | `gpio1` @0x50000300（`ngpios = <16>`） | `okay` | マトリクス | 同上 |
| GPIOTE | `gpiote` @0x40006000 | `okay` | ピン変化の割込み化 | 同上（nrfx_gpiote） |
| SPIM3 | `spi3` @0x4002F000 | `okay`、`nordic,nrf-spim` | WS2812 のデータ生成（MOSI P0.20） | nrfx SPIM + `drivers/led_strip/ws2812_spi.c` |
| PWM0 | `pwm0` @0x4001C000 | `okay` | 白色バックライト（P0.17） | `drivers/pwm/pwm_nrfx.c` |
| SAADC | `adc` @0x40007000 | `okay` | バッテリ電圧（AIN2） | `drivers/adc/adc_nrfx_saadc.c` |
| USBD | `usbd` @0x40027000（ラベル `zephyr_udc0`） | `okay` | USB デバイス | `drivers/usb/device/usb_dc_nrfx.c` |
| RADIO | `radio` @0x40001000 | `okay`（SoC 既定） | BLE | Zephyr BT コントローラ（`BT_CTLR`） |
| RTC0 | `rtc0` | dtsi 上 `disabled` | BLE コントローラが直接使用 | `subsys/bluetooth/controller/ll_sw/nordic/hal/nrf5/cntr.c` |
| RTC1 | `rtc1` | dtsi 上 `disabled` | Zephyr のシステムタイマ | `drivers/timer/nrf_rtc_timer.c` |
| TIMER0 | `timer0` | dtsi 上 `disabled` | BLE コントローラのイベントタイマ | BT コントローラ |
| NVMC | `flash_controller` @0x4001E000 | 常時 | Flash 書込み・消去 | `drivers/flash/soc_flash_nrf.c` |
| CLOCK / POWER | `clock` / `power` @0x40000000 | `okay` | クロック源・DCDC・USB 電源検出 | `drivers/clock_control/clock_control_nrf.c`、`soc/arm/nordic_nrf/nrf52/soc.c` |

> 「dtsi 上 `disabled` なのに使われている」RTC0/RTC1/TIMER0 は、Devicetree のドライバモデルを通さず、Zephyr のシステムタイマや BT コントローラが **レジスタを直接** 使うためです。たとえば `drivers/timer/nrf_rtc_timer.c` は `#define RTC NRF_RTC1` と直接定義し、BT コントローラの `cntr.c` は `#define NRF_RTC NRF_RTC0` を使います。アプリ側でこれらを別用途に有効化すると衝突します。

### 4.2 GPIO（P0 / P1）

- **P0**: P0.00〜P0.31 の 32 本、**P1**: P1.00〜P1.15 の 16 本（`gpio1` に `ngpios = <16>`）。
- 各ピンは入力 / 出力、プルアップ / プルダウン（内蔵、数十 kΩ 級）、駆動強度（標準 S0S1 / 高 H0H1）を設定できます。
- **SENSE 機能**: 各ピンに「High を検出」「Low を検出」を設定でき、どれか 1 本でも条件を満たすと **DETECT 信号** が立ちます。
  - DETECT は GPIOTE の **PORT イベント**（割込み）になり、
  - **System OFF（最深スリープ）からの復帰要因** にもなります。
- 一部のピンは特別な機能と共有されています（Nordic Product Specification の Pin assignments 参照）。

| ピン | 特別機能 | Adv360 での使用 |
|---|---|---|
| P0.00 / P0.01 | XL1 / XL2（32.768 kHz 水晶） | マトリクスで不使用 → LFXO 用と推定（後述） |
| P0.02〜P0.05 | AIN0〜AIN3 | P0.02, P0.03, P0.05 はマトリクス。**P0.04 = AIN2 はバッテリ測定** |
| P0.28〜P0.31 | AIN4〜AIN7 | マトリクス（デジタル入出力として使用） |
| P0.09 / P0.10 | NFC1 / NFC2 | 不使用 |
| P0.18 | nRESET（オプション） | 不使用 |
| D+ / D-、VBUS | USB 専用ピン | USB-C |

### 4.3 GPIOTE（GPIO Tasks and Events）

GPIOTE はピン変化をイベント（割込み）に変換したり、イベントでピンを操作（タスク）したりするブロックです。

- **IN / OUT チャネル 8 本**: 個別ピンのエッジ（立上り/立下り）を高精度に検出。8 本しかない。
- **PORT イベント**: 上記の SENSE / DETECT による「どれかのピンが条件を満たした」イベント。本数制限なし、低消費電力。

Zephyr の `gpio_nrfx.c` は **レベル割込み（`GPIO_INT_LEVEL_ACTIVE`）を SENSE（PORT イベント）で実装** します。
ZMK のマトリクスドライバは、待機中は行ピンにレベル割込みを設定するので（Step 05/11）、5 本の行ピンは GPIOTE チャネルを消費せず SENSE で監視されます。

```c
// zmk/app/module/drivers/kscan/kscan_gpio_matrix.c
static int kscan_matrix_interrupt_enable(const struct device *dev) {
    int err = kscan_matrix_interrupt_configure(dev, GPIO_INT_LEVEL_ACTIVE);
    ...
    // While interrupts are enabled, set all outputs active so a pressed key
    // will trigger an interrupt.
    return kscan_matrix_set_all_outputs(dev, 1);
}
```

### 4.4 SPIM（SPI Master with EasyDMA）

- nRF52840 は SPIM0〜SPIM3 を持ち、**SPIM3 のみ最大 32 MHz**（dtsi の `spi3` に `max-frequency = <DT_FREQ_M(32)>`）。
- **EasyDMA**: CPU を介さず RAM から直接送信。`easydma-maxcnt-bits = <16>` → 1 回の転送で最大 65535 バイト。
- Adv360 は SPIM3 を **SPI 通信としてではなく、WS2812 の波形生成器として** 使います（MOSI のみ、SCK も CS もピン割当てなし）。

```c
// config/boards/arm/adv360/adv360.dtsi
&spi3 {
    compatible = "nordic,nrf-spim";
    status = "okay";
    pinctrl-0 = <&spi3_default>;
    ...
    led_strip: ws2812@0 {
        compatible = "worldsemi,ws2812-spi";
        reg = <0>;
        spi-max-frequency = <4000000>;
        chain-length = <3>; /* number of LEDs */
        spi-one-frame = <0x70>;
        spi-zero-frame = <0x40>;
        ...
    };
};
```

4 MHz では 1 SPI ビット = 250 ns。WS2812 の 1 ビットを SPI の 1 バイト（8 ビット = 2 µs）で表します（詳細は Step 03 / 18）。

### 4.5 PWM

- PWM0〜PWM3 の 4 インスタンス、各 4 チャネル。基準クロック 16 MHz をプリスケーラで分周し、COUNTERTOP までカウント。
- EasyDMA でデューティ比のシーケンスを RAM から読むため、CPU 負荷なしで波形を出し続けられます。

```c
// adv360.dtsi
backlight: pwmleds {
    compatible = "pwm-leds";
    pwm_led_0 {
        pwms = <&pwm0 0 10000 PWM_POLARITY_NORMAL>;
    };
};
```

- `&pwm0 0 10000 ...` → PWM0 の **チャネル 0**、周期 **10000 ns = 10 µs（100 kHz）**、正論理。
- `drivers/pwm/pwm_nrfx.c` は周期をクロック数に変換し、COUNTERTOP に収まるプリスケーラを探します。16 MHz・プリスケーラ 0 なら 10 µs = 160 カウント → 輝度分解能は約 160 段階（ZMK は 0〜100% で指定）。

### 4.6 SAADC（Successive Approximation ADC）

- 12 bit（オーバーサンプリングで実効 14 bit まで）、8 入力チャネル（AIN0〜AIN7）＋VDD / VDDHDIV5 の内部入力。
- ゲイン 1/6〜4、基準電圧は内部 0.6 V または VDD/4。**ゲイン 1/6 + 内部 0.6 V → フルスケール 3.6 V**。

ZMK のバッテリドライバ（`zmk/app/module/drivers/sensor/battery/battery_voltage_divider.c`）はまさにこの設定を使います。

```c
.oversampling = 4,
...
#ifdef CONFIG_ADC_NRFX_SAADC
    .gain = ADC_GAIN_1_6,
    .reference = ADC_REF_INTERNAL,
    .acquisition_time = ADC_ACQ_TIME(ADC_ACQ_TIME_MICROSECONDS, 40),
    .input_positive = SAADC_CH_PSELP_PSELP_AnalogInput0 + drv_cfg->io_channel.channel,
...
drv_data->as.resolution = 12;
```

- `io-channels = <&adc 2>` → `AnalogInput0 + 2` = **AnalogInput2 = AIN2 = P0.04**。
- 取得時間 40 µs は、分圧抵抗（100 kΩ + 100 kΩ、出力インピーダンス 50 kΩ）のような高インピーダンス源を正しく測るための長めの設定です。

### 4.7 USBD

- USB 2.0 Full Speed デバイス（12 Mbps）。D+/D- は専用ピン。
- エンドポイント数は dtsi で `num-bidir-endpoints = <1>`（EP0）、`num-in-endpoints = <7>`、`num-out-endpoints = <7>`、ISO 各 1。
- USB の動作には **HFXO（外部 32 MHz 水晶）** が必要です（ドライバが自動要求）。
- VBUS 検出は POWER ペリフェラルの USBDETECTED / USBREMOVED イベントで行われ、ZMK は「USB 給電中はディープスリープしない」判定などに使います。

```c
// adv360.dtsi
zephyr_udc0: &usbd {
    status = "okay";
};
```

`zephyr_udc0` というラベルは、Zephyr の USB デバイススタックや ZMK の snippet（`zmk-usb-logging`、`studio-rpc-usb-uart`）が CDC-ACM 仮想シリアルを追加するときの親ノードとして参照します。

### 4.8 RADIO

- 2.4 GHz トランシーバ。BLE 1 Mbps / 2 Mbps / Coded（長距離）、802.15.4、Nordic 独自プロトコル。
- 送信電力は -40 dBm〜+8 dBm。Adv360 は最大の +8 dBm を選択しています。

```kconfig
CONFIG_BT_CTLR_TX_PWR_PLUS_8=y
```

- `Kconfig.defconfig` の `config BT_CTLR default BT` により、Nordic の SoftDevice ではなく **Zephyr のオープンソース BLE コントローラ（`subsys/bluetooth/controller`）** が RADIO を制御します。
- そのため Flash 先頭の `sd_partition`（0x26000 まで）は「SoftDevice を置くための場所」ではあっても、ZMK からは使われません（ブートローダとの互換のために空けてあると考えられます。Step 19）。

### 4.9 RTC と TIMER

| ブロック | クロック | ビット幅 | 用途（Adv360） |
|---|---|---|---|
| RTC0 / RTC1 / RTC2 | LFCLK 32.768 kHz | 24 bit | RTC0 = BLE コントローラ、RTC1 = Zephyr システムタイマ |
| TIMER0〜TIMER4 | HFCLK 16 MHz 系 | 最大 32 bit | TIMER0 = BLE イベントタイマ（他は未使用） |

**RTC は低速クロックで動くため数 µA で動作し続けられる** のがポイントです。Zephyr の「tickless カーネル」は、次に起きる必要がある時刻だけを RTC1 のコンペアに設定し、それまで CPU を眠らせます（Step 04/05/17）。

`soc/arm/nordic_nrf/Kconfig.defconfig`:

```kconfig
config NRF_RTC_TIMER
	default y
...
config SYS_CLOCK_HW_CYCLES_PER_SEC
	default 32768

config SYS_CLOCK_TICKS_PER_SEC
	default 128 if !TICKLESS_KERNEL
	default 32768
```

tickless 有効時は 1 tick = 1/32768 秒 ≈ 30.5 µs です。

`dts/arm/nordic/nrf_common.dtsi` では Cortex-M の SysTick が明示的に無効化されています。

```c
&systick {
	/*
	 * Nordic SoCs rely by default on the RTC for system clock
	 * implementation, so the SysTick node is not to be enabled.
	 */
	status = "disabled";
};
```

SysTick は CPU クロック（HFCLK）で動くため、眠っている間も 64 MHz 系を止められません。RTC を使うのは省電力のためです。

### 4.10 NVMC（Non-Volatile Memory Controller）

- Flash への書込み・消去を行うブロック。
- 書込み単位 4 バイト（`write-block-size = <4>`）、消去単位 4 KB ページ（`erase-block-size = <4096>`）。
- 書込み・消去中は Flash からの命令フェッチが止まり、CPU が待たされます（ページ消去はミリ秒オーダー）。
- BLE 通信中に長時間 CPU が止まると接続イベントを取りこぼすため、Zephyr の `soc_flash_nrf.c` は BLE コントローラの空き時間に合わせて消去・書込みを分割する仕組みを持っています（`CONFIG_SOC_FLASH_NRF_RADIO_SYNC_NONE` でない場合）。
- Flash の書換え耐性は Nordic の仕様で 1 万回程度とされ、NVS はページを循環して使うことで寿命を延ばします（Step 16）。

```c
flash_controller: flash-controller@4001e000 {
	compatible = "nordic,nrf52-flash-controller";
	reg = <0x4001e000 0x1000>;
	partial-erase;
	flash0: flash@0 {
		compatible = "soc-nv-flash";
		erase-block-size = <4096>;
		write-block-size = <4>;
	};
};
```

---

## 5. クロック系統

### 5.1 2 系統のクロック

```mermaid
flowchart LR
    subgraph HF["HFCLK（高速）"]
        HFINT["HFINT<br/>内蔵 64MHz RC<br/>（低精度・すぐ起動）"]
        HFXO["HFXO<br/>外付け 32MHz 水晶<br/>（高精度・起動に時間）"]
    end
    subgraph LF["LFCLK（低速 32.768kHz）"]
        LFRC["LFRC 内蔵 RC<br/>（要キャリブレーション）"]
        LFXO["LFXO 外付け水晶<br/>（XL1/XL2 = P0.00/P0.01）"]
        LFSYNT["LFSYNT<br/>HFCLK から合成"]
    end
    HFINT --> CPU["CPU / 多くのペリフェラル"]
    HFXO --> RADIO["RADIO（必須）"]
    HFXO --> USB["USBD（必須）"]
    LFXO --> RTC["RTC0/1/2<br/>（システムタイマ・BLE タイミング）"]
```

- **HFCLK**: CPU は普段 HFINT で動き、RADIO や USB を使うときだけドライバが HFXO を要求します（`clock_control_nrf.c` の on/off マネージャ）。
- **LFCLK**: RTC の源。**BLE のスリープクロック精度（SCA）** に直結し、精度が悪いと接続イベントの受信窓を広げる必要があり消費電力が増えます。

### 5.2 `CONFIG_CLOCK_CONTROL_NRF_K32SRC_XTAL`

両 defconfig:

```kconfig
# Enable 32kHz crystal
CONFIG_CLOCK_CONTROL_NRF_K32SRC_XTAL=y
CONFIG_CLOCK_CONTROL_NRF_K32SRC_150PPM=y
```

- `K32SRC_XTAL` … LFCLK 源に外付け 32.768 kHz 水晶（LFXO）を使う。
- `K32SRC_150PPM` … その精度を 150 ppm として BLE コントローラに申告する（SCA の計算に使われる）。

`drivers/clock_control/clock_control_nrf.c` の `lfclk_spinwait()` は、XTAL を選んだ場合に「LFXO が本当に起動するまで」待つ処理を持っています。

```c
static const nrf_clock_lfclk_t target_type =
	/* For sources XTAL, EXT_LOW_SWING, and EXT_FULL_SWING,
	 * NRF_CLOCK_LFCLK_XTAL is returned as the type of running clock.
	 */
	(IS_ENABLED(CONFIG_CLOCK_CONTROL_NRF_K32SRC_XTAL) ||
	 IS_ENABLED(CONFIG_CLOCK_CONTROL_NRF_K32SRC_EXT_LOW_SWING) ||
	 IS_ENABLED(CONFIG_CLOCK_CONTROL_NRF_K32SRC_EXT_FULL_SWING))
	? NRF_CLOCK_LFCLK_XTAL
	: CLOCK_CONTROL_NRF_K32SRC;
```

クロックドライバ自体は最も早い段階で初期化されます。

```c
DEVICE_DT_DEFINE(DT_NODELABEL(clock), clk_init, NULL,
		 &data, &config,
		 PRE_KERNEL_1, CONFIG_CLOCK_CONTROL_INIT_PRIORITY,
		 &clock_control_api);
```

> **推定**: `K32SRC_XTAL` を指定しているので、基板上に 32.768 kHz 水晶が XL1/XL2（P0.00/P0.01）に実装されていると推定できます。マトリクス定義が P0.00/P0.01 を使っていないこととも整合します。もし水晶がなければ LFCLK が起動せず、システムタイマが動きません。

---

## 6. 電源系統と DCDC（REG0 / REG1）

### 6.1 2 段のレギュレータ

```text
            ┌──────────── REG0 ────────────┐      ┌──────────── REG1 ────────────┐
VDDH ──────►│ LDO または DC/DC(DCDCEN0)     │─VDD─►│ LDO または DC/DC(DCDCEN)      │──► コア電源 (約1.3V)
(2.5–5.5V)  │ 出力電圧は UICR.REGOUT0 で設定 │      │                              │
            └──────────────────────────────┘      └──────────────────────────────┘
VBUS (5V) ──► USB 用 3.3V レギュレータ（USBD 専用）
```

- **Normal voltage モード**: VDD に直接 1.7–3.6 V を供給（REG0 は使わない）。
- **High voltage モード**: VDDH に 2.5–5.5 V（Li-ion 直結など）を供給し、REG0 が VDD を作る。
- **REG1** は VDD からコア電圧を作る。LDO より **DC/DC の方が効率が良く**、無線送信中などの消費電流を大きく下げられる。ただし **外付けインダクタが必要**。

### 6.2 Adv360 での設定

`config/boards/arm/adv360/Kconfig`:

```kconfig
config BOARD_ENABLE_DCDC
    bool "Enable DCDC mode"
    select SOC_DCDC_NRF52X
    default y
    depends on BOARD_ADV360_LEFT || BOARD_ADV360_RIGHT
```

`SOC_DCDC_NRF52X` が有効になると、`soc/arm/nordic_nrf/nrf52/soc.c` の初期化関数が DCDC をオンにします。

```c
static int nordicsemi_nrf52_init(void)
{
#ifdef CONFIG_NRF_ENABLE_ICACHE
	/* Enable the instruction cache */
	NRF_NVMC->ICACHECNF = NVMC_ICACHECNF_CACHEEN_Msk;
#endif

#if defined(CONFIG_SOC_DCDC_NRF52X)
	nrf_power_dcdcen_set(NRF_POWER, true);         // ← REG1 を DC/DC に
#endif
#if NRF_POWER_HAS_DCDCEN_VDDH && defined(CONFIG_SOC_DCDC_NRF52X_HV)
	nrf_power_dcdcen_vddh_set(NRF_POWER, true);    // ← REG0 を DC/DC に（Adv360 では無効）
#endif

	return 0;
}
...
SYS_INIT(nordicsemi_nrf52_init, PRE_KERNEL_1, 0);
```

- Adv360 は **REG1 の DC/DC のみ** を有効化します（`SOC_DCDC_NRF52X_HV` は select していない）。
- 同じ関数で **命令キャッシュ（I-Cache）** も有効化されます（`CONFIG_NRF_ENABLE_ICACHE` の既定値は nRF52840 で `y`）。
- `SYS_INIT(..., PRE_KERNEL_1, 0)` なので、カーネルが動き出す前、最初期に実行されます（Step 05）。

> **未公開**: Adv360 が Normal / High voltage のどちらの電源モードで設計されているか、REG0 の出力電圧（UICR.REGOUT0）、充電 IC の型番は回路図が公開されていないため不明です（**要実機確認**）。`BOARD_ENABLE_DCDC` が既定で `y` であることから、REG1 用インダクタは実装されていると推定できます。

---

## 7. Zephyr の nRF52840 記述の読み方

### 7.1 インクルード階層

```mermaid
flowchart TB
    A["config/boards/arm/adv360/adv360_left.dts"] --> B["adv360.dtsi"]
    B --> C["nordic/nrf52840_qiaa.dtsi<br/>（Flash 1MB / RAM 256KB）"]
    C --> D["nordic/nrf52840.dtsi<br/>（全ペリフェラル・status=disabled が基本）"]
    D --> E["arm/armv7-m.dtsi<br/>（NVIC, SysTick）"]
    D --> F["nrf_common.dtsi<br/>（pinctrl, NRF_DEFAULT_IRQ_PRIORITY, systick disabled）"]
    B --> G["adv360-layouts.dtsi / adv360_pinctrl.dtsi"]
```

### 7.2 「SoC は全部書いて無効化、ボードが必要なものだけ有効化」

`nrf52840.dtsi` ではほとんどのペリフェラルが `status = "disabled"` です。ボード側 `adv360.dtsi` が必要なものだけを `okay` にします。

| ノード | SoC dtsi の既定 | adv360.dtsi |
|---|---|---|
| `gpio0` / `gpio1` | disabled | `status = "okay"` |
| `gpiote` | disabled | `status = "okay"` |
| `adc` | disabled | `status = "okay"` |
| `pwm0` | disabled | `status = "okay"` + pinctrl |
| `spi3` | disabled | `status = "okay"` + pinctrl + 子ノード `ws2812@0` |
| `usbd` | disabled | `status = "okay"`（ラベル `zephyr_udc0` 付与） |
| `radio` | okay | 変更なし |

この「有効化されたノードだけドライバのインスタンスが生成される」仕組みは Step 06（Devicetree）で詳しく扱います。

### 7.3 コードリーディング: GPIO ノード

```c
gpio0: gpio@50000000 {
	compatible = "nordic,nrf-gpio";   // ← gpio_nrfx.c が対応するバインディング
	gpio-controller;                   // ← 他ノードから <&gpio0 13 ...> と参照される
	reg = <0x50000000 0x200            // ← P0 の主要レジスタ領域
	       0x50000500 0x300>;          // ← OUT/IN/DIR/PIN_CNF などの領域
	#gpio-cells = <2>;                 // ← 参照時のセル数: <ピン番号 フラグ>
	status = "disabled";               // ← ボードで okay にする
	port = <0>;
};

gpio1: gpio@50000300 {
	...
	ngpios = <16>;                     // ← P1 は 16 本のみ
	port = <1>;
};
```

`#gpio-cells = <2>` だから、`adv360_left.dts` で `<&gpio1 11 (GPIO_ACTIVE_HIGH | GPIO_PULL_DOWN)>` のように「ピン番号」と「フラグ」の 2 セルで書けるわけです。

### 7.4 コードリーディング: SPIM3 ノード

```c
spi3: spi@4002f000 {
	compatible = "nordic,nrf-spim";       // EasyDMA 付き SPI マスタ
	#address-cells = <1>;
	#size-cells = <0>;                     // 子ノード（ws2812@0）は reg=<0> のように CS 番号で指定
	reg = <0x4002f000 0x1000>;
	interrupts = <47 NRF_DEFAULT_IRQ_PRIORITY>;  // ID 0x2F = 47
	max-frequency = <DT_FREQ_M(32)>;       // SPIM3 だけ 32MHz まで
	easydma-maxcnt-bits = <16>;
	rx-delay-supported;
	rx-delay = <2>;
	status = "disabled";
};
```

---

## 図解: Adv360 片側の SoC 内部の使われ方

```text
                     ┌──────────────────────── nRF52840 (QIAA) ─────────────────────────┐
                     │  Cortex-M4F 64MHz  ── I-Cache(有効) ── Flash 1MB / RAM 256KB      │
                     │     │ NVIC (3bit 優先度)   MPU(8 region)                          │
                     │     │                                                             │
 キー行(5本) ───────►│ GPIO P0/P1 ── SENSE/DETECT ──► GPIOTE(PORT, IRQ6, prio5)          │
 キー列(10本) ◄──────│ GPIO P0/P1（出力）                                                 │
 WS2812 x3 ◄─────────│ P0.20 ◄── SPIM3 (4MHz, EasyDMA, IRQ47)                             │
 バックライト ◄──────│ P0.17 ◄── PWM0 ch0 (100kHz, IRQ28)                                 │
 LED 電源 ◄──────────│ P0.13 ◄── GPIO 出力（EXT_POWER）                                   │
 電池/2 ────────────►│ P0.04 = AIN2 ──► SAADC (12bit, 1/6, 0.6Vref, IRQ7)                 │
 USB-C ◄────────────►│ D+/D-, VBUS ◄──► USBD (IRQ39) ※HFXO 必須                           │
 アンテナ ◄─────────►│ RADIO (BLE, +8dBm, IRQ1) ◄── BT controller: RTC0 + TIMER0          │
 32.768kHz 水晶 ────►│ XL1/XL2 ──► LFCLK ──► RTC1 = Zephyr システムタイマ（tickless）      │
 32MHz 水晶(推定) ──►│ XC1/XC2 ──► HFXO（RADIO / USB 使用時のみ起動）                     │
 インダクタ(推定) ───│ DCC ──► REG1 DC/DC（BOARD_ENABLE_DCDC）                            │
                     └──────────────────────────────────────────────────────────────────┘
```

---

## ハンズオン

### ハンズオン 1: 最終 Devicetree から有効ノードを数える

ビルド後（Step 01 ハンズオン 2 参照）:

```bash
grep -nE 'status = "okay"' build/left/zephyr/zephyr.dts | wc -l
grep -nB3 'status = "okay"' build/left/zephyr/zephyr.dts | grep -E '@[0-9a-f]+ \{'
```

**期待結果**: `gpio@50000000`、`gpio@50000300`、`gpiote@40006000`、`adc@40007000`、`pwm@4001c000`、`spi@4002f000`、`usbd@40027000`、`radio@40001000`、`clock@40000000` などが並ぶ。

### ハンズオン 2: IRQ 番号を自分で計算する

`nrf52840.dtsi` から任意の 5 ノードを選び、`(アドレス - 0x40000000) / 0x1000` を計算して `interrupts` の第 1 セルと一致するか確認してください。

```bash
grep -nE '@40[0-9a-f]+ \{|interrupts =' zephyr/dts/arm/nordic/nrf52840.dtsi | head -40
```

### ハンズオン 3: Kconfig でクロックと DCDC を確かめる

```bash
grep -E 'K32SRC|DCDC|NRF_RTC_TIMER|SYS_CLOCK_TICKS_PER_SEC|TICKLESS|ICACHE' build/left/zephyr/.config
```

**期待結果**:

```text
CONFIG_SOC_DCDC_NRF52X=y
CONFIG_NRF_ENABLE_ICACHE=y
CONFIG_CLOCK_CONTROL_NRF_K32SRC_XTAL=y
CONFIG_CLOCK_CONTROL_NRF_K32SRC_150PPM=y
CONFIG_NRF_RTC_TIMER=y
CONFIG_SYS_CLOCK_TICKS_PER_SEC=32768
CONFIG_TICKLESS_KERNEL=y
CONFIG_BOARD_ENABLE_DCDC=y
```

（順序は異なることがあります）

### ハンズオン 4: メモリ使用量を見る

ビルドログ末尾の Memory region 表を確認します。

```text
Memory region         Used Size  Region Size  %age Used
           FLASH:      xxxxxx B       792 KB     xx.xx%
             RAM:       xxxxx B       256 KB     xx.xx%
```

**期待結果**: FLASH の Region Size が `code_partition` の 0xC6000 = **792 KB** になっていること（1 MB ではない）。これが `CONFIG_USE_DT_CODE_PARTITION=y` の効果です。

### ハンズオン 5（発展）: パーティション境界の検算

```bash
python3 -c "print(hex(0x26000+0xc6000), hex(0xec000+0x8000), hex(0xf4000+0xc000))"
```

**期待結果**: `0xec000 0xf4000 0x100000`。すべての境界が 4 KB（0x1000）の倍数であることも確認しましょう。

---

## 理解度チェック

**Q1.** `spi3: spi@4002f000` の IRQ 番号はいくつで、どう計算できますか？

<details><summary>解答</summary>

47。nRF52 の APB ペリフェラルは 4 KB ごとに ID が振られ、ID = IRQ 番号なので (0x4002F000 - 0x40000000) / 0x1000 = 0x2F = 47。dtsi の `interrupts = <47 NRF_DEFAULT_IRQ_PRIORITY>` と一致する。

</details>

**Q2.** Zephyr のシステムタイマに SysTick ではなく RTC1 を使う理由は何ですか？

<details><summary>解答</summary>

SysTick は CPU クロック（HFCLK）で動くため、待機中も高速クロックを止められない。RTC は 32.768 kHz の LFCLK で動き数 µA で計時を続けられるので、tickless カーネルと組み合わせて CPU を長時間眠らせられる。`nrf_common.dtsi` で systick は `disabled` にされ、`nrf_rtc_timer.c` が `NRF_RTC1` を直接使う。

</details>

**Q3.** `CONFIG_MPU_ALLOW_FLASH_WRITE=y` がないと何が困りますか？

<details><summary>解答</summary>

MPU により Flash 領域が書込み禁止として扱われ、NVS（`CONFIG_NVS` / `CONFIG_SETTINGS_NVS`）による Flash への書込み（BLE ボンド、Studio のキーマップ、RGB 設定等の保存）ができなくなる。

</details>

**Q4.** `BOARD_ENABLE_DCDC` を有効にすると、いつ・どのコードで・どのレギュレータが DC/DC に切り替わりますか？

<details><summary>解答</summary>

`BOARD_ENABLE_DCDC` が `SOC_DCDC_NRF52X` を select し、`soc/arm/nordic_nrf/nrf52/soc.c` の `nordicsemi_nrf52_init()`（`SYS_INIT(..., PRE_KERNEL_1, 0)`）で `nrf_power_dcdcen_set(NRF_POWER, true)` が呼ばれ、REG1 が DC/DC モードになる。REG0（HV 側）は `SOC_DCDC_NRF52X_HV` が無効なので切り替わらない。

</details>

**Q5.** バッテリ電圧はどのピンで測定されていますか？ 根拠となる 2 か所のソースを挙げてください。

<details><summary>解答</summary>

P0.04（AIN2）。`adv360.dtsi` の `vbatt` ノードが `io-channels = <&adc 2>` を指定し、ZMK の `battery_voltage_divider.c` が `.input_positive = SAADC_CH_PSELP_PSELP_AnalogInput0 + drv_cfg->io_channel.channel` としてチャネル番号 2 を AnalogInput2 に対応させる。nRF52840 のピン割当てで AIN2 は P0.04。

</details>

---

## 参考資料

- nRF52840 Product Specification（Nordic Infocenter / TechDocs）: https://docs.nordicsemi.com/bundle/ps_nrf52840/page/keyfeatures_html5.html
  - Memory、CLOCK、POWER（REG0/REG1）、GPIO（SENSE）、GPIOTE、SAADC、SPIM、PWM、USBD、RADIO、RTC、NVMC の各章
- Zephyr nRF52840 DTS: https://github.com/zmkfirmware/zephyr/blob/v3.5.0%2Bzmk-fixes/dts/arm/nordic/nrf52840.dtsi
- Zephyr nRF52 SoC 初期化: https://github.com/zmkfirmware/zephyr/blob/v3.5.0%2Bzmk-fixes/soc/arm/nordic_nrf/nrf52/soc.c
- Zephyr nRF クロック制御: https://github.com/zmkfirmware/zephyr/blob/v3.5.0%2Bzmk-fixes/drivers/clock_control/clock_control_nrf.c
- Zephyr nRF RTC システムタイマ: https://github.com/zmkfirmware/zephyr/blob/v3.5.0%2Bzmk-fixes/drivers/timer/nrf_rtc_timer.c
- Zephyr nRF Flash ドライバ: https://github.com/zmkfirmware/zephyr/blob/v3.5.0%2Bzmk-fixes/drivers/flash/soc_flash_nrf.c
- ZMK バッテリ分圧ドライバ: https://github.com/refil/zmk/blob/adv360-z3.5-2/app/module/drivers/sensor/battery/battery_voltage_divider.c
- Arm Cortex-M4 Technical Reference Manual / ARMv7-M Architecture Reference Manual（developer.arm.com）

## 次のステップ

- [Step 03: Adv360 基板・ピン配置完全解析](./step03_hardware_adv360_board.md) — SoC のピンが基板上で何につながっているかを解析します。
