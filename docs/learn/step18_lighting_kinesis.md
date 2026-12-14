# Step 18: ライティング — WS2812 インジケーター、PWM バックライト、Kinesis 独自実装

> 前提: [Step15](./step15_split_architecture.md) / [Step06](./step06_zephyr_devicetree.md) / [Step07](./step07_zephyr_kconfig.md)  
> 所要時間目安: 4〜5 時間  
> 難易度: ★★★★☆

Advantage 360 Pro の左右ユニットには、**フルカラーのインジケーター LED が 3 個ずつ**と**白色バックライト**があります。
このステップでは、次の内容を順に読み解きます。

- 物理層: 電気信号として LED を光らせる仕組み
- ドライバ層: Zephyr の `ws2812_spi` と `pwm_nrfx`
- アプリ層: ZMK の `rgb_underglow.c` と `backlight.c`
- Kinesis フォーク独自の「どの LED が何を表示するか」というロジック

そして、それが左右でどのように同期されているかまで追いかけます。

---

## 学習目標

1. WS2812 の 1 線式プロトコルと、**SPI の MOSI で WS2812 波形を作るトリック**（0x70 / 0x40 @ 4 MHz）のビットタイミングを自分で計算できる。
2. `color-mapping`（GRB 順）、`chain-length = <3>` の意味を Devicetree から説明できる。
3. PWM0（P0.17、周期 10000 ns = 100 kHz）と `pwm-leds` / `led_pwm` ドライバ、ZMK `backlight.c` の輝度計算を追える。
4. Kinesis エフェクト（effect 4）が左右 6 個の LED に表示する内容（レイヤー色、BT プロファイル、接続状態、Caps/Num/Scroll Lock）を表にできる。
5. 32 レイヤー分の色の計算式と、キーマップの `extra1`〜`extra4`（Red/Purple/Cyan/Yellow）の関係を説明できる。
6. `RGB_MEFS_CMD`、`&stp`、split GATT による右側へのミラーリングの流れを説明できる。
7. フォークのコミット（"Disable saving underglow" など）が何を変えたかを理解する。

---

## 1. ハードウェア全体像

まず、ボード定義 [`adv360.dtsi`](../../config/boards/arm/adv360/adv360.dtsi) と [`adv360_pinctrl.dtsi`](../../config/boards/arm/adv360/adv360_pinctrl.dtsi) から、ライティング関連の部分を抜き出します。

```dts
/* adv360.dtsi (抜粋) */
chosen {
    zmk,backlight = &backlight;
    zmk,underglow = &led_strip;
};

backlight: pwmleds {
    compatible = "pwm-leds";
    pwm_led_0 {
        pwms = <&pwm0 0 10000 PWM_POLARITY_NORMAL>;
    };
};

&spi3 {
    compatible = "nordic,nrf-spim";
    status = "okay";
    /* pinctrl 省略 */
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
};
```

| 機能 | nRF52840 周辺機能 | ピン | DT ノード | ZMK 側 chosen |
|------|------------------|------|-----------|---------------|
| RGB インジケーター（3 LED） | SPIM3（MOSI のみ使用） | P0.20 | `led_strip: ws2812@0` | `zmk,underglow` |
| 白色バックライト | PWM0 チャンネル 0 | P0.17 | `backlight: pwmleds` | `zmk,backlight` |
| LED 電源 | GPIO（EXT_POWER） | P0.13 | `zmk,ext-power-generic` | — |

> 補足: 名前は "underglow"（筐体の下側を光らせる LED テープ）ですが、Adv360 Pro ではこれが**キーボード上面の 3 個のインジケーター LED**として使われています。ZMK の汎用サブシステムを、用途を変えて流用しているわけです。

```
                 nRF52840 (左右それぞれ)
   ┌──────────────────────────────────────────────┐
   │  SPIM3 ── MOSI P0.20 ──────────► WS2812 #0 ─► #1 ─► #2   (DIN→DOUT デイジーチェーン)
   │                                                           │
   │  PWM0  ── OUT0 P0.17 ──► (MOSFET 等: 推定) ──► 白色 LED 群(バックライト)
   │                                                           │
   │  GPIO P0.13 (EXT_POWER) ──► LED 電源スイッチ(推定)          │
   └──────────────────────────────────────────────┘
```

> ⚠ 要実機確認: 回路図は公開されていません。そのため、PWM 出力の先にあるドライバ素子の構成や、EXT_POWER が具体的にどの電源を切るのかは**推定**です。

---

## 2. WS2812 プロトコルと SPI トリック

### 2.1 WS2812 の 1 線式プロトコル

WS2812 は、データ線 1 本だけでつながるシリアル LED です。

- 1 ビットは「High パルスの長さ」で 0 / 1 を表します。
  - 短い High → `0`
  - 長い High → `1`
- 1 LED あたり 24 ビット（G8 R8 B8、MSB first）を受け取ります。
- 受け取ったあとのデータは DOUT から次の LED へ転送されます。
- 一定時間以上 Low が続く（リセット）と、受け取った値をラッチして表示します。

Zephyr のバインディング `dts/bindings/led_strip/ws2812.yaml` には、次のタイミング要件が書かれています。

| 記号 | 意味 | バインディング記載 |
|------|------|------------------|
| T0H | 0 ビットの High 時間 | 200〜500 ns |
| T1H | 1 ビットの High 時間 | 550 ns 以上 |
| reset | ラッチ | `reset-delay`（既定 8 µs） |

### 2.2 なぜ SPI を使うのか

ナノ秒単位の波形を GPIO の bit-bang（CPU でピンを直接 High/Low する方式）で作ると、次の問題が起きます。

- 割り込みを禁止しないとタイミングが崩れます。
- 割り込みを禁止すると、今度は BLE スタックのタイミング要求と衝突します。

そこで、**SPI の MOSI をシリアル波形ジェネレータとして使う**トリックを使います。

- WS2812 の 1 ビットを、SPI の 1 バイト（8 クロック）で表します。
- SPIM の EasyDMA がバッファを CPU を介さずに送るので、タイミングがぶれません。

### 2.3 ビットタイミングの導出

