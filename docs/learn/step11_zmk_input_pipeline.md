# Step 11: ZMK 入力パイプライン ― キースイッチから HID レポートまで

> 前提: [Step10](./step10_zmk_architecture.md)（ZMK アーキテクチャ） / 所要時間目安: 4時間 / 難易度: ★★★★☆

## 学習目標

- `kscan_gpio_matrix` ドライバが、割り込みとスキャンをどのように切り替えて動くかを説明できる
- col2row 配線とインテグレータ型デバウンスの動きを、このボードの実際の値（15ms）を使って計算できる
- (row, col) → キー位置番号への変換（matrix transform と col-offset）を、Advantage360 Pro の 5×20 マトリクス・76 キーで追える
- `keymap.c` がレイヤーを上から順に調べ、`&trans` を透過していく仕組みと、Kinesis フォークの "Fallback to trans" を説明できる
- `keycode_state_changed` → `hid_listener` → `hid.c` → `endpoints` → USB/BLE という最終段の流れを、シーケンス図で描ける

---

## 1. 概念: パイプラインの全体像

キーを 1 回押すと、ファームウェアの中ではおおよそ次の **8 段**の処理が行われます。

| 段 | 処理 | 担当ファイル | 実行コンテキスト |
|---:|------|--------------|------------------|
| 1 | GPIO 割り込み → スキャン予約 | `module/drivers/kscan/kscan_gpio_matrix.c` | ISR |
| 2 | マトリクススキャン + デバウンス | 同上 + `module/lib/zmk_debounce/debounce.c` | システムワークキュー |
| 3 | kscan コールバック → メッセージキュー | `src/physical_layouts.c` | 同上 |
| 4 | (row,col) → position、`position_state_changed` を発行 | `src/matrix_transform.c`、`physical_layouts.c` | 同上 |
| 5 | hold-tap / combo などの前処理 | `behaviors/behavior_hold_tap.c`、`combo.c` | 同上 |
| 6 | レイヤー解決 → ビヘイビア呼び出し | `src/keymap.c`、`src/behavior.c` | 同上 |
| 7 | `&kp` → `keycode_state_changed` → HID レポート更新 | `behavior_key_press.c`、`hid_listener.c`、`hid.c` | 同上 |
| 8 | 送信先を選んで送信 | `endpoints.c` → `usb_hid.c` / `hog.c` | 同上（BLE は送信スレッド経由） |

右側のキーの場合は、段 4 までを右モジュールが行い、BLE で左へ送ります。左側では段 5 から処理が続きます（[Step15](./step15_split_architecture.md)）。

---

## 2. 仕組み: kscan マトリクスドライバ

### 2.1 このボードの配線

[`config/boards/arm/adv360/adv360_left.dts`](../../config/boards/arm/adv360/adv360_left.dts) の定義は次のとおりです。

```dts
kscan0: kscan {
    compatible = "zmk,kscan-gpio-matrix";
    wakeup-source;
    diode-direction = "col2row";
    row-gpios
        = <&gpio1 11 (GPIO_ACTIVE_HIGH | GPIO_PULL_DOWN)>
        , <&gpio1 15 (GPIO_ACTIVE_HIGH | GPIO_PULL_DOWN)>
        , <&gpio0 3  (GPIO_ACTIVE_HIGH | GPIO_PULL_DOWN)>
        , <&gpio1 14 (GPIO_ACTIVE_HIGH | GPIO_PULL_DOWN)>
        , <&gpio1 12 (GPIO_ACTIVE_HIGH | GPIO_PULL_DOWN)>
        ;
    col-gpios
        = <&gpio0 25 GPIO_ACTIVE_HIGH>
        , <&gpio0 11 GPIO_ACTIVE_HIGH>
        ...（全 10 本）
```

- **5 行 × 10 列**のマトリクスが片側ごとにあります。右側（`adv360_right.dts`）も同じ構造ですが、ピンの割り当てが異なります。
- `col2row` は、ダイオードが列から行の向きに付いていることを意味します。つまり **列（col）を出力として順に High にし、行（row）を入力として読む** という方式です。
- 行の入力は `GPIO_PULL_DOWN` で、普段は Low です。押されたキーがある列が High になると、その行も High になります。

ドライバ内では、出力と入力の役割が次のように決まります。

```c
enum kscan_diode_direction { KSCAN_ROW2COL, KSCAN_COL2ROW };

static int state_index_rc(const struct kscan_matrix_config *config, const int row, const int col) {
    return (col * config->rows) + row;
}
static int state_index_io(const struct kscan_matrix_config *config, const int input_idx,
                          const int output_idx) {
    return (config->diode_direction == KSCAN_ROW2COL)
               ? state_index_rc(config, output_idx, input_idx)
               : state_index_rc(config, input_idx, output_idx);
}
```

