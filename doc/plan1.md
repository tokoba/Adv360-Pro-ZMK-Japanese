# Adv360 Pro ファームウェア開発カリキュラム

---

## You

advantage 360 pro (kinesis) firmware を開発したいです​‌
その前に完全に west, docker, zephyr を使ったシステムを理解したいです。​‌
カリキュラムを構築してください​‌

複数のレイヤーになっているはずなので​‌
hardware​‌
CPU ：何を使っている？​‌
基板構成？​‌
回路構成?​‌
github のリポジトリの解説​‌
無線通信は? nordic semiconductor ?​‌
KConfig?​‌
などすべて網羅的に学習したいので，基礎編から順番に網羅した詳細な解説書をマークダウンで作成してください​‌

---

## AI Studio

Kinesis Advantage 360 Pro（以下 **Adv360 Pro**）のファームウェア開発は、単なるキーマップの書き換えにとどまらず、**組み込みLinux由来のビルドシステム（Kconfig / Devicetree / CMake）**、**RTOS（Zephyr）**、**BLE無線通信（Nordic nRF52840）**、**マルチラポ管理（West）**、**コンテナ技術（Docker）**が美しく統合された現代的な組み込み開発スタックを学ぶ絶好の題材です。

以下、**学習カリキュラム（ロードマップ）**と、基礎から実装層までを完全に網羅した**体系的な解説書**をMarkdown形式でまとめました。

---

# Kinesis Advantage 360 Pro ファームウェア開発 完全学習カリキュラム＆技術解説書

---

## 第0章：システム全体像と学習カリキュラム

### 0.1 ソフトウェア＆ハードウェア・スタック全体像

Adv360 Pro のファームウェアは、以下の **7つのレイヤー** が積み重なって構成されています。下位層から順に理解することで、「エラーが出たときにどの層の問題か」が即座に判別できるようになります。

```text
+=======================================================================+
| Layer 7: CI/CD & コンテナ実行環境 (Docker / Podman / GitHub Actions)   |
|          -> ビルド環境の再現性担保 (zmkfirmware/zmk-build-arm)          |
+-----------------------------------------------------------------------+
| Layer 6: マルチラポ管理＆ビルドフロントエンド (West / CMake / Ninja)    |
|          -> west.yml による依存取得とビルドオーケストレーション          |
+-----------------------------------------------------------------------+
| Layer 5: ユーザー設定＆ボード定義 (Adv360-Pro-ZMK リポジトリ)           |
|          -> .keymap / macros.dtsi / defconfig / boards/arm/adv360/    |
+-----------------------------------------------------------------------+
| Layer 4: キーボードフレームワーク (ZMK Firmware / Kinesis Fork)         |
|          -> キースキャン / Behavior / Split BLE / HID / Clique(Studio) |
+-----------------------------------------------------------------------+
| Layer 3: コンフィギュレーション層 (Kconfig & Devicetree)               |
|          -> 機能のON/OFF (Kconfig) と ハードウェア配線記述 (DTS)        |
+-----------------------------------------------------------------------+
| Layer 2: リアルタイムOS & ドライバ層 (Zephyr RTOS + hal_nordic)         |
|          -> カーネル / BLEスタック / USBスタック / GPIO・SPI・PWM・NVS   |
+-----------------------------------------------------------------------+
| Layer 1: ハードウェア層 (Nordic nRF52840 / Holyiot-18010 / 3枚PCB)      |
|          -> Cortex-M4F / 2.4GHz Radio / 76キーマトリックス / 電池 / LED |
+=======================================================================+
```

---

### 0.2 段階的学習カリキュラム（全6フェーズ）

| Phase | テーマ | 学習内容 | 到達目標（完了条件） |
| :--- | :--- | :--- | :--- |
| **Phase 1** | **ハードウェアと無線アーキテクチャ** | nRF52840 SoC、Holyiotモジュール、PCB構成、キースキャン回路、BLE Central/Peripheral構造 | 左右の物理構成、電源・LED制御、BLE通信トポロジーを図解できる |
| **Phase 2** | **ツールチェーンとコンテナ基盤** | Dockerの役割、Zephyr SDK、Westマニフェスト（`west.yml`）、CMake/Ninjaの流れ | ローカルで `make` を実行し、`left.uf2` / `right.uf2` を生成できる |
| **Phase 3** | **Zephyr RTOS の2大言語** | **Devicetree**（`.dts`/`.dtsi`/`.keymap`）と **Kconfig**（`defconfig`/`.conf`）の文法と解決順序 | ビルド成果物内の `zephyr.dts` と `.config` を読んで最終設定を検証できる |
| **Phase 4** | **GitHubリポジトリ構造の完全理解** | `Adv360-Pro-ZMK`、Kinesis版ZMKフォーク、本家ZMK、Zephyrの4者関係とファイル配置 | `west.yml` を書き換えて自分のZMKフォークからビルドできるようになる |
| **Phase 5** | **ZMK内部構造とデバッグ技法** | Event Manager（Pub/Sub）、Behaviorシステム、USBシリアルログ（`CONFIG_ZMK_USB_LOGGING`） | キーボードからリアルタイムのデバッグログをPCに出力・解析できる |
| **Phase 6** | **カスタムファームウェア開発実践** | 既存機能の改造（LED輝度・色制御等）、カスタムBehavior（C言語）実装、ZMKモジュール作成 | 独自のC言語ロジックを組み込んだファームウェアを実機で動作させる |

---

## 第1章：Hardware（ハードウェア層）

