# Adv360 Pro / Zephyr / ZMK / ReFil 横断学習プラン（全 4 トラック・6 モジュール）

このカリキュラムは、既存の入門カリキュラム（[docs/learn/](../learn/README.md)：`Adv360-Pro-ZMK-Japanese` リポジトリ中心の全 22 ステップ）を拡張し、**Zephyr OS 本体の実ソース → ZMK 本体・Devicetree・West/ビルド・BLE/Split → ReFil フォーク固有差分（37 ファイル） → Zephyr 4.1 vs 3.5 および ZMK 本流の世代差** までを、ワークスペース内の実コードに即して一貫理解するための上級学習プランです。

---

## 1. 全体ロードマップ

```mermaid
flowchart LR
    T1["Track 1: Zephyr 3.5 基盤<br/>01 カーネル/デバイス/NVS<br/>02 DT/Kconfig/West/Build"]
    T2["Track 2: ZMK コア & 無線<br/>03 パイプライン/Keymap/USB<br/>04 BLE/Split/Studio"]
    T3["Track 3: ReFil フォーク差分<br/>05 共通祖先 3377ed02 からの<br/>37 ファイル固有実装"]
    T4["Track 4: 世代差 & 本流比較<br/>06 Zephyr 4.1 vs 3.5<br/>HwMv2 / 本流 adv360pro"]
    T1 --> T2 --> T3 --> T4
```

| トラック | モジュール | 教材ファイル | 主対象リポジトリ | 分量 / 状態 | 目安時間 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Track 1: Zephyr 理解** | Module 01 | [01_zephyr_kernel_device_model.md](./01_zephyr_kernel_device_model.md) | `zephyr-3.5-zmk` | 545 行 / 作成済み | 3〜4 時間 |
| **Track 1: Zephyr / Build** | Module 02 | [02_zephyr_devicetree_kconfig_build.md](./02_zephyr_devicetree_kconfig_build.md) | `zephyr-3.5-zmk`, `Adv360-Pro-ZMK-Japanese`, `refil-zmk` | 469 行 / 作成済み | 3〜4 時間 |
| **Track 2: ZMK 理解** | Module 03 | [03_zmk_core_pipeline.md](./03_zmk_core_pipeline.md) | `refil-zmk`, `Adv360-Pro-ZMK-Japanese` | 652 行 / 作成済み | 4〜5 時間 |
| **Track 2: ZMK BLE / Split** | Module 04 | [04_zmk_ble_split_studio.md](./04_zmk_ble_split_studio.md) | `refil-zmk`, `Adv360-Pro-ZMK-Japanese` | 538 行 / 作成済み | 4〜5 時間 |
| **Track 3: ReFil ZMK 理解** | Module 05 | [05_refil_zmk_fork_diff.md](./05_refil_zmk_fork_diff.md) | `refil-zmk`（`3377ed02..d93499bb`） | 629 行 / 作成済み | 3〜4 時間 |
| **Track 4: Zephyr 4.1 差分** | Module 06 | [06_zephyr41_vs_35_and_upstream.md](./06_zephyr41_vs_35_and_upstream.md) | `zephyr-3.5-zmk`, `zephyr-4.1-zmk`, `zmk-upstream` | 435 行 / 作成済み | 3〜4 時間 |

> [!NOTE]
> 各教材（Module 01〜06）は、ワークスペース内の実ソースコードおよび差分サマリー（`.copilot-context/refil_diff_from_3377ed02.diff`, `.copilot-context/zephyr41_vs_35_summary.md`）を `copilot-consult`（Microsoft 365 Copilot / Claude Opus 5.5）へ添付して生成し、GFM 整合とリンク検証を行ったものです。各教材内の `L123` 等の行番号表記は、原則として添付サマリー内の位置を示します（実ファイル上の行番号はハンズオン時の `grep -n` 等で確認してください）。

---

## 2. ワークスペース構成（一次ソース地図）

作業ディレクトリ `~/work/kinesis/` 配下の各リポジトリの役割と基準リビジョンです。

