# Step 01: 全体像・レイヤー構造・リポジトリ地図・学習の進め方

> 前提: なし（この教材の入口） / 所要時間目安: 2〜3 時間 / 難易度: ★☆☆☆☆

## 学習目標

- Kinesis Advantage360 Pro（以下 Adv360 Pro）のファームウェアが **どの層の技術の積み重ね** でできているかを、ハードウェアから CI まで 7 層で説明できる
- 本リポジトリ（`Adv360-Pro-ZMK-Japanese`）の **追跡対象ファイルすべて** について、何のためにあり、ビルドのどこで使われるかを言える
- 「ユーザー設定リポジトリ」「Kinesis 系 ZMK フォーク」「Zephyr」の 3 つのリポジトリの関係（west manifest による連結）を図で描ける
- ビルドで実際に使われるボード定義が **本リポジトリの `config/boards/arm/adv360/`** であることを、CMake のソースを根拠に説明できる
- 全 22 ステップのロードマップを把握し、自分の目的に応じた学習順序を選べる

---

## 1. Adv360 Pro ファームウェアとは何か

Adv360 Pro は左右分離型のエルゴノミクスキーボードで、**左右それぞれに Nordic nRF52840 SoC** を 1 個ずつ搭載しています。
左右は Bluetooth Low Energy（BLE）で互いに通信し、PC とは USB または BLE で接続します。

そのファームウェアは **ZMK Firmware**（Zephyr Mechanical Keyboard）という OSS で、ZMK はさらに **Zephyr RTOS** の上に作られたアプリケーションです。
ただし、本家 ZMK そのものではなく、Kinesis 向けの機能（レイヤー色インジケータ、左右の LED 状態同期など）を追加した **フォーク** を使っています。

本リポジトリは、そのフォークを「ライブラリ」として取り込み、**キーマップやボード定義などユーザー側の設定だけ** を持つ「ZMK config リポジトリ」です。
C のソースコードは 1 行も含まれていません。それでも、ビルドの結果できる `.uf2` は数百 KB の完全なファームウェアです。
この「設定だけのリポジトリから完全なファームウェアができる」仕組みを分解して理解するのが、本カリキュラム全体のテーマです。

### 1.1 一文で言うと

> **nRF52840 という BLE 対応マイコンの上で、Zephyr RTOS がスレッド・割込み・ドライバを提供し、ZMK がその上でキースキャン→キーマップ→HID 送信を行う。Kinesis フォークが LED まわりを拡張し、本リポジトリの config/ がボード配線とキー配置を与え、Docker / GitHub Actions がそれを `.uf2` に焼き上げる。**

---

## 2. 7 層のレイヤー構造

### 2.1 全体図

```mermaid
flowchart TB
    subgraph L7["⑦ ビルド / CI 層"]
        MK["Makefile / Dockerfile / bin/build.sh"]
        GA[".github/workflows/build.yml"]
    end
    subgraph L6["⑥ ユーザー設定層（本リポジトリ config/）"]
        KM["adv360.keymap / macros.dtsi / version.dtsi"]
        BD["boards/arm/adv360/*（ボード定義）"]
        WY["west.yml（依存の指定）"]
    end
    subgraph L5["⑤ Kinesis フォーク層（refil/zmk @ adv360-z3.5-2）"]
        KF["rgb_underglow.c 拡張 / split central・service 拡張 / behavior_stp_indicators.c"]
    end
    subgraph L4["④ ZMK 層（app/）"]
        ZK["kscan → keymap → behavior → HID → USB/BLE"]
    end
    subgraph L3["③ Zephyr RTOS 層（v3.5.0+zmk-fixes）"]
        ZE["kernel / drivers / Bluetooth host+controller / USB / settings+NVS"]
    end
    subgraph L2["② SoC 層（nRF52840）"]
        SO["Cortex-M4F / 1MB Flash / 256KB RAM / RADIO / USBD / GPIO / SPIM / PWM / SAADC"]
    end
    subgraph L1["① ボードハードウェア層"]
        HW["キーマトリクス / WS2812 x3 / 白色バックライト / バッテリ / USB-C"]
    end
    L7 --> L6 --> L5 --> L4 --> L3 --> L2 --> L1
```

上から下へ「より抽象的 → より物理的」に並べています。
学習は逆に **下から上** に積み上げると理解しやすいので、本カリキュラムも Step 02（SoC）から始まり、Step 22（総合演習）で上の層に戻ってきます。

### 2.2 各層の役割と本リポジトリとの接点

| 層 | 主な技術 | 本リポジトリで触れる場所 | 詳しく学ぶステップ |
|---|---|---|---|
| ① ボード HW | キーマトリクス、ダイオード、WS2812、PWM 調光、分圧抵抗、Li-ion | `config/boards/arm/adv360/adv360_left.dts` / `adv360_right.dts` / `adv360.dtsi` のピン番号 | Step 03 |
| ② SoC | nRF52840（Arm Cortex-M4F、BLE 5、USB 2.0 FS） | `adv360.dtsi` 先頭の `#include <nordic/nrf52840_qiaa.dtsi>` | Step 02 |
| ③ Zephyr | RTOS カーネル、Devicetree、Kconfig、ドライバモデル、BT スタック、NVS | `*_defconfig`、`Kconfig*`、`*.dts*` の書式そのもの | Step 04–08, 16, 17 |
| ④ ZMK | kscan、keymap、behavior、HID、split、Studio | `adv360.keymap` の `&kp` / `&mo` / `&tog` など | Step 10–15, 21 |
| ⑤ Kinesis フォーク | レイヤー色・BT プロファイル色・モディファイア色、左右 LED 同期 | `#include <dt-bindings/zmk/stp.h>`、`&stp` 系、`&rgb_ug` 拡張コマンド | Step 15, 18 |
| ⑥ ユーザー設定 | キーマップ、マクロ、ボード定義、依存バージョン | `config/` 以下すべて | Step 06, 07, 12 |
| ⑦ ビルド / CI | Docker、west、CMake、Ninja、GitHub Actions | `Makefile`、`Dockerfile`、`bin/*.sh`、`.github/workflows/build.yml` | Step 08, 09 |

