# Kinesis Advantage360 Pro ファームウェア開発 完全攻略カリキュラム

本ドキュメントは、**Kinesis Advantage360 Professional (Pro)** のファームウェアをゼロから理解し、自在にカスタマイズ・開発するための網羅的な学習カリキュラムおよび技術解説書です。

ハードウェア（物理層）から始まり、無線通信、RTOS（Zephyr）、キーボードフレームワーク（ZMK）、ビルドシステム（West / Docker）、そして実際の GitHub リポジトリ構造までをレイヤーごとに分解して解説します。

---

## 0. 全体アーキテクチャ俯瞰（フルスタック構造）

Advantage360 Pro のファームウェア開発では、以下の 6 つのレイヤーが密接に連携しています。まずは全体像を把握しましょう。

```text
+-------------------------------------------------------------------+
| Layer 6: 開発・ビルド環境 (Docker / Makefile / GitHub Actions)    |
+-------------------------------------------------------------------+
| Layer 5: リポジトリ・ビルド管理 (West / west.yml / CMake / Ninja) |
+-------------------------------------------------------------------+
| Layer 4: アプリケーション (ZMK Firmware / Keymap / Behaviors)     |
+-------------------------------------------------------------------+
| Layer 3: OS & 設定システム (Zephyr RTOS / Kconfig / Devicetree)   |
+-------------------------------------------------------------------+
| Layer 2: 無線通信プロトコル (BLE 5.0 / Split Central-Peripheral)  |
+-------------------------------------------------------------------+
| Layer 1: ハードウェア (nRF52840 SoC / Flex PCB / Key Matrix)      |
+-------------------------------------------------------------------+
```

---

## 第 1 章：ハードウェア・レイヤー（Hardware & Electronics）

ソフトウェアを書く前に、コードが実際に制御する物理デバイスの中身を理解します。

### 1.1 CPU / SoC：何を使っているのか？
Advantage360 Pro は、**Nordic Semiconductor 製の `nRF52840`** を**左右のモジュールに 1 基ずつ（計 2 基）**搭載しています。

*   **アーキテクチャ**: 32-bit ARM Cortex-M4F（浮動小数点演算ユニット FPU 搭載）
*   **クロック周波数**: 64 MHz
*   **メモリ**: 1 MB Flash / 256 KB RAM
*   **内蔵ペリフェラル**:
    *   2.4 GHz 無線トランシーバ（Bluetooth Low Energy 5.0 対応）
    *   USB 2.0 フルスピードコントローラ（ネイティブ USB 対応）
    *   豊富な GPIO、I2C、SPI、PWM、ADC（バッテリー残量測定用）
*   **特徴**: 超低消費電力であり、ワイヤレス自作キーボード（ZMK 界隈）におけるデファクトスタンダードの SoC です。

### 1.2 基板構成（PCB Architecture）
Advantage360 Pro は左右完全分離（スプリット）型であり、特徴的なお椀型（Keywell）の立体構造を実現するために特殊な基板構成を採用しています。

1.  **メイン制御基板（左右各 1 枚）**:
    *   nRF52840 SoC、アンテナ回路、USB-C コネクタ、バッテリー充電 IC、電源スイッチ、リセットボタンを搭載。
2.  **フレキシブル基板（Flex PCB）**:
    *   立体的な Keywell の曲面に沿ってキースイッチを配置するため、折り曲げ可能なフレキシブル基板が使用されています。
3.  **親指クラスタ基板（Thumb Cluster PCB）**:
    *   親指キー群をまとめる独立したリジッド基板。メイン基板とケーブル/コネクタで接続されています。

### 1.3 回路構成（Circuit Design）
ファームウェアが直接やり取りする主な電気回路は以下の通りです。

*   **キーマトリクス回路**:
    *   多数のキースイッチを少ない GPIO ピンで読み取るため、行（Row）と列（Column）の格子状に配線されています。
    *   同時押しによる誤認識（ゴースト）を防ぐため、各スイッチに直列に**ダイオード**が配置されています。