| ディレクトリ | ブランチ / リビジョン | 役割 | 本プランでの位置づけ |
| :--- | :--- | :--- | :--- |
| `Adv360-Pro-ZMK-Japanese/` | `V3.0-Japanese` (`903cc21`) | 個人設定・日本語キーマップ・Adv360 ボード定義 (`config/boards/arm/adv360/`) | Track 1〜4 すべての起点（設定・ボード定義・ビルド入口） |
| `refil-zmk/` | `adv360-z3.5-2` (`d93499bb`) | Kinesis Adv360 Pro 用 ZMK フォーク（`config/west.yml` の指定先） | Track 2（ZMK 本体）と Track 3（37 ファイル固有差分）の一次ソース |
| `zephyr-3.5-zmk/` | `v3.5.0+zmk-fixes` (`dacab487`) | ReFil ZMK が参照する Zephyr 3.5 RTOS | Track 1（カーネル・DT・Build・Settings/NVS）の一次ソース |
| `zmk-upstream/` | `main` (`603bc3c7`) | ZMK 本流（本流版 `app/boards/kinesis/adv360pro/` 同梱） | Track 4（本流ボード定義・最新構造との比較対象） |
| `zephyr-4.1-zmk/` | `v4.1.0+zmk-fixes` (`10ba6d0c`) | ZMK 本流が参照する Zephyr 4.1 RTOS | Track 4（HwMv2・`drivers/input`・USB next 等 4.1 差分）の一次ソース |

---

## 3. 既存 `docs/learn/`（全 22 ステップ）との対応表

既存の [docs/learn/README.md](../learn/README.md) は「Adv360 設定リポジトリを軸にした全体地図・概念解説」として維持し、本プランの各モジュールで C / DTS / CMake / Kconfig の実ソース読解へ接続します。

| 本プランのモジュール | 対応する既存 `docs/learn/` ステップ | 既存教材からの拡張ポイント |
| :--- | :--- | :--- |
| **01. Zephyr カーネル・デバイスモデル・NVS** | Step 04, 05, 16 | `kernel/init.c`, `work.c`, `thread.c`, `device.h`, `settings.c`, `nvs.c` の実装と初期化レベル（`POST_KERNEL`, `APPLICATION`）を実コードで追跡 |
| **02. Devicetree・Kconfig・West・Build** | Step 03, 06, 07, 08, 09 | `dts.cmake` / `boards.cmake` による DTS→C ヘッダ生成、Kconfig 解決、`west build`、`Makefile`/`Dockerfile`/`bin/build.sh` の連結を解析 |
| **03. ZMK コア・入力パイプライン・Keymap・USB HID** | Step 10, 11, 12, 13 | `kscan_gpio_matrix.c` → `event_manager.c` → `keymap.c` → `behavior.c` → `hid.c` / `endpoints.c` / `usb_hid.c` の全コールチェーンを解読 |
| **04. ZMK BLE・Split・ZMK Studio** | Step 14, 15, 17, 21 | `ble.c`, `hog.c`, `split/bluetooth/{central,peripheral,service}.c`, `studio/{core,rpc,gatt_rpc_transport,keymap_subsystem}.c` の実構造を解析 |
| **05. ReFil ZMK フォーク差分（37 ファイル）** | Step 15, 18, 22 | 本流との共通祖先 `3377ed02` からの 36 コミット・37 ファイルを分類し、`rgb_underglow.c`, `backlight.c`, `behavior_stp_indicators.c`, Split 拡張の意図を解読 |
| **06. Zephyr 4.1 vs 3.5 & ZMK 本流比較** | Step 06, 08, 22 | HwMv2 (`board.yml`, `boards.cmake`)、`drivers/kscan`→`drivers/input`、`usb/device_next`、本流 `adv360pro/` とローカル `adv360/` の差分と移行論点を整理 |

---

## 4. 実践アプローチ：生成物から逆向きに読む

