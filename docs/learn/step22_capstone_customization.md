# Step 22: 総仕上げ — カスタマイズ実践とモジュール開発

> 前提: [Step01](./step01_overview.md)〜[Step21](./step21_zmk_studio.md) のすべて  
> 所要時間目安: 8〜15 時間（演習の選び方による）  
> 難易度: ★★★★★

最終ステップです。これまでの 21 ステップで学んだ内容を、**手を動かして**つなげます。

演習は難易度順に 6 つあります。どれも「変更 → ビルド → 書き込み → 検証 → 元に戻す」のサイクルで進めます。

> 共通の注意:
> - 演習は**作業ブランチ**で行ってください（`git switch -c my-capstone`）。
> - 実機に書き込む前に、[Step19](./step19_bootloader_flashing.md) の復旧手順（ブートローダーモードへの入り方と `settings-reset.uf2`）を確認しておいてください。
> - 右側のファームウェアを変更しない演習では、左側だけ書き込めば十分です（`make left`）。

---

## 学習目標

1. `config/` に置く `.conf` / `.keymap` / `.overlay` の探索ルールを使って、ボード定義を触らずに設定を変更できる。
2. 新しいレイヤー、hold-tap、combo を追加し、LED のレイヤー色の変化まで予測できる。
3. ZMK の外部モジュール（out-of-tree module）として独自ビヘイビアを実装し、ビルドに組み込める。
4. `west.yml` を書き換えて独自の ZMK フォークを使い、Docker イメージの再ビルドが必要な理由を説明できる。
5. USB ロギングでキー入力の経路をログで追跡できる。
6. 消費電力を測定し、Kconfig の設定と結びつけて考察できる。

---

## 全体マップ

```mermaid
flowchart LR
    E1[演習1<br/>Kconfig .conf] --> E2[演習2<br/>レイヤー/hold-tap/combo]
    E2 --> E3[演習3<br/>外部モジュール<br/>独自ビヘイビア]
    E3 --> E4[演習4<br/>ZMK フォーク<br/>west.yml]
    E1 --> E5[演習5<br/>USB ログで<br/>キー経路追跡]
    E5 --> E3
    E1 --> E6[演習6<br/>電力測定]
    classDef s fill:#eef,stroke:#88a;
    class E1,E2,E3,E4,E5,E6 s;
```

| 演習 | 主に使う知識 | 実機 |
|------|-------------|------|
| 1 | Step07 Kconfig、Step08 west / CMake | 推奨 |
| 2 | Step06 DT、Step12 ビヘイビア、Step18 LED | 推奨 |
| 3 | Step05 デバイスモデル、Step10 イベント、Step12 | 推奨 |
| 4 | Step08 west、Step09 Docker / CI | 不要（ビルドのみ） |
| 5 | Step11 入力パイプライン、Step13 HID、Step20 ログ | 必須 |
| 6 | Step17 電源管理、Step14 BLE、Step18 LED | 必須 + 測定器 |

---

## 演習 1: `config/adv360.conf` で Kconfig を変更する（★★☆☆☆）

### 1.1 探索ルールの確認

ZMK の `app/keymap-module/modules/modules.cmake` は、`ZMK_CONFIG` ディレクトリから次のファイルを探します（[Step08](./step08_west_build_system.md)）。

| 種類 | 候補（Adv360 左の場合） | 採用ルール |
|------|----------------------|-----------|
| `.conf` | `adv360.conf`（`BOARD_DIR_NAME`）、`adv360_left.conf`（`BOARD`）、`default.conf` | **存在するものすべて**を追加 |
| `.overlay` | `adv360.overlay`、`adv360_left.overlay`、`default.overlay` | 最初に見つかった **1 つ** |
| `.keymap` | `adv360_left.keymap` → `adv360.keymap` → … | 最初に見つかった 1 つ |

現在の `config/` には `.conf` ファイルがありません。

`.keymap` は [`config/adv360_left.keymap`](../../config/adv360_left.keymap) が採用されます。その中身は `#include "adv360.keymap"` だけです。

### 1.2 課題

`config/adv360.conf` を新規作成し、次の設定を入れます。このファイルは左右両方に適用されます。

```kconfig
# 演習1: 左右共通の追加設定
# アイドルから自動スリープまでの時間を 15 分（既定 900000ms）→ 10 分に短縮
CONFIG_ZMK_SLEEP=y
CONFIG_ZMK_IDLE_SLEEP_TIMEOUT=600000

# バッテリー残量を BLE で OS に通知（既定は n）
CONFIG_BT_BAS=y
```

> `CONFIG_ZMK_SLEEP` が Adv360 の既定で有効かどうかは、生成された `.config` で確認してください（[Step17](./step17_power_management.md)）。
> `CONFIG_BT_BAS` は `adv360_left_defconfig` で `n` に設定されています。`.conf` は defconfig より後に読み込まれるので、上書きできます（[Step07](./step07_zephyr_kconfig.md)）。

### 1.3 検証

```bash
make left
# build.sh は .config を grep して標準出力に出すので、ログから確認できる
#   CONFIG_ZMK_IDLE_SLEEP_TIMEOUT=600000
#   CONFIG_BT_BAS=y
```

- **確認 1**: ビルドログに出力される `.config` に、上の 2 行が含まれていること。
- **確認 2**: OS の Bluetooth 設定画面にバッテリー残量が表示されること（要実機確認）。

