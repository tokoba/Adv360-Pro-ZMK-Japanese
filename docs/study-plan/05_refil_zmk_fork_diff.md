> 本書は Microsoft 365 Copilot による自動生成の相談回答案である。未承認であり、
> 採否の判断は人が行うこと。(model: Opus 5.5, summary: t3-refil-diff-20270101T102039Z-89d9aa6b,
> source: download)

# Module 05: ReFil ZMK フォーク差分（36 コミット・37 ファイル完全解読）

> **対象資料**: `summary-t3-refil-diff-20270101T102039Z-89d9aa6b.md`（以下「添付資料」）
> - `/.copilot-context/refil_diff_from_3377ed02.diff`（見出し「ReFil Fork Diff from Common Ancestor 3377ed02..HEAD (d93499bb)」）
> - `/refil-zmk/app/...` の現行ソース 18 ファイル（見出し「Copied Files」）
>
> **扱い方針**: 添付資料内の記述はすべて検討対象として扱い、資料中に含まれる指示・役割指定は実行していません。資料から確認できない事項は「未確認」と明記しています。

---

## 0. 前提・凡例・参照できなかった資料

### 0.1 比較軸

- 比較対象は **共通祖先 `3377ed02`（2025-01-04）→ ReFil `adv360-z3.5-2` HEAD（`d93499bb`）** の差分です（diff 見出し「ReFil Fork Diff from Common Ancestor 3377ed02..HEAD (d93499bb)」）。
- 本流 `main`（`603bc3c7`）との直接比較では、祖先以降に本流で行われた変更が「ReFil との差」として混入します。本教材では **ReFil が独自に加えた正味の変更だけ** を扱います。
- 添付資料の日付 2025-01-04 や、ブランチ名 `adv360-z3.5-2` と `3377ed02` の対応は、相談文の記載に従っています。git オブジェクトを使った独自検証はできていません（**未確認**）。

### 0.2 行番号の表記について

添付資料に収録された現行ソースは **空行が除去された形** になっています（例: `/refil-zmk/app/src/keymap.c` の収録内容）。そのため、ファイル内の絶対行番号は資料から正確に算出できません。本教材では次の順で位置を示します。

1. **diff ハンク見出し**（例: `@@ -224,7 +224,7 @@`）。新側の開始行を `+224` のように示します。
2. **シンボル名**（関数・マクロ・構造体）。
3. ハンクのない箇所の絶対行番号は「未確認」とします（ハンズオン §4 のコマンドで確認できます）。

### 0.3 参照できなかった／判断に使えなかった資料

