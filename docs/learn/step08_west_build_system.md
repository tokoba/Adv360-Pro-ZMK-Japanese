# Step 08: west とビルドシステム ― `west build` の内側を読む

> 前提: [Step 06](step06_zephyr_devicetree.md)（Devicetree）と [Step 07](step07_zephyr_kconfig.md)（Kconfig）を読み、ボード定義ファイルの役割を把握していること。Git の基本操作と、CMake が「ビルドファイルを生成するツール」であることを知っていること。

---

## 学習目標

1. west の役割（マルチリポジトリ管理 + Zephyr 用コマンド拡張）を説明できる。
2. `config/west.yml` → `refil/zmk` の `app/west.yml` → Zephyr / nanopb / zmk-studio-messages という **マニフェストの連鎖** をたどれる。
3. `west init -l`、`west update`、`west zephyr-export`、`west build` が何をするかを説明できる。
4. `bin/build.sh` の `west build` コマンドの **各引数の意味** を説明できる。
5. `-DZMK_CONFIG=...` によって `config/boards` が `BOARD_ROOT` に追加され、キーマップと `.conf` が見つかる仕組みを ZMK の CMake コードで説明できる。
6. スニペット（`-S studio-rpc-usb-uart`）が何を追加するかを説明できる。
7. CMake の構成フェーズと Ninja のビルドフェーズを区別し、それぞれの生成物を挙げられる。
8. pristine ビルドが必要な場面を判断できる。

---

## 1. west とは

west は Zephyr プロジェクトのメタツールで、大きく 2 つの役割を持ちます。

| 役割 | 内容 | 主なコマンド |
|------|------|-------------|
| **マルチリポジトリ管理** | マニフェスト（`west.yml`）に従って複数の Git リポジトリを取得・固定 | `west init`, `west update`, `west list`, `west manifest` |
| **拡張コマンド** | Zephyr や各プロジェクトが追加したコマンド | `west build`, `west flash`, `west zephyr-export`, ZMK の `west test` / `west metadata` |

Git のサブモジュールと似ていますが、west は「インポート」によってマニフェストを連鎖させられるのが特徴です。ZMK ユーザーは自分の `config/west.yml` に ZMK だけを書けば、ZMK が必要とする Zephyr とモジュールが自動で揃います。

---

## 2. マニフェストの連鎖

### 2.1 `config/west.yml`（このリポジトリ）

[config/west.yml](../../config/west.yml):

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

| キー | 値 | 意味 |
|------|----|------|
| `remotes` | `zmkfirmware`, `refil` | URL の接頭辞に名前を付ける |
| `projects[0].name` | `zmk` | プロジェクト名 = 既定のチェックアウト先パス（`zmk/`） |
| `remote` | `refil` | `https://github.com/refil/zmk` から取得 |
| `revision` | `adv360-z3.5-2` | **Kinesis 用 ZMK フォーク** のブランチ |
| `import` | `app/west.yml` | ZMK リポジトリ内の `app/west.yml` を続けて読み込む |
| `self.path` | `config` | このマニフェスト自身が置かれるパス（ワークスペース内の `config/`） |

`zmkfirmware` リモートはこのファイル自身では使われていません（インポート先の `app/west.yml` が独自に `zmkfirmware` を定義します）。

> ⚠️ 注意: `revision` がブランチ名なので、`west update` のたびに `refil/zmk` の **その時点の最新コミット** が取得されます。ビルドの再現性を厳密にしたい場合はコミットハッシュを指定します。ベータ版を試すときは CLAUDE.md の記述どおり `revision` を書き換えます。

### 2.2 `zmk/app/west.yml`（ZMK フォーク）

[app/west.yml](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/west.yml):

```yaml
manifest:
  remotes:
    - name: zephyrproject-rtos
      url-base: https://github.com/zephyrproject-rtos
    - name: zmkfirmware
      url-base: https://github.com/zmkfirmware
  projects:
    - name: zephyr
      remote: zmkfirmware
      revision: v3.5.0+zmk-fixes
      clone-depth: 1
      import:
        name-blocklist:
          - ci-tools
          - hal_altera
          - hal_cypress
          # ...（hal_infineon, hal_microchip, hal_nxp, hal_openisa, hal_silabs,
          #     hal_xtensa, hal_st, hal_ti, loramac-node, mcuboot, mcumgr,
          #     net-tools, openthread, edtt, trusted-firmware-m）
    - name: nanopb
      revision: 8c60555d6277a0360c876bd85d491fc4fb0cd74a
      path: modules/lib/nanopb
      remote: zmkfirmware
    - name: zmk-studio-messages
      revision: 6cb4c283e76209d59c45fbcb218800cd19e9339d
      path: modules/msgs/zmk-studio-messages
      remote: zmkfirmware
  self:
    west-commands: scripts/west-commands.yml
```