### 2.2 割り込みモードとスキャンモード

`CONFIG_ZMK_KSCAN_MATRIX_POLLING` が無効（既定）の場合、ドライバは**割り込み駆動**で動きます。

```mermaid
stateDiagram-v2
    [*] --> 待機: kscan_matrix_enable → read → read_end
    待機: 全列 High / 行入力はレベル割り込み有効
    待機 --> スキャン中: 行が High（キー押下）→ ISR
    スキャン中: 割り込み無効 / 全列 Low<br/>列を1本ずつ High にして行を読む
    スキャン中 --> スキャン中: どれかのキーが active<br/>（scan_time += debounce_scan_period_ms）
    スキャン中 --> 待機: 全キーが離されデバウンス完了
```

ISR は、割り込みを止めて「スキャンのワーク」を予約するだけです。

```c
static void kscan_matrix_irq_callback_handler(const struct device *port, struct gpio_callback *cb,
                                              const gpio_port_pins_t pin) {
    ...
    // Disable our interrupts temporarily to avoid re-entry while we scan.
    kscan_matrix_interrupt_disable(data->dev);
    data->scan_time = k_uptime_get();
    k_work_reschedule(&data->work, K_NO_WAIT);
}
```

スキャン本体（`kscan_matrix_read`）は、列を 1 本ずつ High にして全行を読み、結果をデバウンサに渡します。

```c
for (int i = 0; i < config->outputs.len; i++) {          // 出力 = 列（col2row）
    gpio_pin_set_dt(&out_gpio->spec, 1);
    for (int j = 0; j < data->inputs.len; j++) {         // 入力 = 行
        const int index = state_index_io(config, in_gpio->index, out_gpio->index);
        const int active = kscan_gpio_pin_get(in_gpio, &state);
        zmk_debounce_update(&data->matrix_state[index], active,
                            config->debounce_scan_period_ms, &config->debounce_config);
    }
    gpio_pin_set_dt(&out_gpio->spec, 0);
}
// 変化したキーだけコールバック
if (zmk_debounce_get_changed(state)) {
    data->callback(dev, r, c, zmk_debounce_is_pressed(state));
}
```

どれかのキーがまだ active（押されているか、デバウンスの判定中）なら、`kscan_matrix_read_continue()` で `debounce_scan_period_ms`（DT の `debounce-scan-period-ms`、既定 1ms）後に再スキャンします。すべて離されると `kscan_matrix_read_end()` で待機状態に戻ります。
**キーを押している間は約 1ms 周期のポーリング、離すと割り込み待ち**に切り替わるハイブリッド方式で、省電力と応答性を両立しています。

### 2.3 デバウンス（Kinesis フォークは 15ms）

フォークの [`app/module/drivers/kscan/Kconfig`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/module/drivers/kscan/Kconfig) では、既定値が次のように変更されています。

```kconfig
config ZMK_KSCAN_DEBOUNCE_PRESS_MS
    int "Debounce time for key press in milliseconds."
    default 15
config ZMK_KSCAN_DEBOUNCE_RELEASE_MS
    int "Debounce time for key release in milliseconds."
    default 15
```

upstream の既定値は -1 です（-1 のときは DT の `debounce-press-ms`、既定 5ms を使います）。値が 0 以上の場合は、DT の設定より Kconfig の値が優先されます。

```c
#if CONFIG_ZMK_KSCAN_DEBOUNCE_RELEASE_MS >= 0
#define INST_DEBOUNCE_RELEASE_MS(n) CONFIG_ZMK_KSCAN_DEBOUNCE_RELEASE_MS
#else
#define INST_DEBOUNCE_RELEASE_MS(n) \
    DT_INST_PROP_OR(n, debounce_period, DT_INST_PROP(n, debounce_release_ms))
#endif
```