### 1.1 CPU / SoC と無線モジュール

Adv360 Pro は、左右それぞれのユニットに独立したマイコンを搭載した**完全ワイヤレス・スプリットキーボード**です。

* **搭載無線モジュール**: **Holyiot-18010-nRF52840**（Shenzhen Holyiot Technology製、FCC ID: `2ALGY-NRF52840`）
  * 技適・FCC認証済みのセラミックアンテナ一体型モジュールを採用しています。
* **搭載SoC**: **Nordic Semiconductor nRF52840 (QIAAパッケージ)**
  * **CPUコア**: 32-bit ARM Cortex-M4F（浮動小数点演算ユニット FPU 搭載）、最大動作周波数 **64 MHz**
  * **メモリ**: **1 MB Flash**（不揮発性：ブートローダー、ファームウェア、ペアリング情報等）、**256 KB RAM**
  * **無線**: 2.4 GHz マルチプロトコル無線トランシーバ（Bluetooth 5.0 LE対応、最大出力 **+8 dBm**）
  * **内蔵ペリフェラル**: Full-speed USB 2.0 コントローラ（12 Mbps）、GPIO、SPI、PWM、ADC（SAADC）、ARM CryptoCell-310（暗号化）
  * **外部クロック**: 高精度 **32.768 kHz 水晶振動子（XTAL）** を搭載。BLEの正確なタイムスロット同期と、ディープスリープ時の超低消費電力維持に不可欠です。

> **なぜ QMK（ATmega32U4 / STM32）ではなく nRF52840 + ZMK なのか？**
> 従来の有線カスタムキーボードで主流の AVR や一般的な STM32 には無線機能がなく消費電力も大きいためです。nRF52840 はスリープ電流がマイクロアンペア（$\mu\text{A}$）オーダーであり、BLEスタックとUSBコントローラを1チップで完結できるため、無線キーボードのデファクトスタンダードとなっています。

---

### 1.2 基板（PCB）と物理構造

左右の各ユニット内部は、エルゴノミクス形状（お椀型のコンツアー構造）を実現するために、接着剤を使わず保守性の高い**マルチPCB構成**になっています。

1. **メイン・コントローラ PCB（リジッド基板）**
   * Holyiot-18010（nRF52840）モジュール、USB-Cポート、充電制御回路、電源スライドスイッチ、物理リセット/ブートローダーボタン、ステータス用RGB LED（3個）が実装されています。
2. **キーウェル PCB（フレキシブル / セミフレックス基板）**
   * 曲面（凹型キーウェル）に沿って湾曲させて固定される基板です。
   * キースイッチ（標準はハンダ付けされた Gateron Brown 等）が実装されます。
   * 逆流防止ダイオードは**表面実装（SMD）**としてPCB側に実装されています（旧世代Advantageのようなスイッチ内蔵ではない）。
3. **サムクラスター PCB（親指用リジッド基板）**
   * 親指用6キーを搭載する独立基板で、フラットケーブル（リボンケーブル）等でメイン基板に接続されます。

---

### 1.3 回路構成ブロック図（片側モジュール）

```text
                        [USB-C ポート]
                         |          |
                    (5V VBUS)    (D+/D-)
                         |          |
               [Li-Ion 充電IC]      +------------------> [USB 2.0 コントローラ]
                     |                                           |
             [1500mAh Li-Ion] ---> [電源SW] ---> [電圧レギュレータ] |
                     |                                 |         |
                  (分圧回路)                       (VDD 3.3V)    |
                     v                                 v         |
            [SAADC (電圧監視)] <===============+===================+
                                              |                   |
 [32.768kHz XTAL] --------------------------->|  Nordic nRF52840  |---> [2.4GHz セラミックアンテナ]
                                              |  (Cortex-M4F)     |
 [キーマトリックス (SMDダイオード付)] <==GPIO==>|                   |
  (左右各38キー / 合計76キー + ペダル予約)      |                   |
                                              |                   |
 [白色バックライト LED群] <--- [MOSFET / PWM] <| (PWM ペリフェラル) |
                                              |                   |
 [ステータス RGB LED x3] <--- [WS2812 データ] <| (SPI MOSI ピン)    |
                              (外部電源制御付) +-------------------+
```

#### 各回路サブシステムの技術ポイント

1. **キーマトリックス回路（合計76キー）**
   * 左右それぞれに複数の **Row（行）** と **Column（列）** のGPIO線が格子状に配線されています。
   * 各キーの交点にダイオードが直列接続されており、複数キー同時押し時の回り込み（ゴースト）を防止し、**NKRO（N-Key Rollover）**を実現しています。
   * Adv360 Pro のマトリックス定義には、オプションのフットペダル用スロットも予約されています。
2. **LED駆動回路（2系統の異なる制御方式）**
   * **白色バックライトLED（単色・全体調光）**: nRF52840 の **PWM（パルス幅変調）** でMOSFETを高速スイッチングし、デューティ比で輝度を調整します（`CONFIG_PWM=y`, `CONFIG_LED_PWM=y`）。
   * **インジケータRGB LED（左右各3個＝計6個）**: **WS2812系**（アドレス可能シリアルRGB LED）を使用します。nRF52840の厳密なタイミング制約をCPU負荷なく満たすため、**SPIのMOSIラインを使ってWS2812の0/1パルス波形を疑似生成するドライバ**（`CONFIG_WS2812_STRIP=y`, `CONFIG_SPI_NRFX=y`）で駆動しています。
   * **外部電源カット（`ext-power`）**: WS2812は消灯時でも静止電流（約1mA/個）を消費するため、スリープ時にLEDへのVCC供給自体を遮断する電源制御回路（`CONFIG_ZMK_RGB_UNDERGLOW_EXT_POWER=y`）を備えています。