*   **LED 制御回路**:
    *   **インジケータ LED**: 現在のレイヤーや Bluetooth プロファイル、バッテリー状態を示すための RGB LED（WS2812 互換のアドレス指定可能 LED）。
    *   **バックライト LED**: キー全体を照らす白色 LED（PWM 制御により明るさを調整）。
*   **電源・充電回路**:
    *   リチウムイオンバッテリー（1500mAh）を左右それぞれに内蔵。
    *   USB-C ポートからの 5V 給電を受け、充電 IC を介してバッテリーを充電しつつ、レギュレータで 3.3V を生成して nRF52840 に供給します。
    *   バッテリー電圧を分圧して nRF52840 の ADC ピンに入力し、残量（%）を計算します。

---

## 第 2 章：無線通信・スプリット構造（Wireless & BLE）

### 2.1 Nordic Semiconductor と BLE スタック
nRF52840 の無線機能は、Zephyr RTOS に組み込まれたオープンソースの Bluetooth LE スタック（および Nordic の HAL: Hardware Abstraction Layer）によって制御されます。

### 2.2 スプリット・アーキテクチャ（Central と Peripheral）
Advantage360 Pro は左右を繋ぐケーブル（TRRS ケーブル等）が存在せず、左右間も完全に BLE で通信します。

```text
[ PC / Mac / スマホ ]  <===(BLE または USB-C)===>  [ Left (Central / 親機) ]
                                                           ^
                                                           | (BLE 独自スプリット通信)
                                                           v
                                                   [ Right (Peripheral / 子機) ]
```

*   **Left 側（Central / マスター）**:
    *   PC やスマートフォンと BLE（最大 5 台のプロファイル切替）または USB-C で接続します。
    *   同時に Right 側からのキー押下イベントを BLE で受信し、自身のキー入力と統合して最終的なキーコード（HID レポート）を PC へ送信します。
    *   **重要**: キーマップのロジックやマクロの実行はすべて Left 側が司ります。
*   **Right 側（Peripheral / スレーブ）**:
    *   PC とは直接通信しません。Left 側とペアリングし、自分のキーマトリクスの変化（どの位置のキーが押されたか/離されたか）だけを Left 側へ送信します。
    *   ※Right 側の USB-C ポートは基本的に**充電およびファームウェア書き込み専用**です。

---

## 第 3 章：OS & ミドルウェア・レイヤー（Zephyr RTOS & ZMK）

従来の自作キーボードで主流だった QMK Firmware はベアメタル（OS なし）ですが、Advantage360 Pro が採用する **ZMK Firmware** は、**Zephyr RTOS** の上で動作するアプリケーションとして構築されています。

### 3.1 Zephyr RTOS とは？
Linux Foundation が主導する、省電力・組み込み機器向けのオープンソース RTOS（リアルタイム OS）です。
*   **メリット**: 高度な省電力管理（ディープスリープ）、堅牢な BLE スタック、ハードウェアとソフトウェアの完全な分離。

### 3.2 Devicetree（`.dts`, `.dtsi`, `.overlay`）
**「ハードウェアの配線図・構成情報」**を記述する仕組みです。C 言語のコード内にピン番号をハードコーディングせず、Devicetree で定義します。
*   `adv360_left.dts` / `adv360_right.dts`: 左右それぞれの基板のピン配置（どの GPIO が Row/Col に繋がっているか、LED はどのピンか等）を定義します。
*   **`.keymap` ファイル**: 実は ZMK のキーマップファイルも **Devicetree 構文** で書かれています。

### 3.3 Kconfig（`prj.conf`, `Kconfig.*`）
**「機能の ON/OFF や動作パラメータ」**を設定する仕組みです（Linux カーネルと同じ仕組み）。
*   例：
    ```ini
    # Bluetooth の送信出力を最大にする
    CONFIG_BT_CTLR_TX_PWR_PLUS_8=y
    # スリープに入るまでの時間（ミリ秒）
    CONFIG_ZMK_IDLE_SLEEP_TIMEOUT=900000
    # キーのチャタリング防止（デバウンス）時間
    CONFIG_ZMK_KSCAN_DEBOUNCE_PRESS_MS=5
    ```