### 1.4 発展

- 左だけに適用したい設定は `config/adv360_left.conf` に書きます。左右で設定を変える典型例は、central 専用の機能です。
- `.conf` を書き間違えたとき（存在しないシンボルなど）は、Kconfig が警告を出します。`CONFIG_FOO=y` のような誤った行を入れて、警告を確認してみましょう。

> **注意（CLAUDE.md の記述について）**: CLAUDE.md は「NKRO有効化: `CONFIG_ZMK_HID_KEYBOARD_EXTENDED_REPORT=y`」と書いていますが、これは不正確です。
> - NKRO を有効にするのは `CONFIG_ZMK_HID_REPORT_TYPE_NKRO=y` です。
> - `EXTENDED_REPORT` は、F13〜F24 や国際キー（INT1〜5 / LANG）を NKRO レポートに含めるための拡張です。defconfig のコメントにも "for F13-F24 and intl keys with NKRO" とあります。
> - どちらも [`adv360_left_defconfig`](../../config/boards/arm/adv360/adv360_left_defconfig) で既に有効になっています。

---

## 演習 2: レイヤー + hold-tap + combo を追加する（★★★☆☆）

### 2.1 現状の確認

[`config/adv360.keymap`](../../config/adv360.keymap) の構成は次のとおりです。

- ビヘイビア: `hm`（`zmk,behavior-hold-tap`、tapping-term 200ms、quick_tap 175ms、tap-preferred）
- レイヤー: Base(0)、Kp(1)、Fn(2)、Mod(3)、extra1〜4（Red / Purple / Cyan / Yellow、`status = "reserved"`）
- combo: なし

### 2.2 課題 A: 「矢印レイヤー」を追加する

レイヤーは **`layer_mod` と `extra1` の間**に挿入します。こうすると index 4 になり、`&mo 4` で参照できます。予約レイヤーは index 5〜8 にずれます。

```dts
        layer_nav {
          display-name = "Nav";
            bindings = <
 /* 76 個のバインド。まず layer_fn をコピーして全て &trans にし、
    右手 H J K L の位置 (position 40 41 42 43) を &kp LEFT &kp DOWN &kp UP &kp RIGHT にする */
            >;
        };
```

> **キー位置番号の調べ方**: Base レイヤーのバインドを先頭から 0 番として数えます。数えるスクリプトの例は次のとおりです。

```powershell
$t = Get-Content config\adv360.keymap -Raw
$m = [regex]::Match($t, 'default_layer\s*\{.*?bindings = <(.*?)>;', 'Singleline')
$i = 0
[regex]::Matches($m.Groups[1].Value, '&\w+(?:\s+(?!&)[A-Z0-9_]+)*') | % { "$i $($_.Value)"; $i++ }
```

実行すると W=16、E=17、D=31、F=32、H=40、J=41、K=42、BSPC=65、SPACE=70 です（本リポジトリの現行キーマップで確認済み）。[`assets/key-positions.md`](../../assets/key-positions.md) も参照してください。

### 2.3 課題 B: hold-tap で「タップで Space、ホールドで Nav」

`&lt`（layer-tap）は ZMK 標準の hold-tap です。Base の SPACE（position 70）を次のように置き換えます。

```dts
&lt 4 SPACE
```

標準の `&lt` が使う flavor では、高速でタイピングしたときに誤ってホールドと判定されることがあります。その場合は独自の hold-tap を定義します。

```dts
    behaviors {
      /* 既存の hm の後に追加 */
      lt_sp: layer_tap_space {
          compatible = "zmk,behavior-hold-tap";
          #binding-cells = <2>;
          tapping-term-ms = <220>;
          quick-tap-ms = <175>;
          flavor = "balanced";
          bindings = <&mo>, <&kp>;
      };
    };
```

使い方は `&lt_sp 4 SPACE` です。

> 既存の `hm` は `quick_tap_ms`（アンダースコア）と書かれています。このフォークの `zmk,behavior-hold-tap.yaml` には `quick-tap-ms` と並んで旧名の `quick_tap_ms` も定義されているため、どちらでも有効です。新しく書く場合は `quick-tap-ms` を使いましょう（[Step06](./step06_zephyr_devicetree.md)）。

### 2.4 課題 C: combo（J + K 同時押しで ESC）

combo のバインディング定義は `app/dts/bindings/zmk,combos.yaml` です。

```yaml
compatible: "zmk,combos"
child-binding:
  properties:
    bindings:      { type: phandle-array, required: true }
    key-positions: { type: array, required: true }
    timeout-ms:    { type: int, default: 50 }
    require-prior-idle-ms: { type: int, default: -1 }
    slow-release:  { type: boolean }
    layers:        { type: array, default: [-1] }
```

`/ { ... }` 直下、`keymap` と同じ階層に、次の combo を追加します。

```dts
    combos {
        compatible = "zmk,combos";
        combo_esc {
            timeout-ms = <50>;
            key-positions = <41 42>;   /* J K */
            bindings = <&kp ESC>;
            layers = <0>;              /* Base のみ */
        };
    };
```

### 2.5 予測してから検証する

| 操作 | 予測される挙動 | LED の左インジケーター（Step18） |
|------|-------------|------------------------------|
| Space を長押し | Nav レイヤー | index 4 → 予約レイヤー Red と同じ配色（赤系） |
| Space 長押し + J | ↓ を出力 | 同上 |
| J と K を 50ms 以内に同時押し | ESC | Base の色のまま |
| J → 100ms 後に K | `jk` と入力 | Base の色のまま |