3. **電源＆バッテリー回路**
   * 左右それぞれに **1500 mAh リチウムイオン充電池** を搭載しています。
   * バッテリーの消費電力はバックライトLEDが支配的です（バックライトONで1〜2日、OFFで数ヶ月稼働）。
   * アイドル後30秒で省電力移行する設計になっています。
4. **Flashメモリとブートローダー（UF2方式）**
   * 工場出荷時に **Adafruit nRF52 Bootloader** がFlash領域に書き込まれています。
   * `Mod + Macro 1`（左手）または `Mod + Macro 3`（右手）、あるいは本体の物理リセットボタン操作によりブートローダーモードに入ると、PCからはUSBマスストレージ（仮想ドライブ `ADV360PRO` 等）として認識されます。
   * ビルドした **`.uf2`（USB Flashing Format）** ファイルをドラッグ＆ドロップするだけでFlashへ安全に書き込めるため、J-LinkなどのSWDデバッガなしでもファームウェア開発が可能です。
   * Flash内部は大きく **Bootloader領域 / Applicationコード領域 / NVS（不揮発性ストレージ：BLEペアリング情報やCliqueの設定保存領域）** にパーティション分割されています。

---

## 第2章：無線通信アーキテクチャ（Nordic & BLE Split）

### 2.1 Zephyr BLEスタックと Nordic HAL

Nordicの公式SDK（旧nRF5 SDK）ではプロプライエタリな「SoftDevice」が使われていましたが、Zephyr RTOS上のZMKでは **Zephyrオープンソース Bluetooth Controller + Host スタック** と Nordic 提供のハードウェア抽象化層（`hal_nordic`）を組み合わせて使用します。

### 2.2 左右スプリット通信のトポロジー

Adv360 Pro は、左右が有線ケーブルで繋がっていない**完全無線スプリット構成**であり、明確な主従関係（ロール）を持ちます。

```text
  [右手モジュール: Peripheral]                    [左手モジュール: Central]                    [PC / Mac / タブレット]
  Board: adv360_right                           Board: adv360_left                           (Host: 最大5プロファイル)
  +-------------------------+                   +-----------------------------+              +----------------------+
  | 1. 右側キーマトリックススキャン |    BLE (独自GATT)   | 1. 左側キーマトリックススキャン    |   BLE (HOGP) |                      |
  | 2. 物理キー押下/解放位置  | ================> | 2. 左右イベントを統合         | ============>| OS HIDドライバ        |
  |    (Position) を送信    |                   | 3. レイヤー/Behavior/マクロ解決|  または USB  |                      |
  | 3. LED状態/輝度を受信    | <================ | 4. HIDレポート生成＆送信      | -----------> | (USB-C有線接続時)     |
  +-------------------------+   状態同期(LED等)  +-----------------------------+              +----------------------+
```

* **左手（`adv360_left`）= Central（親機）**:
  * 右手からのBLE接続を受け入れる「BLE Central」として機能すると同時に、PCに対しては「BLE Peripheral（キーボードデバイス）」として振る舞います（マルチロール動作）。
  * **すべてのキーマップ処理、レイヤー状態管理、マクロ実行、コンボ判定、Bluetoothプロファイル（最大5台）管理は左手が担当**します。
  * PCとUSB-Cケーブルで接続して有線キーボードとして使う場合、**左手のみ**がUSB HID通信を行います（右手のUSB-Cは充電・ファームウェア書き換え専用）。
* **右手（`adv360_right`）= Peripheral（子機）**:
  * 右手は基本的に「物理キーの何番が押されたか/離されたか」という生の位置イベントとバッテリー残量を左手に送るだけのシンプルな構造です。
  * そのため、**キーマップだけを変更した場合は通常「左手（`left.uf2`）」の書き換えだけで反映**されます（ただしZMK本体のバージョン更新やLED設定・BLE設定変更時は左右両方の更新が必要です）。

### 2.3 BLEの実践的パラメータとトラブルシューティングの仕組み

`adv360_left_defconfig` を見ると、無線通信のチューニング項目が明確に現れています。

* `CONFIG_BT_CTLR_TX_PWR_PLUS_8=y`: 無線送信出力を最大の **+8 dBm** に引き上げ、左右間およびPCとの接続安定性を確保しています。
* `CONFIG_BT_BAS=n`: BLE Battery Service（OSへのバッテリー残量通知）は、一部PCでスリープからの意図しない復帰を引き起こすためデフォルトで無効化されています。
* `CONFIG_ZMK_BLE_EXPERIMENTAL_FEATURES=y`: Bluetooth接続安定化のための実験的機能（Intel製BTドライバ対策等。macOS環境で不安定な場合は `n` に切り替えることがあります）。
* **`settings-reset.uf2` の正体**:
  * 左右のペアリング鍵（Bonding情報）やPCとのペアリング情報は、Flashメモリ内の **NVS（Non-Volatile Storage）パーティション** に永続化されます。
  * 通常のファームウェア更新ではコード領域のみ上書きされ、NVS領域は保持されます。左右の同期が完全に壊れたときに書き込む `settings-reset.uf2` は、起動時にこの **NVS領域を全消去する専用ファームウェア** です。

---