`spi-max-frequency = <4000000>` なので、SPI の 1 クロック（1 ビット）は次のようになります。

```
T_spi = 1 / 4 MHz = 250 ns
WS2812 1 ビット = SPI 8 ビット = 8 × 250 ns = 2.0 µs   → 500 kbit/s
```

MSB first（mode 0）で送るため、波形は次のようになります。

```
spi-one-frame = 0x70 = 0b0111_0000
  bit:   0    1    1    1    0    0    0    0
       ____┌────────────────┐_____________________
       250ns│   750 ns High  │      1000 ns Low
       Low  │                │
  → T1H = 3 × 250 = 750 ns  (要件 ≥ 550 ns を満たす)

spi-zero-frame = 0x40 = 0b0100_0000
  bit:   0    1    0    0    0    0    0    0
       ____┌─────┐__________________________________
           │250ns│          1500 ns Low
  → T0H = 1 × 250 = 250 ns  (要件 200〜500 ns を満たす)
```

ポイント:

- **先頭ビットを 0 にする理由**: どちらのフレームも MSB が 0 です。こうすると、直前のバイトの末尾（必ず Low）と次の High の間に必ず Low 区間ができ、立ち上がりエッジがはっきりします。High 区間の長さ（250 ns か 750 ns か）だけが 0 と 1 の違いになります。
- **1 ビットの周期について**: 1 ビットあたり 2.0 µs で、WS2812 の典型値（約 1.25 µs）より遅い設定です。WS2812 は Low 期間の長さには比較的寛容なので、この設定で動作します。Low が数十 µs 以上続くとリセットとみなされますが、2 µs では問題になりません。
- **リセット時間について**: バインディングの `reset-delay` 既定値は 8 µs です。WS2812B の新しいロットではデータシートが 280 µs 以上を要求するものもあります。ただし ZMK はフレームを **50 ms ごと**にしか送らないので、フレーム間の無通信時間が十分なリセットとして働きます（推定。実機波形は §10 のハンズオンで確認してください）。

> 注: 「MOSI が転送の合間に何レベルを保持するか」は SPIM の実装に依存します。nRF SPIM では、転送終了後は最後に出力したビットのレベルを保持すると考えられます。今回のフレームはどちらも LSB 側が 0 なので、Low のまま止まります（推定）。

### 2.4 Zephyr `ws2812_spi.c` を読む