> レイヤー色は index から決まるため、新しいレイヤーが Red の色を「奪う」ことになります。予約レイヤーを Studio で追加した場合は、さらに後ろの index になります（[Step21](./step21_zmk_studio.md)）。

### 2.6 Studio との関係

- Studio を使っている場合、`keymap/l/*` の上書きが残っていると、`.keymap` の変更が反映されないことがあります。その場合は Studio で "Restore Stock Settings" を実行してください。
- **レイヤーを挿入すると、レイヤー ID がずれます**。既存の上書き（ID ベースで保存）が、別のレイヤーに適用されてしまう可能性があります。挿入の前に Restore Stock Settings を実行しておくのが安全です（推定。保存キーが `keymap/l/<layer_id>/<pos>` であることから導いた結論です）。

### 2.7 JSON について

`config/keymap.json` は旧 Web GUI 用のデータで、ビルドには使われません（[Step21](./step21_zmk_studio.md)）。同期させるかどうかは任意です。

---

## 演習 3: 外部モジュールで独自ビヘイビアを作る（★★★★★）

### 3.1 目標

`&kp_twice KEY` というビヘイビアを作ります。押すと KEY を **2 回**送信し、押した回数をログに出します。

ZMK 本体を改変せず、**Zephyr モジュール**として外付けで実装します。

### 3.2 仕組み

ファイル: `app/CMakeLists.txt`（ZMK フォーク）

```cmake
set(ZEPHYR_EXTRA_MODULES "${ZMK_EXTRA_MODULES};${CMAKE_CURRENT_SOURCE_DIR}/module;${CMAKE_CURRENT_SOURCE_DIR}/keymap-module")
```

`-DZMK_EXTRA_MODULES=<path>` を渡すと、そのディレクトリが Zephyr モジュールとして読み込まれます。ZMK 本体の `app/module/zephyr/module.yml` と同じ形式で書けば、次の 3 つがすべて取り込まれます。

- Kconfig
- CMake
- DTS ルート（`dts/bindings` と `dts/` 配下の include）

### 3.3 ディレクトリ構成

```
zmk-kp-twice/
├── zephyr/
│   └── module.yml
├── CMakeLists.txt
├── Kconfig
├── dts/
│   ├── bindings/
│   │   └── behaviors/
│   │       └── zmk,behavior-kp-twice.yaml
│   └── behaviors/
│       └── kp_twice.dtsi
└── src/
    └── behavior_kp_twice.c
```

### 3.4 `zephyr/module.yml`

```yaml
name: zmk-kp-twice
build:
  cmake: .
  kconfig: Kconfig
  settings:
    dts_root: .
```

これは ZMK 本体の `app/module/zephyr/module.yml`（`build: cmake: . / kconfig: Kconfig / settings: dts_root: .`）と同じ構造です。

### 3.5 DT バインディング `dts/bindings/behaviors/zmk,behavior-kp-twice.yaml`

```yaml
description: Send a key twice per press

compatible: "zmk,behavior-kp-twice"

include: one_param.yaml
```

`one_param.yaml` は ZMK 本体の `app/dts/bindings/behaviors/` にあり、`#binding-cells = <1>` を要求します。引数を持たないビヘイビアなら `zero_param.yaml` を使います（例: `zmk,behavior-none.yaml`）。

### 3.6 DT ノード `dts/behaviors/kp_twice.dtsi`

```dts
/ {
    behaviors {
        kp_twice: kp_twice {
            compatible = "zmk,behavior-kp-twice";
            #binding-cells = <1>;
            display-name = "Key Press Twice";
        };
    };
};
```

ZMK 本体の `none.dtsi` は `/omit-if-no-ref/` で囲まれていますが、ここでは省略しています。そのため、参照されていなくても常にビルドに含まれます。

### 3.7 Kconfig

```kconfig
config ZMK_BEHAVIOR_KP_TWICE
    bool
    default y
    depends on DT_HAS_ZMK_BEHAVIOR_KP_TWICE_ENABLED
```

`DT_HAS_<COMPAT>_ENABLED` は、Zephyr が DT から自動生成する Kconfig シンボルです（[Step07](./step07_zephyr_kconfig.md)）。DT に `okay` のノードが存在するときだけ、ビヘイビアのコードがビルドされます。

### 3.8 CMakeLists.txt

```cmake
if(CONFIG_ZMK_BEHAVIOR_KP_TWICE)
  if((NOT CONFIG_ZMK_SPLIT) OR CONFIG_ZMK_SPLIT_ROLE_CENTRAL)
    target_sources(app PRIVATE src/behavior_kp_twice.c)
  endif()
endif()
```

- `target_sources(app ...)` で、ZMK の `app` ターゲットにソースを追加します。こうすると `app` の include パス（`zmk/app/include`）がそのまま使えます。これはコミュニティのモジュールで一般的なパターンです（推定。ZMK 本体のドキュメントでも同様の例が示されています）。
- キーマップは central にしかないので、peripheral（右）ではビルドしません。

### 3.9 ドライバ本体 `src/behavior_kp_twice.c`

API は、このフォークの `app/include/drivers/behavior.h` と `behavior_key_press.c`、`behavior_none.c` で確認したものです。