デバウンス処理（[`debounce.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/module/lib/zmk_debounce/debounce.c)）は**インテグレータ方式**です。

```c
void zmk_debounce_update(struct zmk_debounce_state *state, const bool active, const int elapsed_ms,
                         const struct zmk_debounce_config *config) {
    state->changed = false;
    if (active == state->pressed) {          // 現状と同じ → カウンタを減らす
        decrement_counter(state, elapsed_ms);
        return;
    }
    const uint32_t flip_threshold = get_threshold(state, config);
    if (state->counter < flip_threshold) {   // 現状と違う → カウンタを増やす
        increment_counter(state, elapsed_ms);
        return;
    }
    state->pressed = !state->pressed;        // 閾値に達した → 状態を反転
    state->counter = 0;
    state->changed = true;
}
```

**計算例（elapsed_ms=1、threshold=15）**: 押下を検出した最初のスキャンでカウンタは 0→1 になり、以後 1 スキャンごとに 1 ずつ増えます。15 回目のスキャンでカウンタが 15 になり、16 回目のスキャンで「15 < 15 が偽」となって状態が反転します。
つまり、押下が確定するまでに**約 16 スキャン ≒ 15〜16ms** かかります（推定。スケジューラの遅延は含みません）。途中でチャタリングして接点が離れると、カウンタは減っていきます。

> 注意: これは「押してから最短でも約 15ms は HID レポートが出ない」ことを意味します。ゲーム用途などで反応を速くしたい場合は、`adv360_left_defconfig` に `CONFIG_ZMK_KSCAN_DEBOUNCE_PRESS_MS=5` などを追加すると短くできます。ただしチャタリングの危険があるので、要実機確認です。また右側にも同じ設定が必要です（右のキーは右側でデバウンスされます）。

---

## 3. 仕組み: kscan コールバック → position

### 3.1 メッセージキューで受ける

[`app/src/physical_layouts.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/physical_layouts.c) の実装は次のとおりです。

```c
K_MSGQ_DEFINE(physical_layouts_kscan_msgq, sizeof(struct zmk_kscan_event),
              CONFIG_ZMK_KSCAN_EVENT_QUEUE_SIZE, 4);

static void zmk_physical_layout_kscan_callback(const struct device *dev, uint32_t row,
                                               uint32_t column, bool pressed) {
    if (dev != active->kscan) return;
    struct zmk_kscan_event ev = {.row = row, .column = column,
        .state = (pressed ? ZMK_KSCAN_EVENT_STATE_PRESSED : ZMK_KSCAN_EVENT_STATE_RELEASED)};
    k_msgq_put(&physical_layouts_kscan_msgq, &ev, K_NO_WAIT);
    k_work_submit(&msg_processor.work);
}

static void zmk_physical_layouts_kscan_process_msgq(struct k_work *item) {
    struct zmk_kscan_event ev;
    while (k_msgq_get(&physical_layouts_kscan_msgq, &ev, K_NO_WAIT) == 0) {
        bool pressed = (ev.state == ZMK_KSCAN_EVENT_STATE_PRESSED);
        int32_t position = zmk_matrix_transform_row_column_to_position(
            active->matrix_transform, ev.row, ev.column);
        if (position < 0) { LOG_WRN("Not found in transform: ..."); continue; }
        raise_zmk_position_state_changed((struct zmk_position_state_changed){
            .source = ZMK_POSITION_STATE_CHANGE_SOURCE_LOCAL,   // = UINT8_MAX
            .state = pressed, .position = position, .timestamp = k_uptime_get()});
    }
}
```

`timestamp` は、**スキャンした時刻ではなく、キューから取り出した時刻**（`k_uptime_get()`）であることに注意してください。hold-tap の判定は、この時刻を基準に行われます。

### 3.2 matrix transform

[`config/boards/arm/adv360/adv360.dtsi`](../../config/boards/arm/adv360/adv360.dtsi) の定義は次のとおりです。

```dts
matrix_transform0: keymap_transform_0 {
    compatible = "zmk,matrix-transform";
    columns = <20>;
    rows = <5>;
    map = <
RC(4,0) RC(4,1) RC(4,2) RC(4,3) RC(4,4) RC(4,5) RC(4,6)   RC(4,13) RC(4,14) ... RC(4,19)
RC(3,0) ...                                     RC(3,6)   RC(3,13) ...          RC(3,19)
RC(2,0) ... RC(2,6)  RC(2,8) RC(2,9)  RC(2,10) RC(2,11)   RC(2,13) ...          RC(2,19)
RC(1,0) ... RC(1,5)        RC(1,9)    RC(1,10)                     RC(1,14) ... RC(1,19)
RC(0,0) ... RC(0,4)  RC(0,7) RC(0,8) RC(0,9)  RC(0,10) RC(0,11) RC(0,12)  RC(0,15) ... RC(0,19)
    >;
};
```

- `RC(row, col)` は `((row) << 8) + (col)` という 16bit のエンコードです（`dt-bindings/zmk/matrix_transform.h`）。
- `map` に並べた順番が、そのまま**キー位置番号（position）**になります。各行の要素数は **14 + 14 + 18 + 14 + 16 = 76** です。これは `adv360-layouts.dtsi` の `keys` の数（76）とも一致します。
- **キーマップの 1 行目はマトリクスの row 4 に対応します**（電気的な行番号と、見た目の上下が逆になっています）。
- 列 0〜9 が左手側、列 10〜19 が右手側です。