| プロジェクト | 取得元 | revision | 用途 |
|-------------|-------|----------|------|
| `zephyr` | `zmkfirmware/zephyr` | `v3.5.0+zmk-fixes` | ZMK 用パッチを当てた Zephyr 3.5.0 |
| （zephyr の `west.yml` から） | 各 HAL など | Zephyr が指定 | `hal_nordic`、`cmsis` など。**blocklist にあるものは取得しない** |
| `nanopb` | `zmkfirmware/nanopb` | 固定コミット | ZMK Studio の Protocol Buffers 実装 |
| `zmk-studio-messages` | `zmkfirmware/zmk-studio-messages` | 固定コミット | ZMK Studio の `.proto` 定義 |

- `clone-depth: 1`: Zephyr の履歴を取得せず、ダウンロード量を減らします。
- `name-blocklist`: Zephyr 自体のマニフェストをインポートしつつ、キーボードに不要な巨大 HAL（NXP、ST、TI など）を除外します。nRF52840 に必要な `hal_nordic` はリストに無いため取得されます。
- `self.west-commands`: ZMK が提供する west 拡張コマンド（後述）。

### 2.3 図解: ワークスペースの構成

```mermaid
flowchart TD
    A["config/west.yml<br/>(manifest repo, self.path=config)"] -->|"projects: zmk<br/>remote refil, rev adv360-z3.5-2"| B["zmk/<br/>refil/zmk"]
    B -->|"import: app/west.yml"| C["zmk/app/west.yml"]
    C -->|"zephyr v3.5.0+zmk-fixes<br/>import + name-blocklist"| D["zephyr/<br/>zmkfirmware/zephyr"]
    D -->|"zephyr/west.yml"| E["modules/hal/nordic<br/>modules/hal/cmsis<br/>modules/... (blocklist 以外)"]
    C --> F["modules/lib/nanopb"]
    C --> G["modules/msgs/zmk-studio-messages"]
```

`west update` 後のディレクトリ（Docker イメージ内の `/app`、CI では `$GITHUB_WORKSPACE`）:

```text
/app                      ← west ワークスペースのトップ
├── .west/config          ← west init が作成（manifest.path = config）
├── config/               ← このリポジトリの config/（Docker では実行時にマウント）
│   ├── west.yml
│   ├── adv360.keymap ...
│   └── boards/arm/adv360/...
├── zmk/                  ← refil/zmk @ adv360-z3.5-2
│   └── app/              ← ZMK アプリケーション本体（west build -s zmk/app）
├── zephyr/               ← zmkfirmware/zephyr @ v3.5.0+zmk-fixes
├── modules/
│   ├── hal/nordic/ ...
│   ├── lib/nanopb/
│   └── msgs/zmk-studio-messages/
├── bootloader/, tools/   ← Zephyr のマニフェストが定義（中身はプロジェクトに依存）
└── build/                ← west build の出力（-d で指定）
```

CI のキャッシュ対象（`modules/ tools/ zephyr/ bootloader/ zmk/`）はこの構成に対応しています（[Step 09](step09_build_env_docker_ci.md)）。

---

## 3. west の主要コマンド

### 3.1 `west init -l config`

`-l`（`--local`）は「**既にあるディレクトリをマニフェストリポジトリとして使う**」という意味です。`config/west.yml` を読み、その親ディレクトリ（`/app`）をワークスペースのトップにして `.west/config` を作成します。リモートからマニフェストリポジトリを clone する通常の `west init -m URL` とは異なります。

### 3.2 `west update`

マニフェストを解決（インポートを再帰的に展開）し、すべてのプロジェクトを指定された `revision` で fetch / checkout します。既存のプロジェクトも指定 revision に **強制的に合わせます**。`zmk/` 内でローカル変更をしていると、作業ブランチから外れることがあるので注意してください。

### 3.3 `west zephyr-export`

Zephyr の CMake パッケージ（`ZephyrConfig.cmake`）を CMake のユーザーパッケージレジストリ（`~/.cmake/packages/Zephyr`）に登録します。これにより、ZMK の `app/CMakeLists.txt` の

```cmake
find_package(Zephyr REQUIRED HINTS ../zephyr)
```

が Zephyr を見つけられるようになります。ZMK は `HINTS ../zephyr` も指定しているので、標準的なワークスペース構成では export が無くても見つかることが多いですが、Docker イメージや CI では念のため実行しています。

### 3.4 `west build`

Zephyr が提供する拡張コマンドで、内部的には CMake（構成）と Ninja（ビルド）を呼び出します。

### 3.5 ZMK の拡張コマンド

`zmk/app/scripts/west-commands.yml`:

```yaml
west-commands:
  - file: scripts/west_commands/test.py
    commands:
      - name: test
        class: Test
        help: run ZMK testsuite
  - file: scripts/west_commands/metadata.py
    commands:
      - name: metadata
        class: Metadata
        help: Operate on ZMK metadata files
```