## 第3章：ビルドシステム基盤（Docker・West・CMake・Ninja）

### 3.1 なぜ Docker を使うのか？

Zephyr RTOS のビルドには、以下の複雑なツール群のバージョンを厳密に一致させる必要があります。

* **Zephyr SDK**: クロスコンパイラ（`arm-zephyr-eabi-gcc`）とホストツール
* **DTC**: Device Tree Compiler（`dtc`）
* **CMake / Ninja / Python 3 / West** および各種 Python パッケージ

これらをローカルPC（Windows / macOS / Linux）に直接インストールすると環境差異でビルドが壊れやすくなります。そこで公式リポジトリでは **Docker（または Podman）** を用い、ZMK公式のビルド用イメージ **`docker.io/zmkfirmware/zmk-build-arm:stable`** の内部ですべてのビルドを完結させています。

### 3.2 West（ウェスト）とは何か？

**West** は Zephyr Project が開発した **Python製のメタツール** で、以下の2つの大きな役割を担います。

#### ① マルチリポジトリ管理ツール（Gitの上位ラッパー）

ZMKファームウェアを1つビルドするには、ZMK本体だけでなく、Zephyr RTOS本体、Nordic HAL（`hal_nordic`）、ARM CMSIS、暗号ライブラリ（`tinycrypt`）、MCUboot関連など、**十数個のGitリポジトリを正確なコミットハッシュで揃える**必要があります。

West は **`west.yml`（マニフェストファイル）** を読み込み、依存ツリーを再帰的に解決して一括 `clone` / `checkout` します。

```text
Adv360-Pro-ZMK/config/west.yml
  │
  └── imports: zmk (Kinesisフォーク / 指定ブランチ)
        │
        └── zmk/app/west.yml
              ├── zephyr (Zephyr RTOS本体: 例 v3.5.0)
              │     ├── hal_nordic (Nordic nRF52840 ドライバ群)
              │     ├── cmsis (ARM Cortex-M コア定義)
              │     ├── tinycrypt (BLE暗号化)
              │     └── ...
              └── zmk-studio / nanopb 等 (ZMK追加モジュール)
```

* `west init -l config/`: `config/west.yml` をマニフェストとしてワークスペースを初期化（`.west/config` を生成）
* `west update`: マニフェストに従って全リポジトリを取得・同期
* `west zephyr-export`: Zephyr の CMake パッケージパスを登録

#### ② ビルド＆書き込みコマンドのフロントエンド

`west build` コマンドを実行すると、内部で **CMake** を呼び出してビルドシステムを生成し、**Ninja** を実行してコンパイル・リンク・バイナリ変換（`.elf` → `.hex` / `.uf2`）まで自動実行します。

実際のビルドコマンドの構造を解剖すると、以下のようになります：

```bash
west build \
  -s zmk/app \                        # アプリケーションソースディレクトリ (CMakeLists.txtがある場所)
  -d build/left \                     # ビルド成果物の出力先ディレクトリ
  -b adv360_left \                    # ターゲットボード名 (boards/arm/adv360/adv360_left.dts を探す)
  -- \                                # これ以降は CMake へ直接渡す引数
  -DZMK_CONFIG="/app/config"          # ユーザー設定・カスタムボード定義のルートディレクトリ
```

### 3.3 ビルドパイプラインの完全な流れ

`west build` を実行した瞬間から `.uf2` が出来上がるまでのデータフローは以下の通りです。

```text
[入力ファイル群]
 ├── Hardware定義: nrf52840.dtsi + adv360.dtsi + adv360_left.dts + pinctrl.dtsi
 ├── ユーザー定義: adv360_left.keymap (overlay扱い) + macros.dtsi + version.dtsi
 └── Kconfig定義:  Kconfig + adv360_left_defconfig + .conf
         │
         ▼ (Phase A: CMake 構成フェーズ)
  1. Cプリプロセッサが .dts / .keymap の #include とマクロを展開
  2. dtc (Devicetree Compiler) が構文解析し、最終ツリー `zephyr.dts` を生成
  3. Pythonスクリプトが `zephyr.dts` からCヘッダ `devicetree_generated.h` を生成
  4. Kconfig パーサが全設定を解決し、`.config` と Cヘッダ `autoconf.h` を生成
  5. Ninja 用ビルドファイル (`build.ninja`) を出力
         │
         ▼ (Phase B: Ninja コンパイル＆リンクフェーズ)
  6. `arm-zephyr-eabi-gcc` が Zephyr カーネル・ドライバ・ZMK本体をCコンパイル
  7. リンカが nRF52840 のメモリマップ（Flash/RAMアドレス）に従って `zephyr.elf` を生成
  8. 変換スクリプトが `zephyr.elf` -> `zephyr.hex` -> `zephyr.uf2` に変換
         │
         ▼
  [成果物: firmware/YYYYMMDDHHMM-commit-left.uf2]
```

> **重要ポイント**: ビルドが失敗したときや、自分の設定が本当に効いているか確認したいときは、必ずビルドディレクトリ内の中間生成物 **`build/left/zephyr/zephyr.dts`**（結合後の最終Devicetree）と **`build/left/zephyr/.config`**（解決後の最終Kconfig）を確認するのがプロの開発手法です。

---

## 第4章：Zephyr RTOS の2大コア技術（Devicetree と Kconfig）

Zephyr / ZMK 開発で初心者が最もつまずきやすいのが **Devicetree** と **Kconfig** の使い分けです。役割分担は明確です。