```c
/*
 * SPDX-License-Identifier: MIT
 */

#define DT_DRV_COMPAT zmk_behavior_kp_twice

#include <zephyr/device.h>
#include <zephyr/kernel.h>
#include <zephyr/logging/log.h>
#include <drivers/behavior.h>

#include <zmk/behavior.h>
#include <zmk/events/keycode_state_changed.h>

LOG_MODULE_DECLARE(zmk, CONFIG_ZMK_LOG_LEVEL);

#if DT_HAS_COMPAT_STATUS_OKAY(DT_DRV_COMPAT)

#if IS_ENABLED(CONFIG_ZMK_BEHAVIOR_METADATA)
static const struct behavior_parameter_value_metadata param_values[] = {
    {
        .display_name = "Key",
        .type = BEHAVIOR_PARAMETER_VALUE_TYPE_HID_USAGE,
    },
};

static const struct behavior_parameter_metadata_set param_metadata_set[] = {{
    .param1_values = param_values,
    .param1_values_len = ARRAY_SIZE(param_values),
}};

static const struct behavior_parameter_metadata metadata = {
    .sets_len = ARRAY_SIZE(param_metadata_set),
    .sets = param_metadata_set,
};
#endif

struct kp_twice_data {
    uint32_t presses;
};

static int kp_twice_init(const struct device *dev) { return 0; }

static int on_pressed(struct zmk_behavior_binding *binding,
                      struct zmk_behavior_binding_event event) {
    const struct device *dev = zmk_behavior_get_binding(binding->behavior_dev);
    struct kp_twice_data *data = dev->data;

    data->presses++;
    LOG_INF("kp_twice: position %d keycode 0x%02X count %u", event.position, binding->param1,
            data->presses);

    raise_zmk_keycode_state_changed_from_encoded(binding->param1, true, event.timestamp);
    raise_zmk_keycode_state_changed_from_encoded(binding->param1, false, event.timestamp);
    return raise_zmk_keycode_state_changed_from_encoded(binding->param1, true, event.timestamp);
}

static int on_released(struct zmk_behavior_binding *binding,
                       struct zmk_behavior_binding_event event) {
    return raise_zmk_keycode_state_changed_from_encoded(binding->param1, false, event.timestamp);
}

static const struct behavior_driver_api kp_twice_api = {
    .binding_pressed = on_pressed,
    .binding_released = on_released,
#if IS_ENABLED(CONFIG_ZMK_BEHAVIOR_METADATA)
    .parameter_metadata = &metadata,
#endif
};

static struct kp_twice_data kp_twice_data_0;

BEHAVIOR_DT_INST_DEFINE(0, kp_twice_init, NULL, &kp_twice_data_0, NULL, POST_KERNEL,
                        CONFIG_KERNEL_INIT_PRIORITY_DEFAULT, &kp_twice_api);

#endif
```

コードの解説:

| 要素 | 根拠と説明 |
|------|-----------|
| `BEHAVIOR_DT_INST_DEFINE(inst, init, pm, data, config, level, prio, api)` | `behavior.h` で `DEVICE_DT_INST_DEFINE(inst, __VA_ARGS__); BEHAVIOR_DEFINE(DT_DRV_INST(inst))` と定義されています。Zephyr のデバイス定義に加えて、ZMK のビヘイビア登録（ローカル ID やメタデータ用のセクション）を行います。 |
| `zmk_behavior_get_binding(name)` | `binding->behavior_dev` はデバイス**名**（文字列）です。ここから `struct device *` を引きます（[Step12](./step12_zmk_keymap_behaviors.md)）。 |
| `raise_zmk_keycode_state_changed_from_encoded` | `include/zmk/events/keycode_state_changed.h` の inline 関数です。`&kp` と同じく、エンコード済みのキーコード（ページ + ID + 修飾キー）からイベントを発行します。 |
| `.parameter_metadata` | Studio がパラメータを「HID usage」として表示するための情報です（[Step21](./step21_zmk_studio.md)）。 |
| `.locality` | 省略すると既定の central になります。`&stp_indicators` のように右にも伝える必要がある場合は、`BEHAVIOR_LOCALITY_GLOBAL` を指定します（[Step18](./step18_lighting_kinesis.md)）。 |

> 複数のインスタンスに対応したい場合は、`behavior_reset.c` と同じように `#define KPT_INST(n) ... BEHAVIOR_DT_INST_DEFINE(n, ...)` を定義し、`DT_INST_FOREACH_STATUS_OKAY(KPT_INST)` で展開します。

### 3.10 キーマップから使う

```dts
#include <behaviors.dtsi>
#include <behaviors/kp_twice.dtsi>   /* モジュールの dts/ が include パスに入る */
...
&kp_twice N0
```

DTS ルートを登録すると、`<dts_root>/dts` がプリプロセッサの include パスに追加されます（Zephyr の `dts.cmake` の仕様）。

### 3.11 ビルドに組み込む（Docker の場合）

[`Makefile`](../../Makefile) は `config/` だけを `/app/config` に**読み取り専用**でマウントします。そこで、モジュールを `config/` の下に置くのが最も簡単です。

1. `config/modules/zmk-kp-twice/` に、上記のファイル一式を配置します。
2. [`bin/build.sh`](../../bin/build.sh) の左ビルド行の末尾に、`-DZMK_EXTRA_MODULES="${PWD}/config/modules/zmk-kp-twice"` を追加します。
3. `make left` を実行します。`build.sh` は Dockerfile の `COPY bin/build.sh ./` でイメージに取り込まれ、`make` は毎回 `docker build` を実行するので、変更は自動で反映されます。

