# Step 12: キーマップとビヘイビア ― 日本語 JIS 配列を読み解く

> 前提: [Step11](./step11_zmk_input_pipeline.md)（入力パイプライン） / 所要時間目安: 4時間 / 難易度: ★★★☆☆

## 学習目標

- `config/adv360.keymap` の Devicetree 構文（ノード、`compatible`、`bindings`、`#binding-cells`）を一字ずつ説明できる
- このキーマップで使われているすべてのビヘイビア（`&kp` `&mo` `&tog` `&trans` `&none` `&bt` `&rgb_ug` `&bl` `&bootloader` `&studio_unlock` `&macro_ver` `hm`）の動きと実装場所を答えられる
- hold-tap の 4 つの flavor とタイミングパラメータの違いを、コードを根拠に説明できる
- マクロ・コンボ・条件付きレイヤーの書き方と、このリポジトリで使われているか・いないかを区別できる
- Base レイヤーの 76 キーそれぞれについて、position・HID usage・**JIS 配列の OS で実際に入力される文字**を対応づけられる
- CLAUDE.md の国際キー表を実際のキーマップと照らし合わせ、誤りを指摘できる

---

## 1. 概念: キーマップは「位置 × レイヤー → ビヘイビア」の表

ZMK のキーマップは、**2 次元の表**として考えるとわかりやすくなります。

```
              position 0     position 1   ...  position 75
layer 0 Base  &kp GRAVE      &kp N1       ...  &mo 2
layer 1 Kp    &kp GRAVE      &kp N1       ...  &mo 2
layer 2 Fn    &kp F1         &kp F2       ...  &trans
layer 3 Mod   &none          &bt BT_SEL 0 ...  &none
layer 4..7    (reserved: Red / Purple / Cyan / Yellow)
```

`keymap.c` は、この表を `zmk_keymap[ZMK_KEYMAP_LAYERS_LEN][ZMK_KEYMAP_LEN]`（8 × 76）という C 配列としてコンパイル時に作ります（[Step11](./step11_zmk_input_pipeline.md) 4 章）。
1 つのマスは `struct zmk_behavior_binding { const char *behavior_dev; uint32_t param1; uint32_t param2; }` で、ビヘイビアのデバイス名と最大 2 つの引数を持ちます。

---

## 2. 仕組み: Devicetree 構文

### 2.1 ファイルの骨格

[`config/adv360.keymap`](../../config/adv360.keymap) の冒頭部分です。

```dts
#include <behaviors.dtsi>              // ZMK 標準ビヘイビア（&kp &mo …）を全部定義
#include <dt-bindings/zmk/keys.h>      // GRAVE, INT1 などのキーコード定数
#include <dt-bindings/zmk/bt.h>        // BT_SEL, BT_CLR
#include <dt-bindings/zmk/rgb.h>       // RGB_TOG, RGB_MEFS_CMD
#include <dt-bindings/zmk/stp.h>       // STP_BAT（Kinesis フォーク独自）
#include <dt-bindings/zmk/backlight.h> // BL_TOG, BL_INC
#include <dt-bindings/zmk/pointing.h>  // MB1 など（マウスボタン）

/ {
    behaviors {
      #include "macros.dtsi"           // ユーザーマクロ
      #include "version.dtsi"          // ビルド時に自動生成される macro_ver
      hm: homerow_mods { ... };
    };
    keymap {
        compatible = "zmk,keymap";
        default_layer { display-name = "Base"; bindings = < ... >; };
        layer_keypad  { display-name = "Kp";   bindings = < ... >; };
        layer_fn      { display-name = "Fn";   bindings = < ... >; };
        layer_mod     { display-name = "Mod";  bindings = < ... >; };
        extra1 { display-name = "Red";    status = "reserved"; };
        extra2 { display-name = "Purple"; status = "reserved"; };
        extra3 { display-name = "Cyan";   status = "reserved"; };
        extra4 { display-name = "Yellow"; status = "reserved"; };
    };
};
```

| 構文 | 意味 |
|------|------|
| `hm: homerow_mods { }` | `hm` はラベル（他から `&hm` で参照するための名前）、`homerow_mods` はノード名 |
| `compatible = "..."` | どのドライバ（ビヘイビア実装）と、どの binding YAML を使うかを決める |
| `#binding-cells = <N>` | `&xxx` の後に続く引数の数（0〜2） |
| `bindings = < &kp A  &mo 2 >` | phandle-array 型。`&ラベル` と、そのセル数分の数値が並ぶ |
| `display-name` | Studio やディスプレイに表示する名前 |
| `status = "reserved"` | `okay` ではないので、通常のビルドではレイヤーとして使われない（後述） |

C プリプロセッサが先に実行されるので、`#include` や `#define`、`LS(A)` のようなマクロ関数も使えます（[Step06](./step06_zephyr_devicetree.md)）。

### 2.2 キーコードのエンコード

[`app/include/dt-bindings/zmk/keys.h`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/include/dt-bindings/zmk/keys.h) と `hid_usage_pages.h`、`modifiers.h` を組み合わせると、エンコードは次のようになります。

```
 bit 31..24        23..16        15..0
 ┌────────────┬──────────────┬────────────────┐
 │ 修飾キー    │ usage page    │ usage ID       │
 └────────────┴──────────────┴────────────────┘
 例: &kp INT1        = (0x07 << 16) | 0x87
     &kp LS(N2)      = 0x02000000 | (0x07<<16) | 0x1F   … Left Shift + 2
     &kp C_VOL_UP    = (0x0C << 16) | 0xE9               … Consumer page
```