*   ビルド時に Kconfig の設定値が C 言語のマクロ（`#define CONFIG_...`）に変換され、必要な機能だけがコンパイルされます。

### 3.4 ZMK Firmware の構成要素
*   **Behaviors（ビヘイビア）**: キーを押したときの振る舞い（`&kp` 通常のキー、`&mo` レイヤー一時切替、`&mt` Mod-Tap、`&macro` マクロなど）。
*   **Matrix Transform**: 物理的な Row/Col の配線と、論理的なキーマップの並び順をマッピングする変換テーブル。

---

## 第 4 章：ビルドシステム & 開発環境（West, CMake, Docker）

Zephyr / ZMK のビルド環境は複雑に見えますが、それぞれのツールの役割を整理すれば非常に明快です。

### 4.1 West（Zephyr Meta-tool）
Zephyr プロジェクト専用のメタツール（Python 製）です。以下の 2 つの大きな役割を持ちます。
1.  **マルチリポジトリ管理**:
    *   ファームウェアのビルドには「ZMK 本体」「Zephyr RTOS 本体」「Nordic HAL」「CMSIS」など多数の Git リポジトリが必要です。
    *   `west.yml`（マニフェストファイル）に各リポジトリの URL とバージョン（リビジョン）を記述し、`west update` コマンド一発ですべてを正しいバージョンで同期します。
2.  **ビルド・書き込みのラッパー**:
    *   `west build -b adv360_left ...` のように実行すると、内部で CMake と Ninja を呼び出してクロスコンパイルを行います。

### 4.2 CMake & Ninja
*   **CMake**: `CMakeLists.txt`、Kconfig、Devicetree を読み込み、ARM Cortex-M4 向けのビルド手順書（Ninja ファイル）を生成します。
*   **Ninja**: 実際に ARM GCC コンパイラ（`arm-none-eabi-gcc`）を並列実行し、高速にバイナリを生成します。

### 4.3 なぜ Docker を使うのか？
Zephyr のビルドには、特定バージョンの Zephyr SDK（ARM コンパイラ群）、Python ライブラリ、West、CMake、DTC（Devicetree Compiler）が必要です。これらを自分の PC（Windows/Mac/Linux）に直接インストールすると、バージョン競合で環境構築が破綻しがちです。

**Docker コンテナ**を使うことで、Kinesis や ZMK 公式が用意した「ビルドに必要なツールがすべて完璧に揃った Linux 環境」を瞬時に立ち上げ、誰の環境でも 100% 同じバイナリをビルドできます。

### 4.4 UF2 ブートローダーと書き込み
ビルドが完了すると、**`.uf2`**（USB Flashing Format）という形式のファイルが出力されます。
*   Advantage360 Pro には **Adafruit nRF52 Bootloader** が書き込まれています。
*   ブートローダーモード（リセットボタンを素早く 2 回押す、または特定のキーコマンド）で PC に接続すると、キーボードが **USB メモリ（マスストレージ）** として認識されます。
*   そこにビルドした `.uf2` ファイルをドラッグ＆ドロップするだけで、ファームウェアの書き換えが完了します。

---

## 第 5 章：GitHub リポジトリ徹底解剖（`KinesisCorporation/Adv360-Pro-ZMK`）

Kinesis 公式の Advantage360 Pro 用リポジトリは、ZMK の「ユーザー設定リポジトリ（zmk-config）」をベースに、ローカル Docker ビルド機能を追加した構成になっています。