### 2.3 ランタイムで見た「キーを押してから PC に届くまで」

ビルド時の層構造とは別に、**実行時のデータの流れ** も最初に頭に入れておきましょう（詳細は Step 11）。

```text
 [物理キー押下]
      │  列(col)GPIO を High にしたとき、行(row)GPIO が High になる（col2row）
      ▼
 ① GPIO 割込み（nRF52840 GPIO SENSE → GPIOTE PORT イベント）       … Step 02/03/05
      ▼
 ② kscan_gpio_matrix ドライバ（system workqueue 上でスキャン＋デバウンス） … Step 11
      ▼
 ③ matrix transform（RC(row,col) → キー位置 0..75）                   … Step 06/11
      ▼
 ④ [右手側なら] BLE split で左手(central)へ位置イベントを送信         … Step 15
      ▼
 ⑤ keymap：現在のレイヤーから binding を引く（&kp A など）            … Step 12
      ▼
 ⑥ behavior 実行 → HID レポート更新                                    … Step 12/13
      ▼
 ⑦ endpoint 選択（USB or BLE プロファイル 0–4）→ 送信                 … Step 13/14
```

左手（central）と右手（peripheral）は役割が違います。
`config/boards/arm/adv360/Kconfig.defconfig` を見ると、左手だけが `ZMK_SPLIT_ROLE_CENTRAL` を `y` にしています。

```kconfig
if BOARD_ADV360_LEFT
    config ZMK_KEYBOARD_NAME
    default "Adv360 Pro"

    config ZMK_SPLIT_ROLE_CENTRAL
    default y
endif # BOARD_ADV360_LEFT
```

つまり **PC と話すのは常に左手**で、右手は「キー位置を左手へ送るだけ」の周辺機器（peripheral）です。

---

## 3. 3 つのリポジトリと west による連結

### 3.1 依存関係

本リポジトリ単体ではビルドできません。`config/west.yml` が「どの ZMK を、どのリビジョンで使うか」を指定し、`west update` がそれを取得します。

```yaml
# config/west.yml（全文）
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

- `remote: refil` / `revision: adv360-z3.5-2` … ZMK は **https://github.com/refil/zmk の `adv360-z3.5-2` ブランチ**（Kinesis 系フォーク）から取得
- `import: app/west.yml` … ZMK 側の manifest をさらに読み込む（入れ子）
- `self: path: config` … 本リポジトリの `config/` がワークスペース内の「マニフェストリポジトリ」になる

ZMK フォーク側の `app/west.yml` は次のように Zephyr などを指定しています（抜粋）。

```yaml
# zmk/app/west.yml（抜粋）
  projects:
    - name: zephyr
      remote: zmkfirmware
      revision: v3.5.0+zmk-fixes
      clone-depth: 1
      import:
        name-blocklist:
          - ci-tools
          - hal_altera
          ...
    - name: nanopb
      revision: 8c60555d6277a0360c876bd85d491fc4fb0cd74a
      path: modules/lib/nanopb
      remote: zmkfirmware
    - name: zmk-studio-messages
      revision: 6cb4c283e76209d59c45fbcb218800cd19e9339d
      path: modules/msgs/zmk-studio-messages
      remote: zmkfirmware
```

```mermaid
flowchart LR
    A["Adv360-Pro-ZMK-Japanese<br/>config/west.yml"] -- "import app/west.yml" --> B["refil/zmk<br/>@ adv360-z3.5-2"]
    B -- "import (blocklist 付き)" --> C["zmkfirmware/zephyr<br/>@ v3.5.0+zmk-fixes"]
    B --> D["nanopb<br/>(Studio の protobuf)"]
    B --> E["zmk-studio-messages"]
    C --> F["hal_nordic / cmsis / tinycrypt など<br/>Zephyr の west.yml が持つモジュール"]