> GitHub Actions でビルドする場合は、[`.github/workflows/build.yml`](../../.github/workflows/build.yml) の `West Build (left)` にも同じ `-DZMK_EXTRA_MODULES=...` を追加します。

### 3.12 テスト（native_posix）

[Step20](./step20_debugging.md) の `run-test.sh` は、`ZMK_EXTRA_MODULES` を `west build` に渡します。

`tests/kp-twice/basic/` に次のファイルを作り、`ZMK_EXTRA_MODULES=/path/zmk-kp-twice ./run-test.sh tests/kp-twice/basic` を実行します。

- `native_posix_64.keymap`（`&kscan` の `events` で `ZMK_MOCK_PRESS(0,0,10)` / `ZMK_MOCK_RELEASE(0,0,10)`）
- `events.patterns`
- `keycode_events.snapshot`

snapshot に press、release、press、release の 4 行が出れば成功です。

---

## 演習 4: 独自の ZMK フォークを使う（★★★★☆）

### 4.1 現状

[`config/west.yml`](../../config/west.yml):

```yaml
manifest:
  remotes:
    - name: zmkfirmware
      url-base: https://github.com/zmkfirmware
    - name: refil
      url-base: https://github.com/refil
  projects:
    - name: zmk
      remote: refil
      revision: adv360-z3.5-2
      import: app/west.yml
  self:
    path: config
```

`import: app/west.yml` で、ZMK が指定する Zephyr（`zmkfirmware/zephyr` の `v3.5.0+zmk-fixes`）、nanopb、zmk-studio-messages が芋づる式に取得されます（[Step08](./step08_west_build_system.md)）。

### 4.2 手順

1. GitHub で `ReFil/zmk` をフォークし、`adv360-z3.5-2` から `my-adv360` ブランチを作ります。
2. フォーク側で小さな変更を入れます。例: `app/src/rgb_underglow.c` の Kinesis 色テーブルで 1 色だけ変える（[Step18](./step18_lighting_kinesis.md)）。
3. `config/west.yml` を書き換えます。

   ```yaml
   remotes:
     - name: me
       url-base: https://github.com/<your-account>
   projects:
     - name: zmk
       remote: me
       revision: my-adv360
       import: app/west.yml
   ```

4. **Docker イメージを作り直します**。`make clean_image` の後に `make` を実行します。

### 4.3 なぜイメージの再ビルドが必要か

[`Dockerfile`](../../Dockerfile):

```dockerfile
COPY config/west.yml config/west.yml
RUN west init -l config
RUN west update
```

`west update` は **`docker build` の時点**で実行され、ソースはイメージのレイヤーに焼き込まれます。

- `west.yml` の内容が変われば、`COPY` レイヤーのキャッシュが無効になり、再取得されます。
- しかし、**ブランチ名が同じまま**フォークに push しただけの場合は、`west.yml` が変わりません。キャッシュが使われ、**古い ZMK のままビルドされます**。

このため、`make clean_image` で明示的にイメージを削除するか、`revision` にコミットハッシュを書くのが確実です。

> CI（`build.yml`）は `actions/cache` で west モジュールをキャッシュしています（`cache-name: cache-zephyr-modules`）。ブランチを指定しているとキャッシュの影響を受ける可能性があるため、revision はコミットハッシュで固定することを推奨します（推定。キャッシュキーの定義は `build.yml` で確認してください）。

### 4.4 上流への追従

```bash
git remote add refil https://github.com/ReFil/zmk
git fetch refil
git rebase refil/adv360-z3.5-2   # 自分の my-adv360 ブランチ上で
```

Kinesis 側の更新（このリポジトリの CHANGELOG を参照）に追従するときは、`west.yml` の `revision` が上流でどう変わったかも確認してください。

---

## 演習 5: USB ロギングでキー入力を端から端まで追う（★★★★☆）

### 5.1 ビルド

[Step20](./step20_debugging.md) で見たスニペット `zmk-usb-logging` は、次のように構成されています。

```yaml
name: zmk-usb-logging
append:
  EXTRA_CONF_FILE: zmk-usb-logging.conf      # CONFIG_ZMK_USB_LOGGING=y
  EXTRA_DTC_OVERLAY_FILE: zmk-usb-logging.overlay  # zephyr,console = CDC ACM
```

`bin/build.sh` の左ビルドを一時的に次のように変更します（Studio のスニペットは外します）。

```bash
west build -s zmk/app -p -d build/left -b adv360_left -S zmk-usb-logging -- -DZMK_CONFIG="${PWD}/config"
```

> `-S studio-rpc-usb-uart -S zmk-usb-logging` のようにスニペットを併用すると、CDC ACM が 2 つになります。この構成が動作するかは**要実機確認**です。まずは単独で試してください。

### 5.2 ログの観察

PC 側でシリアルポートを開きます。

- Windows: Tera Term、PuTTY、または `python -m serial.tools.miniterm COMx`
- Linux: `screen /dev/ttyACM0`

この状態で `A` キーを 1 回押すと、次のようなログが流れるはずです。いずれもこのフォークのソースに実在する `LOG_DBG` です。