[handoff_learn_zmk.md](../handoff_learn_zmk.md) で整理された通り、Zephyr / ZMK はマクロとビルド時生成物（`zephyr.dts` / `.config` / `devicetree_generated.h`）が巨大なため、**「ビルド生成物で有効な設定・ノードを確定してから C ソースへ降りる」** 逆向き読解法を基本にします。

現行の `Makefile` は `docker run --rm` を使うため終了後にコンテナ内の `/app/build/` が消えます。学習用に対話シェルや生成物抽出を行う場合は、以下のように既存の `zmk` イメージを使って `build/` をホスト側一時ディレクトリへ取り出すか、コンテナ内で確認してください。

```bash
# 例: ホスト側の ./tmp-build にコンテナ内の build/left 生成物を取り出す
cd ~/work/kinesis/Adv360-Pro-ZMK-Japanese
mkdir -p tmp-build
docker run --rm \
  -v "$(pwd)/config:/app/config:ro" \
  -v "$(pwd)/tmp-build:/out" \
  zmk bash -lc '
    west build -s zmk/app -p -d /tmp/build/left -b adv360_left -S studio-rpc-usb-uart -- -DZMK_CONFIG=/app/config -DCONFIG_ZMK_STUDIO=y &&
    cp /tmp/build/left/zephyr/.config /out/left.config &&
    cp /tmp/build/left/zephyr/zephyr.dts /out/left.dts &&
    cp /tmp/build/left/zephyr/include/generated/devicetree_generated.h /out/left_devicetree_generated.h
  '
```

> [!NOTE]
> 上記 `tmp-build/` は Git 管理外とするか、学習後に削除してください（`.gitignore` には現在 `/firmware/*.uf2` のみ記載されています）。

---

## 5. 各モジュールの詳細シラバス

### Module 01: Zephyr 3.5 カーネル・デバイスモデル・Settings / NVS
- **教材**: [01_zephyr_kernel_device_model.md](./01_zephyr_kernel_device_model.md)
- **学習目標**:
  1. `z_cstart()` から `main()` に至るシステム初期化レベル（`EARLY` / `PRE_KERNEL_1` / `PRE_KERNEL_2` / `POST_KERNEL` / `APPLICATION`）とリンカセクション配置を理解する。
  2. `DEVICE_DT_DEFINE` による `struct device` の静的生成と `device_get_binding()` / `DEVICE_DT_GET()` の仕組みを説明できる。
  3. Zephyr スレッド・システムワークキュー（`k_work_submit` / `k_work_delayable`）の動作モデルと ZMK での使われ方を理解する。
  4. `settings` サブシステムと `nvs` が Flash パーティション上でキー/値を永続化する仕組みを把握する。
- **対象ソースコード**:
  - `zephyr-3.5-zmk/kernel/init.c`, `work.c`, `thread.c`
  - `zephyr-3.5-zmk/include/zephyr/device.h`, `include/zephyr/init.h`
  - `zephyr-3.5-zmk/subsys/settings/src/settings.c`, `subsys/fs/nvs/nvs.c`
  - `Adv360-Pro-ZMK-Japanese/config/boards/arm/adv360/adv360.dtsi`
- **理解度チェック基準**: 自身の言葉で `SYS_INIT` と `DEVICE_DT_DEFINE` のリンカ解決と、ZMK のキー保存（Settings/NVS）の書き込み先パーティションを説明できる。

### Module 02: Devicetree・Kconfig・West / CMake ビルドシステム
- **教材**: [02_zephyr_devicetree_kconfig_build.md](./02_zephyr_devicetree_kconfig_build.md)
- **学習目標**:
  1. `nrf52840.dtsi` → `nrf52840_qiaa.dtsi` → `adv360.dtsi` → `adv360_left.dts` / `adv360_right.dts` → `adv360.keymap` のオーバーレイ階層を追跡できる。
  2. `dts.cmake` と `boards.cmake` がどのように DTS と YAML バインディングを検証・統合し、`devicetree_generated.h` を出力するかを理解する。
  3. Kconfig（`Kconfig.board`, `Kconfig.defconfig`, `adv360_left_defconfig`, `adv360_right_defconfig`）の優先順位と依存関係解決を追跡できる。
  4. `west.yml` の階層インポート（`Adv360-Pro-ZMK-Japanese/config/west.yml` → `refil-zmk/app/west.yml` → `zephyr`）と `Dockerfile` / `Makefile` / `bin/build.sh` の全体流れを把握する。