`LS()` `LC()` `LA()` `LG()` は修飾キーのビットを OR するマクロです。`DQT` は `LS(SINGLE_QUOTE)`、`LBRC` は `LS(LEFT_BRACKET)` として定義されています。**後の 7 章で説明するように、この「US 配列前提の別名」が JIS 配列では問題になります。**

---

## 3. 仕組み: このキーマップで使われているビヘイビア一覧

| 記述 | compatible / ノード（デバイス名） | 引数 | 動作 | locality |
|------|-----------------------------------|------|------|----------|
| `&kp X` | `zmk,behavior-key-press` / `key_press` | 1 | 押下時と解放時に `keycode_state_changed` を発行する | CENTRAL |
| `&mo N` | `zmk,behavior-momentary-layer` / `momentary_layer` | 1 | 押している間だけレイヤー N を有効にする | CENTRAL |
| `&tog N` | `zmk,behavior-toggle-layer` / `toggle_layer` | 1 | 押すたびにレイヤー N の ON/OFF を切り替える | CENTRAL |
| `&trans` | `zmk,behavior-transparent` / `transparent` | 0 | `ZMK_BEHAVIOR_TRANSPARENT` を返し、下のレイヤーへ処理を委ねる | CENTRAL |
| `&none` | `zmk,behavior-none` / `none` | 0 | `ZMK_BEHAVIOR_OPAQUE` を返し、何もしない（下のレイヤーへも進まない） | CENTRAL |
| `&bt CMD [n]` | `zmk,behavior-bluetooth` / `bluetooth` | 2 | BLE プロファイルの選択・削除など（[Step14](./step14_ble_wireless.md)） | CENTRAL |
| `&rgb_ug CMD [n]` | `zmk,behavior-rgb-underglow` / `rgb_ug` | 2 | RGB LED の制御（[Step18](./step18_lighting_kinesis.md)） | **CENTRAL（フォークで変更）** |
| `&bl CMD [n]` | `zmk,behavior-backlight` / `bcklight` | 2 | 白色バックライトの制御 | **CENTRAL（フォークで変更）** |
| `&bootloader` | `zmk,behavior-reset` / `bootload`（`type = <RST_UF2>`） | 0 | UF2 ブートローダーで再起動する（[Step19](./step19_bootloader_flashing.md)） | EVENT_SOURCE |
| `&studio_unlock` | `zmk,behavior-studio-unlock` / `studio_unlock` | 0 | ZMK Studio の RPC ロックを解除する（[Step21](./step21_zmk_studio.md)） | CENTRAL |
| `&macro_ver` | `zmk,behavior-macro` / `macro_ver` | 0 | バージョン文字列を入力する | CENTRAL |
| `&hm MOD KEY` | `zmk,behavior-hold-tap` / `HOMEROW_MODS`（label） | 2 | ホールドで修飾キー、タップで文字（**未使用**） | CENTRAL |

> 補足: `reset.dtsi` には `// Behavior can be invoked on peripherals, so name must be <= 8 characters.` というコメントがあります。ビヘイビアを右モジュールで実行させる場合、split の GATT でデバイス名の文字列を送るため、名前の長さに制限があります。`bootload` や `bcklight` が 8 文字に切り詰められているのはこのためです。

### 3.1 各ビヘイビアの引数定数

| ヘッダ | 定数 |
|--------|------|
| `bt.h` | `BT_CLR 0`, `BT_NXT 1`, `BT_PRV 2`, `BT_SEL 3`, `BT_CLR_ALL 4`, `BT_DISC 5` |
| `rgb.h` | `RGB_TOG_CMD 0` … `RGB_EFS_CMD 13`, `RGB_MEFS_CMD 14`, `RGB_COLOR_HSB_CMD 15`（短縮名 `RGB_MEFS` ではなく、誤字の `#define RFB_MEFS RGB_MEFS_CMD` だけが定義されているので、キーマップでは `RGB_MEFS_CMD` と書くのが安全） |
| `backlight.h` | `BL_ON 0`, `BL_OFF 1`, `BL_TOG 2`, `BL_INC 3`, `BL_DEC 4`, `BL_CYCLE 5`, `BL_SET 6` |
| `stp.h` | `STP_BAT 0`（フォーク独自。このキーマップでは未使用） |
| `reset.h` | `RST_WARM 0`, `RST_COLD 1`, `RST_UF2 0x57` |

`&rgb_ug RGB_MEFS_CMD 5`（Mod レイヤー position 39）は、**押している間だけ**エフェクト 5 に切り替え、離すと元のエフェクトに戻すという、フォークで追加されたモーメンタリ版です。フォークの `rgb_underglow.c` のエフェクト列挙は `SOLID 0, BREATHE 1, SPECTRUM 2, SWIRL 3, KINESIS 4, BATTERY 5, TEST 6` なので、**5 = バッテリー残量表示**になります。

> 注意: CLAUDE.md では `rgb_ug RGB_MEFS_CMD 5` を「エフェクト切り替え」と説明していますが、正確には「押している間だけバッテリー表示エフェクトにする」です。

---

## 4. 仕組み: hold-tap（`hm` の定義）