### 5.1 主要ディレクトリ・ファイル構成
```text
Adv360-Pro-ZMK/
├── .github/workflows/
│   └── build.yml           # GitHub Actions 用の自動ビルド定義（Push するとクラウドで .uf2 を生成）
├── config/
│   ├── west.yml            # 【超重要】使用する ZMK 本体（Kinesis カスタム版など）のリポジトリとブランチ指定
│   ├── adv360.keymap       # キーマップ定義（Devicetree 形式）
│   ├── adv360_left.conf    # Left 側固有の Kconfig 設定
│   ├── adv360_right.conf   # Right 側固有の Kconfig 設定
│   ├── macros.dtsi         # マクロ定義ファイル（adv360.keymap からインクルードされる）
│   └── version.dtsi        # ファームウェアバージョン文字列出力用
├── Dockerfile              # ローカルビルド用 Docker イメージの設計図
├── Makefile                # `make` コマンドで Docker ビルドを簡単に実行するための自動化スクリプト
└── build.yaml              # GitHub Actions でビルドする対象ボード（adv360_left, adv360_right）のリスト
```

### 5.2 公式 ZMK（Upstream）と Kinesis カスタム ZMK の関係
*   `config/west.yml` を開くと、参照先が `zmkfirmware/zmk`（本家）ではなく、`KinesisCorporation/zmk`（Kinesis がフォークしてカスタマイズした版）になっている場合があります（ブランチによって異なります。例：`V3.0` ブランチなど）。
*   Advantage360 Pro 特有のハードウェア定義（ボード定義ファイル `boards/arm/adv360/`）や、インジケータ LED の独自制御などが Kinesis 版に含まれているためです。

---

## 第 6 章：実践学習ロードマップ（ハンズオン計画）

以下の 4 つのフェーズに沿って手を動かすことで、システム全体を完全にマスターできます。

### Phase 1：環境構築と最初のビルド（Docker + Make）
*   **目標**: リポジトリを Fork / Clone し、ローカルの Docker 環境で無変更の `.uf2` をビルドしてキーボードに書き込めるようにする。
*   **学ぶこと**:
    1.  `Dockerfile` と `Makefile` の中身を読み、Docker コンテナ内でどのような `west build` コマンドが走っているかを確認する。
    2.  `make` を実行し、`firmware/` ディレクトリに左右の `.uf2` が生成されるのを確認する。
    3.  GitHub Actions によるクラウドビルドとローカルビルドの違いを体験する。

### Phase 2：キーマップと Kconfig のカスタマイズ
*   **目標**: 自分の理想のキー配列と省電力・無線設定を実装する。
*   **学ぶこと**:
    1.  `config/adv360.keymap` を編集し、レイヤー、Hold-Tap（`&mt` / `&lt`）、マクロを追加する。
    2.  `config/adv360_left.conf` に Kconfig オプションを追加し、スリープ時間や BLE 送信出力（`CONFIG_BT_CTLR_TX_PWR_PLUS_8`）、USB ロギング（デバッグ用）を有効化してみる。

### Phase 3：Devicetree とハードウェア定義の深掘り
*   **目標**: ZMK 本体側（`west update` で取得されたソースコード内）にあるボード定義を読み解く。
*   **学ぶこと**:
    1.  ビルドコンテナ内（または `KinesisCorporation/zmk` リポジトリ）の `app/boards/arm/adv360/` を探す。
    2.  `adv360_left.dts` を読み、nRF52840 のどの GPIO ピンがキーマトリクスや LED、バッテリー監視に繋がっているかを解読する。
    3.  `Kconfig.board` や `Kconfig.defconfig` を読み、デフォルト設定がどこから来ているかを追跡する。

### Phase 4：C 言語によるカスタム機能開発（上級）
*   **目標**: ZMK の C ソースコードを拡張し、標準にはない独自の機能（カスタム Behavior や LED アニメーションなど）を実装する。
*   **学ぶこと**:
    1.  Zephyr のデバイスドライバモデルと、ZMK の Event Manager（キーイベントの購読・発行）の仕組みを学ぶ。
    2.  `config/west.yml` を変更し、自分で Fork した ZMK リポジトリや、外部の ZMK Module を読み込む構成を作る。
    3.  USB シリアルコンソール（`CONFIG_ZMK_USB_LOGGING=y`）を有効にし、PC 上でリアルタイムにログを見ながらデバッグを行う。