| 比較項目 | **Devicetree (DTS)** | **Kconfig** |
| :--- | :--- | :--- |
| **一言でいうと** | **「ハードウェアの構成図・配線図・構造データ」** | **「ソフトウェア機能のスイッチ・パラメータ設定」** |
| **対象の例** | どのGPIOピンがRow/Colか、SPIピン配置、Flashパーティション、**キーマップ配列、マクロ、コンボ** | BLEを有効にするか、NKROを使うか、送信出力を+8dBmにするか、バックライト初期輝度、USBログ出力 |
| **主な拡張子** | `.dts`, `.dtsi`, `.overlay`, `.keymap` | `Kconfig`, `*_defconfig`, `*.conf`, `prj.conf` |
| **Cコードでの参照** | `DT_NODELABEL(...)`, `DT_PROP(...)` マクロ | `#ifdef CONFIG_...`, `IS_ENABLED(CONFIG_...)` |

---

### 4.1 Devicetree（デバイスツリー）の基礎と ZMK 独自の活用

Devicetree は、ハードウェアをツリー構造（ルート `/` からぶら下がるノードとプロパティ）で表現する記述言語です。

#### 基本文法

```dts
/ {
    /* ラベル: ノード名 { プロパティ = 値; }; */
    kscan0: kscan {
        compatible = "zmk,kscan-gpio-matrix"; // このノードを処理するドライバを識別するキー
        diode-direction = "col2row";          // ダイオードの向き
        col-gpios = <&gpio0 10 GPIO_ACTIVE_HIGH>, ...; // phandle(&gpio0)で他ノードを参照
        row-gpios = <&gpio1 2 (GPIO_ACTIVE_HIGH | GPIO_PULL_DOWN)>, ...;
    };
};

/* 既存ノードへの上書き・追記（オーバーレイ記法） */
&spi3 {
    status = "okay";                          // デフォルト "disabled" のペリフェラルを有効化
    pinctrl-0 = <&spi3_default>;              // ピン割り当ての指定
};
```

#### ZMKにおける Devicetree の巧妙な仕組み

通常、Devicetree はハードウェア記述に使いますが、**ZMKではキーマップ（`.keymap`）も Devicetree のオーバーレイファイルとしてコンパイル**されます。

1. **物理ピン → 論理行列**: `kscan0` ノードが GPIO の押下を `(row, col)` 座標として検出。
2. **論理行列 → キー位置番号**: `matrix_transform` ノード（`RC(row, col)` の並び）が、物理マトリックスの座標を `0`〜`75` 等の1次元インデックス（Key Position）へ変換。
3. **キー位置番号 → Behavior実行**: `.keymap` 内の `keymap` ノード（`compatible = "zmk,keymap"`）が、各レイヤーごとに Position と Behavior（`&kp A`, `&mo 1`, `&bt BT_SEL 0` 等）を紐付けます。

#### Pinctrl（Pin Control）とは

Zephyr 3.2以降（Adv360 Pro V3.0以降で採用）では、SPIやPWMなどのペリフェラルが使う物理ピンと動作モード（通常動作 `default` / スリープ時低消費電力 `sleep`）を **`*-pinctrl.dtsi`** ファイルに分離して定義します。スリープ移行時にピンを自動的に高インピーダンス化することでリーク電流を防いでいます。

---

### 4.2 Kconfig の詳細解説（実物 `adv360_left_defconfig` リーディング）

`config/boards/arm/adv360/adv360_left_defconfig` に記述されている設定は、Adv360 Pro のソフトウェア仕様書そのものです。主要な設定項目の意味を読み解きましょう。

```ini
# 1. SoC と ボードの指定
CONFIG_SOC_SERIES_NRF52X=y
CONFIG_SOC_NRF52840_QIAA=y
CONFIG_BOARD_ADV360_LEFT=y

# 2. CPU保護機能・基本ペリフェラル
CONFIG_ARM_MPU=y                        # ARM Memory Protection Unit 有効化
CONFIG_GPIO=y                           # GPIOドライバ有効化
CONFIG_PINCTRL=y                        # ピン制御API有効化
CONFIG_SPI=y                            # SPIバス有効化（WS2812 RGB LED用）
CONFIG_SPI_NRFX=y                       # Nordic専用SPIドライバ有効化

# 3. Flash書き込み・不揮発性設定ストレージ (NVS)
CONFIG_USE_DT_CODE_PARTITION=y          # Devicetreeのcode_partitionに配置（ブートローダー保護）
CONFIG_MPU_ALLOW_FLASH_WRITE=y          # 実行時のFlash書き込み許可
CONFIG_NVS=y                            # Non-Volatile Storage 有効化
CONFIG_SETTINGS_NVS=y                   # Zephyr SettingsサブシステムのバックエンドにNVSを使用
CONFIG_FLASH=y
CONFIG_FLASH_PAGE_LAYOUT=y
CONFIG_FLASH_MAP=y

# 4. クロック設定
CONFIG_CLOCK_CONTROL_NRF_K32SRC_XTAL=y  # 外部32.768kHz水晶振動子を使用
CONFIG_CLOCK_CONTROL_NRF_K32SRC_150PPM=y

# 5. RGBステータスLED (ZMKのUnderglow機構をインジケータとして流用・拡張)
CONFIG_WS2812_STRIP=y
CONFIG_ZMK_RGB_UNDERGLOW=y
CONFIG_ZMK_RGB_UNDERGLOW_EXT_POWER=y    # アイドル時に外部電源を遮断して節電
CONFIG_ZMK_RGB_UNDERGLOW_AUTO_OFF_IDLE=y

# 6. 白色バックライトLED (PWM駆動)
CONFIG_PWM=y
CONFIG_LED_PWM=y
CONFIG_ZMK_BACKLIGHT=y
CONFIG_ZMK_BACKLIGHT_BRT_START=20       # 起動時輝度 20%
CONFIG_ZMK_BACKLIGHT_AUTO_OFF_IDLE=y

# 7. Bluetooth 設定
CONFIG_BT_CTLR_TX_PWR_PLUS_8=y          # 無線出力 +8dBm
CONFIG_BT_DIS_MANUF="Kinesis Corporation"
CONFIG_BT_BAS=n                         # OSへのバッテリー通知（必要に応じ y に変更可）
CONFIG_ZMK_BLE=y
CONFIG_ZMK_BLE_EXPERIMENTAL_FEATURES=y

# 8. USB・HID・出力形式
CONFIG_USB_DEVICE_VID=0x29EA            # Kinesis社 USB Vendor ID
CONFIG_USB_DEVICE_PID=0x0362            # Advantage360 Pro Product ID
CONFIG_ZMK_USB=y
CONFIG_ZMK_HID_REPORT_TYPE_NKRO=y       # N-Key Rollover 有効
CONFIG_ZMK_HID_INDICATORS=y             # Caps/Num/Scroll Lock LED状態をホストから受信
CONFIG_ZMK_POINTING=y                   # マウスキー等のポインティング機能
CONFIG_BUILD_OUTPUT_UF2=y               # .uf2 形式のビルド出力を有効化
```