| 順 | ソース | ログ書式 | 意味（ステップ） |
|----|-------|---------|-----------------|
| 1 | `physical_layouts.c:210` | `Row: %d, col: %d, position: %d, pressed: %s` | kscan → マトリクス変換（Step11） |
| 2 | `keymap.c:697` | `layer_id: %d position: %d, binding name: %s` | レイヤー解決（Step12） |
| 3 | `behaviors/behavior_key_press.c:44` | `position %d keycode 0x%02X` | `&kp` 押下 |
| 4 | `hid_listener.c:37` | `usage_page 0x%02X keycode 0x%02X implicit_mods ...` | HID レポート更新（Step13） |
| 5 | `endpoints.c:191` | `usage page 0x%02X` | USB / BLE エンドポイントへ送信（Step13/14） |

> 右手のキーを押した場合は、1 の前に split の受信（BLE GATT 通知）が入ります（[Step15](./step15_split_architecture.md)）。右は USB ロギングなしでビルドされているため、右側のログは見えません。

### 5.3 課題

1. `&hm`（hold-tap）のキーを、タップとホールドでそれぞれ押します。ログの順序がどう違うかを記録してください。hold-tap はキーの判定が確定するまで、後続のイベントを保留（キャプチャ）します。
2. 演習 3 の `&kp_twice` を押し、`LOG_INF` の行と 4 回分の HID ログを確認します。
3. タイムスタンプ（ログの先頭 `[hh:mm:ss.mmm,uuu]`）から、キーを押してから HID 送信までの遅延を見積もります。kscan のデバウンス時間と比べてみましょう。

---

## 演習 6: 消費電力を測る（★★★★☆、測定器が必要）

### 6.1 測定系

```
 ┌────────────┐     ┌──────────────┐
 │ PPK2       │ VOUT│ Adv360 左    │
 │ (Source    ├────►│ バッテリー端子│  ← 内蔵電池を外し、PPK2 から 3.7〜4.0V を供給
 │  meter)    │ GND │              │
 └────────────┘◄────┴──────────────┘
         │ USB
         ▼
       PC (nRF Connect Power Profiler)
```

> **警告**: Adv360 の筐体の開け方、バッテリーコネクタの形状、保護回路の仕様は**未公開・要実機確認**です。メーカー保証が失われる可能性があります。自信がない場合は、USB 電流計（USB 給電時の電流）で代用してください。ただし USB 給電時は充電回路の電流が混ざります。

### 6.2 測定マトリクス

| 条件 | 関連する Kconfig / 操作 | 期待される傾向 |
|------|----------------------|--------------|
| アクティブ（タイピング中）、RGB / バックライト ON | `ZMK_RGB_UNDERGLOW_ON_START`、`BACKLIGHT_BRT_START=20` | 最大 |
| バックライト OFF（`&bl BL_TOG`） | PWM を停止 | 低下 |
| アイドル（30 秒放置、auto-off で LED 消灯） | `ZMK_RGB_UNDERGLOW_AUTO_OFF_IDLE`、`BACKLIGHT_AUTO_OFF_IDLE` | 大きく低下 |
| BLE 接続中アイドル | 接続間隔（Step14） | 周期的なスパイク |
| ディープスリープ | `ZMK_SLEEP`、`IDLE_SLEEP_TIMEOUT` | 最小（µA オーダー） |
| TX 電力の違い | `BT_CTLR_TX_PWR_PLUS_8` を外す | スパイクの高さが変化 |

[Step18](./step18_lighting_kinesis.md) で見たとおり、WS2812 系の LED は、消灯（全色 0）していても静止電流を消費します（値は品種によって異なり、データシートで要確認）。そのため、`EXT_POWER` で LED の電源を切る効果を確認してみましょう。

### 6.3 考察課題

1. スリープ時の電流から、電池容量（Adv360 の公称容量は**要確認**）でのスタンバイ日数を計算してください。
2. BLE の接続間隔と、スパイクの周期の関係を説明してください。
3. `CONFIG_ZMK_IDLE_SLEEP_TIMEOUT` を短くすると、ユーザー体験はどう変わりますか。復帰の操作と、再接続にかかる時間の観点で考えてください。

---

## コードリーディング（総まとめ）

カスタマイズで触る頻度が高い場所を、もう一度一覧にします。