右側では、`adv360_right.dts` が次のように列のオフセットを足しています。

```dts
&matrix_transform0 {
    col-offset = <10>;
};
```

右モジュールの kscan は列 0〜9 を報告しますが、`matrix_transform.c` がそこへ +10 してから表を引きます。

```c
int32_t zmk_matrix_transform_row_column_to_position(zmk_matrix_transform_t mt, uint32_t row,
                                                    uint32_t column) {
    column += mt->col_offset;
    row += mt->row_offset;
    ...
    uint16_t lookup_index = ((row * mt->columns) + column);
    if (lookup_index >= mt->len) return -EINVAL;
    int32_t val = mt->lookup_table[lookup_index];
    if (val == 0) return -EINVAL;        // マトリクス上にキーが存在しない交点
    return val - INDEX_OFFSET;           // INDEX_OFFSET = 1
};
```

逆引き表 `lookup_table` は、コンパイル時に `LISTIFY` マクロで `[row*columns+col] = i+1` という形で作られます（0 を「キーなし」に使うため、+1 して格納しています）。

**計算例**:
- 右側の kscan が row=2, col=3 を報告した場合 → col-offset で col=13 → `RC(2,13)` → map の 3 行目で、左から 18 要素中 12 番目（index 11）→ position = 28 + 11 = **39**
- 左側の row=0, col=9 → `RC(0,9)` → 5 行目の 8 番目（index 7）→ position = 60 + 7 = **67**（Base レイヤーでは `&kp INT4`）

### 3.3 物理レイアウト

`physical_layouts.c` は、`chosen { zmk,physical-layout = &physical_layout0; }` で選ばれたレイアウトの kscan と transform を `active` として保持します。
ZMK Studio はこのレイアウト情報（`adv360-layouts.dtsi` のキー座標）を使って、キーボードの絵を描きます（[Step21](./step21_zmk_studio.md)）。
レイアウトを切り替えると kscan が再設定され、`zmk_physical_layout_selection_changed` が発行されます。

---

## 4. 仕組み: キーマップによるビヘイビア解決

### 4.1 レイヤーを上から順に調べる

[`app/src/keymap.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/keymap.c) の処理は次のとおりです。

```c
int zmk_keymap_position_state_changed(uint8_t source, uint32_t position, bool pressed,
                                      int64_t timestamp) {
    if (pressed) {
        zmk_keymap_active_behavior_layer[position] = _zmk_keymap_layer_state;
    }
    for (int layer_idx = ZMK_KEYMAP_LAYERS_LEN - 1;
         layer_idx >= LAYER_ID_TO_INDEX(_zmk_keymap_layer_default); layer_idx--) {
        zmk_keymap_layer_id_t layer_id = LAYER_INDEX_TO_ID(layer_idx);
        if (layer_id == ZMK_KEYMAP_LAYER_ID_INVAL) continue;
        if (zmk_keymap_layer_active_with_state(layer_id,
                                               zmk_keymap_active_behavior_layer[position])) {
            int ret = zmk_keymap_apply_position_state(source, layer_id, position, pressed, timestamp);
            if (ret > 0) { continue; }          // ZMK_BEHAVIOR_TRANSPARENT(1) → 下のレイヤーへ
            else if (ret < 0) { return ret; }   // エラー
            else { return ret; }                // ZMK_BEHAVIOR_OPAQUE(0) → 確定
        }
    }
    return -ENOTSUP;
}
```

ここで重要なのは、次の 2 点です。

1. **押した瞬間のレイヤー状態を、キー位置ごとに記録しておく**（`zmk_keymap_active_behavior_layer[position]`）。キーを離したときは、その記録を使ってレイヤーを判定します。そのため、`&mo 2` を先に離してから文字キーを離しても、「Fn レイヤーで押したキー」として正しく解放されます。
2. **上位レイヤーから順に調べ、TRANSPARENT が返ったら 1 つ下のレイヤーへ進む**。`&trans` は `ZMK_BEHAVIOR_TRANSPARENT`（=1）を返すだけのビヘイビアです。`&none` は `ZMK_BEHAVIOR_OPAQUE`（=0）を返して何もしません。

> 補足: このリポジトリは Studio 有効でビルドされます（`bin/build.sh` と CI の clique ジョブで `-DCONFIG_ZMK_STUDIO=y`）。そのため `ZMK_KEYMAP_LAYER_REORDERING` が有効になり、「表示上の順番（index）」と「レイヤー ID」が `keymap_layer_orders[]` で対応づけられます。Studio でレイヤーを並べ替えると、優先順位も変わります。

### 4.2 `zmk_behavior_invoke_binding` と "Fallback to trans"

[`app/src/behavior.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/behavior.c) の実装は次のとおりです。

