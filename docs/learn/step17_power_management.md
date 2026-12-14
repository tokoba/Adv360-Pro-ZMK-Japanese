# Step 17: 電源管理とバッテリー

> 前提: [Step 02](./step02_hardware_nrf52840.md)（nRF52840 の電源系）/ [Step 05](./step05_zephyr_kernel.md)（タイマ・ワークキュー）/ [Step 14](./step14_ble_wireless.md)・[Step 15](./step15_split_architecture.md)（BLE・左右通信）
> 所要時間目安: 4 時間
> 難易度: ★★★☆☆

## 学習目標

- ZMK の `activity.c` が実装する **ACTIVE → IDLE（→ SLEEP）** の状態機械を説明でき、Adv360 Pro では**ディープスリープが無効**であることを Kconfig から確認できる
- IDLE になったときに何が止まるか（RGB、バックライト、バッテリー測定）を、イベントリスナ単位で追跡できる
- `EXT_POWER`（P0.13）による LED 電源の制御と、フォークの変更点を説明できる
- バッテリー電圧が SAADC → 分圧回路 → % 換算 → LED 表示に至る流れを、コードと数式で説明できる
- DCDC、32 kHz 水晶、TX 電力、BLE 接続パラメータが消費電流に与える影響を、定性的に説明できる
- 消費電流の見積もり方法と、PPK2 などを使った実測方法を説明できる

> **本 Step の数値について**: 電流値は nRF52840 Product Specification の代表値や一般的な部品特性による**推定**です。Adv360 Pro の実測値ではありません。Kinesis は回路図を公開していないため、充電 IC やバッテリー容量も**未確認**です。

---

## 1. 全体像: 電力を食うもの

```text
 ┌───────────── 片手のボード（推定構成） ─────────────┐
 │                                                     │
 │  Li-ion バッテリー ──┬──> レギュレータ ──> nRF52840 │  ← CPU / RADIO / SAADC
 │       │              │                  (DCDC 有効) │
 │   100k/100k 分圧 ──> AIN2 (P0.04)                   │  ← 電圧測定
 │                      │                              │
 │                      ├──> [EXT_POWER スイッチ] ──> WS2812 ×3（RGB）
 │                      │        ▲ P0.13                │
 │                      │                              │
 │                      └──> バックライト LED ←── PWM0 (P0.17)
 │                                                     │
 │  キーマトリクス（kscan, wakeup-source）              │
 └─────────────────────────────────────────────────────┘
```

（EXT_POWER スイッチが WS2812 の電源を切る構成は、ZMK の一般的な設計と `rgb_underglow.c` の呼び出しからの**推定**です。回路図による確認はできていません。）

消費の大きい順の目安（推定）:

1. **LED 類**: RGB とバックライト。点灯時は数 mA〜数十 mA。WS2812 は消灯（黒）でも内部回路が待機電流を流すため、電源ごと切るのが効果的です。
2. **無線**: nRF52840 の TX/RX。PS の代表値で、DCDC 有効時に +8 dBm 送信で約 15 mA、受信で数 mA。ただし通信は短時間のバーストなので、**平均値は接続間隔で決まります**。
3. **CPU とその他**: スリープ（System ON、WFI）中は µA オーダー。

---

## 2. activity.c: アクティビティ状態機械

### 2.1 コード