```

### 3.2 Kinesis フォークは本家 ZMK と何が違うのか

教材作成時に本家 ZMK との差分を取ると、36 コミット・約 30 ファイルの変更がありました。主なものは次のとおりです（詳細は Step 15 / Step 18）。

| ファイル（ZMK リポジトリ相対） | 変更の要旨 |
|---|---|
| `app/src/rgb_underglow.c` | レイヤー色、BT プロファイル色、モディファイア色、インジケータ表示（+300 行規模） |
| `app/src/split/bluetooth/central.c` / `service.c` | RGB / バックライト状態を central → peripheral へ送る GATT 書き込みと専用ワークキュー |
| `app/src/backlight.c` / `behaviors/behavior_backlight.c` | 左右バックライト同期 |
| `app/src/behaviors/behavior_stp_indicators.c`（新規） | `&stp` 系インジケータ behavior |
| `app/src/ext_power_generic.c` | 外部電源（LED 電源）制御の変更 |
| `app/include/dt-bindings/zmk/rgb.h` / `stp.h` | キーマップから使う定数の追加 |
| `app/Kconfig` / `app/src/split/bluetooth/Kconfig` | `ZMK_SPLIT_BLE_CENTRAL_SPLIT_LED_STACK_SIZE` などの新 Kconfig |

> **注意（このフォークを正とする）**: 本家 ZMK の最新版（Zephyr 4.x 系へ移行中）とは、ボード定義の書式（HWMv2）や一部 API が異なります。本教材は **Zephyr 3.5 ベースのこのフォーク** の実装を正として説明します。

### 3.3 どのボード定義が使われるのか（重要）

ZMK フォークの中にも Adv360 Pro 用のボード `app/boards/arm/adv360pro/`（ボード名 `adv360pro_left` / `adv360pro_right`）があります。
しかし本リポジトリのビルドコマンドは `-b adv360_left` / `-b adv360_right` を指定しています（`bin/build.sh`、`.github/workflows/build.yml`）。

この名前のボードは ZMK 本体にはなく、**本リポジトリの `config/boards/arm/adv360/`** にあります。
ZMK の CMake モジュール `zmk/app/keymap-module/modules/modules.cmake` が、`ZMK_CONFIG` に `boards` ディレクトリがあればそれをボードルートに追加するためです。

```cmake
# zmk/app/keymap-module/modules/modules.cmake（抜粋）
if (ZMK_CONFIG)
    set(ENV{ZMK_CONFIG} "${ZMK_CONFIG}")
    if(EXISTS ${ZMK_CONFIG}/boards)
        message(STATUS "Adding ZMK config directory as board root: ${ZMK_CONFIG}")
        list(APPEND BOARD_ROOT ${ZMK_CONFIG})
    endif()
```

さらに同じファイルで、キーマップは `${ZMK_CONFIG}/${BOARD}.keymap` などの候補から探されます。

```cmake
foreach(keymap_prefix ${shield_candidate_names} ${SHIELD_AS_LIST} ${SHIELD_DIR} ${KEYMAP_BOARD_REVISION_PREFIX} ${BOARD} ${BOARD_DIR_NAME})
    if (EXISTS ${keymap_dir}/${keymap_prefix}.keymap)
        set(KEYMAP_FILE "${keymap_dir}/${keymap_prefix}.keymap" CACHE STRING "Selected keymap file")
```

`BOARD=adv360_left` なので `config/adv360_left.keymap` が選ばれ、その中身は `#include "adv360.keymap"` だけです。
これが **`adv360_left.keymap` / `adv360_right.keymap` という 1 行ファイルが存在する理由** です。

```mermaid
flowchart LR
    BL["west build -b adv360_left<br/>-DZMK_CONFIG=.../config"] --> BR["BOARD_ROOT += config/"]
    BR --> BDIR["config/boards/arm/adv360/<br/>adv360_left.dts + adv360_left_defconfig"]
    BL --> KF["KEYMAP_FILE = config/adv360_left.keymap"]
    KF --> INC["#include adv360.keymap"]
    INC --> MAC["#include macros.dtsi / version.dtsi"]
```

---

## 4. リポジトリ完全地図（追跡対象ファイル全件）

`git ls-files` で得られる全ファイルを、役割ごとに分類します。リンクは本ファイル（`docs/learn/`）からの相対パスです。

### 4.1 ルート直下

| ファイル | 役割 | 使われる場面 |
|---|---|---|
| [`Makefile`](../../Makefile) | ローカルビルドの入口。`make`（左右）/`make left`（左のみ）/`make clean*` | ローカル |
| [`Dockerfile`](../../Dockerfile) | `zmkfirmware/zmk-build-arm:stable` を基に `west init/update/zephyr-export` 済みイメージを作る | ローカル |
| [`README.md`](../../README.md) / [`README_JA.md`](../../README_JA.md) | 利用者向け説明（英 / 日） | ドキュメント |
| [`CHANGELOG.md`](../../CHANGELOG.md) / [`CHANGELOG_JA.md`](../../CHANGELOG_JA.md) | 変更履歴 | ドキュメント |
| [`UPGRADE.md`](../../UPGRADE.md) / [`UPGRADE_JA.md`](../../UPGRADE_JA.md) | V2 → V3 への移行手順 | ドキュメント |
| [`CLAUDE.md`](../../CLAUDE.md) | AI エージェント向けのプロジェクト説明 | ドキュメント |
| [`LICENSE`](../../LICENSE) | ライセンス | — |
| [`settings-reset.uf2`](../../settings-reset.uf2) | 設定（NVS）消去用ファームウェア。書き込むと storage 領域を初期化する（Step 16/19） | 書き込み時 |
| [`.gitignore`](../../.gitignore) | `/firmware/*.uf2` を無視（ビルド成果物をコミットしない） | git |

### 4.2 `.github/` と `.vscode/`

| ファイル | 役割 |
|---|---|
| [`.github/workflows/build.yml`](../../.github/workflows/build.yml) | GitHub Actions。`build`（Legacy: Studio なし）と `build-clique`（左手に Studio 有効）の 2 ジョブ |
| [`.github/pull_request_template.md`](../../.github/pull_request_template.md) | PR テンプレート |
| [`.vscode/settings.json`](../../.vscode/settings.json) | 保存時の自動整形を無効化（キーマップの手整形した桁揃えを壊さないため） |

### 4.3 `bin/`