```dts
hm: homerow_mods {
    compatible = "zmk,behavior-hold-tap";
    label = "HOMEROW_MODS";
    #binding-cells = <2>;
    tapping-term-ms = <200>;
    quick_tap_ms = <175>;
    flavor = "tap-preferred";
    bindings = <&kp>, <&kp>;
};
```

使い方は `&hm LSHFT A` です（ホールドで Left Shift、タップで A）。**ただし、このリポジトリのどのレイヤーでも `&hm` は使われていません**。CLAUDE.md の「ホームローモディファイア対応」は、「定義はあるが、割り当てはしていない」という意味になります。

### 4.1 プロパティ（`zmk,behavior-hold-tap.yaml`）

| プロパティ | 型・既定値 | 意味 |
|-----------|-----------|------|
| `tapping-term-ms` | int | この時間を超えて押し続けると hold と判定する |
| `quick-tap-ms` | int, -1 | 同じキーを直前にタップしてからこの時間内なら、必ず tap にする（キーリピート用） |
| `quick_tap_ms` | int, **deprecated** | 旧名 |
| `require-prior-idle-ms` | int, -1 | 直前の**任意のキー**からこの時間内なら tap にする（タイピング中の誤爆防止） |
| `global-quick-tap` | bool, deprecated | 旧仕様。真なら quick-tap-ms を require-prior-idle として使う |
| `flavor` | enum, 既定 `hold-preferred` | 判定方式（下表） |
| `hold-while-undecided` (`-linger`) | bool | 判定前から hold 側のキーを押しておく |
| `retro-tap` | bool | 他のキーを押さずに tapping-term を超えて離したとき、tap を送る |
| `hold-trigger-key-positions` | array | positional hold-tap。ここに含まれないキーを押した場合は tap にする |
| `hold-trigger-on-release` | bool | positional の判定を、他キーの解放時まで遅らせる |

> 注意: このキーマップは**非推奨の `quick_tap_ms`（アンダースコア）**を使っています。DT のマクロ名では `quick-tap-ms` と `quick_tap_ms` がどちらも `quick_tap_ms` というトークンになるため、`behavior_hold_tap.c` の `DT_INST_PROP(n, quick_tap_ms)` がどちらの値（175 または既定値 -1）を取るかは、生成される `devicetree_generated.h` を見ないと確定できません（**要確認**）。新しく書く場合は `quick-tap-ms` を使いましょう。

### 4.2 flavor ごとの判定（`behavior_hold_tap.c` の `decide_*` 関数）

| イベント | hold-preferred | balanced | tap-preferred | tap-unless-interrupted |
|----------|----------------|----------|---------------|-------------------------|
| 自分のキーを tapping-term 内に離した | TAP | TAP | TAP | TAP |
| tapping-term が経過した（タイマー） | HOLD | HOLD | HOLD | **TAP** |
| 他のキーを押した | **HOLD** | – | – | **HOLD** |
| 他のキーを押して離した | – | **HOLD** | – | – |
| quick-tap / prior-idle の条件に当てはまる | TAP | TAP | TAP | TAP |

（– は「その時点では判定しない」という意味です。）

`hm` は tap-preferred なので、**200ms 経過するまでは、他のキーを押しても判定しません**。そのため、ホームロー修飾を速いタイピングで使うと、修飾が効かずに文字が 2 つ並ぶことがあります（例: Shift+A のつもりが "ab"）。ホームロー修飾には、balanced と `require-prior-idle-ms`、positional hold-tap を組み合わせる設定がよく使われます。

### 4.3 未決定の間に何が起きるか

```mermaid
sequenceDiagram
    participant U as ユーザー
    participant HT as hold-tap listener
    participant KM as keymap / hid
    U->>HT: hm キー押下（position_state_changed）
    HT->>HT: undecided に登録、k_work_schedule(tapping-term)
    U->>HT: 別のキー B 押下
    HT->>HT: CAPTURED（captured_events[] に保存）
    alt 200ms 経過
        HT->>KM: hold 側（&kp LSHFT）押下
        HT->>KM: ZMK_EVENT_RAISE_AT で B を再送 → Shift+B
    else 先に hm を離す
        HT->>KM: tap 側（&kp A）押下・解放
        HT->>KM: B を再送 → "aB" ではなく "ab"
    end
```

同時に未決定でいられる hold-tap は 1 つだけです。また、`CONFIG_ZMK_BEHAVIOR_HOLD_TAP_MAX_HELD=10`、`..._MAX_CAPTURED_EVENTS=40` という上限があります。

---

## 5. 仕組み: マクロ

### 5.1 実行モデル

`zmk,behavior-macro` は、`bindings` を先頭から順に、**behavior queue**（[Step11](./step11_zmk_input_pipeline.md) 6 章）へ「押下（tap-ms 待ち）→ 解放（wait-ms 待ち）」のペアで積みます。

| 設定 | 既定値（`app/Kconfig`） | DT で上書き |
|------|-------------------------|-------------|
| `CONFIG_ZMK_MACRO_DEFAULT_WAIT_MS` | 15 | `wait-ms` |
| `CONFIG_ZMK_MACRO_DEFAULT_TAP_MS` | 30 | `tap-ms` |

制御用の疑似ビヘイビアとして、`&macro_tap`（既定）、`&macro_press`、`&macro_release`、`&macro_pause_for_release`、`&macro_wait_time N`、`&macro_tap_time N`、`&macro_param_1to1` などがあります（`app/dts/behaviors/macros.dtsi`）。