出典: [`app/src/activity.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/activity.c)

```c
#define MAX_IDLE_MS CONFIG_ZMK_IDLE_TIMEOUT

#if IS_ENABLED(CONFIG_ZMK_SLEEP)
#define MAX_SLEEP_MS CONFIG_ZMK_IDLE_SLEEP_TIMEOUT
#endif

static int note_activity(void) {
    activity_last_uptime = k_uptime_get();

    return set_state(ZMK_ACTIVITY_ACTIVE);
}

static int activity_event_listener(const zmk_event_t *eh) { return note_activity(); }

void activity_work_handler(struct k_work *work) {
    int32_t current = k_uptime_get();
    int32_t inactive_time = current - activity_last_uptime;
#if IS_ENABLED(CONFIG_ZMK_SLEEP)
    if (inactive_time > MAX_SLEEP_MS && !is_usb_power_present()) {
        // Put devices in suspend power mode before sleeping
        set_state(ZMK_ACTIVITY_SLEEP);

        if (zmk_pm_suspend_devices() < 0) {
            LOG_ERR("Failed to suspend all the devices");
            zmk_pm_resume_devices();
            return;
        }

        sys_poweroff();
    } else
#endif /* IS_ENABLED(CONFIG_ZMK_SLEEP) */
        if (inactive_time > MAX_IDLE_MS) {
            set_state(ZMK_ACTIVITY_IDLE);
        }
}

K_WORK_DEFINE(activity_work, activity_work_handler);

void activity_expiry_function(struct k_timer *_timer) { k_work_submit(&activity_work); }

K_TIMER_DEFINE(activity_timer, activity_expiry_function, NULL);

static int activity_init(void) {
    activity_last_uptime = k_uptime_get();

    k_timer_start(&activity_timer, K_SECONDS(1), K_SECONDS(1));
    return 0;
}

ZMK_LISTENER(activity, activity_event_listener);
ZMK_SUBSCRIPTION(activity, zmk_position_state_changed);
ZMK_SUBSCRIPTION(activity, zmk_sensor_event);
```

| 行 | 解説 |
|---|---|
| `ZMK_SUBSCRIPTION(activity, zmk_position_state_changed)` | キーの押下・解放イベントを購読する。左手（central）では、右手から届いた位置イベントも同じイベントとして発行されるため、**左手は左右どちらの打鍵でも ACTIVE を維持する**。右手は自分のキーだけ |
| `note_activity()` | 最終操作時刻を更新し、ACTIVE に遷移（状態が変わったときだけイベント発行） |
| `k_timer_start(..., K_SECONDS(1), K_SECONDS(1))` | 1 秒ごとにタイマ割り込み → ワークキューで `activity_work_handler` |
| `inactive_time > MAX_IDLE_MS` | `CONFIG_ZMK_IDLE_TIMEOUT`（既定 **30000 ms**）を超えたら IDLE |
| `#if IS_ENABLED(CONFIG_ZMK_SLEEP)` | ディープスリープの経路。`ZMK_IDLE_SLEEP_TIMEOUT`（既定 900000 ms = 15 分）経過かつ USB 給電なしなら、デバイスをサスペンドして `sys_poweroff()` |
| `set_state()` → `raise_zmk_activity_state_changed` | 他のモジュールはこのイベントを購読して消灯などを行う |

`CONFIG_ZMK_POINTING` が有効なら、入力サブシステム（マウス等）のイベントも活動として扱われます（本ボードには関係しません）。

### 2.2 Adv360 Pro での設定値

| Kconfig | 既定（ZMK） | 本リポジトリ | 結果 |
|---|---|---|---|
| `CONFIG_ZMK_IDLE_TIMEOUT` | 30000 | 指定なし | **30 秒で IDLE** |
| `CONFIG_ZMK_SLEEP` | n | **指定なし**（両 defconfig とも記述なし） | **ディープスリープしない** |
| `CONFIG_ZMK_IDLE_SLEEP_TIMEOUT` | 900000 | （`ZMK_SLEEP` が無効なので無関係） | — |
| `CONFIG_ZMK_PM` | 内部シンボル（`ZMK_SLEEP` → `ZMK_PM_DEVICE_SUSPEND_RESUME` や `ZMK_PM_SOFT_OFF` が select） | 誰も select しない | `app/src/pm.c`（`target_sources_ifdef(CONFIG_ZMK_PM ...)`）はビルドされない |

```mermaid
stateDiagram-v2
    [*] --> ACTIVE: 起動
    ACTIVE --> IDLE: 無操作 > 30 s<br/>(1 秒ごとにチェック)
    IDLE --> ACTIVE: キー押下/解放<br/>(position_state_changed)
    IDLE --> SLEEP: 無操作 > 15 min かつ USB 給電なし<br/>※ CONFIG_ZMK_SLEEP=y のときのみ
    SLEEP --> [*]: sys_poweroff()<br/>(System OFF → wakeup で再起動)
    note right of SLEEP
      Adv360 Pro (本リポジトリ) では
      ZMK_SLEEP 未設定のため到達しない
    end note
```

### 2.3 ディープスリープ（System OFF）を有効にしたら？

nRF52840 の **System OFF** は、RAM 保持なし・クロック停止で µA 以下の待機ができるモードです（PS 記載）。ただし、復帰は**リセットと同じ**（ファームが最初から起動）です。

- 復帰のきっかけには、`kscan` ノードの `wakeup-source` プロパティ（[`adv360.dtsi`](../../config/boards/arm/adv360/adv360.dtsi)）が使われます。ZMK は `zmk_pm_suspend_devices()` の中で、wakeup 可能なデバイスの割り込みを有効にしたまま他を止めます（`app/src/pm.c`）。
- スプリットで System OFF に入ると、BLE 接続が切れます。復帰後は左右の再接続と PC への再接続が必要で、最初のキー入力が失われることがあります。
- 本リポジトリが `ZMK_SLEEP` を有効にしていない理由は、ソースからは分かりません（**未確認**）。上記の使い勝手のトレードオフが考えられます。

試す場合（自己責任）は、左右の defconfig に次を追加します。

```kconfig
CONFIG_ZMK_SLEEP=y
CONFIG_ZMK_IDLE_SLEEP_TIMEOUT=900000
```

> ZMK の `gpio_key_wakeup_trigger`（`zmk,gpio-key-wakeup-trigger`）は、特定キーだけで起こす仕組みです。本ボードの DTS では使われていません。

---

## 3. IDLE で止まるもの

`zmk_activity_state_changed` を購読しているモジュールを、フォーク内で検索した結果です。

| モジュール | Kconfig | IDLE 時の動作 | ACTIVE 復帰時 |
|---|---|---|---|
| `rgb_underglow.c` | `ZMK_RGB_UNDERGLOW_AUTO_OFF_IDLE`（**左 y / 右 n**） | 現在の ON/OFF を記憶して `zmk_rgb_underglow_off()`（→ EXT_POWER OFF、右手へ `on=false` 送信） | 記憶が ON なら `on()` |
| `backlight.c` | `ZMK_BACKLIGHT_AUTO_OFF_IDLE`（**左右 y**） | `state.on = false` → PWM 0 | 前の状態に戻す |
| `battery.c` | 常時 | `k_timer_stop(&battery_timer)`（測定停止） | `zmk_battery_start_reporting()`（即時測定して再開） |

### 3.1 RGB の自動消灯

出典: `rgb_underglow.c` の `rgb_underglow_auto_state()`

```c
static int rgb_underglow_auto_state(bool target_wake_state) {
    static struct rgb_underglow_sleep_state sleep_state = {
        is_awake : true,
        rgb_state_before_sleeping : false
    };

    // wake up event while awake, or sleep event while sleeping -> no-op
    if (target_wake_state == sleep_state.is_awake) {
        return 0;
    }
    sleep_state.is_awake = target_wake_state;

    if (sleep_state.is_awake) {
        if (sleep_state.rgb_state_before_sleeping) {
            return zmk_rgb_underglow_on();
        } else {
            return zmk_rgb_underglow_off();
        }
    } else {
        sleep_state.rgb_state_before_sleeping = state.on;
        return zmk_rgb_underglow_off();
    }
}
```

- 眠る前の `state.on` を `rgb_state_before_sleeping` に記録します。起きたらその状態に戻します。ユーザーが RGB を消していた場合、復帰しても点きません。
- 右手は自動消灯が無効なので、左手の `off()` が送る `led_data.on = false` で消えます（[Step 15](./step15_split_architecture.md) 5.5 節）。

### 3.2 バックライトの自動消灯

```c
static int backlight_auto_state(bool *prev_state, bool new_state) {
    if (state.on == new_state) {
        return 0;
    }
    state.on = new_state && *prev_state;
    *prev_state = !new_state;
    return zmk_backlight_update();
}
```

- `new_state` は「ACTIVE かどうか」です。
- IDLE（`new_state=false`）になると、`state.on = false` にし、`prev_state = true` にします。
- ACTIVE に戻ると、`state.on = true && prev_state` で元に戻ります。
- `zmk_backlight_update()` は central なら右手に状態を送ります。ただしここでは `update_and_save` ではないので、**自動消灯で NVS には書きません**。

---

## 4. EXT_POWER（P0.13）

### 4.1 デバイスツリー

出典: [`config/boards/arm/adv360/adv360.dtsi`](../../config/boards/arm/adv360/adv360.dtsi)

```dts
    EXT_POWER {
            compatible = "zmk,ext-power-generic";
            control-gpios = <&gpio0 13 GPIO_ACTIVE_HIGH>;
        };
```

- `zmk,ext-power-generic` は、GPIO 1 本で外部の電源スイッチを ON/OFF する汎用ドライバです。
- 本家 ZMK の `ZMK_EXT_POWER` は `Kconfig.defaults` で `default y` です。defconfig の `CONFIG_ZMK_RGB_UNDERGLOW_EXT_POWER=y` により、RGB の ON/OFF と連動します。

### 4.2 フォークでの変更点

出典: [`app/src/ext_power_generic.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/ext_power_generic.c)

| 項目 | 本家 ZMK | 本フォーク |
|---|---|---|
| 状態保存 | `ext_power/state` を Settings に保存 | `int ext_power_save_state(void) { return 0; }`（保存しない。コミット 0c1fe74b） |
| 初期化 | 保存値または既定で ON | GPIO を `GPIO_OUTPUT_INACTIVE`（OFF）で初期化し、RGB の ON 処理で有効化 |
| PM アクション | RESUME/SUSPEND | `PM_DEVICE_ACTION_RESUME` → enable、`SUSPEND` → disable（`CONFIG_PM_DEVICE` 時） |

RGB 側の呼び出し（`rgb_underglow.c`）:

| 行 | 関数 | 動作 |
|---|---|---|
| 495 付近 | 初期化 | ON_START なら `ext_power_enable()` |
| 516 付近 | `zmk_rgb_underglow_on()` | `ext_power_enable()` してから描画開始 |
| 551 付近 | `zmk_rgb_underglow_off()` | まず `ext_power_disable()`、続いて消灯描画ワークを投入し、tick タイマを停止。central なら `led_data.on=false` を右手へ送信 |

> バックライト（`backlight.c`）は EXT_POWER を操作しません。PWM のデューティで制御します（`pwms = <&pwm0 0 10000 PWM_POLARITY_NORMAL>` = 周期 10 µs、100 kHz）。

### 4.3 ZMK Studio と PM_DEVICE

左手は Studio 有効でビルドされます（`bin/build.sh`）。Studio の RPC は `PM_DEVICE` を select するため、左手では `ext_power_generic_pm_action()` もビルドに含まれます。ただし `ZMK_SLEEP` が無効なので、`zmk_pm_suspend_devices()` から呼ばれる場面はありません（**推定**。`.config` で確認してください）。

---

## 5. バッテリー測定

### 5.1 ハードウェア定義

```dts
    vbatt: vbatt {
        compatible = "zmk,battery-voltage-divider";
        io-channels = <&adc 2>;
        output-ohms = <100000>;
        full-ohms = <(100000 + 100000)>;
    };
```

`chosen { zmk,battery = &vbatt; }` により、`battery.c` がこのデバイスを使います。

```text
 VBAT ──┬── R1 100kΩ ──┬── R2 100kΩ ── GND
        │              │
        │              └──> AIN2 (SAADC ch2, P0.04) : VBAT / 2
        │
 4.2 V (満充電) → AIN2 = 2.1 V
 3.45 V (0%)     → AIN2 = 1.725 V
```

- 分圧比は `full_ohm / output_ohm = 200k / 100k = 2` です。
- 100 kΩ + 100 kΩ の分圧は常に電流を流します。待機電流の目安は 4.2 V / 200 kΩ ≈ **21 µA** です（計算値）。`power-gpios` で分圧を切る仕組みもドライバにはありますが、本ボードでは使っていません。
- AIN2 = P0.04 は nRF52840 PS のピン割り当てによります。

### 5.2 ドライバ: SAADC から mV と % へ

出典: [`app/module/drivers/sensor/battery/battery_voltage_divider.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/module/drivers/sensor/battery/battery_voltage_divider.c)

```c
    // Read ADC
    rc = adc_read(drv_data->adc, as);
    as->calibrate = false;

    if (rc == 0) {
        int32_t val = drv_data->value.adc_raw;

        adc_raw_to_millivolts(adc_ref_internal(drv_data->adc), drv_data->acc.gain, as->resolution,
                              &val);

        uint16_t millivolts = val * (uint64_t)drv_cfg->full_ohm / drv_cfg->output_ohm;
        LOG_DBG("ADC raw %d ~ %d mV => %d mV", drv_data->value.adc_raw, val, millivolts);
        uint8_t percent = lithium_ion_mv_to_pct(millivolts);
        ...
        drv_data->value.millivolts = millivolts;
        drv_data->value.state_of_charge = percent;
    }
```

| 処理 | 内容 |
|---|---|
| ADC 設定（`bvd_init`） | `CONFIG_ADC_NRFX_SAADC` 時: ゲイン 1/6、内部基準（0.6 V）、取得時間 40 µs、12 bit、オーバーサンプリング 4（2^4 = 16 回平均）、初回のみキャリブレーション |
| 測定範囲 | 0.6 V ÷ (1/6) = 3.6 V フルスケール。AIN2 の最大 2.1 V は範囲内 |
| `adc_raw_to_millivolts` | raw × 600 mV × 6 ÷ 4096（Zephyr の ADC ヘルパ） |
| `× full_ohm / output_ohm` | 分圧を戻す（×2） |
| `lithium_ion_mv_to_pct` | 下記の直線近似 |

```c
uint8_t lithium_ion_mv_to_pct(int16_t bat_mv) {
    if (bat_mv >= 4200) {
        return 100;
    } else if (bat_mv <= 3450) {
        return 0;
    }

    return bat_mv * 2 / 15 - 459;
}
```

計算例:

| VBAT | 計算 | % |
|---|---|---|
| 4200 mV 以上 | — | 100 |
| 3900 mV | 3900 × 2 / 15 − 459 = 520 − 459 | 61 |
| 3700 mV | 493 − 459 | 34 |
| 3450 mV 以下 | — | 0 |

> Li-ion の放電曲線は直線ではありません。そのため、この % は「目安」です。特に 3.7 V 付近の平坦部では、% が急に動くことがあります。

### 5.3 battery.c: 測定周期と通知

出典: [`app/src/battery.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/battery.c)

```c
static void zmk_battery_timer(struct k_timer *timer) {
    k_work_submit_to_queue(zmk_workqueue_lowprio_work_q(), &battery_work);
}

K_TIMER_DEFINE(battery_timer, zmk_battery_timer, NULL);

static void zmk_battery_start_reporting() {
    if (device_is_ready(battery)) {
        k_timer_start(&battery_timer, K_NO_WAIT, K_SECONDS(CONFIG_ZMK_BATTERY_REPORT_INTERVAL));
    }
}
```

| 項目 | 値・動作 |
|---|---|
| 周期 | `CONFIG_ZMK_BATTERY_REPORT_INTERVAL` = **60 秒**（`app/Kconfig.defaults`） |
| 実行場所 | 低優先度ワークキュー（`ZMK_LOW_PRIORITY_WORK_QUEUE`）。キー処理を邪魔しない |
| 取得モード | choice `ZMK_BATTERY_REPORTING_FETCH_MODE` の最初の選択肢 `STATE_OF_CHARGE` が既定。ドライバが計算した % をそのまま使う |
| 変化時 | `raise_zmk_battery_state_changed` を発行。`CONFIG_BT_BAS=y` なら BLE Battery Service も更新 |
| IDLE/SLEEP | タイマ停止。ACTIVE で `K_NO_WAIT`（即時）から再開 |

本リポジトリは `CONFIG_BT_BAS=n`（左 defconfig 58 行）なので、**PC の OS にはバッテリー残量が通知されません**。右手も測定はしますが、`ZMK_SPLIT_BLE_CENTRAL_BATTERY_LEVEL_FETCHING` が無効です。このため右手の値は左手に送られず、右手自身の LED 表示にだけ使われます（[Step 14](./step14_ble_wireless.md) も参照）。

### 5.4 バッテリー表示（Kinesis 拡張）

Mod レイヤーの `&rgb_ug RGB_MEFS_CMD 5`（[`config/adv360.keymap`](../../config/adv360.keymap)）は、エフェクト 5（`UNDERGLOW_EFFECT_BATTERY`）を選びます。

```c
static const struct led_rgb BATTERY_COLORS[NUM_BATTERY_LEVELS + 1] = {
    LED_RGB(0x00FF00), LED_RGB(0xFFFF00), LED_RGB(0xFF8C00), LED_RGB(0xFF0000)};

static void zmk_rgb_underglow_effect_battery() {
    uint8_t soc = zmk_battery_state_of_charge();

    int color = 0;
    for (; color < NUM_BATTERY_LEVELS && soc < BATTERY_LEVELS[color]; color++)
        ;

    struct led_rgb rgb = BATTERY_COLORS[color];
    for (int i = 0; i < STRIP_NUM_PIXELS; i++) {
        pixels[i] = rgb;
    }
}
```

| 残量 | 色 |
|---|---|
| 80% 以上 | 緑 `0x00FF00` |
| 50〜79% | 黄 `0xFFFF00` |
| 20〜49% | 橙 `0xFF8C00` |
| 20% 未満 | 赤 `0xFF0000` |

（しきい値は `BATTERY_LEVELS` 配列 {80, 50, 20} による。）

- この表示はフォークのコミット 3b6527c1 "Improve Advantage360 battery handling code" で入ったものです。**測定方法の変更ではなく、LED 表示の追加・改良**です。
- コミット 2680c7c5 "Add new battery behavior" は `behavior_stp_indicators.c` を追加しました。`STP_BAT` を**押している間**はエフェクト 5、**離すと**エフェクト 4（Kinesis）に戻します。locality は `BEHAVIOR_LOCALITY_CENTRAL` です。
- エフェクト番号は右手にも `led_data.effect` で送られます。右手は**自分の**バッテリー残量で色を決めます。左右で色が違えば、左右の残量が違うということです。

---

## 6. SoC レベルの省電力設定

### 6.1 DCDC コンバータ

出典: [`config/boards/arm/adv360/Kconfig`](../../config/boards/arm/adv360/Kconfig)

```kconfig
config BOARD_ENABLE_DCDC
    bool "Enable DCDC mode"
    select SOC_DCDC_NRF52X
    default y
    depends on BOARD_ADV360_LEFT || BOARD_ADV360_RIGHT
```

Zephyr の `soc/arm/nordic_nrf/nrf52/soc.c` は、`CONFIG_SOC_DCDC_NRF52X` のとき起動時に `nrf_power_dcdcen_set(NRF_POWER, true)` を呼びます。

- nRF52840 の内部レギュレータには、**LDO**（損失大・ノイズ小）と **DC/DC**（効率高）があります。
- 無線動作時のように電流が大きいとき、DC/DC は LDO より大幅に電流を減らせます（PS の電流値は LDO/DCDC で別記載）。
- DC/DC には外付けインダクタが必要です。`default y` にしているので、ボードに実装されていると考えられます（**推定**）。

### 6.2 32 kHz 水晶（LFXO）

```kconfig
# Enable 32kHz crystal
CONFIG_CLOCK_CONTROL_NRF_K32SRC_XTAL=y
CONFIG_CLOCK_CONTROL_NRF_K32SRC_150PPM=y
```

- BLE のスリープ中の時刻管理は 32.768 kHz の低速クロックで行います。
- RC 発振（LFRC）だと精度が悪く（±500 ppm 程度）、定期的な較正が必要です。また、相手の送信を待つ**受信窓（window widening）**が広がり、受信時間＝電流が増えます。
- 水晶（150 ppm 指定）なら受信窓が狭く、**接続維持の平均電流を下げられます**。

### 6.3 TX 電力 +8 dBm

`CONFIG_BT_CTLR_TX_PWR_PLUS_8=y`（両 defconfig）で、nRF52840 の最大送信電力 +8 dBm を使います。

- 利点: 金属机や体による遮蔽、2.4 GHz の混雑に強い。左右間の安定性に効く
- 欠点: 送信時の電流が 0 dBm より大きい（PS 代表値で約 3 倍）
- 平均電流への影響は、送信時間の割合（デューティ）が小さいので、LED に比べれば小さい（推定）

---

## 7. BLE 接続パラメータと消費電流

### 7.1 左右間

[Step 15](./step15_split_architecture.md) のとおり、左右間は interval 7.5 ms / latency 30 / timeout 4 s です。

- **interval 7.5 ms**: central（左手）は 7.5 ms ごとに必ず送信します（1 秒に約 133 回）。
- **latency 30**: peripheral（右手）は、送るデータが無ければ最大 30 回の接続イベントをスキップできます。最長で 7.5 × 31 ≈ **232 ms** に 1 回だけ起きればよくなります。
- キーを押した瞬間は、次の接続イベント（最大 7.5 ms 後）で送れます。応答性と省電力を両立する設定です。

```text
 左手(central) : |▮|▮|▮|▮|▮|▮|▮|▮|▮|▮|▮| ...  7.5 ms ごとに毎回送信
 右手(periph)  : |▮|_|_|_|_| ... |_|▮|    最大30回スキップ（打鍵時は即応答）
                 ←───── 最大 ~232 ms ─────→
```

その結果、**左手のほうが電池を多く消費する構造**です。左手は次をすべて担います。

- 左右間の central（毎イベント送信）
- PC との接続
- スキャン（再接続時）
- USB 接続中の処理

### 7.2 PC との接続

PC との接続では、左手は peripheral です。接続間隔は**ホスト（OS）が決めます**。defconfig の `BT_PERIPHERAL_PREF_*` はコメントアウトされているため、ZMK の既定値（Zephyr 既定）が「希望値」として GAP の PPCP に入ります（[Step 14](./step14_ble_wireless.md)）。実際の値は OS によって異なります（**未確認**）。

---

## 8. 消費電流の見積もり方法（推定）

### 8.1 平均電流の考え方

```text
 I_avg = Σ (I_状態 × その状態の時間割合)

 バッテリー時間 [h] ≈ 容量 [mAh] / I_avg [mA]
```

### 8.2 見積もりの例（すべて仮定）

以下は**計算方法を示すための仮の値**です。実機の値ではありません。

| 項目 | 仮定 | 平均への寄与 |
|---|---|---|
| CPU+RAM 待機（System ON） | 3 µA | 0.003 mA |
| 分圧抵抗 | 4.0 V / 200 kΩ | 0.020 mA |
| 左右リンク（左手側） | 1 イベントあたり 平均 7 mA × 0.3 ms、7.5 ms ごと | 7 × 0.3 / 7.5 ≈ 0.28 mA |
| PC リンク | 1 イベントあたり 7 mA × 0.3 ms、30 ms ごと | ≈ 0.07 mA |
| バックライト | 輝度 20%、点灯時 10 mA と仮定 | 2 mA（点灯中のみ） |
| WS2812 ×3 | 待機 0.6 mA/個 + 点灯分 | 2 mA 以上（点灯中のみ） |

この仮定では次のようになります。

- **LED 消灯時の左手**: 約 0.4 mA
- **LED 点灯時の左手**: 数 mA

**LED が支配的**であることが分かります。IDLE での自動消灯（30 秒）が電池時間に大きく効くのはこのためです。

### 8.3 見積もりの精度を上げるには

1. nRF52840 PS の電流表（TX/RX、CPU、DCDC 有無）を使う
2. Nordic の **Online Power Profiler for BLE**（Web ツール）で、接続間隔・TX 電力・ペイロードから接続イベントの電流を計算する
3. LED は実測する（部品と回路で大きく変わる）

---

## 9. 実測: PPK2 による電流測定

### 9.1 準備

- **Nordic Power Profiler Kit II (PPK2)** と、PC の nRF Connect for Desktop → Power Profiler アプリ
- バッテリーとボードの間に PPK2 を入れる（**Ampere meter モード**）。または、バッテリーを外して PPK2 から給電する（**Source meter モード**、電圧を 3.7〜4.0 V に設定）

> **注意**: Adv360 Pro を分解すると保証を失う可能性があります。また、Li-ion バッテリーの短絡は危険です。コネクタ形状や極性は自分で確認し、自己責任で行ってください。本カリキュラムは分解を推奨しません。

### 9.2 測定シナリオ

| # | シナリオ | 観察ポイント |
|---|---|---|
| 1 | 起動直後（RGB/BL 点灯） | LED 電流の大きさ |
| 2 | 30 秒放置 → IDLE | 自動消灯で電流がどれだけ下がるか（左右で比較） |
| 3 | IDLE 中の波形を拡大 | 7.5 ms 周期のパルス（左手）、間引かれたパルス（右手） |
| 4 | 連続打鍵 | 右手のパルス頻度が上がる |
| 5 | 左手の電源を切る | 右手が広告を繰り返す波形（directed → low duty） |
| 6 | Mod + RGB_TOG で RGB を消す | EXT_POWER OFF による待機電流の減少 |

### 9.3 USB 給電時の注意

USB を挿すと電源経路が変わります（充電回路経由）。この状態では、バッテリー側で測っても正しい消費電流は得られません。測定時は USB を外してください。

---

## 図解: 電源関連のイベントの流れ

```mermaid
sequenceDiagram
    participant T as activity_timer (1s)
    participant A as activity.c
    participant R as rgb_underglow.c (左)
    participant B as backlight.c
    participant Bat as battery.c
    participant E as EXT_POWER (P0.13)
    participant P as 右手
    T->>A: activity_work_handler
    Note over A: inactive > 30s
    A-->>R: activity_state_changed(IDLE)
    R->>R: off() 描画停止
    R->>E: ext_power_disable()
    R->>P: led_data.on=false (UUID 7)
    A-->>B: activity_state_changed(IDLE)
    B->>B: PWM 0
    B->>P: bl on=false (UUID 8)
    A-->>Bat: activity_state_changed(IDLE)
    Bat->>Bat: k_timer_stop
    Note over A: キー押下
    A-->>R: ACTIVE → on() (記憶が ON なら)
    A-->>B: ACTIVE → 元の状態
    A-->>Bat: ACTIVE → 即時測定・再開
```

---

## ハンズオン

### 課題 1: 設定値の確認

```bash
make
grep -E 'CONFIG_ZMK_(IDLE_TIMEOUT|SLEEP|PM|BATTERY_REPORT_INTERVAL|BATTERY_REPORTING_FETCH_MODE_[A-Z_]+|EXT_POWER|RGB_UNDERGLOW_AUTO_OFF_IDLE|BACKLIGHT_AUTO_OFF_IDLE)=|CONFIG_(SOC_DCDC_NRF52X|BT_BAS|PM_DEVICE|BT_CTLR_TX_PWR_PLUS_8)=' build/left/zephyr/.config build/right/zephyr/.config
```

次を確認してください。

- `CONFIG_ZMK_SLEEP` が出力されない（`# CONFIG_ZMK_SLEEP is not set`）
- `CONFIG_ZMK_IDLE_TIMEOUT=30000`
- `CONFIG_SOC_DCDC_NRF52X=y`

### 課題 2: アイドル消灯の観察

1. 左右の LED が点いている状態で、キーボードから手を離してストップウォッチを開始します。
2. 左手の RGB、右手の RGB、左右のバックライトが**いつ・どの順で**消えるかを記録します。
3. 左手のキーだけを 1 分間ときどき押し続け、右手のバックライトの様子を観察します（[Step 15](./step15_split_architecture.md) 5.5 節の検証）。

### 課題 3: 電圧と % の計算

`lithium_ion_mv_to_pct()` で 4100 mV、3800 mV、3500 mV の % を手計算してください。また、それぞれ電池表示（エフェクト 5）が何色になるかも答えてください。

<details><summary>解答</summary>

- 4100 mV: 4100 × 2 / 15 = 546（整数除算）→ 546 − 459 = **87%** → 緑
- 3800 mV: 7600 / 15 = 506 → **47%** → 橙
- 3500 mV: 7000 / 15 = 466 → **7%** → 赤
</details>

### 課題 4: ディープスリープの設計検討

`CONFIG_ZMK_SLEEP=y` を有効にした場合を考えます。

1. 左右それぞれ、どんなとき System OFF に入るか
2. 復帰に何が必要か（`wakeup-source`）
3. 復帰後の再接続でユーザーが体感する遅れ

これらを箇条書きで整理してください。可能なら実際にビルドして試し、元の設定に戻せることも確認してください。

### 課題 5（発展）: 電池時間の見積もり

第 8 節の方法で、「1 日 8 時間使用し、そのうち 2 時間はバックライト点灯、残りは IDLE（LED 消灯）」という条件の 1 日あたりの消費 mAh を見積もってください。仮定値は自分で置き、出典（PS、Online Power Profiler、実測）を明記してください。

---

## 理解度チェック

**Q1.** Adv360 Pro（本リポジトリ）は、無操作が続くとディープスリープ（System OFF）に入るか。根拠を示せ。

<details><summary>解答</summary>

入りません。`activity.c` の SLEEP 遷移と `sys_poweroff()` は `#if IS_ENABLED(CONFIG_ZMK_SLEEP)` の中にあります。両方の defconfig とも `CONFIG_ZMK_SLEEP` を設定しておらず、Kconfig の既定は n です。30 秒（`ZMK_IDLE_TIMEOUT`）で IDLE になるだけです。
</details>

**Q2.** IDLE になったとき、左手で停止・消灯されるものを 3 つ挙げよ。

<details><summary>解答</summary>

1. RGB アンダーグロー（`AUTO_OFF_IDLE=y`。EXT_POWER も OFF、右手にも `on=false` を送信）
2. バックライト（`BACKLIGHT_AUTO_OFF_IDLE=y`）
3. バッテリー測定タイマ（`battery.c` が `k_timer_stop`）
</details>

**Q3.** バッテリー電圧はどう測定され、何秒ごとに更新されるか。

<details><summary>解答</summary>

VBAT を 100 kΩ/100 kΩ で 1/2 に分圧し、SAADC チャンネル 2（AIN2）で測ります。条件はゲイン 1/6、内部基準、12 bit、16 回平均です。結果を mV に変換し、2 倍して VBAT を得ます。`lithium_ion_mv_to_pct()` で % に換算します。更新は `CONFIG_ZMK_BATTERY_REPORT_INTERVAL` の既定 60 秒ごとで、低優先度ワークキューで実行されます。IDLE 中は止まります。
</details>

**Q4.** フォークコミット "Improve Advantage360 battery handling code" は、測定精度を改善したものか。

<details><summary>解答</summary>

いいえ。このコミット（3b6527c1）の中心は、`rgb_underglow.c` のバッテリー表示エフェクト（残量 80/50/20% のしきい値で緑/黄/橙/赤）です。測定は ZMK 標準の `battery_voltage_divider` ドライバと `battery.c` で行います。
</details>

**Q5.** 左右のうち、電池の減りが速いのはどちらと考えられるか。BLE の観点から説明せよ。

<details><summary>解答</summary>

左手と考えられます。左手は左右リンクの central として、7.5 ms ごとの接続イベントで毎回送信します。peripheral の右手はスレーブレイテンシ 30 により、データが無ければ最大 30 イベントをスキップできます。さらに左手は PC との接続と HID 送信も担うため、無線のデューティが大きくなります。ただし LED の点灯時間など他の要因も大きいので、確定には実測が必要です。
</details>

---

## 参考資料

- 本リポジトリ: [`adv360.dtsi`](../../config/boards/arm/adv360/adv360.dtsi)、[`Kconfig`](../../config/boards/arm/adv360/Kconfig)、[`adv360_left_defconfig`](../../config/boards/arm/adv360/adv360_left_defconfig)、[`adv360_right_defconfig`](../../config/boards/arm/adv360/adv360_right_defconfig)、[`adv360.keymap`](../../config/adv360.keymap)
- ZMK フォーク: [`activity.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/activity.c)、[`pm.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/pm.c)、[`battery.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/battery.c)、[`battery_voltage_divider.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/module/drivers/sensor/battery/battery_voltage_divider.c)、[`ext_power_generic.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/ext_power_generic.c)、[`rgb_underglow.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/rgb_underglow.c)、[`backlight.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/backlight.c)、[`behavior_stp_indicators.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/behaviors/behavior_stp_indicators.c)
- Zephyr: [`soc/arm/nordic_nrf/nrf52/soc.c`](https://github.com/zmkfirmware/zephyr/blob/v3.5.0%2Bzmk-fixes/soc/arm/nordic_nrf/nrf52/soc.c)、[`drivers/adc/adc_nrfx_saadc.c`](https://github.com/zmkfirmware/zephyr/blob/v3.5.0%2Bzmk-fixes/drivers/adc/adc_nrfx_saadc.c)
- ZMK ドキュメント: [Power Management](https://zmk.dev/docs/features/low-power-states)、[Battery](https://zmk.dev/docs/features/battery)、[Power 設定](https://zmk.dev/docs/config/power)
- Nordic: nRF52840 Product Specification（POWER / SAADC / RADIO 電流）、[Online Power Profiler for BLE](https://devzone.nordicsemi.com/power/w/opp/2/online-power-profiler-for-bluetooth-le)、Power Profiler Kit II ユーザーガイド

## 次のステップ

- [Step 18: ライティングと Kinesis 拡張](./step18_lighting_kinesis.md) へ進み、RGB エフェクト、レイヤー色、インジケータ LED の実装を詳しく読みます。