| ファイル | 役割 |
|---|---|
| [`bin/build.sh`](../../bin/build.sh) | Docker コンテナ内で実行される。`west build -s zmk/app -p -d build/left -b adv360_left -S studio-rpc-usb-uart -- -DZMK_CONFIG=... -DCONFIG_ZMK_STUDIO=y` などを実行し、`firmware/` にリネームコピー |
| [`bin/get_version.sh`](../../bin/get_version.sh) | CI 用。日付・ブランチ先頭 4 文字・コミット・`clique` を `&kp` 列に変換し `config/version.dtsi` を **上書き生成** |
| [`bin/get_version_local.sh`](../../bin/get_version_local.sh) | ローカル（Makefile）用の同等スクリプト。引数の扱いだけが異なる |

### 4.4 `config/`（ZMK_CONFIG ディレクトリ）

| ファイル | 役割 |
|---|---|
| [`config/west.yml`](../../config/west.yml) | west manifest。ZMK フォークの取得元とリビジョン |
| [`config/adv360.keymap`](../../config/adv360.keymap) | **本体キーマップ**。Base / Kp / Fn / Mod / Red / Purple / Cyan / Yellow の 8 レイヤーと `homerow_mods` |
| [`config/adv360_left.keymap`](../../config/adv360_left.keymap) | `#include "adv360.keymap"` のみ。`BOARD=adv360_left` のキーマップ探索に一致させるため |
| [`config/adv360_right.keymap`](../../config/adv360_right.keymap) | 同上（右手用） |
| [`config/macros.dtsi`](../../config/macros.dtsi) | `macro_quotes` などのマクロ定義。`adv360.keymap` の `behaviors` 内で `#include` |
| [`config/version.dtsi`](../../config/version.dtsi) | `macro_ver`（バージョン文字列を打鍵するマクロ）。ビルド時に `bin/get_version*.sh` が再生成し、Makefile は最後に `git checkout` で戻す |
| [`config/keymap.json`](../../config/keymap.json) | キーマップの JSON 表現（4 レイヤー: base/keypad/fn/mod）。Kinesis のキーマップエディタ系ツール向け。ビルドには不使用 |
| [`config/info.json`](../../config/info.json) | キー配置（x, y, w, row, col）の JSON。レイアウト描画ツール向け。ビルドには不使用 |
| [`config/keymap_default_adv360_ja.json`](../../config/keymap_default_adv360_ja.json) | 日本語既定キーマップの JSON 版。ビルドには不使用 |

### 4.5 `config/boards/arm/adv360/`（実際にビルドされるボード定義）

| ファイル | 役割 | 詳しくは |
|---|---|---|
| [`adv360.dtsi`](../../config/boards/arm/adv360/adv360.dtsi) | 左右共通 Devicetree。`nrf52840_qiaa.dtsi` を include、chosen、matrix transform（20 列×5 行）、EXT_POWER、vbatt、PWM バックライト、Flash パーティション、SPI3 上の WS2812 | Step 03/06 |
| [`adv360_left.dts`](../../config/boards/arm/adv360/adv360_left.dts) | 左手の kscan（行 5 本・列 10 本の GPIO） | Step 03 |
| [`adv360_right.dts`](../../config/boards/arm/adv360/adv360_right.dts) | 右手の kscan と `col-offset = <10>` | Step 03 |
| [`adv360_pinctrl.dtsi`](../../config/boards/arm/adv360/adv360_pinctrl.dtsi) | SPI3 MOSI = P0.20、PWM0 OUT0 = P0.17 | Step 03/06 |
| [`adv360-layouts.dtsi`](../../config/boards/arm/adv360/adv360-layouts.dtsi) | `zmk,physical-layout`（ZMK Studio が描くキー位置・サイズ・回転） | Step 21 |
| [`adv360_left_defconfig`](../../config/boards/arm/adv360/adv360_left_defconfig) | 左手 Kconfig 既定値（SoC、MPU、NVS、32kHz XTAL、RGB、PWM、BT、USB VID/PID、NKRO など） | Step 07 |
| [`adv360_right_defconfig`](../../config/boards/arm/adv360/adv360_right_defconfig) | 右手 Kconfig 既定値（左手との違いに注意） | Step 07 |
| [`Kconfig`](../../config/boards/arm/adv360/Kconfig) | `BOARD_ENABLE_DCDC`（`SOC_DCDC_NRF52X` を select） | Step 02/17 |
| [`Kconfig.board`](../../config/boards/arm/adv360/Kconfig.board) | `BOARD_ADV360_LEFT` / `BOARD_ADV360_RIGHT` の宣言 | Step 07 |
| [`Kconfig.defconfig`](../../config/boards/arm/adv360/Kconfig.defconfig) | キーボード名、central 役割、`ZMK_SPLIT`、`BT_CTLR`、USB 等の既定値 | Step 07 |
| [`adv360.yaml`](../../config/boards/arm/adv360/adv360.yaml) | Zephyr のボードメタデータ（テスト用 supported 一覧） | Step 08 |
| [`adv360.zmk.yml`](../../config/boards/arm/adv360/adv360.zmk.yml) | ZMK のボードメタデータ（features: keys / underglow / backlight） | Step 08 |
| [`board.cmake`](../../config/boards/arm/adv360/board.cmake) | `west flash` のランナー（uf2 / nrfjprog）設定 | Step 19/20 |
| [`macros.dtsi`](../../config/boards/arm/adv360/macros.dtsi) | `config/macros.dtsi` とは **内容が異なる** 別コピー（下の注意を参照） | Step 12 |