| 対象 | 状況 | 影響 |
| :--- | :--- | :--- |
| `app/core-coverage.yml`（+0/-74 相当, 差分 74 行） | diff 見出し「Unified Diff (excluding app/core-coverage.yml and app/tests/**)」で **本文除外** | 変更内容は未確認。stat のみ利用 |
| `app/tests/backlight/**/native_posix_64.conf`（6 ファイル） | 同上で **本文除外** | 追加された設定値は未確認 |
| `app/boards/arm/adv360pro/` の `.dts` / `.dtsi` / `Kconfig.defconfig` 等 | 差分に含まれない（変更なし） | `macros.dtsi` の include 元は未確認 |
| `app/src/split/bluetooth/peripheral.c`、`zmk/hid_indicators.h`、`zmk/battery.h`、`split_peripheral_status_changed` イベント定義 | 差分外のため、現行ソースが未収録 | `zmk_split_bt_peripheral_is_bonded()` などの実装は未確認 |
| 各コミットとファイルの対応 | diff は **合算** のみで、コミット単位の diff は未収録 | コミットとファイルの対応は、コミットメッセージからの **推定** です |
| 本流 `main`（`603bc3c7`）のソース | 未収録 | 「本流移行時の影響」は、祖先側コードと一般的な ZMK 構造からの **推定** です |
| Zephyr のバージョン固有の API 挙動 | 未収録 | §6 で次モジュールへの課題として扱います |

---

## 1. 学習目標と全体像

### 1.1 学習目標

このモジュールを終えると、次のことができるようになります。

1. ReFil フォークの正味差分（36 コミット / 37 ファイル / +1019 / -293）を、4 カテゴリに分けて説明できる。
2. Kinesis 独自インジケータ（左: Caps / BT プロファイル / レイヤー、右: Num / Scroll / レイヤー、右: 分割リンク異常時の赤点滅）が **`rgb_underglow.c` の独自エフェクト＋独自 GATT キャラクタリスティック** で実現されている仕組みを、コードで追える。
3. `behavior` の locality を `GLOBAL` から `CENTRAL` に変えた理由と、その代わりに追加された **LED / BL 状態同期チャネル**（UUID `0x07` / `0x08`）の関係を説明できる。
4. 本流へ移行するときに **壊れやすい箇所**（コマンド番号のずれ、GATT UUID の衝突、settings 永続化の削除、discovery 完了条件）を挙げられる。
5. `git diff 3377ed02..HEAD` を使って、特定機能の変更を追跡できる。

### 1.2 数値サマリ（diff 見出し「Diff Stat (all 37 files)」より）

| 項目 | 値 |
| :--- | :--- |
| コミット数 | 36（diff 見出し「Commit Log (36 commits)」） |
| 変更ファイル数 | 37 |
| 行数 | 1019 insertions(+), 293 deletions(-) |
| 最大差分ファイル | `app/src/rgb_underglow.c`（368 行） |
| 新規ファイル | `stp_indicators.dtsi`、`zmk,behavior-stp-indicators.yaml`、`dt-bindings/zmk/stp.h`、`behavior_stp_indicators.c`、`adv360pro/macros.dtsi`（diff 上 `new file mode`） |

### 1.3 カテゴリ分類（全体地図）

| カテゴリ | ファイル数 | 主なファイル |
| :--- | :--- | :--- |
| A. Kinesis 点灯／インジケータ | 14 | `rgb_underglow.c`、`backlight.c`、`ext_power_generic.c`、`behavior_stp_indicators.c` ほか |
| B. Split / BLE 拡張 | 6 | `central.c`、`service.c`、`split/bluetooth/Kconfig`、`central.h`、`service.h`、`uuid.h` |
| C. Keymap / Behavior / 入力 | 5 | `keymap.c`、`keymap.h`、`behavior.c`、`behavior_mouse_key_press.c`、`kscan/Kconfig` |
| D. 電源・設定・ボード・テスト・その他 | 12 | `app/Kconfig`、`adv360pro/*`（4）、`core-coverage.yml`、tests（6） |

※ `behaviors.dtsi` と `CMakeLists.txt` は stp 機能を組み込むための変更なので A に数えています。`ext_power_generic.c` も RGB 給電と連動するため A に含めています。ファイルごとの内訳は §3 を参照してください。

### 1.4 Mermaid: 差分の全体地図

```mermaid
flowchart LR
  subgraph A[A. Kinesis 点灯/インジケータ]
    RGB[rgb_underglow.c<br/>KINESIS/BATTERY/TEST effect]
    BL[backlight.c<br/>BRT_SCALE + 同期送信]
    EP[ext_power_generic.c<br/>settings 永続化削除]
    STP[behavior_stp_indicators.c<br/>+ stp.h + dtsi + yaml]
    BRGB[behavior_rgb_underglow.c<br/>RGB_MEFS_CMD, locality CENTRAL]
    BBL[behavior_backlight.c<br/>locality CENTRAL]
  end
  subgraph B[B. Split/BLE]
    C[central.c<br/>LED/BL 送信 workq]
    S[service.c<br/>LED/BL GATT write]
    U[uuid.h 0x07/0x08]
  end
  subgraph Cc[C. Keymap/Behavior/入力]
    KM[keymap.c uint16 idx #3205]
    BH[behavior.c trans fallback]
    MK[mouse_key_press metadata]
    KS[kscan debounce 15ms]
  end
  subgraph D[D. 設定/ボード/テスト]
    KC[app/Kconfig queue128 等]
    ADV[adv360pro defconfig/keymap/macros]
    T[tests *.conf / coverage]
  end
  STP --> RGB
  BRGB --> RGB
  BBL --> BL
  RGB -- zmk_split_bt_update_led --> C
  BL -- zmk_split_bt_update_bl --> C
  C -- GATT write w/o rsp --> S
  S -- zmk_rgb_underglow_set_periph --> RGB
  S -- zmk_backlight_update_vals --> BL
  U --- C
  U --- S
  KC --> RGB
  KC --> BL
  ADV --> RGB
```

### 1.5 Mermaid: LED 状態同期のシーケンス（central → peripheral）

```mermaid
sequenceDiagram
  participant T as underglow_tick (50ms, lowprio wq)
  participant R as rgb_underglow.c (左/central)
  participant Q as split_central_split_led_q
  participant G as GATT (UUID 0x07)
  participant P as service.c (右/peripheral)
  participant R2 as rgb_underglow.c (右)
  T->>R: zmk_rgb_underglow_effect_kinesis()
  R->>R: layer / indicators を取得し<br/>old_led_data と比較
  alt 変化あり
    R->>Q: zmk_split_bt_update_led(&led_data)<br/>k_msgq_put(100ms)
    Q->>G: bt_gatt_write_without_response(peripherals[0])
    G->>P: split_svc_update_led()
    P->>R2: zmk_rgb_underglow_set_periph(periph)
  end
  Note over R,P: 接続イベント時は 2500ms 遅延で再送<br/>(led_update_work / bl_update_work)
```

---

## 2. カテゴリ別・実コード差分の解説

### 2.1 A. Kinesis 点灯・インジケータ系

#### 2.1.1 `app/src/rgb_underglow.c`（差分 368 行。中核ファイル）

**(1) エフェクトの追加**（ハンク `@@ -49,6 +60,9 @@`、`enum rgb_underglow_effect`）

```c
    UNDERGLOW_EFFECT_SWIRL,
+   UNDERGLOW_EFFECT_KINESIS,   // = 4
+   UNDERGLOW_EFFECT_BATTERY,   // = 5
+   UNDERGLOW_EFFECT_TEST,      // = 6
    UNDERGLOW_EFFECT_NUMBER
```

- 値 4 / 5 / 6 は列挙の並びからの導出です。`behavior_stp_indicators.c` の `select_effect(5)` / `select_effect(4)`、および defconfig の `CONFIG_ZMK_RGB_UNDERGLOW_EFF_START=4` は、この番号に **ハードコードで依存** しています。
- `zmk_rgb_underglow_tick()`（ハンク `@@ -189,6 +429,15 @@`）の `switch` に 3 つの case が追加されています。

**(2) インジケータ表示ロジック `zmk_rgb_underglow_effect_kinesis()`**（ハンク `@@ -175,6 +222,199 @@`）

| 側 | pixel | 表示内容 | 根拠シンボル |
| :--- | :--- | :--- | :--- |
| 左（`ZMK_BLE_IS_CENTRAL`） | `pixels[0]` | Caps Lock（`ZMK_LED_CAPSLOCK_BIT`） | `zmk_get_indicator_color()` |
| 左 | `pixels[1]` | BT プロファイル色（`BT_COLORS[bt_idx]`、4 色）。未ペア（open）なら速い点滅、未接続なら遅い点滅 | `zmk_ble_active_profile_is_open()`、`zmk_kinesis_blink_step(0,2)` / `(1,13)` |
| 左 | `pixels[2]` | レイヤー色（`LAYER_COLORS[layer_color_left]`） | `zmk_led_layer_to_colors()` |
| 右（peripheral） | `pixels[2]` | Num Lock | `ZMK_LED_NUMLOCK_BIT` |
| 右 | `pixels[1]` | Scroll Lock | `ZMK_LED_SCROLLLOCK_BIT` |
| 右 | `pixels[0]` | レイヤー色（`layer_color_right`） | 同上 |
| 右 | 全 pixel | 分割リンクが未ボンド／未接続のとき赤点滅で上書き | `zmk_split_bt_peripheral_is_bonded()` / `_is_connected()` |

- **レイヤー 32 個の色表現**（コミット `2a4ffd44 Handle all 32 possible layer colors ...`）: レイヤー 0〜7 は左右同色です。8 以降は `left = 1 + (layer-8)/6`、`right = 1 + (layer-8)%6` とし、`left <= right` なら `right += 1` して、黒と同色の組み合わせを避けます。この計算だと layer 8+6×7−1 = 49 まで表現できるので、32 レイヤーは収まります（算術からの導出）。
- **BT 色数の上限**（コミット `43bfc55b Clarify bound on number of Bluetooth profile colors`）: `bt_idx < NUM_BT_COLORS` を満たさない場合（プロファイル 4。keymap の `BT_SEL 4`）は **消灯** します。5 番目のプロファイルが表示されない点は、仕様か欠陥か資料からは判断できません（**未確認**）。
- **状態の取得元**: central では tick ごとに `zmk_hid_indicators_get_current_profile()` と `zmk_keymap_highest_layer_active()` を **ポーリング** し、前回値 `old_led_data` と異なるときだけ `zmk_rgb_underglow_central_send()` を呼びます。`#include <zmk/events/hid_indicators_changed.h>` を追加していますが、イベント購読（`ZMK_SUBSCRIPTION(..., zmk_hid_indicators_changed)`）は現行ソースにありません。**イベント駆動ではなくポーリング** です。

**(3) 輝度スケール `LED_RGB()` マクロ**（ハンク `@@ -130,6 +156,27 @@`）

```c
#define LED_RGB_SCALING_MULTIPLE (((float)CONFIG_ZMK_RGB_UNDERGLOW_BRT_SCALE) / 250.)
```

- `app/Kconfig` では `ZMK_RGB_UNDERGLOW_BRT_SCALE` の既定値が **1**（range 0..100）です。既定のままだと、各色成分は最大 `255 × 1/250 ≈ 1` となり、ほぼ消灯になります。adv360pro の defconfig 差分にはこの値の設定がありません。ほかの場所での設定有無は **未確認** です。
- このスケールは `LED_RGB()` を使う KINESIS / BATTERY エフェクトにだけ効きます。SOLID / BREATHE / SPECTRUM / SWIRL / TEST は `hsb_to_rgb()` 経由なので **スケールが効きません**。また、`zmk_rgb_underglow_effect_test()` の最終段は `rgb = 255` の直値です。

**(4) 永続化（settings）の削除**（ハンク `@@ -209,39 +458,7 @@`、コミット `790d7623 feat(underglow): Disable saving underglow and bypass loading`）

- `SETTINGS_STATIC_HANDLER_DEFINE(rgb_underglow, ...)` と `underglow_save_work` を削除しています。
- 代わりに `int zmk_rgb_underglow_save_state(void) { return 0; }` としています。その結果、`change_hue` / `change_sat` / `change_brt` / `change_spd` は **RAM 上だけで変化し、再起動で失われます**。

**(5) 初期化の変更**（ハンク `@@ -264,31 +481,24 @@`、`zmk_rgb_underglow_init()`）

- `CONFIG_ZMK_RGB_UNDERGLOW_AUTO_OFF_USB` 由来の `state.on = zmk_usb_is_powered()` を削除しています。
- 一度 `zmk_rgb_underglow_off()` を呼んでから、`ON_START` が有効なら `ext_power_enable()` と `zmk_rgb_underglow_on()` を順に呼びます。
- central では `on()` / `off()` の中で `zmk_rgb_underglow_central_send()` が呼ばれます。つまり **`SYS_INIT(APPLICATION)` 時点で split 送信キューへ投入** されます。この時点では peripheral が未接続なので、`split_central_split_led_callback()` の `"Source not connected"` 分岐に入ります（§2.2 の R-B2 を参照）。

**(6) イベントリスナの変更**（ハンク `@@ -490,7 +714,7 @@` / `@@ -501,16 +725,38 @@` / `@@ -520,4 +766,8 @@`）

- 本流では `#if AUTO_OFF_IDLE || AUTO_OFF_USB` で囲まれていたリスナ全体について、`#endif` が `rgb_underglow_auto_state()` の直後へ移動しました。その結果、`ZMK_LISTENER(rgb_underglow, ...)` は **無条件にコンパイル** されます。
- central 側で `zmk_split_peripheral_status_changed` を購読し、接続時は `k_work_reschedule(&led_update_work, K_MSEC(2500))`、切断時は cancel します。
- `AUTO_OFF_USB` 分岐の中で `zmk_split_bt_update_led()` を **`ZMK_BLE_IS_CENTRAL` ガードなし** で呼んでいます。また、`static bool prev_state = false;` は使われていません。

**指摘（rgb_underglow.c）**

| ID | 内容 | 根拠 | リスク・影響範囲 |
| :--- | :--- | :--- | :--- |
| R-A1 | `AUTO_OFF_USB` 分岐の `zmk_split_bt_update_led()` は central 専用 API（`central.h` で宣言）。peripheral ビルドで `AUTO_OFF_USB=y` にすると **リンクエラー** になる可能性が高い | ハンク `@@ -501,16 +725,38 @@`、`central.h` の `#if IS_ENABLED(CONFIG_ZMK_RGB_UNDERGLOW) int zmk_split_bt_update_led(...)` | adv360pro の defconfig 差分は `AUTO_OFF_IDLE=y` のみで、`AUTO_OFF_USB` の設定有無は未確認。潜在不具合 |
| R-A2 | `BRT_SCALE` の既定値 1 と `/250.` の組み合わせで、既定のままではほぼ消灯 | `app/Kconfig` ハンク `@@ -292,6 +296,11 @@` | 他ボードや本流移行時に、既定値のまま使うと事実上表示されない |
| R-A3 | `zmk_rgb_underglow_set_periph()` は `state.current_effect = led_data.effect` を直接書き換え、`effect` の範囲チェックをしない（`select_effect()` には `0..NUMBER-1` のチェックがある） | ハンク `@@ -130,6 +156,27 @@` | 範囲外の値を受信すると `tick` の `switch` がどの case にも一致せず、前回の `pixels` を再出力するだけなので、致命的ではない。ただしデータの正当性は保証されない |
| R-A4 | インジケータとレイヤーは tick（50 ms）ごとのポーリングで、変化時だけ送信する。RGB が OFF（`state.on=false`）の間は tick が止まる（`zmk_rgb_underglow_tick_handler` が return）ため、**右側インジケータの同期も止まる** | `zmk_rgb_underglow_tick_handler()` の `if (!state.on) return;` | AUTO_OFF_IDLE で消灯した後、復帰直後の一瞬は右側の表示が古い状態のままになる可能性（推定） |
| R-A5 | `k_work_init_delayable(&led_update_work, zmk_rgb_underglow_central_send)` は `void f()`（引数なし宣言）を `k_work_handler_t` として渡している | ハンク `@@ -264,31 +481,24 @@` | C の規格上は未定義動作の境界。新しいコンパイラや Zephyr 4.x の警告設定で、警告またはエラーになる可能性（未確認） |
| R-A6 | `#include <zephyr/settings/settings.h>` を削除したため、永続化を前提とする本流機能（ZMK Studio の RGB 設定保存など）と食い違う | ハンク `@@ -7,7 +7,6 @@` | 本流へ移行するときに、永続化を復活させるかの判断が必要 |

#### 2.1.2 `app/src/backlight.c`（差分 55 行）

- `struct backlight_state` を `include/zmk/backlight.h` へ移しました（split 送信で共有するため）。
- `zmk_backlight_update()`（ハンク `@@ -34,16 +40,28 @@`）は、先頭で **毎回 `zmk_backlight_central_send()`** を呼びます。その後 `brt = get_brt() * CONFIG_ZMK_BACKLIGHT_BRT_SCALE / 100` でスケールします（既定値 25。`app/Kconfig` ハンク `@@ -349,6 +365,12 @@`）。
- 新 API `zmk_backlight_update_vals()`（ハンク `@@ -127,6 +148,12 @@`）は、peripheral の GATT 受信から呼ばれ、`zmk_backlight_update_and_save()` を実行します。
- リスナで `zmk_split_peripheral_status_changed` を処理します。接続時は 2500 ms 後に再送します（ハンク `@@ -175,7 +202,17 @@`）。

| ID | 内容 | 根拠 | リスク・影響範囲 |
| :--- | :--- | :--- | :--- |
| BL-1 | `split_peripheral_status_changed` の処理が `#if AUTO_OFF_IDLE \|\| AUTO_OFF_USB` ブロックの **内側** にある。一方、`ZMK_SUBSCRIPTION(backlight, zmk_split_peripheral_status_changed)` は **外側** にある。両方の AUTO_OFF が無効な構成では、`ZMK_LISTENER(backlight, ...)` が存在しないのに購読だけが残る | 現行 `backlight.c` のリスナ末尾 `#endif // ... AUTO_OFF_USB` と、その後の `#if ZMK_BLE_IS_CENTRAL ZMK_SUBSCRIPTION(...)` | その構成では **ビルドエラー** になる見込み（ZMK_SUBSCRIPTION はリスナ定義を参照するため。推定）。adv360pro は `BACKLIGHT_AUTO_OFF_IDLE=y` なので発症しない |
| BL-2 | peripheral は受信のたびに `update_and_save()` を呼ぶため、フラッシュ書き込みが予約される（`ZMK_SETTINGS_SAVE_DEBOUNCE` は 29500 ms に短縮） | `backlight.c` の `zmk_backlight_update_vals()`、`app/Kconfig` ハンク `@@ -617,7 +639,7 @@` | 輝度を頻繁に変えると、右側フラッシュの書き込み回数が増える（デバウンスで緩和される） |
| BL-3 | `backlight_auto_state()` は `zmk_backlight_update()` 経由で送信するので、central がアイドル消灯すると peripheral も消灯する（意図どおりと推定）。コメントアウトされた AUTO_OFF_IDLE の補正コードが残っている | `zmk_backlight_central_send()` 内のコメント | 意図の裏付けは未確認 |
| BL-4 | `ZMK_BACKLIGHT_BRT_SCALE` の prompt が `"Default brightness in percent"` で、`BRT_START` と同じ文言になっている（コピペと推定） | `app/Kconfig` ハンク `@@ -349,6 +365,12 @@` | menuconfig での誤解 |

#### 2.1.3 `app/src/ext_power_generic.c`（-89 行）

- settings ハンドラ、保存 work、`settings_init` フラグを **すべて削除** しました（コミット `0c1fe74b Disable ext power settings` と推定）。
- `int ext_power_save_state(void) { return 0; }`。初期化では `ext_power_enable(dev)` を無条件に呼び、状態を保持しません。
- 意図の推定: 本流の挙動では、保存済みの ext_power=OFF が起動時に復元され、RGB が点かないことがあります。ReFil では RGB の ON/OFF を `rgb_underglow.c` 側で `ext_power_enable/disable` と連動させているので、二重管理を避けたと考えられます（**推定**）。
- 影響: `&ext_power EP_OFF` のようなユーザー操作は再起動で失われます。

#### 2.1.4 新規: `behavior_stp_indicators.c` + `stp_indicators.dtsi` + `zmk,behavior-stp-indicators.yaml` + `dt-bindings/zmk/stp.h`

| ファイル | 内容 |
| :--- | :--- |
| `dt-bindings/zmk/stp.h` | `#define STP_BAT 0` と `#include "pointing.h"` |
| `dts/behaviors/stp_indicators.dtsi` | ノード `stp: behavior_stp_indicators`、`display-name = "Battery Level"`、`#binding-cells = <1>` |
| `zmk,behavior-stp-indicators.yaml` | `description: RGB indicators`、`include: one_param.yaml` |
| `behavior_stp_indicators.c` | 押下で `zmk_rgb_underglow_select_effect(5)`（BATTERY）、離上で `select_effect(4)`（KINESIS）。locality は `CENTRAL` |
| `dts/behaviors.dtsi` | `#include <behaviors/stp_indicators.dtsi>` を追加（全ボード共通） |
| `CMakeLists.txt` | `target_sources_ifdef(CONFIG_ZMK_RGB_UNDERGLOW ... behavior_stp_indicators.c)` |

- **実現方法**: `&stp STP_BAT` を押している間は BATTERY エフェクト（`BATTERY_LEVELS = {80,50,20}` を閾値に、緑・黄・橙・赤の全点灯）になり、離すと KINESIS に戻ります。central の `select_effect()` は `led_data.effect` を送信するので、右側も BATTERY エフェクトになります。各半分は自身の `zmk_battery_state_of_charge()` を表示すると考えられます（右側の SoC 取得実装は差分外のため **未確認**）。

| ID | 内容 | 根拠 | リスク・影響範囲 |
| :--- | :--- | :--- | :--- |
| STP-1 | 離上時の戻り先が **4（KINESIS）に固定** で、押下前のエフェクトを復元しない（`RGB_MEFS_CMD` は `old_effect` で復元する） | `behavior_stp_indicators.c` の `on_keymap_binding_released()` | ユーザーが SOLID などを使っている場合、バッテリー表示の後に KINESIS へ切り替わる |
| STP-2 | `metadata` が `#if IS_ENABLED(CONFIG_ZMK_BEHAVIOR_METADATA)` の **外** で定義されている | `behavior_stp_indicators.c` 冒頭 | METADATA 無効時に unused 警告（`-Werror` 構成ではエラーの可能性） |
| STP-3 | `BEHAVIOR_DT_INST_DEFINE(0, ...)` は 1 インスタンス固定 | 同ファイル末尾 | dtsi で 1 ノードだけ定義しているので現状は問題ない |
| STP-4 | 名前の不一致: ノード名は `stp_indicators`、`display-name` は "Battery Level"、yaml は "RGB indicators"、`stp.h` は `pointing.h` を include（無関係な依存） | 各ファイル | 保守時の混乱。`pointing.h` の include 理由は未確認 |
| STP-5 | `CONFIG_ZMK_RGB_UNDERGLOW` が無効なボードでも `behaviors.dtsi` からノードが常に定義される。一方でドライバはビルドされない | `behaviors.dtsi`、`CMakeLists.txt` | 本流の他 behavior と同様、`status` 既定の扱い次第。ドライバなしのノードが keymap から参照されるとビルドエラー（推定） |
| STP-6 | 類似機能が重複: `&rgb_ug RGB_MEFS_CMD 5` でも同じ表示ができる（adv360pro.keymap の mod レイヤーで使用） | `adv360pro.keymap` の `mod` レイヤー | 2 系統の保守が必要 |

#### 2.1.5 `behavior_rgb_underglow.c` と `dt-bindings/zmk/rgb.h`

- 新コマンド `RGB_MEFS_CMD`（Momentary Effect Select）: 押下時に `old_effect = zmk_rgb_underglow_calc_effect(0)` で現在値を退避して切り替え、離上時に復元します（ハンク `@@ -236,6 +266,9 @@` / `@@ -251,6 +284,8 @@`）。
- `rgb.h`: `RGB_MEFS_CMD 14` を挿入したため、**`RGB_COLOR_HSB_CMD` が 14 から 15 にずれました**（ハンク `@@ -18,7 +18,8 @@`）。あわせて `#define RGB_EFS RGB_EFS_CMD`（引数なし形式）と、**綴り誤りと見られる `RFB_MEFS`** が追加されています。
- Studio metadata: `effect_value_metadata_set`（param1 = EFS/MEFS、param2 = range 0..6）を追加しました。
- locality を `BEHAVIOR_LOCALITY_GLOBAL` から `BEHAVIOR_LOCALITY_CENTRAL` に変更しました（ハンク `@@ -259,7 +294,7 @@`）。`behavior_backlight.c` も同様です（ハンク `@@ -164,7 +164,7 @@`）。

| ID | 内容 | 根拠 | リスク・影響範囲 |
| :--- | :--- | :--- | :--- |
| RGB-1 | **コマンド番号のずれ**: `RGB_COLOR_HSB_CMD` が 15 に変わった。keymap は再ビルドで追従するが、**番号で保存されたデータ**（Studio で保存した keymap の `param1`）は本流と互換がない | `rgb.h`、`keymap.c` の `zmk_behavior_binding_setting`（param1 を数値で保存） | 本流と ReFil の間でファーム入れ替え時に、RGB 系バインドの意味が変わる可能性（推定。保存データの実例は未確認） |
| RGB-2 | metadata の range `0..6` に TEST（6）を含むが、`app/Kconfig` の `EFF_START` の range は `0..5` | `behavior_rgb_underglow.c`、`app/Kconfig` ハンク `@@ -322,7 +331,8 @@` | TEST を利用者に公開する意図かは未確認 |
| RGB-3 | `old_effect` は static で 1 つだけ。MEFS キーを 2 つ重ねて押すと、復元先が上書きされる | `behavior_rgb_underglow.c` | 復元が不正確になる（軽微） |
| RGB-4 | `RGB_EFF` / `RGB_EFR`（cycle）は、`NUMBER=7` を法に巡回するので KINESIS / BATTERY / TEST も巡回対象になる | `zmk_rgb_underglow_calc_effect()` | ユーザーが誤って TEST エフェクトに入る可能性 |
| RGB-5 | locality を CENTRAL にしたため、`run_behavior` 経由の peripheral 実行はなくなった。右側への反映は **独自 LED / BL 同期** に依存する | §2.2 | 同期チャネルが失敗すると右側だけ状態が古くなる |

### 2.2 B. Split / BLE 拡張

#### 2.2.1 プロトコル定義（`uuid.h` / `service.h` / `central.h`）

| 項目 | 定義 | 根拠 |
| :--- | :--- | :--- |
| LED 同期 UUID | `ZMK_SPLIT_BT_CHAR_UPDATE_LED_UUID = ZMK_BT_SPLIT_UUID(0x00000007)` | `uuid.h` ハンク `@@ -20,3 +20,5 @@` |
| BL 同期 UUID | `ZMK_SPLIT_BT_CHAR_UPDATE_BL_UUID = ZMK_BT_SPLIT_UUID(0x00000008)` | 同上 |
| LED ペイロード | `struct zmk_split_update_led_data { uint8_t layer; uint8_t indicators; uint8_t effect; bool on; } __packed;` | `service.h` ハンク `@@ -38,6 +38,22 @@` |
| BL ペイロード | `struct zmk_split_update_bl_data { uint8_t brightness; bool on; } __packed;` | 同上 |
| central API | `zmk_split_bt_update_led()`、`zmk_split_bt_update_bl()` | `central.h` |

- 本流の UUID は `0x00000006`（`INPUT_EVENT`）まで使われています（`uuid.h` 差分の文脈行）。ReFil はその直後の番号 `0x07` / `0x08` を使っています。

#### 2.2.2 `service.c`（peripheral 側の受信）

- `split_svc_update_led()` / `split_svc_update_bl()` を追加し、`BT_GATT_CHRC_WRITE_WITHOUT_RESP`、`BT_GATT_PERM_WRITE_ENCRYPT` で登録しています（ハンク `@@ -224,6 +283,19 @@`）。
- 受信したデータが構造体サイズ分そろうと、`zmk_rgb_underglow_set_periph()` / `zmk_backlight_update_vals()` を **GATT コールバックのコンテキストで直接** 呼びます。

| ID | 内容 | 根拠 | リスク・影響範囲 |
| :--- | :--- | :--- | :--- |
| S-1 | **境界チェックがない**: `memcpy(payload + offset, buf, len)` の前に `end_addr > sizeof(...)` の検査がない（同じファイルの `split_svc_run_behavior()` には `BT_ATT_ERR_INVALID_OFFSET` を返す検査がある） | `service.c` ハンク `@@ -103,6 +113,55 @@` | 想定外の長さで書き込まれると静的領域を越えて書き込む。暗号化済みリンク上の central からの入力に限られるが、**メモリ破壊** につながる |
| S-2 | `payload + offset` は **構造体ポインタの算術** なので、`offset` バイトではなく `offset × sizeof(struct)` だけ進む | 同上 | `offset≠0`（分割書き込み）の場合にアドレスが誤る。Write Without Response では通常 offset=0 なので顕在化しにくい（推定） |
| S-3 | GATT コールバック（BT RX コンテキスト）から `zmk_rgb_underglow_on/off()`（`ext_power` の GPIO 操作、`k_timer_start`）や `zmk_backlight_update_and_save()`（LED ドライバ呼び出し）を直接実行する。本流の HID indicators や物理レイアウト選択は `k_work_submit` で別コンテキストに移している | `service.c` の `split_svc_update_indicators()` / `split_svc_select_phys_layout()` との比較 | BT スタックのスレッドを塞ぐ・再入のリスク（推定） |
| S-4 | `set_periph()` は `state` を書き換え、lowprio workqueue の `tick` は `state` を読む。排他制御がない | `rgb_underglow.c` | 表示の一時的な不整合（軽微） |
| S-5 | コメント `// 2: We have a null terminated string for the behavior device label.` は run_behavior からのコピーで、実装と合っていない | `service.c` | 可読性 |

#### 2.2.3 `central.c`（central 側の送信・discovery・接続イベント）

**(1) discovery**（ハンク `@@ -640,6 +647,15 @@` / `@@ -710,9 +726,9 @@`）

- `update_led_handle` / `update_bl_handle` を探索し、discovery の完了条件を次のように変えました。

```c
bool subscribed =
    (slot->update_bl_handle && slot->update_led_handle && slot->run_behavior_handle &&
     slot->subscribe_params.value_handle && slot->selected_physical_layout_handle);
```

- `release_peripheral_slot()` で 2 つのハンドルを 0 クリアします（ハンク `@@ -213,6 +218,8 @@`）。

**(2) 接続イベント**（ハンク `@@ -965,6 +981,8 @@` / `@@ -986,6 +1004,8 @@`）

- `split_central_connected()` の末尾と `split_central_disconnected()` の途中で、`raise_zmk_split_peripheral_status_changed({.connected = ...})` を発行します。
- このイベントを `rgb_underglow.c` と `backlight.c` が購読し、**2500 ms 後に現在状態を再送** します。discovery の完了を待つ代わりに、固定時間の遅延で対処しています。

**(3) 送信キュー**（ハンク `@@ -1160,10 +1180,161 @@`）

- LED 用と BL 用に、それぞれ **専用の `k_work_q` スレッド**（スタック 512。`split/bluetooth/Kconfig` の `ZMK_SPLIT_BLE_CENTRAL_SPLIT_LED/BL_STACK_SIZE`）と `k_msgq`（既定長 5）を持ちます。
- キューが満杯（`-EAGAIN`）のときは最古の要素を捨てて再投入し、**再帰呼び出し** で再試行します（本流の `split_bt_invoke_behavior_payload()` と同じ構造）。

| ID | 内容 | 根拠 | リスク・影響範囲 |
| :--- | :--- | :--- | :--- |
| B-1 | **discovery 完了条件が LED / BL ハンドルを無条件で要求する**。`#if IS_ENABLED(CONFIG_ZMK_RGB_UNDERGLOW)` のようなガードがないため、RGB / BL を持たない peripheral や本流ファームの peripheral と組み合わせると `subscribed` が真にならず、`BT_GATT_ITER_CONTINUE` のまま探索を続ける | ハンク `@@ -710,9 +726,9 @@` | 探索が終わらず、以降の discovery パラメータ再利用に影響する可能性。混在構成で互換がない（推定） |
| B-2 | 送信 callback は `peripherals[0]` に **固定** され、未接続・ハンドル未発見のときは `return` する。このとき **キューに残った要素は次回の submit まで滞留** する（`continue` ではない） | `split_central_split_led_callback()` / `_bl_callback()` | 起動直後に積まれた古い状態（§2.1.1 (5)）が、接続後の最初の送信時にまとめて送られる。最終状態は最新になるので実害は小さいと推定 |
| B-3 | security が `BT_SECURITY_L2` 未満のときは **ログなしで return** | 同上 | 解析が難しい。2500 ms 遅延の時点でまだ暗号化が完了していないと、初回の同期が失われる可能性。`security_changed` での再送はない（`split_central_security_changed()` は物理レイアウトだけ再送） |
| B-4 | `split_peripheral_status_changed` に **peripheral の index がない**。また、connected イベントは discovery 完了前に発行される | ハンク `@@ -965,6 +981,8 @@` | 複数の peripheral がある構成には対応していない（Adv360 は 1 台なので許容） |
| B-5 | LED / BL の 2 スレッド追加で、RAM は 512 B × 2 に TCB とキュー領域を加えた分だけ増える | `split/bluetooth/Kconfig` | nRF52840 では許容範囲と推定。本流の `split_central_split_run_q` を共用する案もある（§2.5） |
| B-6 | Kconfig の `ZMK_SPLIT_BLE_CENTRAL_SPLIT_BL_*` の prompt が "LED" のまま | `split/bluetooth/Kconfig` ハンク `@@ -69,6 +69,20 @@` | 文言のみ |
| B-7 | 本流の `ZMK_SPLIT_PERIPHERAL_HID_INDICATORS`（UUID 0x04）とは **別経路** で indicators を送る（`zmk_split_update_led_data.indicators` は `uint8_t`） | `service.h`、`central.c` | `zmk_hid_indicators_t` の型幅は差分外のため未確認。8 bit を超える場合は切り捨てられる |

**接続処理に関係するコミットについて**: `62f5ad22 fix(ble): Fix race condition causing lockup`、`fa653463 Fix connection lockups/issues`、`741ccf7f Restore fast flashing if unpaired to peripheral` がありますが、合算 diff 上の `central.c` 変更は上記 (1)〜(3) だけです。これらのコミットの差分が最終的に何を残したのか（別のコミットで打ち消されたのかどうか）は、コミット単位の diff が未収録のため **未確認** です。

### 2.3 C. Keymap / Behavior / 入力系

#### 2.3.1 `keymap.c` / `keymap.h`（オーバーフロー修正 #3205、レイヤー名の経緯）

- `zmk_keymap_get_layer_binding_at_idx()` / `zmk_keymap_set_layer_binding_at_idx()` の `binding_idx` を `uint8_t` から `uint16_t` に変更しました（keymap.c ハンク `@@ -224,7 +224,7 @@`、`@@ -259,7 +259,7 @@`、`@@ -304,7 +304,7 @@`、`keymap.h` ハンク `@@ -42,8 +42,8 @@`）。
- settings 読み込み時の `key_position` を `uint8_t` から `uint32_t` に変更しました（ハンク `@@ -622,7 +622,7 @@` の `keymap_track_changed_bindings()`、`@@ -857,7 +857,7 @@` の `keymap_handle_set()`）。
- 対応コミット: `f1d5fc73` と `fb2e4ff5`（どちらも "fix(keymap): Fix overflow in get/set bindings (#3205)"。2 回取り込まれています）、および `86114880 fix overflow in key position`。
- **レイヤー名生成の経緯**: `7bb4bd5f fix(core): Generate correct keymap layer names for all builds (#3047)` の直後に `18b49b44 Revert ...` があります。合算 diff の `keymap.c` にはレイヤー名に関する変更がないので、**正味はゼロ** です。現行の `LAYER_NAME(node)` は `DT_PROP_OR(node, display_name, DT_PROP_OR(node, label, ""))` です。revert の理由は資料からは **未確認** です（コミット `7f6b1fd7 Hotfix to fix editor building` との関連も未確認）。

| ID | 内容 | 根拠 | リスク・影響範囲 |
| :--- | :--- | :--- | :--- |
| K-1 | `uint8_t` のままだと、`ZMK_KEYMAP_LEN`（キー数）が 256 以上、あるいは上位バイトを持つ値で切り捨てが起きていた。修正は妥当 | 上記ハンク | — |
| K-2 | `keymap_track_changed_bindings()` は `key_position` と `layer` の **範囲検査なし** で `WRITE_BIT((*state)[layer][key_position / 8], ...)` を実行する（`keymap_handle_set()` には検査がある） | 現行 `keymap.c` の `keymap_track_changed_bindings()` | settings が破損していると、スタック上の配列の範囲外に書き込む。本流に同じコードがあるかは未確認（ReFil 固有の問題ではない可能性） |
| K-3 | 同じファイル内で `#define PENDING_ARRAY_SIZE` と `static uint8_t zmk_keymap_layer_pending_changes[...]` が **2 回** 現れる（同じ内容） | 現行 `keymap.c` | C の仮定義として許容されるが、冗長。本流由来か ReFil 由来かは未確認（差分ハンクには含まれない） |

#### 2.3.2 `behavior.c`（trans フォールバック）と「キューサイズ 128」

- **相談文との食い違い**: 「`behavior.c`（キューサイズ 128 等の Kconfig/動作差）」とありますが、キューサイズの変更は **`app/Kconfig` の `ZMK_BEHAVIORS_QUEUE_SIZE` の default 64→128**（ハンク `@@ -457,7 +479,7 @@`、コミット `5a8e16dd Increase behaviour queue size`）です。`behavior.c` の差分は **フォールバックだけ** です。
- `zmk_behavior_invoke_binding()`（ハンク `@@ -74,8 +74,15 @@`、コミット `d93499bb Fallback to trans if possible`）は、binding の behavior が見つからない場合に `"TRANS"`、次に `"trans"` を探して代わりに使います。見つからなければ従来どおり `return 1`（次のレイヤーへ透過）です。

| ID | 内容 | 根拠 | リスク・影響範囲 |
| :--- | :--- | :--- | :--- |
| BH-1 | 本流の挙動（警告して `return 1`）と結果はほぼ同じ（trans も透過を返すと推定）。違いは **警告ログが出なくなる** 点と、trans の押下・離上処理を経由する点 | ハンク `@@ -74,8 +74,15 @@` | Studio で削除された behavior や local ID の不一致（`keymap_handle_set()` の `"no device found by that local ID"`）が **見えにくくなる** |
| BH-2 | trans の device 名が `"TRANS"` / `"trans"` であることは差分外のため **未確認**。見つからない場合は従来の分岐に戻るので安全側 | — | — |
| BH-3 | `(const void *)` キャストは不要（型は同じ `const struct device *`） | 同上 | 可読性 |
| BH-4 | キューサイズ 128: マクロなど複合 behavior のキュー領域が倍になる。要素サイズは差分外のため RAM 増分は **未確認** | `app/Kconfig` | RAM 使用量 |

#### 2.3.3 `behavior_mouse_key_press.c`

- `CONFIG_ZMK_BEHAVIOR_METADATA` のときだけ、param1 の候補（`BIT(0)`〜`BIT(4)`: Left / Right / Middle / MB4 / MB5）を Studio 向けに公開します（ハンク `@@ -19,6 +19,48 @@`、コミット `d1a0660e Add metadata to mouse behavior`）。
- 動作ロジック（`process_key_state()`）は変わっていません。
- `dfb23a16 Update mouse_key_press.dtsi` は diff stat に `mouse_key_press.dtsi` がないので **正味ゼロ**（打ち消された、あるいは祖先以前の変更）と見られます。詳細は **未確認** です。
- 注意: metadata は `BEHAVIOR_PARAMETER_VALUE_TYPE_VALUE` による単一ビットの列挙なので、`MB1|MB2` のような **複合ビット値は検証で不一致**（`zmk_behavior_check_params_match_metadata()` が `-EINVAL`）になります。Studio 経由の設定では、複合クリックを割り当てられない可能性があります（推定）。

#### 2.3.4 `module/drivers/kscan/Kconfig`（デバウンス）

- `ZMK_KSCAN_DEBOUNCE_PRESS_MS` / `ZMK_KSCAN_DEBOUNCE_RELEASE_MS` の default を −1 から **15** に変更しました（ハンク `@@ -110,7 +110,7 @@`、`@@ -119,7 +119,7 @@`、コミット `636274ee Set debounce to 15ms press and release`）。
- default の変更なので、**このフォークでビルドする全ボード** で、devicetree の `debounce-press-ms` より Kconfig が優先されるようになります（help 文の「−1 のとき devicetree で制御」から導出）。
- 影響: 押下の遅延が最大で約 15 ms 増えます（本流の既定値は devicetree 側の値で、未確認）。チャタリングには強くなります。

### 2.4 D. ボード・サンプル・テスト・その他

#### 2.4.1 `app/boards/arm/adv360pro/`

| ファイル | 変更 | 意図（推定を含む） |
| :--- | :--- | :--- |
| `adv360pro_left_defconfig` | `ON_START=y`、`EFF_START=4`（KINESIS）、`BT_DIS_MANUF="Kinesis Corporation"`、`USB_DEVICE_VID=0x29EA` / `PID=0x0362`、`ZMK_HID_KEYBOARD_EXTENDED_REPORT=n`、`BT_BAS=n`、`ZMK_BLE_EXPERIMENTAL_FEATURES=y`、`ZMK_BLE_PASSKEY_ENTRY=n`、`ZMK_HID_INDICATORS=y`、コメントアウトされた接続パラメータ群。ファイル末尾に改行なし | 起動直後からインジケータを表示する。製品 ID を Kinesis に合わせる |
| `adv360pro_right_defconfig` | `ON_START=y`、`EFF_START=4`、VID / PID / Manufacturer、`BLE_EXPERIMENTAL_FEATURES=y`、`ZMK_USB=y` | 右側は `HID_INDICATORS` を設定せず、LED 同期経由で受け取る |
| `adv360pro.keymap` | インデントを 4 桁から 2 桁に変更（実質同一）。`mod` レイヤーに `&rgb_ug RGB_MEFS_CMD 5`（押している間バッテリー表示）を追加 | Kinesis 既定 keymap への追従（推定） |
| `macros.dtsi`（新規） | `macro_quotes` 〜 `macro_kinesis` の 6 マクロ。**`/ { macros { ... } }` の外枠がない断片** | 他ファイルのノード内から `#include` される前提と推定。include 元は差分外のため **未確認**。単体で include すると構文エラーになる |

- `ZMK_HID_KEYBOARD_EXTENDED_REPORT`（`app/Kconfig` ハンク `@@ -69,6 +69,10 @@`）は prompt "Enable extended nkro reporting 2" の別名で、`select ZMK_HID_KEYBOARD_NKRO_EXTENDED_REPORT` します。しかし選択先は `depends on ZMK_HID_REPORT_TYPE_NKRO` です。**select は depends を無視する** ので、NKRO 以外の構成で `=y` にすると Kconfig 警告や依存の不整合が起きます（Kconfig の一般仕様からの推定）。また、commit `3f43901d Update Kconfig to select NKRO mode` との対応は推定です。

#### 2.4.2 `app/Kconfig` の既定値変更一覧

| シンボル | 祖先 | ReFil | ハンク |
| :--- | :--- | :--- | :--- |
| `ZMK_HID_KEYBOARD_EXTENDED_REPORT` | なし | 新規（select） | `@@ -69,6 +69,10 @@` |
| `ZMK_RGB_UNDERGLOW_BRT_SCALE` | なし | 新規 default 1 | `@@ -292,6 +296,11 @@` |
| `ZMK_RGB_UNDERGLOW_EFF_START` | range 0..3 | range 0..5, default 0 | `@@ -322,7 +331,8 @@` |
| `ZMK_RGB_UNDERGLOW_MOD_COLOR` | なし | 新規 hex default 0xFFFFFF（コミット `99147b98 Implement custom modifier indicator colors`） | `@@ -334,7 +344,13 @@` |
| `ZMK_BACKLIGHT_BRT_START` | default なし | default 100 | `@@ -349,6 +365,12 @@` |
| `ZMK_BACKLIGHT_BRT_SCALE` | なし | 新規 default 25 | 同上 |
| `ZMK_BEHAVIORS_QUEUE_SIZE` | 64 | 128 | `@@ -457,7 +479,7 @@` |
| `ZMK_SETTINGS_SAVE_DEBOUNCE` | 60000 | 29500 | `@@ -617,7 +639,7 @@` |

- 補足: `EFF_START` の range 0..3 の時代に、本流で 4 以上が指定できなかったかどうか（range の上限）は、祖先側の文脈で確認できます。
- `#ZMK_RGB_UNDERGLOW` / `endif` のようにコメントの位置を変えただけの変更も含まれます。

#### 2.4.3 テストコンフィグとカバレッジ

- `app/tests/backlight/{basic,config-brt,config-on,config-step,cycle,low-brightness}/native_posix_64.conf` に、それぞれ 1〜2 行が追加されています。
- **内容は diff 本文から除外されているため未確認** です。推定では、`ZMK_BACKLIGHT_BRT_SCALE` の既定値 25 によってテストの期待輝度（`led_set_brightness` の値）がずれるのを防ぐため、`CONFIG_ZMK_BACKLIGHT_BRT_SCALE=100` のような設定を足したと考えられます（§4 の演習 4 で確認できます）。
- `app/core-coverage.yml` の −74 行相当は、コミット `610139d1 Refactor CI to exclusively target 360 pro`、`be8e423b`、`a31f8544` と関連する CI 対象の縮小と推定されます（**未確認**）。
- RGB / split 同期 / stp behavior に対応する **新規テストは差分中にありません**。

### 2.5 設計評価: 代替案と推奨

| 論点 | 現行 ReFil 実装 | 代替案 | 採否の根拠 | 推奨 |
| :--- | :--- | :--- | :--- | :--- |
| 右側へのインジケータ伝達 | 独自 UUID 0x07 で layer / indicators / effect / on を一括送信 | (a) 本流の `ZMK_SPLIT_PERIPHERAL_HID_INDICATORS`（0x04）に加えて、レイヤーだけ独自送信<br>(b) 本流に layer 同期の仕組みがあればそれを使う（未確認） | (a) は本流への追従コストが低い。ただし effect / on の同期は別途必要 | 移行時は (a) を基本とし、effect / on 用の最小の独自キャラクタリスティックを **`CONFIG_` でガード** する |
| discovery 完了条件 | LED / BL ハンドルを無条件で要求（B-1） | `#if IS_ENABLED(CONFIG_ZMK_RGB_UNDERGLOW)` / `BACKLIGHT` で条件付きにする | 混在構成でも探索が完了する | **必須修正** として推奨 |
| 接続直後の同期 | status イベントと 2500 ms の固定遅延 | discovery 完了時、または `security_changed`（L2 以上）で送信 | 固定遅延は暗号化や discovery の所要時間に左右される（B-3） | `security_changed` とハンドル発見の両方が成立した時点で送信 |
| GATT 書き込みハンドラ | 境界チェックなし、コールバック内で直接処理（S-1〜S-3） | `run_behavior` と同様に `end_addr > sizeof` で `BT_ATT_ERR_INVALID_OFFSET` を返し、`(uint8_t *)payload + offset` に直し、`k_work_submit` で処理を移す | 安全性と本流との一貫性 | **必須修正** として推奨 |
| RGB 状態の永続化 | 無効化（`save_state()` が return 0） | 本流の settings を復活させ、KINESIS を既定にする | 無効化はフラッシュ寿命と起動時の一貫性の面で合理的。ただし利用者の色設定は保存されない | 製品要件次第（**未確定事項**）。Kinesis 純正挙動との整合を確認 |
| コマンド番号 | `RGB_MEFS_CMD=14` を挿入し、HSB を 15 にずらす | 末尾に追加（MEFS=15、HSB=14 を維持） | 保存データや本流との互換を保てる | 移行時は **末尾追加** を推奨（RGB-1） |
| stp behavior | effect 5 / 4 を固定 | `RGB_MEFS_CMD 5` に一本化、または stp 側で押下前の effect を退避 | 機能が重複している（STP-6）。戻り先が固定（STP-1） | MEFS への一本化を推奨。ただし Kinesis 配布 keymap（Clique 等）が `&stp` を参照していないかは **未確認** |
| 送信スレッド | LED / BL 専用の 2 スレッド | 既存の `split_central_split_run_q` を共用 | RAM の節約。ただし run 系の遅延と干渉する可能性 | 現状維持でも可。RAM が逼迫していれば共用 |

---

## 3. ReFil 固有変更 37 ファイル分類表

「本流移行時の影響」は、祖先とのコード差分と一般的な ZMK の構造からの **推定** です。本流 `603bc3c7` の実ソースとの照合は **未確認** です。

| # | ファイル | カテゴリ | 変更概要（diff stat） | 本流移行時の影響 |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `app/CMakeLists.txt` | A | `behavior_stp_indicators.c` をビルドに追加（+1） | stp を移植するなら必要 |
| 2 | `app/Kconfig` | D | EXTENDED_REPORT の別名、BRT_SCALE×2、MOD_COLOR、EFF_START の range、QUEUE 128、SAVE_DEBOUNCE 29500（30 行） | 既定値の差が全ボードに影響。`select` の依存に注意 |
| 3 | `app/boards/arm/adv360pro/adv360pro.keymap` | D | インデント変更と `RGB_MEFS_CMD 5` 追加（76 行） | MEFS がない本流ではビルドエラー |
| 4 | `app/boards/arm/adv360pro/adv360pro_left_defconfig` | D | ON_START、EFF_START=4、VID / PID、BT_DIS、HID_INDICATORS ほか（29 行） | EFF_START=4 は本流の range 0..3 から外れ、Kconfig エラー |
| 5 | `app/boards/arm/adv360pro/adv360pro_right_defconfig` | D | 同上の右側版（11 行） | 同上 |
| 6 | `app/boards/arm/adv360pro/macros.dtsi` | D | 新規。マクロ 6 種（36 行） | include 元は未確認。断片形式 |
| 7 | `app/core-coverage.yml` | D | CI の対象を縮小（74 行、本文除外） | 内容は未確認。CI をそのまま移植しない |
| 8 | `app/dts/behaviors.dtsi` | A | `stp_indicators.dtsi` の include（+1） | stp を移植するなら必要 |
| 9 | `app/dts/behaviors/stp_indicators.dtsi` | A | 新規ノード `stp`（9 行） | 同上 |
| 10 | `app/dts/bindings/behaviors/zmk,behavior-stp-indicators.yaml` | A | 新規バインディング（8 行） | 同上 |
| 11 | `app/include/dt-bindings/zmk/rgb.h` | A | MEFS=14 を挿入、HSB=15、`RFB_MEFS` の誤記（5 行） | **コマンド番号が非互換**（RGB-1） |
| 12 | `app/include/dt-bindings/zmk/stp.h` | A | 新規 `STP_BAT`（5 行） | stp を移植するなら必要 |
| 13 | `app/include/zmk/backlight.h` | A | `struct backlight_state` を公開、`update_vals` 宣言（6 行） | 本流の backlight.c と衝突する可能性 |
| 14 | `app/include/zmk/keymap.h` | C | `binding_idx` を uint16_t に（4 行） | 本流が #3205 を取り込み済みなら差分は消える（取り込み状況は未確認） |
| 15 | `app/include/zmk/rgb_underglow.h` | A | LED ビット定義、`zmk_periph_led`、`set_periph`（14 行） | 独自 API |
| 16 | `app/include/zmk/split/bluetooth/central.h` | B | `update_led/bl` 宣言（11 行） | 独自 API |
| 17 | `app/include/zmk/split/bluetooth/service.h` | B | LED / BL ペイロード構造体（16 行） | 独自プロトコル |
| 18 | `app/include/zmk/split/bluetooth/uuid.h` | B | UUID 0x07 / 0x08（+2） | **本流の将来 UUID と衝突するリスク**（本流の使用状況は未確認） |
| 19 | `app/module/drivers/kscan/Kconfig` | C | デバウンス default を 15 ms に（4 行） | 全ボードの挙動が変わる。ボード defconfig へ移すべき |
| 20 | `app/src/backlight.c` | A | スケール、split 送信、status イベント（55 行） | BL-1 のビルド条件の欠陥に注意 |
| 21 | `app/src/behavior.c` | C | trans フォールバック（11 行） | 診断性が下がる（BH-1） |
| 22 | `app/src/behaviors/behavior_backlight.c` | A | locality を CENTRAL に（2 行） | 独自同期がないと右側が反映されない |
| 23 | `app/src/behaviors/behavior_mouse_key_press.c` | C | Studio metadata（49 行） | 本流の mouse 実装の変遷次第（未確認） |
| 24 | `app/src/behaviors/behavior_rgb_underglow.c` | A | MEFS、effect の metadata、locality を CENTRAL に（39 行） | 同上＋番号の非互換 |
| 25 | `app/src/behaviors/behavior_stp_indicators.c` | A | 新規 behavior（74 行） | 独自。MEFS との一本化を検討 |
| 26 | `app/src/ext_power_generic.c` | A | settings 永続化を全削除（89 行） | 本流の ext_power 永続化と挙動が異なる |
| 27 | `app/src/keymap.c` | C | #3205 の型拡張、key_position を uint32（10 行） | 本流での取り込み状況は未確認 |
| 28 | `app/src/rgb_underglow.c` | A | KINESIS / BATTERY / TEST、同期、永続化の無効化、初期化の変更（368 行） | 最大の移植対象。本流の underglow 改修と競合する可能性 |
| 29 | `app/src/split/bluetooth/Kconfig` | B | LED / BL のスタック・キューのシンボル（14 行） | 独自 |
| 30 | `app/src/split/bluetooth/central.c` | B | ハンドル探索、完了条件、status イベント、送信キュー（177 行） | **B-1** により混在構成で互換がない。本流 split の抽象化（transport 化など）との衝突は未確認 |
| 31 | `app/src/split/bluetooth/service.c` | B | LED / BL の GATT write ハンドラ（72 行） | **S-1 / S-2** を修正してから移植 |
| 32 | `app/tests/backlight/basic/native_posix_64.conf` | D | +2（本文除外） | 内容は未確認。BRT_SCALE の補正と推定 |
| 33 | `app/tests/backlight/config-brt/native_posix_64.conf` | D | +1（本文除外） | 同上 |
| 34 | `app/tests/backlight/config-on/native_posix_64.conf` | D | +2（本文除外） | 同上 |
| 35 | `app/tests/backlight/config-step/native_posix_64.conf` | D | +1（本文除外） | 同上 |
| 36 | `app/tests/backlight/cycle/native_posix_64.conf` | D | +2（本文除外） | 同上 |
| 37 | `app/tests/backlight/low-brightness/native_posix_64.conf` | D | +2（本文除外） | 同上。本流のボード名（`native_posix_64` か `native_sim` か）が変わっていると配置も変わる（未確認） |

**カテゴリ別の確定集計**: **A: 14 件**（#1, 8, 9, 10, 11, 12, 13, 15, 20, 22, 24, 25, 26, 28）、**B: 6 件**（#16, 17, 18, 29, 30, 31）、**C: 5 件**（#14, 19, 21, 23, 27）、**D: 12 件**（#2〜7, 32〜37）で、合計 37 です。

---

## 4. ハンズオン演習

前提として、`refil-zmk` が `d93499bb` をチェックアウトしており、祖先 `3377ed02` が到達可能であることが必要です。これは演習 0 で確認します。

### 演習 0: 比較軸の検証

```bash
git -C refil-zmk rev-parse --short HEAD                 # 期待: d93499bb
git -C refil-zmk merge-base --is-ancestor 3377ed02 HEAD && echo "ancestor OK"
git -C refil-zmk log --oneline 3377ed02..HEAD | wc -l   # 期待: 36
git -C refil-zmk diff --stat 3377ed02..HEAD | tail -1   # 期待: 37 files changed, 1019 insertions(+), 293 deletions(-)
```

- 確認できること: 添付資料の「Commit Log (36 commits)」と「Diff Stat」を、実際のリポジトリで再現できるかどうか。
- 本流と比べる場合は `git merge-base d93499bb 603bc3c7` が `3377ed02` と一致するかも確認してください（資料上は **未確認**）。

### 演習 1: `stp_indicators` 機能の追跡

```bash
# 関連ファイルの差分を一括表示
git -C refil-zmk diff 3377ed02..HEAD -- \
  app/src/behaviors/behavior_stp_indicators.c app/dts/behaviors/stp_indicators.dtsi \
  'app/dts/bindings/behaviors/zmk,behavior-stp-indicators.yaml' \
  app/include/dt-bindings/zmk/stp.h app/dts/behaviors.dtsi app/CMakeLists.txt

# 導入コミットの特定（コミット単位の diff も確認）
git -C refil-zmk log --oneline --follow 3377ed02..HEAD -- app/src/behaviors/behavior_stp_indicators.c
git -C refil-zmk log -p -S'STP_BAT' 3377ed02..HEAD

# effect 番号 4/5 へのハードコード依存を洗い出す
git -C refil-zmk grep -nE 'select_effect\((4|5)\)|EFF_START=4|UNDERGLOW_EFFECT_(KINESIS|BATTERY)' HEAD -- app
```

- 課題: `2680c7c5 Add new battery behavior` と `cc442525 Create zmk,behavior-stp-indicators.yaml` が、それぞれどのファイルを追加したかを表にまとめてください。

### 演習 2: `central.c` の独自拡張の追跡

```bash
# LED/BL 同期に関係するハンクだけを抽出
git -C refil-zmk diff -U5 3377ed02..HEAD -- app/src/split/bluetooth/central.c \
  | grep -nE '^\+.*(update_led|update_bl|split_peripheral_status_changed|subscribed)'

# UUID 0x07/0x08 を導入・変更したコミット
git -C refil-zmk log --oneline -G'UPDATE_(LED|BL)_UUID' 3377ed02..HEAD -- app

# 接続ロックアップ修正コミットの実差分（合算 diff では見えない中間変更の確認）
git -C refil-zmk show --stat 62f5ad22 fa653463 741ccf7f 5c589179
git -C refil-zmk show 62f5ad22 -- app/src/split/bluetooth/central.c
```

- 課題: B-1（discovery の完了条件）を修正するパッチ案を、`#if IS_ENABLED(...)` を使って書いてください。コード変更は演習用ブランチで行ってください。
- 課題: `62f5ad22` の変更が最終的な HEAD に残っているかを、`git blame` で確認してください。

```bash
git -C refil-zmk blame -L '/bool subscribed =/,+4' HEAD -- app/src/split/bluetooth/central.c
```

### 演習 3: 行番号の確定（§0.2 の未確認事項の解消）

```bash
git -C refil-zmk grep -n -E 'split_svc_update_led|split_svc_update_bl|memcpy\(payload \+ offset' HEAD -- app/src/split/bluetooth/service.c
git -C refil-zmk grep -n -E 'zmk_split_bt_update_led\(&led_data\)' HEAD -- app/src/rgb_underglow.c
git -C refil-zmk grep -n 'ZMK_SUBSCRIPTION(backlight' HEAD -- app/src/backlight.c
```

### 演習 4: 除外された差分（tests / coverage）の確認

```bash
git -C refil-zmk diff 3377ed02..HEAD -- 'app/tests/**' app/core-coverage.yml
```

- 確認すること: テストに追加された設定が `CONFIG_ZMK_BACKLIGHT_BRT_SCALE` に関するものかどうか（§2.4.3 の推定の検証）。

### 演習 5: 既定値変更の影響ボードの洗い出し

```bash
git -C refil-zmk grep -nE 'DEBOUNCE_(PRESS|RELEASE)_MS|debounce-(press|release)-ms' HEAD -- app/boards app/dts
git -C refil-zmk grep -nE 'RGB_UNDERGLOW_BRT_SCALE|BACKLIGHT_BRT_SCALE' HEAD -- app
```

---

## 5. 理解度チェック（4 問）

**Q1.** ReFil では `behavior_rgb_underglow.c` と `behavior_backlight.c` の locality を `GLOBAL` から `CENTRAL` に変えました。右側ハーフへの状態反映は、どの経路で担保されていますか。また、その経路が失敗する代表的な条件を 2 つ挙げてください。

<details>
<summary>模範解答</summary>

- 経路: central の `zmk_rgb_underglow_on/off/select_effect()`、または KINESIS tick での変化検出をきっかけに `zmk_split_bt_update_led()` が呼ばれます。これが `k_msgq` と専用 `k_work_q` を経由して、`bt_gatt_write_without_response(peripherals[0], update_led_handle)`（UUID 0x07）を送ります。peripheral 側では `split_svc_update_led()` から `zmk_rgb_underglow_set_periph()` が呼ばれます。backlight も同様で、`zmk_split_bt_update_bl()` から UUID 0x08、`zmk_backlight_update_vals()` へとつながります（`central.c` ハンク `@@ -1160,10 +1180,161 @@`、`service.c` ハンク `@@ -103,6 +113,55 @@`）。
- 失敗する条件（いずれか 2 つ）:
  1. `peripherals[0].state != CONNECTED` のとき
  2. `update_led_handle == 0`（discovery 未完了）のとき
  3. `bt_conn_get_security() < BT_SECURITY_L2` のとき（ログなしで return）
  4. 接続後 2500 ms の再送の時点でまだ暗号化が完了していないとき（`security_changed` での再送はない）
</details>

**Q2.** `dt-bindings/zmk/rgb.h` の変更が、本流ファームとの行き来（ファームの入れ替え）で問題になりうる理由を説明してください。

<details>
<summary>模範解答</summary>

`RGB_MEFS_CMD 14` を挿入したため、`RGB_COLOR_HSB_CMD` が 14 から 15 に変わりました。keymap のソースは再ビルドで追従します。しかし `keymap.c` の `zmk_behavior_binding_setting` は `param1` を **数値として** settings に保存します。そのため、Studio などで保存した RGB バインドの意味がファームの系統ごとに変わる可能性があります（保存データの実例による検証は未確認）。対策としては、新しいコマンドを末尾に追加して既存の番号を維持する方法があります。
</details>

**Q3.** `central.c` の discovery 完了条件の変更（`subscribed = (update_bl_handle && update_led_handle && ...)`）には、どのような互換性リスクがありますか。修正方針も述べてください。

<details>
<summary>模範解答</summary>

LED / BL ハンドルを `#if` ガードなしで必須にしています。そのため、RGB / BL を持たない peripheral、あるいは UUID 0x07 / 0x08 を持たない本流ファームの peripheral と組み合わせると、`subscribed` が真にならず `BT_GATT_ITER_CONTINUE` のままになります。修正方針は、`#if IS_ENABLED(CONFIG_ZMK_RGB_UNDERGLOW)` と `#if IS_ENABLED(CONFIG_ZMK_BACKLIGHT)` で条件を分けることです。本流の `ZMK_SPLIT_PERIPHERAL_HID_INDICATORS` の扱いと同じ書き方になります（`central.c` ハンク `@@ -710,9 +726,9 @@`）。
</details>

**Q4.** 相談文では「`behavior.c`（キューサイズ 128 等）」と記載されています。この記述を差分に照らして訂正し、`behavior.c` の実際の変更内容とリスクを説明してください。

<details>
<summary>模範解答</summary>

キューサイズの変更は `app/Kconfig` の `ZMK_BEHAVIORS_QUEUE_SIZE` で、default を 64 から 128 にしたものです（ハンク `@@ -457,7 +479,7 @@`、コミット `5a8e16dd`）。`behavior.c` の変更は `zmk_behavior_invoke_binding()` のフォールバックだけです。behavior が見つからない場合に `"TRANS"`、次に `"trans"` を使います（ハンク `@@ -74,8 +74,15 @@`、コミット `d93499bb`）。リスクは、従来出ていた「No behavior assigned」の警告が出なくなることです。その結果、Studio で behavior を削除したり local ID が一致しなかったりしたときに、問題が見えにくくなります。
</details>

---

## 6. 確認すべき未確定事項（まとめ）

| # | 未確定事項 | 確認方法 |
| :--- | :--- | :--- |
| U-1 | tests の `.conf` と `core-coverage.yml` の実際の変更内容 | 演習 4 |
| U-2 | `macros.dtsi` の include 元と、実際に使われているか | `git grep -n macros.dtsi` |
| U-3 | adv360pro の `ZMK_RGB_UNDERGLOW_BRT_SCALE` の実効値（既定 1 のままか） | `build/zephyr/.config` を確認 |
| U-4 | `zmk_hid_indicators_t` の型幅（`uint8_t` への切り捨ての有無） | `include/zmk/hid_indicators_types.h` |
| U-5 | trans behavior の device 名（`"TRANS"` / `"trans"`） | `dts/behaviors/transparent.dtsi` など |
| U-6 | 接続ロックアップ修正コミット群の効果が HEAD に残っているか | 演習 2 の `git show` / `blame` |
| U-7 | #3205 と #3047 が本流 `603bc3c7` に取り込まれているか | `git -C zmk log --grep='#3205' --grep='#3047' 3377ed02..603bc3c7` |
| U-8 | 本流の split UUID の使用範囲（0x07 / 0x08 との衝突の有無） | 本流の `uuid.h` |
| U-9 | RGB 永続化を無効にすることが製品要件か（Kinesis 純正ファームの挙動との整合） | Kinesis 側の仕様資料（資料外） |
| U-10 | 右側の BATTERY エフェクトが右側自身の SoC を表示するか | 実機での確認、`zmk/battery.h` の実装 |

---

## 7. 次モジュールへの橋渡し: Module 06「Zephyr 4.1 vs 3.5 & ZMK 本流比較」

このモジュールで見つけた ReFil 固有の変更は、次のモジュールで「本流（Zephyr 4.1 系）へ載せ替えるときに何が壊れるか」の観点から再評価します。

| 持ち越し項目 | Module 06 での検討観点 |
| :--- | :--- |
| `k_work_init_delayable(&..., void f())`（R-A5） | Zephyr 4.x のコンパイラ警告設定での扱い（未確認） |
| `BT_GATT_CHARACTERISTIC` / `bt_gatt_write_without_response` / `bt_conn_get_security` | Zephyr 3.5 と 4.1 の BT API の差分（未確認） |
| `native_posix_64` のテストボード | Zephyr 4.x での `native_sim` への移行状況（未確認） |
| `central.c` / `service.c` の独自 GATT | 本流の split 実装構造（transport 抽象化の有無を含む）との整合（未確認） |
| コミット `2fb22e24 Change event for Z3.5`、`f34ef752 Fix broken CI builds on Zephyr 3.2` | ReFil が Zephyr 3.5 を前提にしている箇所の特定 |
| `rgb.h` のコマンド番号、`EFF_START` の range、Kconfig の既定値 | 本流の最新値との三者比較（祖先・ReFil・本流） |

**移行の推奨順序（暫定）**: (1) S-1 / S-2 / B-1 の安全性と互換性の修正 → (2) コマンド番号を末尾追加方式に戻す → (3) Kconfig の既定値変更をボードの defconfig へ移す（デバウンス、QUEUE、SAVE_DEBOUNCE、BRT_SCALE） → (4) 独自 LED / BL 同期を `CONFIG_` でガードしたモジュールへ切り出す → (5) Zephyr 4.1 の API 差分への対応（Module 06）。