```c
int zmk_behavior_invoke_binding(const struct zmk_behavior_binding *src_binding,
                                struct zmk_behavior_binding_event event, bool pressed) {
    struct zmk_behavior_binding binding = *src_binding;
    const struct device *behavior = zmk_behavior_get_binding(binding.behavior_dev);

    if (!behavior) {
        behavior = (const void *)zmk_behavior_get_binding("TRANS");
        if (!behavior) {
            behavior = (const void *)zmk_behavior_get_binding("trans");
            if (!behavior) {
                LOG_WRN("No behavior assigned to %d on layer %d and no trans found", ...);
                return 1;
            }
        }
    }
    ...
    switch (locality) {
    case BEHAVIOR_LOCALITY_CENTRAL:      return invoke_locally(&binding, event, pressed);
    case BEHAVIOR_LOCALITY_EVENT_SOURCE: /* 押された側（左/右）で実行 */
    case BEHAVIOR_LOCALITY_GLOBAL:       /* 全ペリフェラル + ローカルで実行 */
    }
}
```

upstream では、ビヘイビアが見つからないときは単に `return 1`（透過）します。フォークは、"TRANS"/"trans" という名前のデバイスを探して、それを呼び出すように変更しています。
ただし、ZMK のビヘイビアのデバイス名は `DEVICE_DT_NAME`（`label` プロパティ、なければノード名）です。`&trans` のノードは `trans: transparent { ... }` なので、デバイス名は **"transparent"** になります。そのため、`"TRANS"` や `"trans"` は見つからず、最終的には upstream と同じく `return 1` になる可能性が高いです（**推定**。コードを読んだ結果であり、実機のログでは未確認）。

この「見つからない」状況が起きるのは、主に Studio で設定したキーマップに、ファームウェアに存在しないビヘイビアが含まれている場合などです。

### 4.3 locality（どちらの半分で実行するか）

| locality | 意味 | 該当するビヘイビア（本フォーク） |
|----------|------|----------------------------------|
| CENTRAL（既定） | 左でのみ実行する | `&kp`, `&mo`, `&tog`, `&bt`, `&rgb_ug`★, `&bl`★, `&stp` |
| EVENT_SOURCE | キーが押された側で実行する | `&bootloader`, `&sys_reset` |
| GLOBAL | 全モジュールで実行する | `&ext_power`, `&soft_off` |

★ upstream では GLOBAL ですが、フォークでは CENTRAL に変更されています。右側の LED は、独自の split GATT 特性で同期されます（[Step18](./step18_lighting_kinesis.md)）。

Mod レイヤーの position 20（左）と 21（右）が両方とも `&bootloader` なのは、EVENT_SOURCE によって**押した側のモジュールだけ**がブートローダーに入るからです。

---

## 5. 仕組み: hold-tap / combo の割り込み

キーマップより先に `position_state_changed` を受け取るリスナー（hold-tap、combo）は、イベントを **CAPTURED** して一時的に保留できます（[Step10](./step10_zmk_architecture.md) 4 章）。

- hold-tap は、未決定の hold-tap がある間、他のキーの押下を `copy_raised_zmk_position_state_changed()` で保存します。決定したら `ZMK_EVENT_RAISE_AT(..., behavior_hold_tap)` で**自分自身の位置から**配送し直します。
- このリポジトリのキーマップでは `hm`（homerow_mods）が**定義されているだけで、どのレイヤーでも使われていません**。そのため、実行時には hold-tap は常に「未決定なし → BUBBLE」となり、処理の遅れは発生しません。
- combo は `combos` ノードがないため、`combo.c` 全体が `#if DT_HAS_COMPAT_STATUS_OKAY(DT_DRV_COMPAT)` で無効になり、リスナー自体が存在しません。

---

## 6. 仕組み: behavior queue