- **対象ソースコード**:
  - `zephyr-3.5-zmk/cmake/modules/dts.cmake`, `boards.cmake`
  - `zephyr-3.5-zmk/dts/arm/nordic/nrf52840.dtsi`, `nrf52840_qiaa.dtsi`
  - `Adv360-Pro-ZMK-Japanese/config/boards/arm/adv360/**`, `config/west.yml`, `Dockerfile`, `Makefile`
  - `refil-zmk/app/west.yml`
- **理解度チェック基準**: 任意の `.dts` ノード変更がどの `DT_N_*` マクロになり、どの `.config` シンボルに連動するかを追える。

### Module 03: ZMK コア・イベントパイプライン・Keymap・USB HID
- **教材**: [03_zmk_core_pipeline.md](./03_zmk_core_pipeline.md)
- **学習目標**:
  1. `kscan_gpio_matrix.c` のマトリクススキャンとデバウンスから、`zmk_position_state_changed` イベント発行までを追跡できる。
  2. `event_manager.c`（`ZMK_LISTENER` / `ZMK_SUBSCRIPTION`）のパブリッシュ・サブスクライブ機構をリンカセクション単位で理解する。
  3. `keymap.c` → `behavior.c` → `hid.c` / `hid_listener.c` → `endpoints.c` → `usb_hid.c` までの入力パイプラインとレイヤー解決・ホールドタップ処理を説明できる。
  4. 日本語 JIS キー（`INT1`〜`INT5`、`NON_US_HASH` 等）と `CONFIG_ZMK_HID_KEYBOARD_EXTENDED_REPORT` の関係をコード上で説明できる。
- **対象ソースコード**:
  - `refil-zmk/app/CMakeLists.txt`, `app/Kconfig`, `app/src/main.c`, `event_manager.c`
  - `refil-zmk/app/module/drivers/kscan/kscan_gpio_matrix.c`, `kscan_gpio.h`, `app/src/kscan_sideband_behaviors.c`
  - `refil-zmk/app/src/matrix_transform.c`, `keymap.c`, `behavior.c`, `hid.c`, `hid_listener.c`, `endpoints.c`, `usb.c`, `usb_hid.c`, `activity.c`
  - `Adv360-Pro-ZMK-Japanese/config/adv360.keymap`
- **理解度チェック基準**: 物理キー（Row/Col）押下から USB HID レポート送信までの全関数コールチェーンをトレースできる。

### Module 04: ZMK BLE 無線・左右スプリット通信・ZMK Studio
- **教材**: [04_zmk_ble_split_studio.md](./04_zmk_ble_split_studio.md)
- **学習目標**:
  1. `ble.c` と `hog.c` による BLE 接続管理・マルチプロファイル（BT0〜BT4）・HOGP（HID over GATT）送信の仕組みを理解する。
  2. スプリットキーボードの Peripheral（右手：`peripheral.c`, `service.c`）と Central（左手：`central.c`, `split_listener.c`, `central_bas_proxy.c`）間の GATT 通信・位置イベント転送・バッテリプロキシを説明できる。
  3. 左手のみに載る ZMK Studio（`studio/core.c`, `rpc.c`, `gatt_rpc_transport.c`, `keymap_subsystem.c`）の RPC 構造と、NVS 永続化が `.keymap` に逆流しない理由を理解する。