---

## 第5章：GitHub リポジトリ徹底解剖

### 5.1 関連リポジトリのエコシステム

Adv360 Pro の開発では、以下のリポジトリの関係を正確に把握しておく必要があります。

1. **`KinesisCorporation/Adv360-Pro-ZMK`（コンフィグ＆ボード定義リポジトリ）**
   * ユーザーがフォークして使うメインのリポジトリです。現行の主力ブランチは **`V3.0`** です。
   * 特徴：一般的な ZMK の `zmk-config` と異なり、**Adv360 Pro のボード定義ファイル自体が `config/boards/arm/adv360/` に同梱**されています（Out-of-Tree Board 構成）。
2. **Kinesis カスタム ZMK フォーク（`west.yml` が参照する ZMK 本体）**
   * `config/west.yml` を開くと、本家 `zmkfirmware/zmk` ではなく、Kinesis メンテナ（`ReFil/zmk` 等）が管理するカスタムブランチ（例：`adv360-z3.5` 等）を参照していることが分かります。
   * **なぜフォークを使っているのか？**
     * 本家 ZMK の `rgb_underglow` は本来装飾用ライトですが、Adv360 Pro ではこれを改造し、**「Bluetoothプロファイル色・アクティブレイヤー色（32レイヤー対応）・Caps/Num/Scroll Lock・バッテリー残量」を左右6個のRGB LEDで表示する独自機能**を実装しているためです。
     * また、2025年2月以降導入されたリアルタイム設定ツール **Kinesis Clique（ZMK Studio ベース）** との統合もこの系譜で行われています。
3. **本家 `zmkfirmware/zmk`**
   * ZMK のアップストリーム。Adv360 Pro を本家 ZMK で動かすことも技術的には可能ですが、その場合は上記 Kinesis 独自のインジケータ RGB LED 制御が動作しなくなります。
4. **`zephyrproject-rtos/zephyr`**
   * ZMK の土台となる RTOS（例：Zephyr 3.5.0 系）。

---

### 5.2 `Adv360-Pro-ZMK` ディレクトリ＆ファイル完全マップ

```text
Adv360-Pro-ZMK/
├── .github/workflows/          # GitHub Actions クラウドビルド定義 (push時に自動で.uf2生成)
├── bin/                        # ビルド補助スクリプト群
│   ├── build.sh                # コンテナ内で west build を実行し、.uf2 をリネーム出力する本体
│   └── get_version_local.sh    # Gitブランチ名・コミットハッシュ・日付から version.dtsi を自動生成
├── config/                     # ★ ZMK_CONFIG ルートディレクトリ
│   ├── west.yml                # Westマニフェスト（どのZMKリポジトリ・ブランチを使うか指定）
│   ├── adv360.keymap           # キーマップ本体（レイヤー・キー割り当て・カスタムBehavior）
│   ├── adv360_left.keymap      # 左手用エントリ（通常 adv360.keymap を参照・include）
│   ├── adv360_right.keymap     # 右手用エントリ
│   ├── macros.dtsi             # ユーザー定義マクロ集
│   ├── version.dtsi            # Mod+V でバージョン文字列をタイプ出力するための自動生成ファイル
│   └── boards/arm/adv360/      # ★ ハードウェア・ボード定義（Out-of-Tree Board）
│       ├── Kconfig.board       # BOARD_ADV360_LEFT / RIGHT のシンボル定義
│       ├── Kconfig.defconfig   # 左右共通/個別のデフォルトKconfig（Splitロール定義など）
│       ├── adv360.dtsi         # 左右共通のハードウェア記述（マトリックス変換、Flash分割等）
│       ├── adv360_left.dts     # 左手固有の配線（GPIOピン、USB、LED、バッテリーADC等）
│       ├── adv360_right.dts    # 右手固有の配線
│       ├── adv360_left-pinctrl.dtsi  # 左手ピン制御（SPI / PWM ピン多重化設定）
│       ├── adv360_right-pinctrl.dtsi # 右手ピン制御
│       ├── adv360_left_defconfig     # 左手 Kconfig 設定実体
│       ├── adv360_right_defconfig    # 右手 Kconfig 設定実体
│       ├── adv360_left.yaml    # ボードメタデータ
│       └── adv360_right.yaml
├── firmware/                   # ローカルビルドした .uf2 の出力先ディレクトリ
├── Dockerfile                  # zmk-build-arm イメージをベースに west update までキャッシュ構築
├── Makefile                    # Docker / Podman ビルドのラッパー（`make all` / `make left`）
└── settings-reset.uf2          # NVS（ペアリング情報等）初期化用ファームウェア
```