マクロ（`&macro_ver` など）は、押下・解放を**時間差で**実行する必要があります。そこで [`behavior_queue.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/behavior_queue.c) の `k_msgq` に `{binding, press/release, wait}` を積み、遅延ワークで 1 件ずつ取り出して `zmk_behavior_invoke_binding` を呼びます。
キューの長さは、フォークで **`CONFIG_ZMK_BEHAVIORS_QUEUE_SIZE=128`**（upstream は 64）に拡張されています。`macro_ver` は 29 キー × (press + release) = 58 件を積むので、64 でも収まりますが、長いマクロを作る場合の余裕になっています。

---

## 7. 仕組み: キーコード → HID レポート → 送信

### 7.1 `&kp` は `keycode_state_changed` を発行するだけ

```c
static int on_keymap_binding_pressed(struct zmk_behavior_binding *binding,
                                     struct zmk_behavior_binding_event event) {
    return raise_zmk_keycode_state_changed_from_encoded(binding->param1, true, event.timestamp);
}
```

`param1` は `keys.h` のエンコード値です。上位 8bit が修飾キー（`LS()` など）、bit16〜23 が usage page、下位 16bit が usage ID です。`zmk_keycode_state_changed_from_encoded()` は、page が 0 なら `HID_USAGE_KEY`（0x07）を補います。また修飾キーを、修飾キー自体の場合は explicit、`LS(A)` のような付加修飾の場合は implicit に振り分けます。

### 7.2 `hid_listener` → `hid.c` → `endpoints`

[`app/src/hid_listener.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/hid_listener.c) の処理は次のとおりです。

```c
static int hid_listener_keycode_pressed(const struct zmk_keycode_state_changed *ev) {
    if (!is_mod(ev->usage_page, ev->keycode) &&
        zmk_hid_is_pressed(ZMK_HID_USAGE(ev->usage_page, ev->keycode))) {
        // 既に押されている同じキー → 一度離したレポートを送る（連打対策）
        zmk_hid_release(...); zmk_endpoints_send_report(ev->usage_page);
    }
    err = zmk_hid_press(ZMK_HID_USAGE(ev->usage_page, ev->keycode));
    explicit_mods_changed = zmk_hid_register_mods(ev->explicit_modifiers);
    implicit_mods_changed = zmk_hid_implicit_modifiers_press(ev->implicit_modifiers);
    ...
    return zmk_endpoints_send_report(ev->usage_page);
}
```

`zmk_hid_press()` は、NKRO の場合、レポート内のビットマップの該当ビットを立てます（`TOGGLE_KEYBOARD(code, 1)` → `keys[code/8] |= 1<<(code%8)`）。
`zmk_endpoints_send_report(HID_USAGE_KEY)` は、現在のエンドポイントに応じて `zmk_usb_hid_send_keyboard_report()` か `zmk_hog_send_keyboard_report()` を呼びます。レポートの中身については [Step13](./step13_usb_hid.md) で詳しく扱います。

**キーが 1 つ押されるたびに 1 つの HID レポートが送られます。** NKRO なので、同時押しの数に上限はありません（ビットマップで 0x00〜0x97 の範囲）。

---

## コードリーディング

### 課題 A: 押下から送信までの関数呼び出しスタック

左手で `A`（position 29）を押した場合の、おおよその呼び出しの連鎖です（推定。各関数はシステムワークキュースレッド上で実行されます）。

```
k_work: kscan_matrix_work_handler
 └ kscan_matrix_read
    └ zmk_physical_layout_kscan_callback      (k_msgq_put + k_work_submit)
k_work: zmk_physical_layouts_kscan_process_msgq
 └ zmk_matrix_transform_row_column_to_position → 29
 └ raise_zmk_position_state_changed
    └ zmk_event_manager_handle_from
       ├ activity_event_listener               BUBBLE
       ├ behavior_hold_tap_listener            BUBBLE（未決定なし）
       ├ behavior_combo_listener               （combos ノードがないため combo.c の中身はコンパイルされない）
       └ keymap_listener
          └ zmk_keymap_position_state_changed
             └ zmk_behavior_invoke_binding(&kp A)
                └ on_keymap_binding_pressed
                   └ raise_zmk_keycode_state_changed
                      ├ ...（caps_word, hold_tap など）
                      └ hid_listener
                         └ zmk_hid_press(0x07_0004)
                         └ zmk_endpoints_send_report(0x07)
                            └ zmk_usb_hid_send_keyboard_report
                               └ hid_int_ep_write → usb_write → usb_dc_ep_write (nRF USBD)
```

### 課題 B: `&none` と `&trans` を比べる

[`behavior_transparent.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/behaviors/behavior_transparent.c) と [`behavior_none.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/behaviors/behavior_none.c) を開いて、`binding_pressed` の戻り値を確認してください。前者は `ZMK_BEHAVIOR_TRANSPARENT`、後者は `ZMK_BEHAVIOR_OPAQUE` を返します。

---

## 図解: シーケンス図