> **注意（推定）**: `config/adv360.keymap` の `#include "macros.dtsi"` は C プリプロセッサの規則（`"..."` は **インクルード元ファイルと同じディレクトリを最初に探す**）により `config/macros.dtsi` に解決されると考えられます。`config/boards/arm/adv360/macros.dtsi` はボード側に残った別版で、通常のビルドでは参照されない可能性が高いです。確実に確かめるには、ビルド後の `build/left/zephyr/zephyr.dts`（前処理済み DTS）にどちらのマクロが入っているかを見てください（ハンズオン 3）。

### 4.6 `assets/` と `doc/` と `firmware/`

| パス | 役割 |
|---|---|
| [`assets/key-positions.md`](../../assets/key-positions.md) / `key-positions.png` | キー位置番号（0〜75）の早見表。コンボやホールドタップの `key-positions` 指定に使う |
| `assets/*.jpg` | README 用スクリーンショット（commit / conflict / json / keymap / merge） |
| `assets/swatches/*.svg` | レイヤー色見本（000000, 0000FF, 00FF00, 00FFFF, FF0000, FF00FF, FFFF00, FFFFFF） |
| `doc/*.pdf` | Kinesis 公式マニュアル（ユーザーマニュアル v3-10-23 / v2-5-25 Clique / 日本語版 / QSG / FW 更新 / 設定リセット） |
| `doc/*.webp` | 日本語キー配列図 |
| `firmware/.gitkeep` | 成果物出力先ディレクトリを git に残すための空ファイル |

> 補足: `doc/plan1.md` と `doc/kinesis_advantage360_pro.md` は本教材執筆時点では git 未追跡の既存資料です。本教材はそれらより深く、実ファイルに基づいて書かれています。

---

## 5. ビルドの全体像（2 系統の成果物）

### 5.1 ローカル（Makefile）

```make
all:
	$(shell bin/get_version_local.sh clique >> /dev/null)
	$(DOCKER) build --tag zmk --file Dockerfile .
	$(DOCKER) run --rm -it --name zmk \
		-v $(PWD)/firmware:/app/firmware$(SELINUX1) \
		-v $(PWD)/config:/app/config:ro$(SELINUX2) \
		-e TIMESTAMP=$(TIMESTAMP) \
		-e COMMIT=$(COMMIT) \
		-e BUILD_RIGHT=true \
		zmk
	git checkout config/version.dtsi
```

1. `get_version_local.sh clique` が `config/version.dtsi` を書き換える
2. Docker イメージをビルド（`west init -l config` → `west update` → `west zephyr-export`）
3. コンテナで `bin/build.sh` を実行。`config/` は **読み取り専用** でマウント
4. 終わったら `version.dtsi` を git の状態に戻す

`DOCKER := $(shell { command -v podman || command -v docker; })` なので、**Podman があれば優先** されます。

### 5.2 GitHub Actions（`.github/workflows/build.yml`）

| ジョブ | 左手のビルド | 右手のビルド | アーティファクト名 |
|---|---|---|---|
| `build`（Build (Legacy)） | `-b adv360_left`（Studio なし） | `-b adv360_right` | `firmware-no-clique` |
| `build-clique`（Build (Clique)） | `-b adv360_left -S studio-rpc-usb-uart -DCONFIG_ZMK_STUDIO=y` | `-b adv360_right` | `firmware-clique` |

ZMK Studio（Kinesis の呼称は Clique）は **central（左手）だけ** に入ります。右手は常に Studio なしです。

### 5.3 出力ファイル名の違い

| 経路 | ファイル名 |
|---|---|
| ローカル `make` | `firmware/{YYYYMMDDHHMM}-{commit}-left-clique.uf2`、`...-right-clique.uf2` |
| CI | `{YYYYMMDDHHMM}-{commit7桁}-left.uf2`、`...-right.uf2`（Legacy と Clique はアーティファクト名で区別） |

> **注意（CLAUDE.md の補足）**: `CLAUDE.md` は出力名を `{...}-{left/right}-clique.uf2` と書いていますが、これは **ローカルビルドの場合のみ** です。CI ではファイル名に `-clique` が付かず、ZIP（アーティファクト）名 `firmware-clique` / `firmware-no-clique` で区別します。

---

## 6. CLAUDE.md の記述に関する注意点

本教材の正確性ルールに従い、既存の `CLAUDE.md` で誤解を招く箇所を挙げておきます（元ファイルは編集していません）。

1. **NKRO の Kconfig 名**: `CLAUDE.md` は「NKRO 有効化: `CONFIG_ZMK_HID_KEYBOARD_EXTENDED_REPORT=y`」と書いていますが、NKRO そのものは `CONFIG_ZMK_HID_REPORT_TYPE_NKRO=y` です。`EXTENDED_REPORT` は defconfig のコメントどおり「NKRO で F13–F24 や国際キー（INT1–INT5 など）を使えるようにする」ための拡張です。また **左手 defconfig にのみ** 設定されています（HID を PC に送るのは左手だけなので、右手には不要）。
2. **ボード定義の所在**: 「ボード固有の設定は `Kconfig.defconfig`」とありますが、実際にはボード定義一式（dts / defconfig / Kconfig / pinctrl / layouts）が `config/boards/arm/adv360/` にあり、ZMK 本体の `adv360pro` ボードは **使われません**。
3. **macros.dtsi が 2 つある**: `config/macros.dtsi` と `config/boards/arm/adv360/macros.dtsi` は内容が異なります（4.5 節の注意）。
4. **出力ファイル名**: 5.3 節のとおりローカルと CI で異なります。