ドライバ: [`drivers/led_strip/ws2812_spi.c`](https://github.com/zmkfirmware/zephyr/blob/v3.5.0%2Bzmk-fixes/drivers/led_strip/ws2812_spi.c)

```c
#define SPI_FRAME_BITS 8
/* ... */
static int ws2812_strip_update_rgb(const struct device *dev,
                                   struct led_rgb *pixels,
                                   size_t num_pixels)
{
    const struct ws2812_spi_cfg *cfg = dev_cfg(dev);
    const uint8_t one = cfg->one_frame, zero = cfg->zero_frame;
    struct spi_buf buf = {
        .buf = cfg->px_buf,
        .len = cfg->px_buf_size,
    };
    /* ... */
    /*
     * Convert pixel data into SPI frames. Each frame has pixel data
     * in color mapping on-wire format (e.g. GRB, GRBW, RGB, etc).
     */
    for (i = 0; i < num_pixels; i++) {
        uint8_t j;

        for (j = 0; j < cfg->num_colors; j++) {
            switch (cfg->color_mapping[j]) {
            /* White channel is not supported by LED strip API. */
            case LED_COLOR_ID_WHITE:
                pixel = 0;
                break;
            case LED_COLOR_ID_RED:
                pixel = pixels[i].r;
                break;
            /* ... GREEN / BLUE も同様 ... */
            default:
                return -EINVAL;
            }
            ws2812_spi_ser(px_buf, pixel, one, zero);
            px_buf += 8;
        }
    }

    rc = spi_write_dt(&cfg->bus, &tx);
    ws2812_reset_delay(cfg->reset_delay);
    return rc;
}
```

`ws2812_spi_ser()` は、1 バイトの色値を MSB から 1 ビットずつ調べ、`one` / `zero` フレームのバイトに展開します。

| 項目 | 値 | 根拠 |
|------|----|------|
| 色数 `num_colors` | 3 | `color-mapping` の要素数 |
| 送信順 | G → R → B | `color-mapping = GREEN, RED, BLUE` |
| 1 LED のバッファ | 3 × 8 = 24 バイト | 色ビット 1 つ = SPI 1 バイト |
| 全体バッファ `px_buf_size` | 24 × 3 = **72 バイト** | `chain-length = 3` |
| 送信時間 | 72 × 8 × 250 ns = **144 µs** | 4 MHz |

ZMK 側は常に `struct led_rgb {r,g,b}` という論理的な RGB で扱います。物理的な GRB 順への並べ替えはドライバが担当します。この役割分担が、Devicetree によるハードウェア抽象化の典型例です（[Step06](./step06_zephyr_devicetree.md)）。

なお `update_channels` API は、このドライバでは実装されていません（`-ENOTSUP`）。

---

## 3. PWM バックライト

### 3.1 nRF52840 PWM と 100 kHz

`pwms = <&pwm0 0 10000 PWM_POLARITY_NORMAL>` の各要素は、`<コントローラ チャンネル 周期[ns] フラグ>` を表します。

ドライバ [`drivers/pwm/pwm_nrfx.c`](https://github.com/zmkfirmware/zephyr/blob/v3.5.0%2Bzmk-fixes/drivers/pwm/pwm_nrfx.c) の処理を追うと、周期は次のように扱われます。

```
PWM クロック = 16 MHz (prescaler 0)
周期 10000 ns × 16 MHz = 160 カウント  ≤ COUNTERTOP 最大 32767
→ prescaler 0 のまま COUNTERTOP = 160 →  PWM 周波数 = 16 MHz / 160 = 100 kHz
```

- 100 kHz は可聴域より十分高いので、コイル鳴きやちらつきの心配はほぼありません。
- 分解能は 160 段階です。
- `pwm_nrfx.c` は duty が 0% または 100% のとき、**PWM ペリフェラルを止めてピンを GPIO として固定**します。それ以外のときは `nrfx_pwm_simple_playback` でシーケンスを再生します。消灯時に PWM を止めるので、省電力になります。
- 極性は、シーケンス値の bit15 で表されます。

### 3.2 `led_pwm` ドライバ

`compatible = "pwm-leds"` に対応するのは Zephyr の [`drivers/led/led_pwm.c`](https://github.com/zmkfirmware/zephyr/blob/v3.5.0%2Bzmk-fixes/drivers/led/led_pwm.c) です。

```c
static int led_pwm_set_brightness(const struct device *dev,
				  uint32_t led, uint8_t value)
{
	const struct led_pwm_config *config = dev->config;
	const struct pwm_dt_spec *dt_led;

	if (led >= config->num_leds || value > 100) {
		return -EINVAL;
	}

	dt_led = &config->led[led];

	return pwm_set_pulse_dt(&config->led[led],
			(uint32_t) ((uint64_t) dt_led->period * value / 100));
}
```

輝度は 0〜100（%）で指定し、`pulse = period × value / 100` という単純な線形変換で PWM のパルス幅になります。

### 3.3 ZMK `backlight.c`

ファイル: [`app/src/backlight.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/backlight.c)

```c
static int zmk_backlight_update(void) {
#if ZMK_BLE_IS_CENTRAL
    zmk_backlight_central_send();   /* フォーク追加: 右側へ輝度と on/off を送る */
#endif
    uint8_t brt = ((zmk_backlight_get_brt() * CONFIG_ZMK_BACKLIGHT_BRT_SCALE) / 100);
    LOG_DBG("Update backlight brightness: %d%%", brt);

    for (int i = 0; i < BACKLIGHT_NUM_LEDS; i++) {
        int rc = led_set_brightness(backlight_dev, i, brt);
        if (rc != 0) {
            LOG_ERR("Failed to update backlight LED %d: %d", i, rc);
            return rc;
        }
    }
    return 0;
}
```

`zmk_backlight_central_send()` は、内部で `zmk_split_bt_update_bl()` を呼んで右側へ値を送ります。

| Kconfig | 値 | 定義場所 |
|---------|----|----------|
| `CONFIG_ZMK_BACKLIGHT_BRT_START` | 20 | [`adv360_left_defconfig`](../../config/boards/arm/adv360/adv360_left_defconfig) |
| `CONFIG_ZMK_BACKLIGHT_BRT_SCALE` | 25（フォークで追加、範囲 0〜100） | `app/Kconfig` |
| `CONFIG_ZMK_BACKLIGHT_BRT_STEP` | 20 | `app/Kconfig.defaults` |
| `CONFIG_ZMK_BACKLIGHT_AUTO_OFF_IDLE` | y | defconfig |

計算例（起動直後）は次のとおりです。

```
論理輝度 20 % × BRT_SCALE 25 / 100 = 5 %
→ pulse = 10000 ns × 5 / 100 = 500 ns (High) / 周期 10 µs
```

`BRT_SCALE` はフォークで追加された項目で、**論理値 100% でも実際の duty は 25%** に抑えられます。発熱と電池消費を抑えるための設計と考えられます（推定）。なお、フォークは上流テスト（`app/tests/backlight/*`）のスナップショットを壊さないよう、テスト用 conf で `CONFIG_ZMK_BACKLIGHT_BRT_SCALE=100` を設定しています。

バックライトの状態は、アンダーグローと違って `settings`（`backlight/state`）に**保存されます**。保存はデバウンスされていて、フォークの `ZMK_SETTINGS_SAVE_DEBOUNCE` 既定値は 29500 ms です（上流は 60000 ms）。

---

## 4. ZMK `rgb_underglow.c` の基本構造

ファイル: [`app/src/rgb_underglow.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/rgb_underglow.c)

```c
enum rgb_underglow_effect {
    UNDERGLOW_EFFECT_SOLID, UNDERGLOW_EFFECT_BREATHE, UNDERGLOW_EFFECT_SPECTRUM, UNDERGLOW_EFFECT_SWIRL, // 0-3
    UNDERGLOW_EFFECT_KINESIS,   // 4  ← フォーク追加
    UNDERGLOW_EFFECT_BATTERY,   // 5  ← フォーク追加
    UNDERGLOW_EFFECT_TEST,      // 6  ← フォーク追加
    UNDERGLOW_EFFECT_NUMBER
};
```

defconfig で `CONFIG_ZMK_RGB_UNDERGLOW_EFF_START=4` が設定されているので、起動時は **Kinesis エフェクト**になります。

### 4.1 タイマ → ワークキュー → SPI

```mermaid
sequenceDiagram
    participant T as k_timer underglow_tick (50ms)
    participant WQ as lowprio work queue
    participant FX as effect_kinesis()
    participant DRV as ws2812_spi
    participant HW as SPIM3/EasyDMA
    T->>WQ: k_work_submit(underglow_tick_work)
    WQ->>FX: zmk_rgb_underglow_tick()
    FX->>FX: pixels[0..2] を計算
    WQ->>DRV: led_strip_update_rgb(pixels, 3)
    DRV->>HW: spi_write_dt (72 bytes, 144 µs)
```

```c
static void zmk_rgb_underglow_tick_handler(struct k_timer *timer) {
    if (!state.on) {
        return;
    }

    k_work_submit_to_queue(zmk_workqueue_lowprio_work_q(), &underglow_tick_work);
}

K_TIMER_DEFINE(underglow_tick, zmk_rgb_underglow_tick_handler, NULL);
```

- タイマのハンドラは ISR コンテキストで動きます。SPI 転送のようなブロッキング処理は ISR ではできないので、**低優先度ワークキューへ処理を委譲**しています（[Step04](./step04_rtos_fundamentals.md) / [Step05](./step05_zephyr_kernel.md)）。
- 周期は `zmk_rgb_underglow_on()` の `k_timer_start(&underglow_tick, K_NO_WAIT, K_MSEC(50))` で決まり、**50 ms = 20 fps** です。

### 4.2 on / off と EXT_POWER

`zmk_rgb_underglow_on()` は次の処理を行います。

1. `ext_power_enable()` で LED 電源を入れる
2. `state.on = true`
3. タイマを開始する
4. central（左）なら `led_data.on = true` にして右側へ送信する

`off()` は逆の順序で処理し、さらに「全ピクセルを 0 にして 1 回送る」ワーク（`underglow_off_work`）を投入します。

`CONFIG_ZMK_RGB_UNDERGLOW_AUTO_OFF_IDLE=y`（左のみ）のときは、`zmk_activity_state_changed` を購読します。アイドルになると消灯し、復帰時には元の状態に戻ります。

> **なぜ右は `AUTO_OFF_IDLE=n` なのか**: 右側の on/off は、左から送られてくる `led_data.on` に従います（§7）。右も独自にアイドル判定をすると、左とずれて食い違う可能性があります。そのため、左に一元化していると考えられます。

---

## 5. Kinesis エフェクト（effect 4）の詳細

ここがこのステップの核心です。

### 5.1 色の定義と輝度スケーリング

```c
#define LED_RGB_SCALING_MULTIPLE (((float)CONFIG_ZMK_RGB_UNDERGLOW_BRT_SCALE) / 250.)

#define LED_RGB(hex)                                                                               \
    ((struct led_rgb){                                                                             \
        r : LED_RGB_SCALING_MULTIPLE * (((hex) & 0xFF0000) >> 16),                                 \
        g : LED_RGB_SCALING_MULTIPLE * (((hex) & 0x00FF00) >> 8),                                  \
        b : LED_RGB_SCALING_MULTIPLE * (((hex) & 0x0000FF) >> 0)                                   \
    })
```

- `CONFIG_ZMK_RGB_UNDERGLOW_BRT_SCALE` は、範囲 0〜100、**既定値 1** です（フォークの `app/Kconfig`）。
- 倍率は `BRT_SCALE / 250` です。既定値 1 なら 0.004 倍で、`0xFF → 1.02 → 1`（`uint8_t` への代入で切り捨て）になります。
- つまり既定値では、各チャネルが **0〜1 / 255** という非常に低い輝度で光ります。インジケーターとしては、これで十分視認できるという判断と思われます（実際の見え方は要実機確認）。
- 最大値 `BRT_SCALE=100` でも倍率は 0.4 倍で、最大 102 / 255 です。
- 副作用: 既定値では、電池残量表示のオレンジ `0xFF8C00` の G 成分（0x8C × 0.004 = 0.56）が 0 に切り捨てられます。そのため **オレンジと赤が同じ色に見えます**（計算上。要実機確認）。
- 関連コミット: 2a4ffd4 "Handle all 32 possible layer colors and correctly handle brightness scaling (#18)"。

> 重要: Kinesis エフェクトは `state.color`（HSB）を一切参照しません。そのため `&rgb_ug RGB_BRI` / `RGB_HUI` などの HSB 操作キーは、**Kinesis エフェクトの色や明るさには効きません**。明るさを変えたい場合は、`BRT_SCALE` を Kconfig で変更します。

### 5.2 レイヤー色テーブルと 32 レイヤー対応

```c
static const struct led_rgb LAYER_COLORS[8] = {
    LED_RGB(0x000000), LED_RGB(0xFFFFFF), LED_RGB(0x0000FF), LED_RGB(0x00FF00),
    LED_RGB(0xFF0000), LED_RGB(0xFF00FF), LED_RGB(0x00FFFF), LED_RGB(0xFFFF00)};

static void zmk_led_layer_to_colors(uint8_t layer, uint8_t *left, uint8_t *right) {
    if (layer < 8) {
        *left = layer;
        *right = layer;
        return;
    }

    *left = 1 + ((layer - 8) / 6);
    *right = 1 + ((layer - 8) % 6);

    if (*left <= *right)
        *right += 1;
}
```

| レイヤー index | キーマップ上の名前（[`adv360.keymap`](../../config/adv360.keymap)） | 色 | 左 LED | 右 LED |
|---|---|---|---|---|
| 0 | `default_layer` (Base) | 黒（消灯） | 0 | 0 |
| 1 | `keypad` | 白 | 1 | 1 |
| 2 | `fn` | 青 | 2 | 2 |
| 3 | `mod` | 緑 | 3 | 3 |
| 4 | `extra1` "Red" | 赤 | 4 | 4 |
| 5 | `extra2` "Purple" | マゼンタ（0xFF00FF） | 5 | 5 |
| 6 | `extra3` "Cyan" | シアン | 6 | 6 |
| 7 | `extra4` "Yellow" | 黄 | 7 | 7 |
| 8 | — | 白 / 青 | 1 | 2 |
| 9 | — | 白 / 緑 | 1 | 3 |
| 13 | — | 白 / 黄 | 1 | 7 |
| 14 | — | 青 / 白 | 2 | 1 |
| 31 | — | 赤 / 黄 | 4 | 7 |

計算例: layer 14 は `left = 1 + 6/6 = 2`、`right = 1 + 6%6 = 1`、`left <= right` ではないので（青, 白）。layer 8 は `left=1`、`right=1` → `left <= right` なので `right=2` で（白, 青）です。

**規則**: 右の色が左と同じになる組み合わせ（＝ layer 0〜7 と区別できない組み合わせ）は飛ばします。黒（0）も使いません。そのため、1 つの左色に対して右色は 6 通りあります。

```
組み合わせ数 = 8 (同色) + 7 色 × 6 = 50 ≥ 32 → ZMK の最大 32 レイヤーを全て区別可能
```

キーマップの `extra1`〜`extra4`（`status = "reserved"`）に付いた `display-name` "Red" / "Purple" / "Cyan" / "Yellow" は、**index 4〜7 の LED 色名とそろえてある**ことが分かります。

`status = "reserved"` のレイヤーは、ファームウェアの通常レイヤー順には含まれません。ZMK Studio で「レイヤー追加」したときに使われる予約枠です（[Step21](./step21_zmk_studio.md)）。

> 注意: 色を決めるのは `zmk_keymap_highest_layer_active()` の戻り値です。これは**レイヤー ID ではなく index（表示順の位置）**です（`keymap.c` で `return LAYER_ID_TO_INDEX(layer_id);`）。Studio でレイヤーを並べ替えたり追加したりすると、色はレイヤーの「中身」ではなく「並び順」に追従します。

### 5.3 各 LED の割り当て

```c
#if ZMK_BLE_IS_CENTRAL
    // leds for central (left) side
    pixels[0] = zmk_get_indicator_color(ZMK_LED_CAPSLOCK_BIT);

    int bt_idx = zmk_ble_active_profile_index();
    if (zmk_ble_active_profile_is_open()) {
        bt_blinking = zmk_kinesis_blink_step(0, 2);
    } else if (!zmk_ble_active_profile_is_connected()) {
        bt_blinking = zmk_kinesis_blink_step(1, 13);
    }
    pixels[1] = (bt_idx < NUM_BT_COLORS && !bt_blinking) ? BT_COLORS[bt_idx] : LED_RGB(0x000000);

    pixels[2] = LAYER_COLORS[layer_color_left];
#else
    // leds for peripheral (right) side
    pixels[2] = zmk_get_indicator_color(ZMK_LED_NUMLOCK_BIT);
    pixels[1] = zmk_get_indicator_color(ZMK_LED_SCROLLLOCK_BIT);
    pixels[0] = LAYER_COLORS[layer_color_right];
    ...
```

| 側 | `pixels[]` | 表示内容 | 色 |
|----|-----------|----------|----|
| 左 | 0 | Caps Lock（HID LED bit1） | `CONFIG_ZMK_RGB_UNDERGLOW_MOD_COLOR`（既定 0xFFFFFF 白） |
| 左 | 1 | BT プロファイル | 0 白 / 1 青 / 2 赤 / 3 緑 / 4 消灯 |
| 左 | 2 | レイヤー（左色） | `LAYER_COLORS[left]` |
| 右 | 0 | レイヤー（右色） | `LAYER_COLORS[right]` |
| 右 | 1 | Scroll Lock（bit2） | `MOD_COLOR` |
| 右 | 2 | Num Lock（bit0） | `MOD_COLOR` |

左右で index の並びが鏡像になっています。物理的にどの LED が `pixels[0]` か（チェーンの先頭がどこにあるか）は、配線依存のため**要実機確認**です。鏡像の並びから、左右とも「外側から内側へ」Lock 系 → レイヤーの順に並ぶよう設計されていると推定できます。

> **注意（CLAUDE.md の記述について）**: CLAUDE.md は `CONFIG_ZMK_RGB_UNDERGLOW_MOD_COLOR` を「修飾キーインジケーター色」と説明しています。しかしフォークの Kconfig の help は "RGB hex color of CAPS/SCROLL/NUM LOCK indicators" で、実際に使われるのも **Lock 系インジケーターの点灯色**です。Shift や Ctrl などの修飾キーの押下状態は表示されません（コミット 99147b9 #19 で追加）。

### 5.4 BT プロファイル表示と点滅

```c
static bool zmk_kinesis_blink_step(uint8_t idx, uint8_t limit) {
    state.animation_step++;
    if (state.animation_step > limit) {
        last_ble_state[idx] = !last_ble_state[idx];
        state.animation_step = 0;
    }
    return !last_ble_state[idx];
}
```

| 状態 | 呼び出し | 反転間隔 | 見え方 |
|------|---------|----------|--------|
| プロファイル未ペアリング（open） | `blink_step(0, 2)` | 3 tick × 50 ms = **150 ms** | 速い点滅 |
| ペアリング済み・未接続 | `blink_step(1, 13)` | 14 tick × 50 ms = **700 ms** | 遅い点滅 |
| 接続中 | — | — | 点灯 |

`BT_COLORS` は 4 色しかありません。そのため **プロファイル 4（`&bt BT_SEL 4`）では LED が消灯**します（`bt_idx < NUM_BT_COLORS` が偽になるため）。関連コミットは 43bfc55 です。

USB 出力中でも、左の LED 1 は「アクティブな BLE プロファイル」の状態を表示し続けます。

### 5.5 右側の Split 接続アラート

```c
    if (!zmk_split_bt_peripheral_is_bonded()) {
        bt_alert = true;
        bt_blinking = zmk_kinesis_blink_step(0, 2);
    } else if (!zmk_split_bt_peripheral_is_connected()) {
        bt_alert = true;
        bt_blinking = zmk_kinesis_blink_step(1, 13);
    }
    if (bt_alert) {
        struct led_rgb color = bt_blinking ? LED_RGB(0x000000) : LED_RGB(0xFF0000);
        for (int i = 0; i < STRIP_NUM_PIXELS; i++)
            pixels[i] = color;
    }
```

- 右が左と**ボンディングされていない**場合は、3 個とも赤で速く点滅します。
- ボンディング済みで**未接続**の場合は、3 個とも赤でゆっくり点滅します（コミット 741ccf7）。

この表示は、左右ペアリングのトラブルを切り分けるときの一番の手掛かりになります（[Step15](./step15_split_architecture.md)）。

### 5.6 Battery エフェクト（effect 5）

```c
static const uint8_t BATTERY_LEVELS[NUM_BATTERY_LEVELS] = {80, 50, 20};
static const struct led_rgb BATTERY_COLORS[NUM_BATTERY_LEVELS + 1] = {
    LED_RGB(0x00FF00), LED_RGB(0xFFFF00), LED_RGB(0xFF8C00), LED_RGB(0xFF0000)};
```

| SoC（`zmk_battery_state_of_charge()`） | 色 |
|------|----|
| ≥ 80 % | 緑 |
| 50〜79 % | 黄 |
| 20〜49 % | オレンジ（既定スケールでは赤と同じに見える。§5.1） |
| < 20 % | 赤 |

右側は自分自身の電池 SoC を表示します。各ハーフはそれぞれ自分の `zmk_battery_state_of_charge()` を読みます。

---

## 6. エフェクトを切り替えるビヘイビア

### 6.1 `RGB_MEFS_CMD`（Momentary Effect Select）

キーマップの Mod レイヤーには、次のバインドがあります。

```dts
&rgb_ug RGB_MEFS_CMD 5
```

フォークの `behavior_rgb_underglow.c` では、このコマンドを次のように処理します。

- **押下時**: 現在のエフェクトを `old_effect` に保存し、`param2`（=5、Battery）を選択します。
- **リリース時**: `old_effect` に戻します。

つまり「**押している間だけ電池残量を表示する**」モーメンタリ動作です。

| 定義（`dt-bindings/zmk/rgb.h`、フォーク） | 値 |
|------|----|
| `RGB_EFS_CMD` | 13（フォーク追加。`RGB_EFS` = 特定エフェクトを選択） |
| `RGB_MEFS_CMD` | 14（フォーク追加） |
| `RGB_COLOR_HSB_CMD` | 15（上流では 13。フォークで後ろへ移動） |
| `RFB_MEFS` | `RGB_MEFS_CMD` の別名（typo のまま残っている） |

> **注意（CLAUDE.md の記述について）**: CLAUDE.md の「`rgb_ug RGB_MEFS_CMD 5`: エフェクト切り替え」という説明は不正確です。正しくは**押している間だけ effect 5（電池残量）を表示し、離すと元のエフェクトに戻る**動作です。

### 6.2 `&stp STP_BAT`

フォークは `behavior_stp_indicators.c`（compatible `zmk,behavior-stp-indicators`、ノード `stp`、表示名 "Battery Level"）も追加しています。

```c
static int on_keymap_binding_pressed(struct zmk_behavior_binding *binding,
                                     struct zmk_behavior_binding_event event) {
    switch (binding->param1) {
    case STP_BAT:
        return zmk_rgb_underglow_select_effect(5);
    }
    return -ENOTSUP;
}

static int on_keymap_binding_released(struct zmk_behavior_binding *binding,
                                      struct zmk_behavior_binding_event event) {
    switch (binding->param1) {
    case STP_BAT:
        return zmk_rgb_underglow_select_effect(4);
    }
    return ZMK_BEHAVIOR_OPAQUE;
}
```

`RGB_MEFS_CMD` との違いは、離したときに戻る先が**固定で effect 4**（Kinesis）である点です。

このリポジトリの `adv360.keymap` は `#include <dt-bindings/zmk/stp.h>` していますが、`&stp` 自体はバインドしていません。

### 6.3 locality の変更

フォークでは、`behavior_rgb_underglow` と `behavior_backlight` の locality を `BEHAVIOR_LOCALITY_GLOBAL` から **`BEHAVIOR_LOCALITY_CENTRAL`** に変更しています。

- 上流 ZMK の GLOBAL は、「全ハーフで同じビヘイビアを実行する」という意味です。
- Kinesis は代わりに「左だけで実行し、結果の状態を専用 GATT で右に送る」方式を採っています（§7）。

---

## 7. 左右同期 — 専用 GATT キャラクタリスティック

### 7.1 データ構造

```c
struct zmk_periph_led {
    uint8_t layer;
    zmk_hid_indicators_t indicators;
    uint8_t effect;
    bool on;
} __packed;
```

| 追加 UUID | 用途 | ペイロード |
|-----------|------|-----------|
| `ZMK_SPLIT_BT_CHAR_UPDATE_LED_UUID`（…0007） | LED 状態 | layer, indicators, effect, on（4 バイト） |
| `ZMK_SPLIT_BT_CHAR_UPDATE_BL_UUID`（…0008） | バックライト | brightness, on |

- どちらも **Write Without Response** で、属性パーミッションは `BT_GATT_PERM_WRITE_ENCRYPT`（暗号化必須）です。
- central 側は送信用のメッセージキュー（深さ 5）と専用ワークキュー（スタック 512）を持ちます。
- 書き込みの前にセキュリティレベル `BT_SECURITY_L2` 以上であることを確認します。
- 送信先は `peripherals[0]` だけです。

### 7.2 シーケンス

```mermaid
sequenceDiagram
    participant K as keymap/HID (左)
    participant L as rgb_underglow (左 central)
    participant C as split central.c
    participant P as split service.c (右)
    participant R as rgb_underglow (右 peripheral)
    K->>L: layer/indicator 変化 (50ms tick で検出)
    L->>L: old_led_data と比較
    L->>C: zmk_split_bt_update_led(&led_data)
    C->>C: k_msgq_put → split_led work
    C->>P: GATT Write w/o Rsp (UUID …0007)
    P->>R: zmk_rgb_underglow_set_periph(led_data)
    R->>R: on/off 反映, current_effect = effect
    Note over R: 次の tick で layer→右色を計算し描画
    Note over L,R: 右が再接続 → zmk_split_peripheral_status_changed<br/>→ 2500ms 後に led_update_work で全状態を再送
```

ポイント:

1. **変化の検出はポーリング方式**です。左の Kinesis エフェクトは 50 ms ごとに `zmk_hid_indicators_get_current_profile()` と `zmk_keymap_highest_layer_active()` を読みます。前回値と違うときだけ送信します。レイヤー変化を表示するまでの遅延は、最大で約 50 ms + BLE 接続間隔です。
2. `on()`、`off()`、`select_effect()` は、変化があり次第すぐに送信します。
3. 右の再接続直後は GATT の discovery が終わっていない可能性があります。そのため、`zmk_split_peripheral_status_changed`（フォーク追加イベント）を受けてから **2.5 秒遅らせて**再送します。バックライトも同様です。
4. 右側の `zmk_rgb_underglow_set_periph()` は、`led_data.on` に合わせて `on()` / `off()` を呼びます。そのため右の点灯状態は左に従います。

---

## 8. 設定を保存しないという設計判断

上流 ZMK の `rgb_underglow.c` は、色、エフェクト、on/off を `settings`（NVS）へ保存します（[Step16](./step16_storage_nvs_settings.md)）。フォークでは、この保存を意図的に無効化しています。

```c
int zmk_rgb_underglow_save_state(void) { return 0; }
```

| コミット | 内容 |
|---------|------|
| 790d762 "Disable saving underglow and bypass loading" | 保存と読み込みを無効化 |
| 09eb586 "Remove flash actions from RGB" | フラッシュ関連のコードを 52 行削除 |
| 0c1fe74 | `ext_power_generic` の settings 保存を削除 |

この判断によって、次のような効果があります（理由は推定です）。

- 起動のたびに `EFF_START=4`（Kinesis エフェクト）+ `ON_START` に戻るので、インジケーターが**必ず使える状態**で起動します。
- 頻繁なフラッシュ書き込みと、それによる寿命消耗を避けられます。
- 左右の状態が保存データの違いで食い違うことがありません。

一方、バックライトは保存されます（§3.3）。この違いは理解しておきましょう。

---

## 9. コードリーディング

| 読む場所 | 注目点 |
|---------|--------|
| [`adv360.dtsi`](../../config/boards/arm/adv360/adv360.dtsi) | `led_strip`、`backlight`、chosen |
| [`adv360_pinctrl.dtsi`](../../config/boards/arm/adv360/adv360_pinctrl.dtsi) | `SPIM_MOSI` P0.20、`PWM_OUT0` P0.17、sleep 時の `low-power-enable` |
| [`adv360_left_defconfig`](../../config/boards/arm/adv360/adv360_left_defconfig) | `RGB_UNDERGLOW_*`、`BACKLIGHT_*`、`ZMK_HID_INDICATORS=y` |
| [`adv360_right_defconfig`](../../config/boards/arm/adv360/adv360_right_defconfig) | `AUTO_OFF_IDLE=n` |
| [`ws2812_spi.c`](https://github.com/zmkfirmware/zephyr/blob/v3.5.0%2Bzmk-fixes/drivers/led_strip/ws2812_spi.c) | `ws2812_spi_ser`、`px_buf_size` |
| [`pwm_nrfx.c`](https://github.com/zmkfirmware/zephyr/blob/v3.5.0%2Bzmk-fixes/drivers/pwm/pwm_nrfx.c) | prescaler の選択、0/100% の特別扱い |
| [`rgb_underglow.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/rgb_underglow.c) | `zmk_rgb_underglow_effect_kinesis`、`set_periph`、listener |
| [`backlight.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/backlight.c) | `BRT_SCALE`、split 送信 |
| [`behavior_rgb_underglow.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/behaviors/behavior_rgb_underglow.c) | `RGB_MEFS_CMD` の press/release |
| [`behavior_stp_indicators.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/behaviors/behavior_stp_indicators.c) | `STP_BAT` |
| [`split/bluetooth/central.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/split/bluetooth/central.c) | `zmk_split_bt_update_led/bl`、discovery |
| [`split/bluetooth/service.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/split/bluetooth/service.c) | LED / BL の write コールバック |

**読み方の課題**: `rgb_underglow.c` の AUTO_OFF_USB ブロック内の `zmk_split_bt_update_led(&led_data);` は `ZMK_BLE_IS_CENTRAL` のガードなしで呼ばれています。右側で `AUTO_OFF_USB=y` にすると何が起きるか予想してください（このリポジトリでは無効）。

### フォークのライティング関連コミット（新しい順、抜粋）

| SHA | 概要 |
|-----|------|
| 548af64 | Send RGB state to peripheral |
| 178f2b2 | Add on state to rgb transmission |
| 0c1fe74 | ext_power の設定保存を削除 |
| 09eb586 | Remove flash actions from RGB |
| 43bfc55 / a31f854 | BT プロファイル色まわりの調整 |
| 99147b9 (#19) | `MOD_COLOR` を Kconfig 化 |
| 2a4ffd4 (#18) | 32 レイヤー色、輝度スケーリング |
| 741ccf7 | 右側の未接続時の赤点滅 |
| 790d762 | Disable saving underglow and bypass loading |
| 09b7420 | feat(lighting): Kinesis lighting functionality（2022-09-13 の起点） |

---

## 図解

### 状態の流れ（全体）

```
 ┌──────── 左 (central) ───────────────────────────┐       ┌──────── 右 (peripheral) ───────┐
 │ keymap layer state ─┐                           │       │                                 │
 │ HID LED report ─────┼─► effect_kinesis (50ms) ──┼─GATT─►│ set_periph() → led_data          │
 │ BLE profile state ──┘    │                      │ 0007  │      │                           │
 │                          ▼                      │       │      ▼                           │
 │                pixels[0]=Caps                   │       │ effect_kinesis (50ms)            │
 │                pixels[1]=BT profile             │       │ pixels[0]=Layer(右色)            │
 │                pixels[2]=Layer(左色)            │       │ pixels[1]=Scroll  pixels[2]=Num  │
 │                          ▼                      │       │      ▼                           │
 │                ws2812_spi → SPIM3 P0.20         │       │ ws2812_spi → SPIM3 P0.20         │
 │ backlight.c → led_pwm → PWM0 P0.17 ─────────────┼─GATT─►│ backlight_update_vals → PWM0     │
 └─────────────────────────────────────────────────┘ 0008  └─────────────────────────────────┘
```

### エフェクト状態遷移

```mermaid
stateDiagram-v2
    [*] --> Kinesis: 起動 (EFF_START=4, ON_START)
    Kinesis --> Battery: RGB_MEFS_CMD 5 押下 / &stp STP_BAT 押下
    Battery --> Kinesis: リリース
    Kinesis --> Off: RGB_TOG / アイドル
    Off --> Kinesis: RGB_TOG / 復帰
    Kinesis --> Solid_Breathe_Spectrum_Swirl: RGB_EFF / RGB_EFR
    Solid_Breathe_Spectrum_Swirl --> Kinesis: RGB_EFF / RGB_EFR
```

---

## ハンズオン

### 演習 1: 机上計算（必須）

1. `spi-max-frequency` を 8 MHz にしたと仮定します。0x70 / 0x40 のままでは T1H / T0H はそれぞれ何 ns になりますか。要件を満たすフレーム値（例: 0x7C / 0x60）を提案してください。
2. `chain-length = <3>` を 10 にすると、`px_buf_size` と 1 回あたりの送信時間はどうなりますか。

### 演習 2: レイヤー色表を作る

`zmk_led_layer_to_colors()` を Python で写経し、0〜31 の全レイヤーの（左色, 右色）を表にしてください。

```python
NAMES = ["off","white","blue","green","red","magenta","cyan","yellow"]
def colors(layer):
    if layer < 8:
        return layer, layer
    l = 1 + (layer - 8) // 6
    r = 1 + (layer - 8) % 6
    if l <= r:
        r += 1
    return l, r
for i in range(32):
    l, r = colors(i)
    print(i, NAMES[l], NAMES[r])
```

重複がないことを `len(set(...)) == 32` で確認しましょう。

### 演習 3: インジケーター色を変更する（ビルド）

Caps Lock 表示を赤、輝度を少し上げる設定を試します。`config/adv360_left_defconfig` を直接書き換える代わりに、ユーザー用の `config/adv360.conf` を作ると管理しやすくなります（[Step22](./step22_capstone_customization.md) 演習 1 参照）。

```ini
# config/adv360.conf （新規作成）
CONFIG_ZMK_RGB_UNDERGLOW_MOD_COLOR=0xFF0000
CONFIG_ZMK_RGB_UNDERGLOW_BRT_SCALE=10
```

`make` でビルドします。CI ログの `.config` 出力（`grep -vE '(^#|^$)' build/left/zephyr/.config`）に反映されていることを確認してください。

注意点:

- `BRT_SCALE` は左右それぞれのビルドでコンパイル時に適用されます。`adv360.conf` は左右両方に読み込まれます。
- 輝度を上げると電池消費が増えます（[Step17](./step17_power_management.md)）。

### 演習 4: ロジックアナライザで WS2812 波形を観測（上級・要実機）

> ⚠ 要実機確認。筐体を開ける作業は保証外になる可能性があります。

P0.20（MOSI）を 24 MHz 以上のサンプリングで観測し、次を確認します。

- High パルスが 250 ns / 750 ns の 2 種類であること
- 72 バイト = 144 µs のバーストが 50 ms ごとに出ていること

### 演習 5: Battery 表示の観察

1. Mod レイヤーで `RGB_MEFS_CMD 5` のキーを押し続けて、左右の色を確認します。離すと Kinesis 表示に戻ることも確認します。
2. 左右の色が違う場合、それは左右の電池残量の差を表しています。

---

## 理解度チェック

**Q1.** SPI 4 MHz で `spi-one-frame = 0x70` のとき、WS2812 の T1H は何 ns ですか。また、先頭ビットを 0 にしている理由は何ですか。

<details><summary>解答</summary>

250 ns × 3 = **750 ns** です。

先頭（MSB）を 0 にすると、各 WS2812 ビットの始まりに必ず Low 区間が入ります。こうすると連続したビットの境界が明確になり、High 区間の長さだけで 0 と 1 を区別できます。

</details>

**Q2.** レイヤー index 20 のとき、左右の LED はそれぞれ何色ですか。

<details><summary>解答</summary>

`left = 1 + 12/6 = 3`、`right = 1 + 12%6 = 1` です。`3 <= 1` は偽なので、`right = 1` のままです。

よって、左は **緑**、右は **白** です。

</details>

**Q3.** 既定設定で `&rgb_ug RGB_BRI` を押しても、インジケーター LED の明るさが変わらないのはなぜですか。

<details><summary>解答</summary>

Kinesis エフェクトは `state.color`（HSB）を参照しません。色はすべて `LED_RGB()` マクロで計算され、明るさはコンパイル時の `CONFIG_ZMK_RGB_UNDERGLOW_BRT_SCALE / 250` で固定されています。

さらに、フォークでは状態の保存も無効化されています。

</details>

**Q4.** 右ユニットの 3 個の LED が全部赤でゆっくり点滅しています。何が起きていますか。

<details><summary>解答</summary>

右（peripheral）は左とボンディング済みですが、**現在接続されていません**（`!zmk_split_bt_peripheral_is_connected()`、700 ms 周期の点滅）。

速い点滅の場合は「未ボンディング」です。

</details>

**Q5.** 左のバックライト輝度を変えたとき、右に反映されるまでの経路を説明してください。また、アンダーグローとの保存動作の違いは何ですか。

<details><summary>解答</summary>

経路は次のとおりです。

1. `behavior_backlight`（CENTRAL locality）→ `backlight.c` の `zmk_backlight_update()` が左の PWM を更新する。
2. 同じ関数が `zmk_split_bt_update_bl()` で、GATT UUID …0008 に brightness と on を Write Without Response で送る。
3. 右の `service.c` が `zmk_backlight_update_vals()` を呼んで、右の PWM を更新する。

保存動作の違い:

- バックライトは `backlight/state` として settings に（約 29.5 秒のデバウンス後に）保存されます。
- アンダーグローは `save_state()` が何もしないので保存されません。

</details>

---

## 参考資料

- リポジトリ: [`config/boards/arm/adv360/adv360.dtsi`](../../config/boards/arm/adv360/adv360.dtsi)、[`config/adv360.keymap`](../../config/adv360.keymap)
- ZMK フォーク: [`app/src/rgb_underglow.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/rgb_underglow.c)、[`app/src/backlight.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/backlight.c)、[`app/Kconfig`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/Kconfig)
- Zephyr: [`ws2812_spi.c`](https://github.com/zmkfirmware/zephyr/blob/v3.5.0%2Bzmk-fixes/drivers/led_strip/ws2812_spi.c)、[`ws2812.yaml`](https://github.com/zmkfirmware/zephyr/blob/v3.5.0%2Bzmk-fixes/dts/bindings/led_strip/ws2812.yaml)、[`led_pwm.c`](https://github.com/zmkfirmware/zephyr/blob/v3.5.0%2Bzmk-fixes/drivers/led/led_pwm.c)、[`pwm_nrfx.c`](https://github.com/zmkfirmware/zephyr/blob/v3.5.0%2Bzmk-fixes/drivers/pwm/pwm_nrfx.c)
- ZMK ドキュメント: [Underglow](https://zmk.dev/docs/features/underglow)、[Backlight](https://zmk.dev/docs/features/backlight)
- nRF52840 Product Specification: SPIM / PWM の章
- Worldsemi WS2812B データシート（タイミング仕様）

---

## 次のステップ

ライトの仕組みが分かったら、次はファームウェアを書き込む仕組みです。UF2 ブートローダー、メモリマップ、`&bootloader` キーの内部動作を学びます。

👉 [Step19: ブートローダーと書き込み](./step19_bootloader_flashing.md)