- **対象ソースコード**:
  - `refil-zmk/app/src/ble.c`, `hog.c`, `include/zmk/ble.h`, `include/zmk/hog.h`
  - `refil-zmk/app/src/split/bluetooth/{central,peripheral,service,split_listener,central_bas_proxy}.c`
  - `refil-zmk/app/include/zmk/split/bluetooth/*.h`
  - `refil-zmk/app/src/studio/{core,rpc,gatt_rpc_transport,keymap_subsystem}.c`
  - `Adv360-Pro-ZMK-Japanese/config/boards/arm/adv360/{adv360_left_defconfig,adv360_right_defconfig}`
- **理解度チェック基準**: 右手キー押下が左手の `keymap.c` を経由して BLE/USB へ抜ける経路、および Left/Right の `defconfig` 差分の意味を説明できる。

### Module 05: ReFil ZMK フォーク差分（共通祖先 `3377ed02` からの 37 ファイル）
- **教材**: [05_refil_zmk_fork_diff.md](./05_refil_zmk_fork_diff.md)
- **学習目標**:
  1. ZMK 本流 `main` との直接 diff（1,488 ファイル）ではなく、共通祖先 `3377ed02` からの 36 コミット・37 ファイル差分で ReFil フォークの正体を把握する。
  2. Kinesis 固有の点灯・電源・インジケータ実装（`rgb_underglow.c`, `backlight.c`, `behavior_stp_indicators.c`, `ext_power_generic.c`）の本流との違いを説明できる。
  3. Split/BLE（`central.c`, `service.c`）、Keymap オーバーフロー修正・マウスキー/デバウンス/Kconfig 変更の背景とトレードオフを理解する。
- **対象ソースコード**:
  - `refil-zmk` の共通祖先 `3377ed02..d93499bb` 差分全体
  - `refil-zmk/app/src/{rgb_underglow,backlight,ext_power_generic,keymap,behavior}.c`
  - `refil-zmk/app/src/behaviors/{behavior_stp_indicators,behavior_rgb_underglow,behavior_backlight,behavior_mouse_key_press}.c`
  - `refil-zmk/app/src/split/bluetooth/{central.c,service.c,Kconfig}`
  - `refil-zmk/app/dts/behaviors/stp_indicators.dtsi`, `zmk,behavior-stp-indicators.yaml`
- **理解度チェック基準**: ReFil フォークがなぜ存在し、本流 `zmkfirmware/zmk` へ切り替える場合にどの機能が失われ/代替が必要かを列挙できる。

### Module 06: Zephyr 4.1 vs 3.5 差分と ZMK 本流（`adv360pro`）
- **教材**: [06_zephyr41_vs_35_and_upstream.md](./06_zephyr41_vs_35_and_upstream.md)
- **学習目標**:
  1. Zephyr 3.5 → 4.1 におけるビルド・ボード管理の最大変化である **Hardware Model v2（HwMv2）**（`board.yml`, `boards.cmake`, ターゲット名 `adv360pro/nrf52840` 等）を理解する。
  2. `drivers/kscan` から `drivers/input` への移行、USB スタック（`subsys/usb/device` vs `device_next`）、`nrf52840.dtsi` や `west.yml` の変化点を整理する。
  3. ローカルの `Adv360-Pro-ZMK-Japanese/config/boards/arm/adv360/` と ZMK 本流 `zmk-upstream/app/boards/kinesis/adv360pro/` を比較し、日本語配列を維持したまま 4.1 系へ移行する際の論点・課題を特定する。
- **対象ソースコード**:
  - `zephyr-3.5-zmk` vs `zephyr-4.1-zmk`（`west.yml`, `cmake/modules/boards.cmake`, `dts/arm/nordic/nrf52840.dtsi`, `drivers/input`, `subsys/usb/device_next`）
  - `refil-zmk/app/west.yml` vs `zmk-upstream/app/west.yml`
  - `Adv360-Pro-ZMK-Japanese/config/boards/arm/adv360/` vs `zmk-upstream/app/boards/kinesis/adv360pro/`
- **理解度チェック基準**: 現行 3.5 系（ReFil）から 4.1 系（本流）へ移行する際に変更が必要なファイル・Kconfig・DTS・機能を具体的にリストアップできる。