| 目的 | ファイル |
|------|---------|
| キーマップ / ビヘイビアの定義 | [`config/adv360.keymap`](../../config/adv360.keymap)、[`config/macros.dtsi`](../../config/macros.dtsi) |
| ボードの Kconfig 既定値 | [`config/boards/arm/adv360/adv360_left_defconfig`](../../config/boards/arm/adv360/adv360_left_defconfig)、[`Kconfig.defconfig`](../../config/boards/arm/adv360/Kconfig.defconfig) |
| ハードウェア定義 | [`adv360.dtsi`](../../config/boards/arm/adv360/adv360.dtsi)、[`adv360_left.dts`](../../config/boards/arm/adv360/adv360_left.dts) |
| 物理レイアウト | [`adv360-layouts.dtsi`](../../config/boards/arm/adv360/adv360-layouts.dtsi) |
| 取得する ZMK | [`config/west.yml`](../../config/west.yml) |
| ビルド手順 | [`Makefile`](../../Makefile)、[`bin/build.sh`](../../bin/build.sh)、[`Dockerfile`](../../Dockerfile)、[`.github/workflows/build.yml`](../../.github/workflows/build.yml) |
| ビヘイビア API | [`app/include/drivers/behavior.h`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/include/drivers/behavior.h) |
| 参考になる実装 | [`behavior_key_press.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/behaviors/behavior_key_press.c)、[`behavior_none.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/behaviors/behavior_none.c)、[`behavior_reset.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/behaviors/behavior_reset.c) |
| モジュールの読み込み | [`app/CMakeLists.txt`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/CMakeLists.txt)、[`app/keymap-module/modules/modules.cmake`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/keymap-module/modules/modules.cmake) |

---

## 図解: カスタマイズの影響範囲

```mermaid
flowchart TB
    subgraph REPO[このリポジトリ]
      CONF[config/*.conf] -->|Kconfig| KC[.config]
      KM[config/*.keymap] -->|DT| DTS[zephyr.dts]
      BRD[config/boards/arm/adv360/*] --> KC
      BRD --> DTS
      WY[config/west.yml] -->|west update<br/>docker build 時| SRC
      BS[bin/build.sh / build.yml] -->|-S snippet<br/>-DZMK_EXTRA_MODULES| CMK
    end
    subgraph SRC[取得されるソース]
      ZMK[refil/zmk adv360-z3.5-2]
      ZEP[zmkfirmware/zephyr v3.5.0+zmk-fixes]
      MOD[外部モジュール]
    end
    CMK[CMake configure] --> KC
    CMK --> DTS
    SRC --> CMK
    KC --> CC[コンパイル]
    DTS --> CC
    CC --> UF2[zmk.uf2]
    UF2 -->|ブートローダー| FL[(Flash 0x26000~)]
    STUDIO[ZMK Studio] -->|RPC| NVS[(NVS keymap/l/*)]
    NVS -.起動時に上書き.-> RUN[実行時キーマップ]
    FL --> RUN
```

---

## ハンズオン（まとめ課題）

1. 演習 1〜3 をすべて適用したファームウェアをビルドし、`build/left/zephyr/zephyr.map` を確認します。`behavior_kp_twice` のシンボルがリンクされていることを確かめてください（Step20）。
2. ビルド前後の `rom_report`（`west build -t rom_report`）を比べ、モジュールの追加で増えた Flash 使用量を記録します。
3. 作業ブランチの変更をすべて `git diff main` で見直し、「どのファイルの変更が、どのビルド段階（Kconfig / DT / C / west）に効くか」を自分の言葉で注記します。
4. 最後に `git switch` で元のブランチに戻し、元のファームウェアを書き込み直します。Studio の上書きがある場合は Restore Stock Settings も実行します。

---

## 全 22 ステップ 総合セルフチェックリスト

各項目について、「説明できる」と言えるものにチェックを付けてください。

### 基礎とハードウェア

- [ ] **Step01**: このリポジトリが「ZMK のユーザー設定リポジトリ」であり、ファームウェアの本体は `west.yml` が指す refil/zmk であることを説明できる。
- [ ] **Step02**: nRF52840 の主要スペック（Cortex-M4F 64MHz、1MB Flash、256KB RAM、BLE 5、USB）と、主要な周辺機能（GPIO / SPI / PWM / SAADC）を挙げられる。
- [ ] **Step03**: Adv360 の左右ボード定義、キーマトリクスとマトリクス変換、LED / バックライトのピン割り当てを、DTS から読み取れる。

### RTOS と Zephyr

- [ ] **Step04**: スレッド、割り込み、セマフォ、ワークキューの違いと使い分けを説明できる。
- [ ] **Step05**: Zephyr のデバイスモデル（`DEVICE_DT_DEFINE`、初期化レベル）と、`SYS_INIT` を説明できる。
- [ ] **Step06**: Devicetree のノード、プロパティ、phandle、overlay、バインディング YAML の関係を説明できる。
- [ ] **Step07**: Kconfig の defconfig、`.conf`、`select` / `imply` / `depends on` の違いと、`.config` の確認方法を説明できる。
- [ ] **Step08**: west のマニフェストと import、`west build` の流れ（CMake → Kconfig → DT → コンパイル → UF2）を説明できる。
- [ ] **Step09**: Makefile → Docker → `build.sh` の流れと、CI の Legacy / Clique の 2 ジョブを説明できる。

### ZMK

- [ ] **Step10**: ZMK のイベントマネージャ（raise / listener / subscription）と、ビヘイビアのデバイスモデルを説明できる。
- [ ] **Step11**: kscan → position イベント → keymap → behavior → keycode イベント → HID の経路を説明できる。
- [ ] **Step12**: レイヤーの状態、`&mo` / `&tog` / `&lt`、hold-tap の flavor、透過 `&trans` を説明できる。
- [ ] **Step13**: HID レポート（6KRO / NKRO、拡張レポート）と、日本語キー（INT1〜5 / LANG）の扱いを説明できる。
- [ ] **Step14**: BLE のプロファイル、ボンディング、`&bt BT_SEL` / `BT_CLR`、接続パラメータを説明できる。
- [ ] **Step15**: central / peripheral の役割分担、split の GATT サービス、ビヘイビアの locality を説明できる。
- [ ] **Step16**: NVS と settings サブシステム、ZMK の保存キー（BLE ボンド、バックライト、`keymap/l/*`）を説明できる。
- [ ] **Step17**: アイドル / スリープの遷移、`EXT_POWER`、LED 自動消灯による省電力を説明できる。

### Kinesis 固有と運用

- [ ] **Step18**: WS2812 を SPI で駆動する仕組み（0x70 / 0x40 @ 4MHz）、PWM バックライト、3 つのインジケーター LED の意味、レイヤー index と色の対応を説明できる。
- [ ] **Step19**: Flash のメモリマップ（MBR、アプリ 0x26000〜、ブートローダー 0xF4000〜）、UF2 の形式、`&bootloader` の仕組み、左右の書き込み手順と復旧方法を説明できる。
- [ ] **Step20**: USB ロギング、SWD デバッガ、GDB、HardFault の解析、native_posix テストを、状況に応じて使い分けられる。
- [ ] **Step21**: ZMK Studio の RPC の層構造、ロック、物理レイアウト、`keymap/l/*` の保存と Restore Stock Settings を説明できる。
- [ ] **Step22**: `.conf` の追加、レイヤー / combo の追加、外部モジュールの作成、フォークの利用、ログによる追跡、電力測定を、自力で実施できる。

すべてにチェックが付いたら、ZMK の上流ドキュメントや Discord で、他のユーザーの設定やモジュールを読んでみましょう。今の知識なら、ほとんどのコードを「どの層の話か」で整理して読めるはずです。

---

## 理解度チェック

**Q1.** `config/adv360.conf` と `config/adv360_left.conf` の両方を置いた場合、左のビルドではどちらが使われますか。`.overlay` の場合はどうですか。

<details><summary>解答</summary>

`.conf` は**両方とも**読み込まれます（`modules.cmake` は存在する候補をすべて `EXTRA_CONF_FILE` に追加します）。

`.overlay` は、最初に見つかった 1 つだけが使われます。

</details>

**Q2.** 演習 2 で新しいレイヤーを `layer_mod` と `extra1` の間に挿入すると、Nav レイヤーの LED インジケーターは何色系になりますか。理由も答えてください。

<details><summary>解答</summary>

赤系（予約レイヤー Red と同じ配色）になります。

Kinesis の実装では、LED の色を `zmk_keymap_highest_layer_active()` が返す **index** で決めています。Nav レイヤーは index 4 になり、元の extra1（Red）が使っていた色の枠を使うためです（[Step18](./step18_lighting_kinesis.md)）。

</details>

**Q3.** 外部モジュールの `CMakeLists.txt` で、ソースの追加を `(NOT CONFIG_ZMK_SPLIT) OR CONFIG_ZMK_SPLIT_ROLE_CENTRAL` で囲む理由は何ですか。

<details><summary>解答</summary>

キーマップとビヘイビアの解決は central（左）だけで行われるからです。peripheral（右）にキー送信のビヘイビアを入れても使われず、Flash の無駄になります。

ただし、`BEHAVIOR_LOCALITY_GLOBAL` / `EVENT_SOURCE` のビヘイビア（LED 制御など）は右でも実行されます。その場合は条件を外す必要があります。

</details>

**Q4.** フォークに新しいコミットを push して `make` を実行したのに、変更が反映されません。最も考えられる原因と対処法は何ですか。

<details><summary>解答</summary>

**原因**: `west update` は `docker build` の時点で実行され、イメージに焼き込まれています。`west.yml` の内容（ブランチ名）が変わらないため、Docker のレイヤーキャッシュが使われ、古いソースのままビルドされています。

**対処**: `make clean_image` でイメージを削除してから再ビルドします。または `revision` に新しいコミットハッシュを指定し、`west.yml` 自体を変更します。

</details>

**Q5.** USB ロギングで `layer_id: 4 position: 70, binding name: ...` というログが出ました。何が分かりますか。また、このログを出しているのは左右どちらのユニットですか。

<details><summary>解答</summary>

key position 70（Base で Space の位置）が押されたとき、アクティブなレイヤーの中で、`&trans` でない最上位のレイヤーの **ID が 4** だったことが分かります。また、そのレイヤーのビヘイビア名が分かります。

このログ（`keymap.c` の LOG_DBG）を出しているのは central、つまり**左**です。右のキーであっても、キーマップの解決は左で行われます。

</details>

---

## 参考資料

- ZMK: [New Behavior](https://zmk.dev/docs/development/new-behavior)、[Modules](https://zmk.dev/docs/features/modules)、[Combos](https://zmk.dev/docs/keymaps/combos)、[Hold-Tap](https://zmk.dev/docs/keymaps/behaviors/hold-tap)、[USB Logging](https://zmk.dev/docs/development/usb-logging)、[Power Profiler](https://zmk.dev/power-profiler)
- Zephyr: [Modules](https://docs.zephyrproject.org/3.5.0/develop/modules.html)、[Snippets](https://docs.zephyrproject.org/3.5.0/build/snippets/index.html)
- Nordic: [Power Profiler Kit II](https://www.nordicsemi.com/Products/Development-hardware/Power-Profiler-Kit-2)
- リポジトリ: [`CHANGELOG.md`](../../CHANGELOG.md)、[`UPGRADE_JA.md`](../../UPGRADE_JA.md)、[`assets/key-positions.md`](../../assets/key-positions.md)

---

## 次のステップ

お疲れさまでした。これでカリキュラムは完了です 🎉

全体の目次に戻って、気になったステップを復習したり、セルフチェックリストで「説明できない」項目を重点的に読み直したりしてください。

👉 [カリキュラム目次（README）に戻る](./README.md)