| コマンド | 内容 |
|---------|------|
| `west test` | ZMK のテストスイート（`app/run-test.sh`、native_posix 上でキーマップ動作を検証） |
| `west metadata` | `boards/**/*.zmk.yml`（ボードのメタデータ）をスキーマで検証。このリポジトリの [adv360.zmk.yml](../../config/boards/arm/adv360/adv360.zmk.yml) もこの形式 |

`west help` で、利用可能なコマンドとして表示されるか確認できます（インポートしたマニフェストの拡張コマンドが表示されるかは west のバージョンにより挙動が異なる可能性があるため **要確認**）。

---

## 4. `west build` コマンドを分解する

`bin/build.sh` の 10 行目:

```bash
west build -s zmk/app -p -d build/left -b adv360_left -S studio-rpc-usb-uart -- -DZMK_CONFIG="${PWD}/config" -DCONFIG_ZMK_STUDIO=y
```

| 引数 | 意味 |
|------|------|
| `-s zmk/app` | ソースディレクトリ（アプリケーション）。`CMakeLists.txt` がある場所 |
| `-p` | `--pristine`。値を省略すると `always` 扱いで、**毎回ビルドディレクトリを消して作り直す** |
| `-d build/left` | ビルドディレクトリ。左右で分けることで両方の成果物を残せる |
| `-b adv360_left` | ボード名。`${BOARD}_defconfig` と `${BOARD}.dts` の名前と一致する |
| `-S studio-rpc-usb-uart` | Zephyr スニペット。ZMK Studio の USB シリアル通信を追加 |
| `--` | ここから先は CMake への引数 |
| `-DZMK_CONFIG=.../config` | ユーザー設定ディレクトリ（ZMK 独自の CMake 変数） |
| `-DCONFIG_ZMK_STUDIO=y` | Kconfig シンボルをコマンドラインで設定（[Step 07](step07_zephyr_kconfig.md) の最優先の割り当て） |

右手は `-S` と `-DCONFIG_ZMK_STUDIO=y` が無いだけです。ZMK Studio はセントラル（左手）でのみ動作するためです。

> 💡 スニペットの `.conf` は `ZMK_STUDIO` 自体を有効にしません（USB CDC-ACM などの通信路だけを用意します）。そのため `-DCONFIG_ZMK_STUDIO=y` が別途必要です。

---

## 5. CMake 構成フェーズの中身

### 5.1 ZMK の `app/CMakeLists.txt`

[app/CMakeLists.txt](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/CMakeLists.txt) の冒頭:

```cmake
cmake_minimum_required(VERSION 3.13.1)

set(CONFIG_APPLICATION_DEFINED_SYSCALL true)

set(ZEPHYR_BOARD_ALIASES "boards/aliases.cmake")
set(ZEPHYR_EXTRA_MODULES "${ZMK_EXTRA_MODULES};${CMAKE_CURRENT_SOURCE_DIR}/module;${CMAKE_CURRENT_SOURCE_DIR}/keymap-module")

# Find Zephyr. This also loads Zephyr's build system.
find_package(Zephyr REQUIRED HINTS ../zephyr)
project(zmk)
```

- `ZEPHYR_EXTRA_MODULES`: ZMK 自身の `app/module`（kscan / sensor ドライバーなど）と `app/keymap-module` を Zephyr モジュールとして登録します。ユーザーが `-DZMK_EXTRA_MODULES=...` で外部モジュールを追加することもできます。
- `find_package(Zephyr ...)`: ここで **Zephyr のビルドシステム全体が読み込まれ**、Kconfig と DT の処理もこの中で行われます。
- `project(zmk)` 以降は、`target_sources(app ...)` で ZMK のソースを追加します。多くは `target_sources_ifdef(CONFIG_...)` で Kconfig に応じて選別されます。

### 5.2 Zephyr のモジュール読み込み順

Zephyr の `cmake/modules/zephyr_default.cmake` は次の順で CMake モジュールを読み込みます。

```text
python → user_cache → extensions → version → basic_settings → west → ccache → root
→ zephyr_module → boards → shields → snippets → arch → configuration_files
→ generated_file_directories → pre_dt_board → dts → kconfig → soc
```

ポイントは、**`zephyr_module` の段階で ZMK の `keymap-module/modules/modules.cmake` が実行され**、その後の `boards`（BOARD_DIR の決定）、`dts`、`kconfig` が ZMK の設定した変数を使うことです。

`app/keymap-module/zephyr/module.yml`:

```yaml
# This ensures our modules/modules.cmake file is loaded *after* all the other modules,
# To set up the various keymap DTS and overridden .conf files are located and chosen.
build:
  settings:
    module_ext_root: "."
```