### 5.2 `version.dtsi`（自動生成）

```dts
macro_ver: macro_ver {
    compatible = "zmk,behavior-macro";
    #binding-cells = <0>;
    bindings = <&kp N2>, <&kp N0>, <&kp N2>, <&kp N5>, <&kp N0>, <&kp N6>, <&kp N0>, <&kp N7>,
               <&kp MINUS>, <&kp V>, <&kp N3>, <&kp DOT>, <&kp N0>, <&kp MINUS>,
               <&kp F>, <&kp N6>, <&kp N5>, <&kp E>, <&kp N8>, <&kp A>, <&kp N8>, <&kp MINUS>,
               <&kp C>, <&kp L>, <&kp I>, <&kp Q>, <&kp U>, <&kp E>, <&kp RET>;
};
```

`Mod`+position 50 で `20250607-V3.0-f65e8a8-clique⏎` と入力されます。文字はすべて Shift なしの `&kp` なので、英字は小文字になります（Caps Lock が OFF の場合）。
ここで使われている `-`（MINUS）や `.`（DOT）、数字は、US 配列と JIS 配列で同じ文字になるため、JIS 環境でも正しく表示されます。
このファイルは、ビルド時に CI または `bin/` のスクリプトが生成し直します（[Step09](./step09_build_env_docker_ci.md)）。29 キー × 2（press と release）= 58 件を behavior queue に積みます。

### 5.3 `macros.dtsi` と **JIS での落とし穴**