---

## 7. 学習の進め方

### 7.1 22 ステップのロードマップ

| # | ファイル | テーマ |
|---|---|---|
| 00 | [`README.md`](./README.md) | 索引・学習ロードマップ |
| 01 | [`step01_overview.md`](./step01_overview.md) | 全体像・レイヤー構造・リポジトリ地図・学習の進め方 |
| 02 | [`step02_hardware_nrf52840.md`](./step02_hardware_nrf52840.md) | nRF52840 SoC：CPU/メモリマップ/周辺機能/クロック/電源(DCDC)/無線 |
| 03 | [`step03_hardware_adv360_board.md`](./step03_hardware_adv360_board.md) | Adv360 基板・ピン配置完全解析（行列GPIO, WS2812/SPI3, PWM0 バックライト, SAADC バッテリ, EXT_POWER, USB） |
| 04 | [`step04_rtos_fundamentals.md`](./step04_rtos_fundamentals.md) | RTOS 全般（スケジューリング、割込み、同期、タイマ、メモリ、リアルタイム性） |
| 05 | [`step05_zephyr_kernel.md`](./step05_zephyr_kernel.md) | Zephyr カーネル（スレッド, ワークキュー, k_timer, ISR, SYS_INIT レベル, デバイスモデル, ロギング） |
| 06 | [`step06_zephyr_devicetree.md`](./step06_zephyr_devicetree.md) | Devicetree（構文、バインディング、chosen、pinctrl、生成マクロ、overlay、本リポの dts 全読解） |
| 07 | [`step07_zephyr_kconfig.md`](./step07_zephyr_kconfig.md) | Kconfig（階層、defconfig、Kconfig.defconfig、.config、本リポ全設定の解説） |
| 08 | [`step08_west_build_system.md`](./step08_west_build_system.md) | West（manifest, import, update, build, snippets, board root, ZMK_CONFIG）＋ CMake/Ninja ビルドの流れ |
| 09 | [`step09_build_env_docker_ci.md`](./step09_build_env_docker_ci.md) | Docker / Makefile / build.sh / GitHub Actions / バージョンマクロ生成 / 成果物 |
| 10 | [`step10_zmk_architecture.md`](./step10_zmk_architecture.md) | ZMK 全体アーキテクチャ（ディレクトリ、main、イベントマネージャ、主要モジュール地図） |
| 11 | [`step11_zmk_input_pipeline.md`](./step11_zmk_input_pipeline.md) | 入力パイプライン（kscan GPIO matrix → デバウンス → matrix transform → position event → keymap → behavior → HID） |
| 12 | [`step12_zmk_keymap_behaviors.md`](./step12_zmk_keymap_behaviors.md) | キーマップと Behavior（構文、hold-tap、macro、layer、本リポのキーマップ全解説、日本語 INT キー） |
| 13 | [`step13_usb_hid.md`](./step13_usb_hid.md) | USB と HID（USB スタック、HID レポート記述子、NKRO/拡張レポート、JIS INT1-5/LANG、エンドポイント選択） |
| 14 | [`step14_ble_wireless.md`](./step14_ble_wireless.md) | BLE 無線（物理層、GAP/GATT、HOGP、プロファイル 0–4、ペアリング/ボンディング、送信電力、接続パラメータ） |
| 15 | [`step15_split_architecture.md`](./step15_split_architecture.md) | スプリット通信（central/peripheral、split GATT サービス、Kinesis 拡張: RGB/バックライト状態同期） |
| 16 | [`step16_storage_nvs_settings.md`](./step16_storage_nvs_settings.md) | Storage / 不揮発メモリ（Flash パーティション、NVS、settings サブシステム、何が保存されるか、settings-reset） |
| 17 | [`step17_power_management.md`](./step17_power_management.md) | 電源管理（idle/sleep、deep sleep、wakeup-source、EXT_POWER、バッテリ測定、DCDC、消費電力） |
| 18 | [`step18_lighting_kinesis.md`](./step18_lighting_kinesis.md) | ライティングと Kinesis 独自実装（WS2812 over SPI、PWM バックライト、レイヤー色/BT色/モディファイア色/インジケータ） |
| 19 | [`step19_bootloader_flashing.md`](./step19_bootloader_flashing.md) | ブートローダと書き込み（Adafruit nRF52 UF2 ブートローダ、UF2 形式、パーティション、&bootloader、リセット） |
| 20 | [`step20_debugging.md`](./step20_debugging.md) | デバッグ（USB ロギング、RTT、SWD デバッガ接続 J-Link/nrfjprog/pyOCD/OpenOCD、west flash/debug、board.cmake、BLE スニッファ、ネイティブテスト） |
| 21 | [`step21_zmk_studio.md`](./step21_zmk_studio.md) | ZMK Studio（RPC、snippet studio-rpc-usb-uart、physical layout、studio_unlock、Clique、keymap の永続化） |
| 22 | [`step22_capstone_customization.md`](./step22_capstone_customization.md) | 総合演習（カスタム behavior / ZMK module / フォーク改造 / 総復習チェックリスト） |

### 7.2 目的別のおすすめ順路

```mermaid
flowchart LR
    S1[Step01] --> A{目的は?}
    A -- "キーマップだけ変えたい" --> P1[Step06→07→12→09→19]
    A -- "ファームの仕組みを完全理解" --> P2[Step02→03→04→05→…→22 の順番通り]
    A -- "LED/Kinesis 拡張を改造したい" --> P3[Step05→06→10→15→18→22]
    A -- "無線・電池の問題を調べたい" --> P4[Step02→14→15→16→17→20]
```