```mermaid
sequenceDiagram
    autonumber
    participant SW as キースイッチ
    participant ISR as GPIO ISR
    participant KS as kscan_gpio_matrix<br/>(sysworkq)
    participant DB as debounce
    participant PL as physical_layouts
    participant MT as matrix_transform
    participant EM as event_manager
    participant KM as keymap.c
    participant BH as &kp
    participant HL as hid_listener
    participant HID as hid.c
    participant EP as endpoints
    participant USB as usb_hid / nRF USBD
    SW->>ISR: 行入力が High（列は全部 High で待機中）
    ISR->>KS: 割り込み無効化 / k_work_reschedule(NO_WAIT)
    loop 1ms ごと（約16回）
        KS->>DB: zmk_debounce_update(active=1, 1ms)
    end
    DB-->>KS: changed=1, pressed=1（約15〜16ms後）
    KS->>PL: callback(dev,row,col,true)
    PL->>PL: k_msgq_put + k_work_submit
    PL->>MT: row,col(+col_offset) → position
    PL->>EM: raise position_state_changed
    EM->>KM: keymap_listener
    KM->>KM: 最上位レイヤーから探索（trans なら下へ）
    KM->>BH: binding_pressed
    BH->>EM: raise keycode_state_changed
    EM->>HL: hid_listener
    HL->>HID: zmk_hid_press（ビット ON）
    HL->>EP: zmk_endpoints_send_report(0x07)
    EP->>USB: hid_int_ep_write(22 バイト)
    USB-->>SW: （次のホストポーリングで送出、bInterval=1ms）
```

### ASCII 図: このボードのマトリクスと position

```
            左モジュール (col 0..9)                         右モジュール (col 10..19, kscan 0..9 + offset 10)
row4: [0][1][2][3][4][5][6]                                  [7][8][9][10][11][12][13]        ← キーマップ1行目
row3: [14]..[19][20]                                         [21][22]..[27]
row2: [28]..[33][34]  [35][36]              [37][38]        [39][40]..[45]
row1: [46]..[51]          [52]              [53]                [54]..[59]
row0: [60]..[64]    [65][66][67]          [68][69][70]          [71]..[75]                    ← 最下段＋親指
```

---

## ハンズオン

### ハンズオン 1: キー位置番号を計算する

[`assets/key-positions.md`](../../assets/key-positions.md) と `adv360.dtsi` の `map` を見比べながら、次の (side, kscan row, kscan col) を position に変換してください。

1. 左, row=4, col=0
2. 右, row=4, col=3
3. 右, row=0, col=2
4. 左, row=2, col=9

<details><summary>解答</summary>

1. RC(4,0) → **0**（`&kp GRAVE`）
2. RC(4,13) → **7**（`&mo 3`）
3. RC(0,12) → **70**（`&kp SPACE`）
4. RC(2,9) → **36**（`&kp LALT`）
</details>

### ハンズオン 2: USB ログで実際の流れを見る

1. ローカルビルドで、左側のみに USB ログを有効にします。`adv360_left_defconfig` を直接編集する代わりに、ビルドコマンドに次を追加します。

   ```bash
   west build -s zmk/app -p -d build/left -b adv360_left -- \
     -DZMK_CONFIG="$(pwd)/config" -DCONFIG_ZMK_USB_LOGGING=y
   ```

2. 書き込み後、シリアルポートを開きます（Linux なら `screen /dev/ttyACM0 115200`、Windows なら TeraTerm で COMx）。
3. キーを押すと、`Row: 2, col: 1, position: 29, pressed: true` → `layer_id: 0 position: 29, binding name: key_press` → `usage_page 0x07 keycode 0x04` のようなログが出ることを確認します。

> 注意: `CONFIG_ZMK_USB_LOGGING` を有効にすると、USB CDC ACM（`select USB_CDC_ACM`）が追加されるため、USB ディスクリプタが変わります。上のコマンドは、`bin/build.sh` から Studio 関連の指定（`-S studio-rpc-usb-uart -DCONFIG_ZMK_STUDIO=y`）を外したものです。Studio と同時に使う場合は、CDC ACM が 2 つ必要になる可能性があるため、要実機確認です。ZMK のログレベルは、`app/Kconfig` で既定値が `ZMK_LOG_LEVEL=4`（DBG）になっているので、`LOG_DBG` も表示されます。詳しいデバッグ方法は [Step20](./step20_debugging.md) を参照してください。

### ハンズオン 3: デバウンスの体感

1. 上記のログを有効にした状態で、キーを素早く連打します。
2. 押下ログと解放ログの時間差（ログのタイムスタンプ）を記録します。
3. `-DCONFIG_ZMK_KSCAN_DEBOUNCE_PRESS_MS=5 -DCONFIG_ZMK_KSCAN_DEBOUNCE_RELEASE_MS=5` でビルドし直して、もう一度比べます。チャタリング（1 回押しただけで 2 文字出る）が起きないか確認してください。