| マクロ | bindings | US 配列の OS | **JIS 配列の OS** |
|--------|----------|--------------|-------------------|
| `macro_quotes` | `SQT SQT LEFT` | `''` + ← | `::` + ← |
| `macro_dquotes` | `DQT DQT LEFT`（DQT=LS(SQT)） | `""` + ← | `**` + ← |
| `macro_braces` | `LBRC RBRC LEFT` | `{}` + ← | `` `{ `` + ← |
| `macro_parens` | `LPAR RPAR LEFT`（LS(N9) LS(N0)） | `()` + ← | `)` + ←（Shift+0 は JIS では何も出ない） |
| `macro_brackets` | `LBKT RBKT LEFT` | `[]` + ← | `@[` + ← |
| `macro_kinesis` | `LS(K) I N E S I S` | Kinesis | Kinesis |
| `Win_Copy` など | `LC(C)` など | Ctrl+C | Ctrl+C（同じ） |
| `Double_Click` | `&mkp MB1 &mkp MB1` | ダブルクリック | 同じ（`CONFIG_ZMK_POINTING=y`） |

HID は「文字」ではなく「**キーの位置**」を送ります。OS がそれを、自分の配列（US/JIS）で解釈して文字にします。そのため、US 配列の記号を前提にしたマクロは、JIS 配列の OS では別の文字になります。
JIS 配列の OS で `""` を出したい場合は `LS(N2)`、`()` は `LS(N8) LS(N9)`、`{}` は `LS(RBKT) LS(NUHS)` のように、**JIS 配列での刻印位置**で書く必要があります。

> 注意: これらのマクロは定義されていますが、現在のキーマップのどのレイヤーにも割り当てられていません。Studio から割り当てた場合に、上記の問題が起きます。

---

## 6. 仕組み: コンボと条件付きレイヤー（このリポジトリでは未使用）

### 6.1 コンボ

```dts
/ {
    combos {
        compatible = "zmk,combos";
        combo_esc {
            timeout-ms = <50>;           // 既定 50
            key-positions = <15 16>;     // Q + W
            bindings = <&kp ESC>;
            layers = <0>;                // 既定 [-1] = 全レイヤー
            // require-prior-idle-ms, slow-release も指定可
        };
    };
};
```

上限は `CONFIG_ZMK_COMBO_MAX_PRESSED_COMBOS=4`、`..._MAX_COMBOS_PER_KEY=5`、`..._MAX_KEYS_PER_COMBO=4` です。`combo.c` は position イベントを CAPTURE し、timeout 内に組み合わせがそろえばコンボのビヘイビアを実行します。そろわなければ、保留していたイベントを再送します。

### 6.2 条件付きレイヤー

```dts
/ {
    conditional_layers {
        compatible = "zmk,conditional-layers";
        tri_layer {
            if-layers = <1 2>;   // Kp と Fn が両方 ON のとき
            then-layer = <3>;    // Mod を ON にする
        };
    };
};
```

`conditional_layer.c` は `layer_state_changed` を購読して、条件に合えば then-layer を有効・無効にします。

---

## 7. 実物: レイヤー構成と LED の色

### 7.1 8 レイヤーと reserved

`ZMK_KEYMAP_LAYERS_LEN` は `keymap` ノードの**すべての子ノード数**（`DT_FOREACH_CHILD`）なので、8 になります。`keymap.c` では次のように扱われます。

```c
#define KEYMAP_VAR(_name, _opts)                                                    \
    static _opts struct zmk_behavior_binding _name[ZMK_KEYMAP_LAYERS_LEN][ZMK_KEYMAP_LEN] = { \
        COND_CODE_1(IS_ENABLED(CONFIG_ZMK_STUDIO),                                  \
                    (DT_INST_FOREACH_CHILD_SEP(0, TRANSFORMED_LAYER, (, ))),        \
                    (DT_INST_FOREACH_CHILD_STATUS_OKAY_SEP(0, TRANSFORMED_LAYER, (, ))))};
```

- Studio を有効にしたビルド（このリポジトリの左側）では、reserved のノードも空の配列として確保されます。ただし、`load_stock_keymap_layer_ordering()` は `STATUS_OKAY` の子（0〜3）だけを並び順に登録し、残りは `ZMK_KEYMAP_LAYER_ID_INVAL` にします。
  つまり extra1〜4 は「**Studio の "Add Layer" で使うための空き枠**」です。
- 空き枠の bindings は `behavior_dev == NULL` です。Studio でキーを割り当てる前にこのレイヤーが有効になると、ビヘイビアが見つからない状態になり、フォークの "Fallback to trans" の経路（[Step11](./step11_zmk_input_pipeline.md) 4.2）を通ります。

### 7.2 レイヤーの色（Kinesis フォークの `rgb_underglow.c`）

```c
static const struct led_rgb LAYER_COLORS[8] = {
    LED_RGB(0x000000), LED_RGB(0xFFFFFF), LED_RGB(0x0000FF), LED_RGB(0x00FF00),
    LED_RGB(0xFF0000), LED_RGB(0xFF00FF), LED_RGB(0x00FFFF), LED_RGB(0xFFFF00)};
```

| layer | 名前（display-name） | LED の色 |
|------:|---------------------|----------|
| 0 | Base | 消灯 |
| 1 | Kp | 白 |
| 2 | Fn | 青 |
| 3 | Mod | 緑 |
| 4 | Red（extra1） | 赤 |
| 5 | Purple（extra2） | マゼンタ（紫） |
| 6 | Cyan（extra3） | シアン |
| 7 | Yellow（extra4） | 黄 |

**reserved レイヤーの名前は、そのレイヤーが有効になったときに LED が光る色**そのものです。色の判定には `zmk_keymap_highest_layer_active()` の値を使います。
左モジュールでは `pixels[0]` が Caps Lock、`pixels[1]` が BT プロファイル、`pixels[2]` がレイヤー色です。右モジュールでは `pixels[2]` が Num Lock、`pixels[1]` が Scroll Lock、`pixels[0]` がレイヤー色です。
レイヤーが 8 以上の場合は、`left = 1 + (l-8)/6`、`right = 1 + (l-8)%6`（left 以上なら +1）という式で、左右異なる色の組み合わせになります。

---

## 8. 実物: Base レイヤー全 76 キー表（JIS 配列の OS での結果つき）

物理グループは [`assets/key-positions.md`](../../assets/key-positions.md) に基づきます。「JIS の OS での入力」は、Windows / macOS / Linux で日本語 (JIS) キーボード配列を選んでいる場合に、刻印上期待される文字です（OS ごとの違いは [Step13](./step13_usb_hid.md) を参照。要実機確認）。

| pos | 物理 | binding | HID usage | JIS の OS での入力（通常 / Shift） |
|----:|------|---------|-----------|-----------------------------------|
| 0 | 左・最上段 | `&kp GRAVE` | 0x35 | **半角/全角**（漢字キー） |
| 1 | 左・最上段 | `&kp N1` | 0x1E | 1 / ! |
| 2 | 左・最上段 | `&kp N2` | 0x1F | 2 / " |
| 3 | 左・最上段 | `&kp N3` | 0x20 | 3 / # |
| 4 | 左・最上段 | `&kp N4` | 0x21 | 4 / $ |
| 5 | 左・最上段 | `&kp N5` | 0x22 | 5 / % |
| 6 | 左・最上段内側 | `&tog 1` | – | Kp レイヤー ON/OFF（白 LED） |
| 7 | 右・最上段内側 | `&mo 3` | – | 押している間 Mod レイヤー（緑 LED） |
| 8 | 右・最上段 | `&kp N6` | 0x23 | 6 / & |
| 9 | 右・最上段 | `&kp N7` | 0x24 | 7 / ' |
| 10 | 右・最上段 | `&kp N8` | 0x25 | 8 / ( |
| 11 | 右・最上段 | `&kp N9` | 0x26 | 9 / ) |
| 12 | 右・最上段 | `&kp N0` | 0x27 | 0 / （なし） |
| 13 | 右・最上段 | `&kp MINUS` | 0x2D | - / = |
| 14 | 左・上段 | `&kp TAB` | 0x2B | Tab |
| 15–19 | 左・上段 | `&kp Q W E R T` | 0x14,0x1A,0x08,0x15,0x17 | q w e r t |
| 20 | 左・上段内側 | `&none` | – | なし |
| 21 | 右・上段内側 | `&none` | – | なし |
| 22–26 | 右・上段 | `&kp Y U I O P` | 0x1C,0x18,0x0C,0x12,0x13 | y u i o p |
| 27 | 右・上段 | `&kp LEFT_BRACKET` | 0x2F | **@ / `** |
| 28 | 左・中段 | `&kp CAPS` | 0x39 | **英数**（Windows では Shift+英数 = Caps Lock） |
| 29–33 | 左・中段 | `&kp A S D F G` | 0x04,0x16,0x07,0x09,0x0A | a s d f g |
| 34 | 左・中段内側 | `&none` | – | なし |
| 35 | 左親指 | `&kp LCTRL` | 0xE0 | Ctrl |
| 36 | 左親指 | `&kp LALT` | 0xE2 | Alt（mac: Option） |
| 37 | 右親指 | `&kp LGUI` | 0xE3 | Win（mac: Command） |
| 38 | 右親指 | `&kp RCTRL` | 0xE4 | Ctrl |
| 39 | 右・中段内側 | `&none` | – | なし |
| 40–43 | 右・中段 | `&kp H J K L` | 0x0B,0x0D,0x0E,0x0F | h j k l |
| 44 | 右・中段 | `&kp SEMICOLON` | 0x33 | ; / + |
| 45 | 右・中段 | `&kp SINGLE_QUOTE` | 0x34 | **: / \*** |
| 46 | 左・下段 | `&kp LSHFT` | 0xE1 | Shift |
| 47–51 | 左・下段 | `&kp Z X C V B` | 0x1D,0x1B,0x06,0x19,0x05 | z x c v b |
| 52 | 左親指 | `&kp INT2` | 0x88 | **カタカナ/ひらがな/ローマ字** |
| 53 | 右親指 | `&kp INT1` | 0x87 | **\ / _**（「ろ」キー） |
| 54–55 | 右・下段 | `&kp N M` | 0x11,0x10 | n m |
| 56 | 右・下段 | `&kp COMMA` | 0x36 | , / < |
| 57 | 右・下段 | `&kp DOT` | 0x37 | . / > |
| 58 | 右・下段 | `&kp FSLH` | 0x38 | / / ? |
| 59 | 右・下段 | `&kp RSHFT` | 0xE5 | Shift |
| 60 | 左・最下段 | `&mo 2` | – | 押している間 Fn（青 LED） |
| 61 | 左・最下段 | `&kp ESC` | 0x29 | Esc |
| 62 | 左・最下段 | `&kp INT3` | 0x89 | **¥ / \|** |
| 63 | 左・最下段 | `&kp LEFT` | 0x50 | ← |
| 64 | 左・最下段 | `&kp RIGHT` | 0x4F | → |
| 65 | 左親指 | `&kp BSPC` | 0x2A | BackSpace |
| 66 | 左親指 | `&kp DEL` | 0x4C | Delete |
| 67 | 左親指 | `&kp INT4` | 0x8A | **変換** |
| 68 | 右親指 | `&kp INT5` | 0x8B | **無変換** |
| 69 | 右親指 | `&kp ENTER` | 0x28 | Enter |
| 70 | 右親指 | `&kp SPACE` | 0x2C | Space |
| 71 | 右・最下段 | `&kp UP` | 0x52 | ↑ |
| 72 | 右・最下段 | `&kp DOWN` | 0x51 | ↓ |
| 73 | 右・最下段 | `&kp RIGHT_BRACKET` | 0x30 | **[ / {** |
| 74 | 右・最下段 | `&kp NON_US_HASH` | 0x32 | **] / }** |
| 75 | 右・最下段 | `&mo 2` | – | 押している間 Fn（青 LED） |

### 8.1 日本語特有のキーの解説

- **INT1〜INT5（0x87〜0x8B）**: HID Usage Tables で "Keyboard International1〜5" と定義されているキーです。JIS 106/109 キーボードでは、それぞれ「ろ（\\_）」「カタカナ/ひらがな」「¥」「変換」「無変換」に対応します。`keys.h` には `INT_RO`、`INT_KATAKANAHIRAGANA`、`INT_YEN`、`INT_HENKAN`、`INT_MUHENKAN` という別名もあります。
- **NON_US_HASH（0x32）**: US 配列のキーボードには存在しない、ISO/JIS 用のキーです。JIS では Enter の左にある「]}」キーに当たります。
- **GRAVE（0x35）**: US では「`~」ですが、JIS では「半角/全角」キーになります。
- **CAPS（0x39）**: JIS では「英数」キーです。
- **LEFT_BRACKET / RIGHT_BRACKET（0x2F/0x30）**: JIS ではそれぞれ「@`」「[{」になります。
- **EQUAL（0x2E、JIS では「^~」）は Base レイヤーにありません**。Kp レイヤー（`&tog 1`）の position 62 に `&kp EQUAL` があるので、`^` や `~` を入力するには Kp レイヤーに切り替える必要があります。

> これらの usage は 0x67 より大きい（INT1〜5）ため、NKRO の通常レポートには入りません。`CONFIG_ZMK_HID_KEYBOARD_EXTENDED_REPORT=y`（フォーク独自）が必須です（[Step13](./step13_usb_hid.md)）。

### 8.2 他のレイヤーの要点

- **Kp（layer 1、`&tog 1` で ON）**: 右手側がテンキーになります。position 23/24/25 = `KP_N7/8/9`、41/42/43 = `KP_N4/5/6`、55/56/57 = `KP_N1/2/3`、70 = `KP_N0`、73 = `KP_DOT`、58/74 = `KP_ENTER`、9 = `KP_NUM`、11/12/26/44 = `KP_DIVIDE`/`KP_MULTIPLY`/`KP_MINUS`/`KP_PLUS` です。また position 52/53/67/68 = `HOME`/`PG_UP`/`END`/`PG_DN`、position 62 = `EQUAL`（JIS では ^~）です。
- **Fn（layer 2、`&mo 2`）**: 最上段が F1〜F12 で、ほかは `&trans` です。
- **Mod（layer 3、`&mo 3`）**: position 1〜5 が `&bt BT_SEL 0..4`、7 が `&trans`（Base の `&mo 3` と同じ位置）、20/21 が `&bootloader`（左/右）、28 が `&studio_unlock`、37 が `&bt BT_CLR`、39 が `&rgb_ug RGB_MEFS_CMD 5`、50 が `&macro_ver`、69〜72 が `BL_TOG`/`RGB_TOG`/`BL_INC`/`BL_DEC` です。

---

## 9. 実物: CLAUDE.md の国際キー表の検証

| CLAUDE.md の記述 | 実際のキーマップ | 判定 |
|------------------|------------------|------|
| INT1 / 右親指ブロック / バックスラッシュ (\\) | position 53、右親指 | ✅（JIS では「\\ / _」） |
| INT2 / 左親指ブロック / かな/ひらがな/ローマ字 | position 52、左親指 | ✅ |
| INT3 / 左薬指 / パイプ (\|) | position 62、左最下段の 3 番目 | ⚠️ **通常は「¥」、Shift で「\|」** |
| INT4 / 左親指ブロック / 変換 | position 67、左親指 | ✅（一般的な JIS 配列とは左右が逆） |
| INT5 / 右親指ブロック / 無変換 | position 68、右親指 | ✅（同上） |
| LANG5 / 未使用 / 半角/全角 | どのレイヤーにもなし | ⚠️ **半角/全角は実際には position 0 の `&kp GRAVE`（0x35）が担当** |

> 注意（CLAUDE.md の誤り・補足）
> 1. INT3 単独で入力されるのは「¥」です。「|」は Shift+INT3 です。
> 2. 半角/全角キーは LANG5 ではなく GRAVE です。LANG5（0x94）はキーマップで使われていません。
> 3. CLAUDE.md の「NKRO 有効化: `CONFIG_ZMK_HID_KEYBOARD_EXTENDED_REPORT=y`」は不正確です。NKRO 自体は `CONFIG_ZMK_HID_REPORT_TYPE_NKRO=y` で有効になります。EXTENDED_REPORT は、NKRO の範囲を 0x97（LANG8）まで広げるフォーク独自の設定です（[Step13](./step13_usb_hid.md)）。
> 4. CLAUDE.md の「修飾キー: `&lc KEY_NAME`」という書き方はありません。正しくは `&kp LC(KEY)`（修飾付きキー）または `&kp LCTRL` です。
> 5. ブートローダーは「Mod + macro1 / macro3」と書かれていますが、キーマップ上では Mod レイヤーの **position 20（左）/21（右）** です。「macro1/macro3」は Kinesis の刻印名と推定されます（未確認）。

---

## コードリーディング

### 課題 A: `&mo` と `&tog`

[`behavior_momentary_layer.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/behaviors/behavior_momentary_layer.c) と [`behavior_toggle_layer.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/behaviors/behavior_toggle_layer.c) を読み、`zmk_keymap_layer_activate()` / `deactivate()` / `toggle()` がどこで呼ばれているかを確認してください。`&mo` は press で activate、release で deactivate します。

### 課題 B: hold-tap のコンフィグ生成

`behavior_hold_tap.c` の末尾にある `KP_INST(n)` マクロでは、`.quick_tap_ms = DT_INST_PROP(n, quick_tap_ms)` のように DT プロパティを C の構造体に詰めています。また `global-quick-tap` が真の場合は、`require_prior_idle_ms` に `quick_tap_ms` を入れています。

### 課題 C: マクロのキュー投入

[`behavior_macro.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/behaviors/behavior_macro.c) の `queue_macro()` で、`zmk_behavior_queue_add()` が press と release の 2 回呼ばれていることを確認してください。

---

## 図解: ビヘイビア解決の全体像

```mermaid
flowchart TD
    P[position_state_changed] --> HT{hold-tap 未決定?}
    HT -- yes --> CAP[CAPTURED して保留]
    HT -- no --> KM[keymap.c: 最上位の有効レイヤーから]
    KM --> B{binding}
    B -- "&trans" --> NEXT[1つ下のレイヤー]
    NEXT --> B
    B -- "&none" --> STOP[何もしない]
    B -- "&kp X" --> KC[keycode_state_changed → HID]
    B -- "&mo/&tog" --> LS[layer_state_changed → LED 色]
    B -- "&macro_*" --> Q[behavior queue → 時間差で &kp]
    B -- "&bootloader" --> RST[押した側を UF2 で再起動]
    B -- "&bt/&rgb_ug/&bl" --> SYS[左モジュールで実行 / 右へは独自 GATT で同期]
```

---

## ハンズオン

### ハンズオン 1: Base レイヤーで `^` と `~` を入力できるようにする

1. `config/adv360.keymap` の `default_layer` の position 20（左の `&none`）を `&kp EQUAL` に変更する案を考えてください（**このハンズオンでは自分のフォークで試してください**）。
2. CI でビルドして書き込み、JIS 配列の OS で `^` と `Shift+^ = ~` が入力されることを確認します。

### ハンズオン 2: JIS 向けの括弧マクロを書く

`macro_parens_jis` を書いてみましょう。

<details><summary>解答例</summary>

```dts
macro_parens_jis: macro_parens_jis {
    compatible = "zmk,behavior-macro";
    #binding-cells = <0>;
    bindings = <&kp LS(N8)>, <&kp LS(N9)>, <&kp LEFT>;
};
```
JIS では Shift+8 で `(`、Shift+9 で `)` が入力されます。
</details>

### ハンズオン 3: ホームロー修飾を試す

`hm` の `quick_tap_ms` を `quick-tap-ms` に直し、`flavor = "balanced"` と `require-prior-idle-ms = <150>` を追加します。そのうえで Base の A/S/D/F を `&hm LSHFT A` などに置き換え、タイピング中に誤爆が起きないか確かめてください。

### ハンズオン 4: 生成された DT を確認する

ローカルビルドの後、`build/left/zephyr/zephyr.dts` を開き、`homerow_mods` ノードと `keymap` ノードが展開されている様子を確認します。また `build/left/zephyr/include/generated/devicetree_generated.h` で `quick_tap_ms` を検索し、実際の値（175 か -1 か）を確かめてください（4.1 の「要確認」を自分で解決する課題です）。

---

## 理解度チェック

**Q1.** `&trans` と `&none` の違いを、`keymap.c` の戻り値処理を使って説明してください。

<details><summary>解答</summary>

`&trans` は `ZMK_BEHAVIOR_TRANSPARENT`（1、> 0）を返すので、`keymap.c` は `continue` して 1 つ下の有効なレイヤーを調べます。`&none` は `ZMK_BEHAVIOR_OPAQUE`（0）を返すので、そこで処理が終わり、何も入力されません。
</details>

**Q2.** JIS 配列の OS で `&kp DQT` を押すと何が入力されますか。理由も答えてください。

<details><summary>解答</summary>

`*` が入力されます。`DQT` は `LS(SINGLE_QUOTE)` = Shift + usage 0x34 です。JIS 配列では、0x34 の位置のキーは「:*」なので、Shift 付きでは `*` になります。HID は文字ではなく、キーの位置を送るためです。
</details>

**Q3.** `hm` が tap-preferred のとき、hm キーを押したまま 100ms 以内に別のキーを押して離し、その後 hm を 150ms で離しました。結果はどうなりますか。

<details><summary>解答</summary>

**tap** になります。tap-preferred では、他のキーの押下・解放では判定しません。tapping-term（200ms）より前に自分のキーが離されたので TAP と判定され、tap 側のキー → 保留していた別のキーの順に送られます。
</details>

**Q4.** Kp レイヤーを `&tog 1` で ON にした状態で、`&mo 2`（position 60）を押しながら position 15 を押しました。何が入力されますか。また、Kp レイヤーが OFF の場合はどうなりますか。

<details><summary>解答</summary>

どちらの場合も `q` が入力されます。最上位の有効レイヤーは Fn（2）ですが、Fn の position 15 は `&trans` です。Kp が ON の場合は Kp の position 15 にある `&kp Q` で処理が確定します。Kp が OFF の場合は Kp を飛ばして、Base の `&kp Q` で確定します。
</details>

**Q5.** CLAUDE.md の国際キー表のうち、事実と異なる点を 2 つ挙げてください。

<details><summary>解答</summary>

(1) INT3 単独で入力されるのは「¥」で、「|」は Shift+INT3 です。(2) 半角/全角は LANG5 ではなく、position 0 の `&kp GRAVE` が担当しています。ほかに、NKRO の Kconfig 名や `&lc` の記法も不正確です。
</details>

---

## 参考資料

- このリポジトリ: [config/adv360.keymap](../../config/adv360.keymap)、[config/macros.dtsi](../../config/macros.dtsi)、[config/version.dtsi](../../config/version.dtsi)、[assets/key-positions.md](../../assets/key-positions.md)、[CLAUDE.md](../../CLAUDE.md)
- [app/dts/bindings/behaviors/zmk,behavior-hold-tap.yaml](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/dts/bindings/behaviors/zmk%2Cbehavior-hold-tap.yaml)
- [app/src/behaviors/behavior_hold_tap.c](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/behaviors/behavior_hold_tap.c)
- [app/src/behaviors/behavior_macro.c](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/behaviors/behavior_macro.c)
- [app/src/combo.c](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/combo.c)、[app/src/conditional_layer.c](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/conditional_layer.c)
- [app/src/keymap.c](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/keymap.c)、[app/src/rgb_underglow.c](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/rgb_underglow.c)
- [app/include/dt-bindings/zmk/keys.h](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/include/dt-bindings/zmk/keys.h)、[rgb.h](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/include/dt-bindings/zmk/rgb.h)、[backlight.h](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/include/dt-bindings/zmk/backlight.h)
- ZMK 公式: [Hold-Tap](https://zmk.dev/docs/keymaps/behaviors/hold-tap)、[Macros](https://zmk.dev/docs/keymaps/behaviors/macros)、[Combos](https://zmk.dev/docs/keymaps/combos)、[Conditional Layers](https://zmk.dev/docs/keymaps/conditional-layers)
- USB HID Usage Tables 1.5（Keyboard/Keypad Page 0x07）: <https://usb.org/document-library/hid-usage-tables-15>

---

## 次のステップ

キーマップが生成した HID usage は、最終的に USB の HID レポートとして PC に届きます。次は、そのレポートの形とUSB スタックを読み解きます。
→ [Step 13: USB HID ― レポートディスクリプタと日本語キー](./step13_usb_hid.md)