### 7.3 学習のコツ

1. **必ず実物を開く**: 本教材の引用は抜粋です。エディタで該当ファイルを開き、前後を読む習慣をつけてください。
2. **ビルド成果物を読む**: `build/left/zephyr/zephyr.dts`（最終 Devicetree）、`build/left/zephyr/.config`（最終 Kconfig）、`build/left/zephyr/zephyr.map`（リンクマップ）は「理解の答え合わせ」に最適です。
3. **3 つのリポジトリを手元に置く**: `west update` 後のワークスペースには `zmk/` と `zephyr/` が並びます。`grep -rn` で横断検索しましょう。
4. **不明点は「未公開」と区別する**: 回路図は公開されていません。ソフトウェアから推定できることと、実機でしか確かめられないことを分けて考えます（Step 03）。

---

## 8. コードリーディング: ビルドスクリプト 1 本で全層をなぞる

`bin/build.sh` は短いですが、7 層すべてが顔を出します。

```bash
#!/usr/bin/env bash

set -eu                                   # エラー・未定義変数で即終了

PWD=$(pwd)                                # コンテナ内 /app
TIMESTAMP="${TIMESTAMP:-$(date -u +"%Y%m%d%H%M")}"   # Makefile から -e で渡される
COMMIT="${COMMIT:-$(echo xxxxxx)}"

# West Build (left)
west build -s zmk/app -p -d build/left -b adv360_left -S studio-rpc-usb-uart -- -DZMK_CONFIG="${PWD}/config" -DCONFIG_ZMK_STUDIO=y
```

| 引数 | 意味 | 層 |
|---|---|---|
| `west build` | Zephyr の west 拡張コマンド（内部で CMake + Ninja） | ⑦ |
| `-s zmk/app` | ソース（アプリケーション）は ZMK の `app/` | ④ |
| `-p` | pristine（毎回クリーンビルド） | ⑦ |
| `-d build/left` | ビルドディレクトリ | ⑦ |
| `-b adv360_left` | ボード名 → `config/boards/arm/adv360/adv360_left.dts` が選ばれる | ①② |
| `-S studio-rpc-usb-uart` | ZMK の snippet（Studio 用 USB UART を DTS/Kconfig に追加） | ④⑤ |
| `-DZMK_CONFIG=...` | ユーザー設定ディレクトリ（ボードルート＋キーマップ探索） | ⑥ |
| `-DCONFIG_ZMK_STUDIO=y` | Kconfig をコマンドラインで追加 | ③④ |

```bash
# Adv360 Left Kconfig file
grep -vE '(^#|^$)' build/left/zephyr/.config        # 最終 Kconfig をログへ出力（デバッグ用）
# Rename zmk.uf2
cp build/left/zephyr/zmk.uf2 "./firmware/${TIMESTAMP}-${COMMIT}-left-clique.uf2"
```

- `zmk.uf2` は `CONFIG_BUILD_OUTPUT_UF2=y`（両 defconfig）により生成されます。UF2 の書き込み先アドレスは `code_partition`（0x26000 から）です（Step 16/19）。

```bash
# Build right side if selected
if [ "${BUILD_RIGHT}" = true ]; then
    west build -s zmk/app -p -d build/right -b adv360_right -- -DZMK_CONFIG="${PWD}/config"
    ...
fi
```

- 右手は `-S` も `-DCONFIG_ZMK_STUDIO=y` もありません。

---

## 図解: 起動からキー入力待ちまで（俯瞰）

```text
電源 ON / リセット
   │
   ▼
[Adafruit nRF52 UF2 ブートローダ]（0xF4000〜, Step 19）
   │ アプリが有効なら 0x26000 のアプリへジャンプ
   ▼
[Zephyr 起動] z_cstart()  ─ EARLY → PRE_KERNEL_1（クロック, DCDC 有効化）→ PRE_KERNEL_2
   │                                                       … Step 02/05
   ▼
[main スレッド] bg_thread_main() ─ POST_KERNEL（GPIO, kscan, SPI, PWM, ワークキュー）
   │                              APPLICATION（ZMK: BLE, USB, keymap, RGB, backlight …）
   ▼
[ZMK main()]  settings_load()：NVS から BLE ボンド・Studio キーマップ等を復元  … Step 16
   │
   ▼
[待機] スレッドはすべて sleep、CPU は idle スレッドで WFI、RTC1 だけが時を刻む   … Step 04/05/17
   │ キーが押されると GPIO SENSE → 割込み → ワーク投入
   ▼
[処理] 以降は 2.3 節の流れ
```

---

## ハンズオン

### ハンズオン 1: 依存リポジトリを自分の目で見る

```bash
# WSL / Linux / macOS で（Docker を使わない場合の例）
mkdir adv360-ws && cd adv360-ws
git clone https://github.com/<あなた>/Adv360-Pro-ZMK-Japanese.git
cd Adv360-Pro-ZMK-Japanese
west init -l config
west update            # zmk/, zephyr/, modules/ が取得される
west list              # 取得されたプロジェクトとリビジョンの一覧
```

**期待結果**: `west list` に `zmk`（refil, adv360-z3.5-2）と `zephyr`（v3.5.0+zmk-fixes）、`nanopb`、`zmk-studio-messages`、Nordic HAL などが並ぶ。

### ハンズオン 2: ボードルートが追加されたことをログで確認