### ハンズオン 4: `&trans` の連鎖を確認する

Fn レイヤー（`&mo 2` で一時的に有効）で `Q`（position 15）を押すと、何が出るでしょうか。`layer_fn` の position 15 は `&trans` なので、Kp レイヤー（無効）を飛ばして Base レイヤーの `&kp Q` になります。ログで `behavior processing to continue to next layer` を確認してください。

---

## 理解度チェック

**Q1.** col2row 配線で、ドライバが出力として駆動するのは行と列のどちらですか。また、割り込み待ちの間、出力はどういう状態になっていますか。

<details><summary>解答</summary>

出力として駆動するのは**列（col）**です。割り込み待ちの間は、**全列を High（active）** にしています。行の入力はレベル割り込みが有効になっていて、どれか 1 つでもキーが押されると、その行が High になって ISR が呼ばれます。
</details>

**Q2.** このボードのデバウンス閾値と、押下が確定するまでのおおよその時間を答えてください。

<details><summary>解答</summary>

フォークの Kconfig の既定値は `ZMK_KSCAN_DEBOUNCE_PRESS_MS=15` / `RELEASE_MS=15` です。スキャン周期は 1ms で、カウンタが 15 に達したあとの次のスキャンで反転するので、**約 15〜16ms** かかります（推定）。
</details>

**Q3.** 右モジュールで kscan が (row=1, col=0) を報告しました。position は何番ですか。

<details><summary>解答</summary>

col-offset 10 を足して RC(1,10) になります。map の 4 行目は RC(1,0..5), RC(1,9), RC(1,10), RC(1,14..19) なので、index 7 です。46+7 = **53** で、Base レイヤーでは `&kp INT1` です。
</details>

**Q4.** `&mo 2` を押しながら F1 キー位置（position 0）を押し、先に `&mo 2` を離してから position 0 を離しました。解放イベントはどのレイヤーのビヘイビアで処理されますか。

<details><summary>解答</summary>

**Fn レイヤー（`&kp F1`）**で処理されます。`keymap.c` は押下時に `zmk_keymap_active_behavior_layer[position]` へ、そのときのレイヤー状態を保存します。解放時はその状態を使ってレイヤーを判定するので、F1 が押されたままになることはありません。
</details>

**Q5.** Kinesis フォークの "Fallback to trans" の変更は、どのような場合に働き、実際にはどのような結果になると考えられますか。

<details><summary>解答</summary>

`zmk_behavior_invoke_binding` でビヘイビアのデバイスが見つからない場合に働きます。"TRANS"、"trans" の順に探しますが、`&trans` のデバイス名は "transparent" なので、どちらも見つからない可能性が高いです。その場合は警告を出して `return 1`（透過）となり、結果は upstream と同じになると推定されます。
</details>

---

## 参考資料

- [app/module/drivers/kscan/kscan_gpio_matrix.c](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/module/drivers/kscan/kscan_gpio_matrix.c)
- [app/module/drivers/kscan/Kconfig](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/module/drivers/kscan/Kconfig)
- [app/module/lib/zmk_debounce/debounce.c](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/module/lib/zmk_debounce/debounce.c)
- [app/src/physical_layouts.c](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/physical_layouts.c)
- [app/src/matrix_transform.c](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/matrix_transform.c)
- [app/src/keymap.c](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/keymap.c)
- [app/src/behavior.c](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/behavior.c)
- [app/src/behavior_queue.c](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/behavior_queue.c)
- [app/src/hid_listener.c](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/hid_listener.c)
- Zephyr GPIO API: [include/zephyr/drivers/gpio.h](https://github.com/zmkfirmware/zephyr/blob/v3.5.0%2Bzmk-fixes/include/zephyr/drivers/gpio.h)
- このリポジトリ: [adv360.dtsi](../../config/boards/arm/adv360/adv360.dtsi)、[adv360_left.dts](../../config/boards/arm/adv360/adv360_left.dts)、[adv360_right.dts](../../config/boards/arm/adv360/adv360_right.dts)、[adv360-layouts.dtsi](../../config/boards/arm/adv360/adv360-layouts.dtsi)、[assets/key-positions.md](../../assets/key-positions.md)
- インテグレータ方式デバウンスの原典: <https://www.kennethkuhn.com/electronics/debounce.c>

---

## 次のステップ

入力がキーマップに届くまでの流れがわかりました。次は、そのキーマップ自体（DT 構文・ビヘイビア・日本語キー）を詳しく読み解きます。
→ [Step 12: キーマップとビヘイビア ― 日本語 JIS 配列の実際](./step12_zmk_keymap_behaviors.md)