### 5.3 `Makefile` と `Dockerfile` の連携メカニズム

ローカルで `make all`（または左手のみの `make left`）を実行すると、以下の処理が自動で走ります：

1. `bin/get_version_local.sh` が実行され、現在のGitコミットハッシュと日時を `config/version.dtsi` に書き込みます（これによりキーボード上で `Mod + V` を押すと `YYYYMMDD-branch-hash` がタイプされるようになります）。
2. `docker build --tag zmk --file Dockerfile .` が実行されます。
   * `Dockerfile` はベースイメージ `docker.io/zmkfirmware/zmk-build-arm:stable` 上で `config/west.yml` をコピーし、`west init` & `west update` を実行して **イメージレイヤーに ZMK と Zephyr ソースコードをキャッシュ** します。
   * そのため、2回目以降のキーマップ変更時は `west update` がスキップされ、高速にビルドできます。
3. `docker run` でコンテナを起動し、ホスト側の `./config` をコンテナの `/app/config` に読み取り専用マウント、出力先の `./firmware` を `/app/firmware` にマウントします。
4. コンテナ内のビルドスクリプトが `west build` を実行し、生成された `.uf2` を `/app/firmware` に書き出して終了します。
5. 最後に `git checkout config/version.dtsi` で一時変更を元に戻します。

---

## 第6章：ZMK 内部アーキテクチャ（ファームウェアC開発入門）

キーマップ編集を超えて「ファームウェアそのもの（C言語コード）」を開発したい場合、ZMK の設計思想である **イベント駆動アーキテクチャ** を理解する必要があります。

### 6.1 ZMK Event Manager（Pub/Sub パターン）

ZMK の各機能（キースキャン、キーマップ、BLE送信、RGB LED、バッテリー監視など）は互いに直接関数を呼び出さず、**Event Manager** を介した Pub/Sub（発行/購読）で疎結合に連携しています。

```text
[kscanドライバ (割り込み/ポーリング)]
       │
       ▼  raise: zmk_position_state_changed (位置番号, 押下/解放, タイムスタンプ)
[Keymap / Split通信ハンドラ]
       │  (右手ならBLE経由で左手へ転送。左手なら現在のアクティブレイヤーからBehaviorを検索)
       ▼  invoke: Behavior API (on_keymap_binding_pressed / released)
[各種 Behavior (例: behavior_key_press, behavior_hold_tap, behavior_macro)]
       │
       ▼  raise: zmk_keycode_state_changed (HID Usage Page, Usage ID, Modifiers)
[HID サブシステム] ─────────────────────┐
       │                                │ (並行して別リスナーが購読)
       ▼                                ▼
[USB HID / BLE HOGP 送信]      [RGBインジケータ / アクティビティ監視(スリープタイマー)]
```

### 6.2 ファームウェア改造の3つのアプローチ

やりたいことに応じて、変更を加えるべきレイヤーが異なります。

| 開発レベル | 実現したいことの例 | 変更する場所 |
| :--- | :--- | :--- |
| **Level 1: 構成・キーマップ開発** | 高度なホールドタップ、コンボ、Mod-Morph、マクロ、BLE設定調整、LED輝度変更 | `Adv360-Pro-ZMK/config/` 配下の `.keymap`, `macros.dtsi`, `*_defconfig` |
| **Level 2: 外部 ZMK モジュール開発（推奨）** | 独自のカスタム Behavior（C言語）、独自マクロ処理、独自センサ・入力処理 | 独立した Zephyr Module リポジトリを作成し、`config/west.yml` の `projects:` に追加（ZMK本体を汚さずに拡張可能） |
| **Level 3: ZMK 本体（Fork）の改造** | Adv360 Pro 固有のRGBインジケータの点灯アルゴリズム変更（`app/src/rgb_underglow.c` 等）、BLEコア挙動の変更 | `west.yml` が指す ZMK リポジトリをフォークして C ソースを編集し、`west.yml` の参照先を自分のフォークに変更 |

### 6.3 Kinesis Clique（ZMK Studio）と独自ファームウェア開発の関係

2025年2月以降、Kinesis はブラウザから再フラッシュなしでキーマップを書き換えられる **Clique**（ZMK Studio ベース）を提供しています。

* **Clique（ZMK Studio）の仕組み**: ランタイムに変更したキーマップを nRF52840 の Flash 内（NVS領域）に保存し、起動時にファームウェア埋め込みキーマップより優先して読み込みます。
* **開発時の注意点**: ファームウェアコード（`.keymap` や Cコード）を直接開発・管理する場合、Clique（Studio）で保存された NVS 上のキーマップが残っていると、`.keymap` を書き換えてフラッシュしても反映されない現象が起きます。本格的にコードベースで開発する場合は、`settings-reset.uf2` でクリアするか、Studio機能を無効化した構成でビルドするのが定石です。