`module_ext_root` を指定したモジュールの `modules/modules.cmake` は、Zephyr の [`zephyr_module.cmake`](https://github.com/zmkfirmware/zephyr/blob/v3.5.0%2Bzmk-fixes/cmake/modules/zephyr_module.cmake) の中で `include(${root}/modules/modules.cmake)` として読み込まれます。

### 5.3 `modules.cmake` ― ZMK_CONFIG からボードとキーマップを見つける

[app/keymap-module/modules/modules.cmake](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/keymap-module/modules/modules.cmake) の要点を、Adv360 左手ビルドの値で追います。

**(1) BOARD_ROOT / DTS_ROOT の追加（8〜9、49〜59 行目）**

```cmake
list(APPEND BOARD_ROOT ${APPLICATION_SOURCE_DIR})   # zmk/app
list(APPEND DTS_ROOT ${APPLICATION_SOURCE_DIR})
...
if (ZMK_CONFIG)
    set(ENV{ZMK_CONFIG} "${ZMK_CONFIG}")
    if(EXISTS ${ZMK_CONFIG}/boards)
        message(STATUS "Adding ZMK config directory as board root: ${ZMK_CONFIG}")
        list(APPEND BOARD_ROOT ${ZMK_CONFIG})
    endif()
    if(EXISTS ${ZMK_CONFIG}/dts)
        ...
        list(APPEND DTS_ROOT ${ZMK_CONFIG})
    endif()
endif()
```

`config/boards` が存在するので、`/app/config` が `BOARD_ROOT` に追加されます。Zephyr は各 `BOARD_ROOT` の `boards/<arch>/<board_dir>/` を探すため、`config/boards/arm/adv360/` が見つかります。ビルドログには次のように出ます。

```text
-- Adding ZMK config directory as board root: /app/config
```

`ZMK_CONFIG` の決定順は (a) 既にキャッシュにある値、(b) コマンドライン、(c) 環境変数 `ZMK_CONFIG`、(d) アプリの既定値、です。キャッシュ済みの値と違う値を渡すと次の警告が出ます。

```text
The build directory must be cleaned pristinely when changing user ZMK config
```

**(2) BOARD_DIR の探索（73〜102 行目）**

```cmake
foreach(root ${BOARD_ROOT})
    ...
    if (NOT DEFINED BOARD_DIR_NAME)
        find_path(BOARD_DIR
            NAMES ${BOARD}_defconfig
            PATHS ${root}/boards/*/*
            NO_DEFAULT_PATH
            )
        if(BOARD_DIR)
            get_filename_component(BOARD_DIR_NAME ${BOARD_DIR} NAME)
            list(APPEND KEYMAP_DIRS ${BOARD_DIR})
        endif()
    endif()
```

`adv360_left_defconfig` を `zmk/app/boards/*/*` → `config/boards/*/*` の順に探します。ZMK 本体に同名のボードは無い（upstream のボードは `adv360pro`）ため、`config/boards/arm/adv360` が見つかり、`BOARD_DIR_NAME = adv360` となります。

> 💡 ZMK 本体の `app/boards/arm/adv360pro/` にも Adv360 Pro 用ボードがあります。`-b adv360pro_left` でビルドすると、このリポジトリのボード定義ではなく **ZMK 本体のボード定義** が使われます。このリポジトリのボード（`adv360`）は、Kinesis が旧来の名前で同梱しているものです。

**(3) オーバーレイと `.conf` の候補（152〜198 行目）**

```cmake
list(APPEND overlay_candidates "${ZMK_CONFIG}/${BOARD_DIR_NAME}.overlay")   # config/adv360.overlay
list(APPEND overlay_candidates "${ZMK_CONFIG}/${BOARD}.overlay")            # config/adv360_left.overlay
list(APPEND overlay_candidates "${ZMK_CONFIG}/default.overlay")
list(APPEND config_candidates "${ZMK_CONFIG}/${BOARD_DIR_NAME}.conf")       # config/adv360.conf
list(APPEND config_candidates "${ZMK_CONFIG}/${BOARD}.conf")                # config/adv360_left.conf
list(APPEND config_candidates "${ZMK_CONFIG}/default.conf")
```

| 種類 | 採用ルール | このリポジトリ |
|------|-----------|---------------|
| overlay | 候補のうち **最初に見つかった 1 つだけ** | どれも存在しない |
| conf | 存在する **すべて**（順に追加） | どれも存在しない |

**(4) キーマップの探索（201〜215 行目）**

```cmake
if(NOT KEYMAP_FILE)
    foreach(keymap_dir ${KEYMAP_DIRS})              # [config, config/boards/arm/adv360]
        foreach(keymap_prefix ... ${BOARD} ${BOARD_DIR_NAME})   # adv360_left, adv360
            if (EXISTS ${keymap_dir}/${keymap_prefix}.keymap)
                set(KEYMAP_FILE "${keymap_dir}/${keymap_prefix}.keymap" CACHE STRING "Selected keymap file")
                message(STATUS "Using keymap file: ${KEYMAP_FILE}")
                set(DTC_OVERLAY_FILE ${KEYMAP_FILE})
                break()
```

探索順:

```text
1. config/adv360_left.keymap                 ← 存在する → 採用
2. config/adv360.keymap
3. config/boards/arm/adv360/adv360_left.keymap
4. config/boards/arm/adv360/adv360.keymap
```

`KEYMAP_DIRS` は `list(PREPEND ... ${ZMK_CONFIG})` で `config/` が先頭になっています。見つかったキーマップは `DTC_OVERLAY_FILE` に設定され、Zephyr の DT 処理でボードの DT に重ねられます（[Step 06](step06_zephyr_devicetree.md)）。

> ⚠️ 注意: `KEYMAP_FILE` は **CMake キャッシュ** に保存されます。非 pristine ビルドでキーマップファイルの名前や場所を変えても、古い選択が使われ続けることがあります。`-p` を付けるか `-DKEYMAP_FILE=...` で明示してください。

### 5.4 スニペット `studio-rpc-usb-uart`

Zephyr のスニペットは「ビルドに追加する DT オーバーレイと Kconfig 断片のセット」です。Zephyr は `SNIPPET_ROOT`（アプリのディレクトリ、Zephyr、各モジュール）配下の `snippets/*/snippet.yml` を探します。ZMK フォークには `nrf52833-nosd`、`nrf52840-nosd`、`studio-rpc-usb-uart`、`zmk-usb-logging` があります。

`zmk/app/snippets/studio-rpc-usb-uart/snippet.yml`:

```yaml
name: studio-rpc-usb-uart
append:
  DTS_EXTRA_CPPFLAGS: -DZMK_BEHAVIORS_KEEP_ALL
  EXTRA_DTC_OVERLAY_FILE: studio-rpc-usb-uart.overlay
  EXTRA_CONF_FILE: studio-rpc-usb-uart.conf
```

| 追加される変数 | 内容 | 効果 |
|---------------|------|------|
| `DTS_EXTRA_CPPFLAGS` | `-DZMK_BEHAVIORS_KEEP_ALL` | `behaviors.dtsi` の `/omit-if-no-ref/` を無効化し、未使用のビヘイビアも残す（Studio で後から割り当てられるように） |
| `EXTRA_DTC_OVERLAY_FILE` | `studio-rpc-usb-uart.overlay` | 下記の DT を追加 |
| `EXTRA_CONF_FILE` | `studio-rpc-usb-uart.conf` | `ZMK_USB`, `USB_DEVICE_STACK`, `USB_CDC_ACM`, `SERIAL`, `UART_INTERRUPT_DRIVEN`, `UART_LINE_CTRL` を `y` |

`studio-rpc-usb-uart.overlay`:

```dts
/ {
    chosen {
        zmk,studio-rpc-uart = &snippet_studio_rpc_usb_uart;
    };
};

&zephyr_udc0 {
    snippet_studio_rpc_usb_uart: snippet_studio_rpc_usb_uart {
        compatible = "zephyr,cdc-acm-uart";
    };
};
```

USB デバイス（`zephyr_udc0`）の下に CDC-ACM（仮想シリアルポート）を追加し、ZMK Studio の通信路として `chosen` に登録します。`adv360.dtsi` が `zephyr_udc0: &usbd` とラベルを付けているのはこのためです。結果として左手は **USB HID キーボード + USB シリアル** の複合デバイスになります（[Step 21](step21_zmk_studio.md)）。

### 5.5 構成フェーズの全体像

```mermaid
sequenceDiagram
    participant W as west build
    participant CM as CMake (zmk/app/CMakeLists.txt)
    participant ZM as Zephyr CMake modules
    participant MC as ZMK modules.cmake
    participant DT as dts.cmake (cpp + gen_defines.py)
    participant KC as kconfig.cmake (kconfig.py)
    W->>CM: cmake -B build/left -S zmk/app -GNinja -DBOARD=adv360_left -DSNIPPET=... -DZMK_CONFIG=...
    CM->>ZM: find_package(Zephyr)
    ZM->>MC: zephyr_module: keymap-module の modules.cmake
    MC-->>ZM: BOARD_ROOT += config, KEYMAP_FILE, DTC_OVERLAY_FILE, shield_conf_files
    ZM->>ZM: boards: BOARD_DIR = config/boards/arm/adv360
    ZM->>ZM: snippets: EXTRA_DTC_OVERLAY_FILE, EXTRA_CONF_FILE
    ZM->>DT: adv360_left.dts + keymap + snippet overlay
    DT-->>ZM: zephyr.dts, devicetree_generated.h, Kconfig.dts
    ZM->>KC: defconfig + prj.conf + *.conf + snippet conf + CLI
    KC-->>ZM: .config, autoconf.h
    ZM-->>CM: Zephyr ターゲット定義完了
    CM->>CM: target_sources(app ...) を CONFIG_* に応じて追加
    CM-->>W: build/left/build.ninja
```

DT が Kconfig より **先に** 処理される点に注意してください。だから Kconfig 側で `$(dt_compat_enabled,...)` が使えます。

---

## 6. Ninja ビルドフェーズと生成物

CMake が `build.ninja` を生成した後、west は `ninja -C build/left` 相当を実行します。

1. `offsets.h` などの生成ヘッダーの作成
2. Zephyr カーネル・ドライバー・サブシステムのコンパイル（`libzephyr.a`、`libkernel.a` など）
3. ZMK アプリのコンパイル（`app/libapp.a`）
4. リンク（2 パス: 最初のリンクでシンボル情報を集め、デバイス順序などを確定した後に最終リンク）
5. `objcopy` で `.hex` / `.bin` を作成し、`.bin` から `.uf2` を生成

| ファイル（`build/left/zephyr/`） | 内容 | 使い道 |
|--------------------------------|------|--------|
| `zmk.elf` | シンボル付き実行ファイル | デバッガー（[Step 20](step20_debugging.md)）、`arm-zephyr-eabi-nm` で解析 |
| `zmk.hex` | Intel HEX | J-Link / nrfjprog での書き込み |
| `zmk.bin` | 生バイナリ（0x26000 からの内容） | UF2 変換の元 |
| `zmk.uf2` | UF2 形式 | **ブートローダーへのドラッグ＆ドロップ書き込み** |
| `zmk.map` | リンカーマップ | どの関数・変数がどこに何バイトあるか |
| `.config` | 最終 Kconfig | 設定の確認 |
| `zephyr.dts` | 最終 DT | DT の確認 |
| `include/generated/autoconf.h` | Kconfig マクロ | |
| `include/generated/devicetree_generated.h` | DT マクロ | |

ファイル名が `zephyr.*` ではなく `zmk.*` になるのは、ZMK の `app/Kconfig` が `config KERNEL_BIN_NAME default "zmk"` を設定しているからです。`zmk.uf2` は `CONFIG_BUILD_OUTPUT_UF2=y`（[Step 07](step07_zephyr_kconfig.md)）で生成され、ファミリー ID は既定の `0xada52840`（nRF52840）です。

ボードの [board.cmake](../../config/boards/arm/adv360/board.cmake) は `west flash` 用のランナーを設定しています。

```cmake
board_runner_args(nrfjprog "--nrf-family=NRF52" "--softreset")
include(${ZEPHYR_BASE}/boards/common/uf2.board.cmake)
include(${ZEPHYR_BASE}/boards/common/nrfjprog.board.cmake)
```

`west flash -r uf2` はマウントされた UF2 ドライブへのコピーを、`-r nrfjprog` は SWD デバッガー経由の書き込みを行います。SWD 端子の有無・位置は **未公開 / 要実機確認** です。通常は UF2 で書き込みます（[Step 19](step19_bootloader_flashing.md)）。

### 6.1 サイズを確認する

ビルドの最後に、Flash と RAM の使用量が表示されます。

```text
Memory region         Used Size  Region Size  %age Used
           FLASH:      xxxxxx B       792 KB     xx.xx%
             RAM:       xxxxx B       256 KB     xx.xx%
```

FLASH の Region Size が 1MB ではなく 792KB（0xC6000）なのは、`CONFIG_USE_DT_CODE_PARTITION=y` により `code_partition` の大きさに制限されているためです。

---

## 7. pristine ビルドとインクリメンタルビルド

| 状況 | pristine（`-p`）が必要か |
|------|------------------------|
| `.c` ファイルや `.keymap` の **内容** を変更 | 不要（インクリメンタルで反映） |
| defconfig / `.conf` の内容を変更 | 通常は不要（Kconfig は再実行される） |
| ボード（`-b`）を変更 | **必要**（west が検出して促す） |
| `ZMK_CONFIG` を変更 | **必要**（上記の警告） |
| キーマップや `.conf` / overlay を **新規追加** | **推奨**（キャッシュされた探索結果が使われるため） |
| スニペット（`-S`）の追加・削除 | **推奨** |
| `west update` で ZMK / Zephyr が更新された | **推奨** |

`bin/build.sh` は毎回 `-p` を付けており、Docker コンテナも `--rm` で毎回破棄されるため、ローカルビルドは常に pristine です。CI は `-p` を付けていませんが、毎回新しいランナーで `build/` はキャッシュされないため、実質的に pristine です。

`west build` の `-p auto`（既定）は「ソースディレクトリが変わったときだけ pristine」にします。

---

## 8. 図解: 入力ファイルから UF2 まで

```text
                 ┌──────────────────────────── 入力 ───────────────────────────┐
                 │ config/west.yml        → west update → zmk/, zephyr/, modules/ │
                 │ config/boards/arm/adv360/                                       │
                 │   adv360_left.dts, *.dtsi   ─┐                                  │
                 │   adv360_left_defconfig      │                                  │
                 │   Kconfig*, board.cmake      │                                  │
                 │ config/adv360_left.keymap ───┤ (DTC_OVERLAY_FILE)               │
                 │ snippet studio-rpc-usb-uart ─┤ (EXTRA_DTC_OVERLAY / CONF)       │
                 │ -DCONFIG_ZMK_STUDIO=y ───────┘ (CLI)                            │
                 └─────────────────────────────────────────────────────────────────┘
                                         │
                       west build -s zmk/app -b adv360_left ...
                                         │
       ┌──────────────────── CMake 構成フェーズ ─────────────────────┐
       │ modules.cmake → boards → snippets → dts → kconfig → soc     │
       │  出力: zephyr.dts, devicetree_generated.h, .config,          │
       │        autoconf.h, build.ninja                               │
       └──────────────────────────────────────────────────────────────┘
                                         │
       ┌──────────────────── Ninja ビルドフェーズ ───────────────────┐
       │ arm-zephyr-eabi-gcc で .c → .o → .a                          │
       │ ld でリンク → zmk.elf, zmk.map                                │
       │ objcopy → zmk.hex, zmk.bin → uf2conv → zmk.uf2               │
       └──────────────────────────────────────────────────────────────┘
                                         │
                cp → firmware/<TIMESTAMP>-<COMMIT>-left-clique.uf2
```

---

## 9. ハンズオン

### 9.1 マニフェストを解決する

Docker イメージ内（[Step 09](step09_build_env_docker_ci.md) の `zmk` イメージ）で:

```bash
docker run --rm -it zmk bash
west list                    # 取得済みプロジェクトとパス・revision
west manifest --resolve | head -60   # インポートを展開した最終マニフェスト
```

`west list` に `hal_nxp` などが **出てこない** こと、`nanopb` と `zmk-studio-messages` が出てくることを確認してください。

### 9.2 ビルドログを読む

```bash
docker run --rm -it -v "$PWD/config:/app/config:ro" zmk bash
west build -s zmk/app -p -d build/left -b adv360_left -S studio-rpc-usb-uart -- \
  -DZMK_CONFIG=/app/config -DCONFIG_ZMK_STUDIO=y 2>&1 | tee build-left.log
grep -E "board root|Using keymap|ZMK Config|Board:|Found devicetree overlay|Merged configuration" build-left.log
```

次のような行が出るはずです。

```text
-- Adding ZMK config directory as board root: /app/config
-- Using keymap file: /app/config/adv360_left.keymap
-- Board: adv360_left
-- Found devicetree overlay: /app/config/adv360_left.keymap
```

### 9.3 構成とビルドを分けて実行する

```bash
west build -d build/left -t menuconfig   # 構成の確認（Step 07）
west build -d build/left -t rom_report   # Flash 使用量をツリー表示
west build -d build/left -t ram_report   # RAM 使用量をツリー表示
ninja -C build/left                      # 変更が無ければ "no work to do"
```

### 9.4 インクリメンタルビルドを体験する

コンテナ内で `config` は読み取り専用マウントなので、コンテナ内に作業用コピーを作って試します。

```bash
cp -r /app/config /app/myconfig
west build -s zmk/app -p -d build/test -b adv360_left -- -DZMK_CONFIG=/app/myconfig
sed -i 's/&kp Q/\&kp W/' /app/myconfig/adv360.keymap
time west build -d build/test        # 2 回目は差分だけ再ビルドされる
```

### 9.5 （発展）ZMK 本体のボードと比較する

```bash
west build -s zmk/app -p -d build/pro -b adv360pro_left -- -DZMK_CONFIG=/app/config
```

`Using keymap file:` に何が表示されるか確認してください。`config/` には `adv360pro_left.keymap` / `adv360pro.keymap` が無いため、ZMK 本体のボードディレクトリにある `zmk/app/boards/arm/adv360pro/adv360pro.keymap`（英語配列の標準キーマップ）が使われます。このリポジトリの日本語キーマップを使うには、`-DKEYMAP_FILE=/app/config/adv360.keymap` を指定するか、`config/adv360pro.keymap` を用意する必要があります。

---

## 10. 理解度チェック

**Q1.** `config/west.yml` には Zephyr が書かれていないのに、`west update` で `zephyr/` が取得されるのはなぜですか？

<details><summary>解答</summary>

`zmk` プロジェクトに `import: app/west.yml` が指定されているためです。west は `refil/zmk` の `app/west.yml` を読み込み、そこに定義された `zephyr`（`zmkfirmware/zephyr` の `v3.5.0+zmk-fixes`）、`nanopb`、`zmk-studio-messages` も取得します。さらに Zephyr 自身のマニフェストもインポートされ、`name-blocklist` に無いモジュール（`hal_nordic` など）が取得されます。

</details>

**Q2.** `-b adv360_left` を指定したとき、Zephyr はどうやって `config/boards/arm/adv360/` を見つけますか？

<details><summary>解答</summary>

ZMK の `keymap-module/modules/modules.cmake` が、`ZMK_CONFIG`（`/app/config`）に `boards` ディレクトリがあることを確認し、`BOARD_ROOT` に `/app/config` を追加します。Zephyr のボード探索は各 `BOARD_ROOT` の `boards/*/<board>` を探すため、`config/boards/arm/adv360/adv360_left_defconfig` があるディレクトリがボードディレクトリになります。

</details>

**Q3.** 左手ビルドで使われるキーマップファイルはどれで、どの順序で探索されますか？

<details><summary>解答</summary>

`config/adv360_left.keymap` です。探索順は `config/adv360_left.keymap` → `config/adv360.keymap` → `config/boards/arm/adv360/adv360_left.keymap` → `config/boards/arm/adv360/adv360.keymap` で、最初に見つかったものが `KEYMAP_FILE` になり、`DTC_OVERLAY_FILE` として DT に重ねられます。`adv360_left.keymap` の中身は `#include "adv360.keymap"` だけなので、実質的な内容は `adv360.keymap` です。

</details>

**Q4.** スニペット `studio-rpc-usb-uart` が追加する 3 つのものを挙げてください。また、それだけで ZMK Studio が有効になるか答えてください。

<details><summary>解答</summary>

(1) DT のプリプロセッサフラグ `-DZMK_BEHAVIORS_KEEP_ALL`（全ビヘイビアを残す）、(2) DT オーバーレイ（`zephyr_udc0` の下に CDC-ACM UART を追加し、`chosen` の `zmk,studio-rpc-uart` に設定）、(3) Kconfig 断片（USB、CDC-ACM、シリアルなど）です。スニペットは `ZMK_STUDIO` を有効にしないため、`-DCONFIG_ZMK_STUDIO=y` が別途必要です。

</details>

**Q5.** 生成物が `zephyr.uf2` ではなく `zmk.uf2` という名前になるのはなぜですか？また、FLASH の Region Size が 1MB ではなく 792KB と表示されるのはなぜですか？

<details><summary>解答</summary>

ZMK の `app/Kconfig` が `KERNEL_BIN_NAME` の既定値を `"zmk"` にしているためです。Region Size は、`CONFIG_USE_DT_CODE_PARTITION=y` により DT の `code_partition`（0x26000 から 0xC6000 バイト = 792KB）にリンク範囲が制限されているためです。

</details>

---

## 11. 参考資料

- west ドキュメント: <https://docs.zephyrproject.org/3.5.0/develop/west/index.html>
- west マニフェスト: <https://docs.zephyrproject.org/3.5.0/develop/west/manifest.html>
- west build: <https://docs.zephyrproject.org/3.5.0/develop/west/build-flash-debug.html>
- Zephyr ビルドシステム（CMake）: <https://docs.zephyrproject.org/3.5.0/build/cmake/index.html>
- Zephyr スニペット: <https://docs.zephyrproject.org/3.5.0/build/snippets/index.html>
- Zephyr モジュール: <https://docs.zephyrproject.org/3.5.0/develop/modules.html>
- ZMK ローカルビルド: <https://zmk.dev/docs/development/local-toolchain/build-flash>
- ZMK `app/CMakeLists.txt`: <https://github.com/refil/zmk/blob/adv360-z3.5-2/app/CMakeLists.txt>
- ZMK `modules.cmake`: <https://github.com/refil/zmk/blob/adv360-z3.5-2/app/keymap-module/modules/modules.cmake>
- ZMK スニペット: <https://github.com/refil/zmk/tree/adv360-z3.5-2/app/snippets/studio-rpc-usb-uart>
- Zephyr `zephyr_default.cmake`: <https://github.com/zmkfirmware/zephyr/blob/v3.5.0%2Bzmk-fixes/cmake/modules/zephyr_default.cmake>
- このリポジトリ: [config/west.yml](../../config/west.yml)、[bin/build.sh](../../bin/build.sh)

---

## 次のステップ

west とビルドシステムの内部が分かりました。次は、このビルドを誰でも同じ環境で再現するための **Docker、Makefile、GitHub Actions** を読み解きます。

👉 [Step 09: ビルド環境 ― Docker・Makefile・GitHub Actions](step09_build_env_docker_ci.md)