```bash
west build -s zmk/app -p -d build/left -b adv360_left -- -DZMK_CONFIG="$(pwd)/config" 2>&1 | tee build-left.log
grep -E "board root|Using keymap file|ZMK Config directory" build-left.log
```

**期待結果**: `Adding ZMK config directory as board root: .../config` と `Using keymap file: .../config/adv360_left.keymap` が表示される。

### ハンズオン 3: どの macros.dtsi が使われたか確かめる

```bash
grep -n "Windows Copy" build/left/zephyr/zephyr.dts || echo "board 側 macros.dtsi のマクロは含まれていない"
grep -n "macro_quotes" build/left/zephyr/zephyr.dts
```

**期待結果**: `config/boards/arm/adv360/macros.dtsi` にのみある `display-name = "Windows Copy"` が見つからなければ、4.5 節の推定が正しい。

### ハンズオン 4: 左右の defconfig の差分を取る

```bash
diff config/boards/arm/adv360/adv360_left_defconfig config/boards/arm/adv360/adv360_right_defconfig
```

**期待結果**: `BOARD_ADV360_LEFT/RIGHT`、`ZMK_RGB_UNDERGLOW_AUTO_OFF_IDLE`（左 y / 右 n）、`BT_DIS_MANUF`、`BT_BAS`、`ZMK_HID_KEYBOARD_EXTENDED_REPORT`、`ZMK_BLE_PASSKEY_ENTRY`、`ZMK_HID_INDICATORS`、`ZMK_BEHAVIOR_LOCAL_ID_TYPE_CRC16`、`ZMK_POINTING` が左手のみ、などの差が見える。それぞれ「なぜ左手だけか」を考えてみましょう（答えの多くは「HID ホストと話すのは central だけ」）。

### ハンズオン 5: リポジトリ地図を自分で作り直す

```bash
git ls-files | awk -F/ '{print $1}' | sort | uniq -c
```

**期待結果**: ディレクトリ別のファイル数が出る。4 章の表と照らし合わせ、分類漏れがないか確認する。

---

## 理解度チェック

**Q1.** 本リポジトリのビルドで使われる Adv360 Pro のボード定義はどこにありますか？ ZMK 本体の `app/boards/arm/adv360pro/` が使われない理由も答えてください。

<details><summary>解答</summary>

`config/boards/arm/adv360/`（ボード名 `adv360_left` / `adv360_right`）。ビルドで `-b adv360_left` を指定しており、この名前のボードは ZMK 本体ではなく、`ZMK_CONFIG` の `boards/` を `BOARD_ROOT` に追加する `zmk/app/keymap-module/modules/modules.cmake` の処理によって本リポジトリから見つかるため。ZMK 本体のボード名は `adv360pro_left` であり別物。

</details>

**Q2.** `config/adv360_left.keymap` の中身が `#include "adv360.keymap"` だけなのはなぜですか？

<details><summary>解答</summary>

ZMK はキーマップを `${ZMK_CONFIG}/${BOARD}.keymap` などの候補名で探す。ボード名が `adv360_left` / `adv360_right` なので、その名前のファイルが必要。左右で共通のキーマップを使うため、実体は `adv360.keymap` に置いて include している。

</details>

**Q3.** PC と HID 通信するのは左右どちらですか？ それを決めている設定はどこですか？

<details><summary>解答</summary>

左手（central）。`config/boards/arm/adv360/Kconfig.defconfig` の `if BOARD_ADV360_LEFT` ブロックで `ZMK_SPLIT_ROLE_CENTRAL` を `default y` にしている。

</details>

**Q4.** CI の `build` と `build-clique` ジョブの違いを 1 文で説明してください。

<details><summary>解答</summary>

`build-clique` は左手ビルドに `-S studio-rpc-usb-uart` と `-DCONFIG_ZMK_STUDIO=y` を付けて ZMK Studio（Clique）を有効化し、`build` は付けない（右手はどちらも Studio なし）。

</details>

**Q5.** `config/version.dtsi` は誰がいつ書き換え、ローカルビルドの最後にどうなりますか？

<details><summary>解答</summary>

ビルド前に `bin/get_version_local.sh`（ローカル）または `bin/get_version.sh`（CI）が日付・ブランチ・コミット・clique を `&kp` 列に変換して上書き生成する。ローカルの Makefile は最後に `git checkout config/version.dtsi` で元に戻す。

</details>

---

## 参考資料

- ZMK 公式ドキュメント: https://zmk.dev/docs
- ZMK フォーク（本リポジトリが使用）: https://github.com/refil/zmk/tree/adv360-z3.5-2
- ZMK のキーマップ/ボード探索ロジック: https://github.com/refil/zmk/blob/adv360-z3.5-2/app/keymap-module/modules/modules.cmake
- Zephyr（ZMK 用ブランチ）: https://github.com/zmkfirmware/zephyr/tree/v3.5.0%2Bzmk-fixes
- Zephyr 3.5 ドキュメント: https://docs.zephyrproject.org/3.5.0/
- West（Zephyr のメタツール）: https://docs.zephyrproject.org/3.5.0/develop/west/index.html
- Kinesis Advantage360 公式: https://kinesis-ergo.com/keyboards/advantage360/
- 上流の設定リポジトリ: https://github.com/KinesisCorporation/Adv360-Pro-ZMK

## 次のステップ

- [Step 02: nRF52840 SoC](./step02_hardware_nrf52840.md) — 一番下の層、SoC の中身から積み上げます。