---

## 第7章：実践ハンズオン・トレーニング課題

解説書の知識を定着させるため、以下の順で手を動かしてください。

### Lab 1：ローカル Docker ビルド環境の構築と内部観察

1. `KinesisCorporation/Adv360-Pro-ZMK`（`V3.0` ブランチ）をフォーク＆クローンします。
2. Docker（Windowsなら WSL2 + Docker、macOSなら Docker Desktop または Colima）を用意し、リポジトリルートで `make left` を実行します。
3. **【観察課題】** コンテナにインタラクティブに入り（例：`docker run --rm -it --entrypoint /bin/bash -v "$PWD/config:/app/config:ro" zmk`）、以下を確認してください：
   * `/app/.west/config` の中身と、展開されている `zmk/`、`zephyr/`、`modules/hal/nordic/` のディレクトリ構造
   * ビルド後に生成される `zephyr/zephyr.dts` の中から、`kscan0` と `led_strip`（WS2812）の最終的なピン定義を探し出す
   * ビルド後に生成される `zephyr/.config` の中から、`CONFIG_BT_CTLR_TX_PWR_PLUS_8` が有効になっていることを確認する

### Lab 2：Devicetree と Kconfig の実機テスト

1. `config/boards/arm/adv360/adv360_left_defconfig` と `adv360_right_defconfig` で、`CONFIG_ZMK_RGB_UNDERGLOW_MOD_COLOR`（Caps/Num/Scroll Lock の色）を変更してビルド＆フラッシュし、色が変わることを確認します。
2. `config/adv360.keymap` に `combos` ノードを追加し、任意の2キー同時押しで特殊キーが発動するように実装します（キー位置番号は公式リポジトリのポジションマップと `adv360.dtsi` の `matrix_transform` を突き合わせて確認します）。

### Lab 3：USBシリアルデバッグログの取得（開発者の必須武器）

ファームウェア開発では `printf` デバッグ（Zephyr Logging サブシステム）が不可欠です。

1. 左手のビルド時に ZMK の USB ロギングスニペット（`-S zmk-usb-logging`）を有効化するか、`adv360_left_defconfig` に `CONFIG_ZMK_USB_LOGGING=y` を追加してビルド・フラッシュします。
2. 左手を PC に USB-C 接続し、シリアルモニタ（`tio`, `screen`, `minicom`, PuTTY 等）で CDC-ACM ポートに接続します。
3. キーを押下したときに流れる Zephyr / ZMK のイベントログ（キースキャン位置、BLE接続ステータス、Behavior 実行トレース）をリアルタイムで観察します。

### Lab 4：自分の ZMK フォークを `west.yml` で接続して C コードを改造する

1. `config/west.yml` に記載されている ZMK リポジトリを自分の GitHub にフォークします。
2. `config/west.yml` の `remotes` の `url-base` と `revision` を自分のフォークに向けるよう編集します。
3. 自分の ZMK フォーク内の `app/src/`（例：`rgb_underglow.c` のLED発光ロジックや任意のBehavior）に `LOG_INF("My custom Adv360 log!");` を追加します。
4. ローカルでコンテナを再ビルド（`make clean_image && make left`）し、実機に書き込んで Lab 3 のシリアルモニタに自分のログが出力されることを確認します。

### Lab 5：ZMK Module としてカスタム Behavior をゼロから作る

1. Zephyr Module 規約（`zephyr/module.yml`, `CMakeLists.txt`, `Kconfig`, `dts/bindings/behaviors/*.yaml`, `src/behavior_*.c`）に従った小さなモジュールを作成します。
2. `ZMK_LISTENER` / `ZMK_SUBSCRIPTION` マクロ、または `DEVICE_DT_INST_DEFINE` と `behavior_driver_api` を使って独自の振る舞いを C 言語で記述します。
3. `config/west.yml` にそのモジュールを追加し、`.keymap` から自分のカスタム Behavior を呼び出して実機で動作させます。

---

## 付録：重要用語・チートシート

* **`.uf2` (USB Flashing Format)**: Microsoft が開発した、ブートローダーの仮想USBドライブへコピーするだけでFlash書き込みができるバイナリ形式。
* **`phandle` (`&label`)**: Devicetree内で別ノードを参照するためのハンドル記法（例：`&gpio0`, `&kp`, `&bt`）。
* **Out-of-Tree Board**: Zephyr本体やZMK本体のツリー外（ここでは `Adv360-Pro-ZMK/config/boards/`）に配置されたボード定義。CMake変数 `BOARD_ROOT`（ZMKでは `-DZMK_CONFIG` により自動追加）で探索対象に含められます。
* **NVS (Non-Volatile Storage)**: Zephyrが提供するFlashメモリ上のキーバリュー型不揮発性ストレージ。BLEのペアリング鍵（Bond）やZMK Studio/Cliqueの設定保存に使われます。
* **`west build -p` (Pristine build)**: ビルドキャッシュを完全に削除して一から再ビルドするオプション。KconfigやDevicetreeの構造を大きく変えた際にキャッシュ不整合を防ぐために使います。

---

もし次に進めたいステップ（例：**Lab 1 のローカルビルド環境構築の具体的手順**、**`adv360_left.dts` の配線・Devicetree構造の深掘り**、**C言語でのカスタムBehaviorやLED制御の具体的なコード例**など）があれば、どのフェーズからでも詳細にガイドします！
