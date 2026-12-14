# Step 20: デバッグ手法 — ログ、SWD、GDB、テスト、計測

> 前提: [Step08](./step08_west_build_system.md) / [Step09](./step09_build_env_docker_ci.md) / [Step19](./step19_bootloader_flashing.md)  
> 所要時間目安: 5〜6 時間（実機・機材による）  
> 難易度: ★★★★☆

ファームウェア開発では、デバッグに使う時間が実装の時間より長くなるのが普通です。

このステップで扱うデバッグ手段は、次の 4 段階に分けられます。

| 段階 | 手段 | 必要なもの |
|---|---|---|
| ① 追加機材なし | ログ、ビルド成果物の解析、ネイティブテスト | PC のみ |
| ② ケーブル 1 本 | USB ログ | USB ケーブル |
| ③ 専用ハード | SWD デバッガ | デバッガ（＋筐体を開ける作業） |
| ④ 計測器 | ロジックアナライザ、BLE スニファ、電流計 | 計測器 |

まず ① と ② を使いこなせるようになることを目標にしてください。

---

## 学習目標

1. `zmk-usb-logging` スニペットで USB CDC ACM ログを有効にし、`LOG_DBG` の出力を読める。
2. Zephyr のログ API（`LOG_MODULE_REGISTER` / `DECLARE`、ログレベル）と、ZMK の Kconfig（`ZMK_USB_LOGGING` / `ZMK_RTT_LOGGING`）を説明できる。
3. `.config`、`zephyr.map`、`zephyr.dts`、`rom_report` / `ram_report` を使って、ビルド結果を検証できる。
4. SWD の配線と、各種デバッガ（J-Link、nRF52840-DK、CMSIS-DAP、Black Magic Probe）と west ランナーの対応を説明できる。
5. GDB でブレークポイントを置き、HardFault のレジスタ（CFSR など）を解析する手順を説明できる。
6. **ブートローダーを消さずに** SWD で作業する方法と、バックアップの手順を理解する。
7. `app/run-test.sh` / `west test` で、ZMK のネイティブテストを実行できる。

---

## 1. デバッグ手段の全体マップ

```mermaid
flowchart TB
    subgraph PCのみ
      A1[.config / zephyr.dts 確認]
      A2[zephyr.map / rom_report / ram_report]
      A3[native_posix テスト<br/>run-test.sh / west test]
    end
    subgraph USBケーブル
      B1[zmk-usb-logging スニペット<br/>CDC ACM ログ]
      B2[ZMK Studio 接続<br/>studio-rpc-usb-uart]
    end
    subgraph SWDデバッガ
      C1[RTT ログ]
      C2[GDB: break/step/watch]
      C3[HardFault 解析]
      C4[フラッシュ読み出し・バックアップ]
    end
    subgraph 計測器
      D1[ロジアナ: WS2812, マトリクス]
      D2[BLE スニファ]
      D3[電流計 PPK2 等]
    end
    PCのみ --> USBケーブル --> SWDデバッガ --> 計測器
```

---

## 2. USB ロギング

### 2.1 スニペット `zmk-usb-logging`

ZMK フォークには、次のスニペットが用意されています（`app/snippets/zmk-usb-logging/`）。

```yaml
# snippet.yml
name: zmk-usb-logging
append:
  EXTRA_CONF_FILE: zmk-usb-logging.conf
  EXTRA_DTC_OVERLAY_FILE: zmk-usb-logging.overlay
```

```dts
/* zmk-usb-logging.overlay */
/ {
    chosen {
        zephyr,console = &snippet_zmk_usb_logging_uart;
        zephyr,shell-uart = &snippet_zmk_usb_logging_uart;
    };
};

&zephyr_udc0 {
    snippet_zmk_usb_logging_uart: snippet_zmk_usb_logging_uart {
        compatible = "zephyr,cdc-acm-uart";
    };
};
```

```ini
# zmk-usb-logging.conf
CONFIG_ZMK_USB_LOGGING=y
```

このスニペットは、次の 2 つを行います。

- USB デバイスコントローラ（`zephyr_udc0`）の下に**仮想シリアルポート（CDC ACM）**を生やす
- そのポートをコンソールとして chosen に設定する

### 2.2 `CONFIG_ZMK_USB_LOGGING` の中身

ファイル: [`app/Kconfig`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/Kconfig)

```kconfig
config ZMK_USB_LOGGING
    bool "Enable USB CDC ACM logging to help debug"
    select LOG
    select USB
    select USB_DEVICE_STACK
    select USB_CDC_ACM
    select SERIAL
    select CONSOLE
    select UART_INTERRUPT_DRIVEN
    select UART_LINE_CTRL
    select UART_CONSOLE
    select USB_UART_CONSOLE

if ZMK_USB_LOGGING

choice USB_CDC_ACM_LOG_LEVEL_CHOICE
    default USB_CDC_ACM_LOG_LEVEL_OFF
endchoice

choice USB_DRIVER_LOG_LEVEL_CHOICE
    default USB_DRIVER_LOG_LEVEL_OFF
endchoice

# We do this to avoid log loop where logging to USB generates more log messages.

config USB_CDC_ACM_RINGBUF_SIZE
    default 1024

config LOG_PROCESS_THREAD_STARTUP_DELAY_MS
    default 1000

endif # ZMK_USB_LOGGING
```

設定のポイント:

- **USB ドライバ自身のログを OFF にする理由**: USB 経由でログを出すと USB ドライバがログを出し、そのログをまた USB で出し……という**ログの無限ループ**が起きます。これを避けるためです。
- **起動後 1 秒待つ理由**: `LOG_PROCESS_THREAD_STARTUP_DELAY_MS 1000` は、ホストが CDC ポートを開く前に出たログが失われるのを減らすための設定です。それでも起動直後のログは取りこぼしやすいです。初期化処理を調べたいときは、RTT（§3）を使うか、`k_msleep` を入れて遅らせる工夫をします。
- **既定のログレベル**: ZMK の `ZMK_LOG_LEVEL` は、`ZMK_LOGGING_MINIMAL` でなければ既定値 4（DBG）です。そのため ZMK のすべての `LOG_DBG` が出力されます。

### 2.3 ビルドと接続

ローカル（Docker）の [`bin/build.sh`](../../bin/build.sh) は `-S studio-rpc-usb-uart` を固定で指定しています。USB ログを試すには、build.sh のコピーを作って `-S` を追加するか、コンテナ内で手動ビルドします。

```bash
# 左 (central) に USB ログを追加した例
west build -s zmk/app -p -d build/left -b adv360_left \
  -S studio-rpc-usb-uart -S zmk-usb-logging \
  -- -DZMK_CONFIG="${PWD}/config" -DCONFIG_ZMK_STUDIO=y
```

> 注: Studio 用とログ用で、CDC ACM ポートが 2 つ作られる構成になります。ZMK の Studio は `zmk,studio-rpc-uart`、ログは `zephyr,console` という別々の chosen を使うので、理論上は共存できます。ただし、このフォークでの両スニペット併用の動作は**要確認**です。うまくいかないときは、Studio のスニペットを外した Legacy 構成（`.github/workflows/build.yml` の "Build (Legacy)" ジョブと同じ）で試してください。

ホスト側では、次のように接続します。

| OS | ポート例 | コマンド例 |
|----|---------|-----------|
| Linux | `/dev/ttyACM0` | `tio /dev/ttyACM0` / `screen /dev/ttyACM0 115200` |
| macOS | `/dev/tty.usbmodem*` | `screen /dev/tty.usbmodemXXXX 115200` |
| Windows | `COM5` など | PuTTY / Tera Term / `python -m serial.tools.miniterm COM5` |

CDC ACM は仮想シリアルなので、ボーレートの値は無視されます。

> Windows + WSL2 の場合: USB デバイスを WSL に渡すには `usbipd-win` が必要です。ログを見るだけなら、Windows 側のターミナルソフトで COM ポートを開くほうが簡単です。

### 2.4 ログ出力の読み方

ログはおおよそ次のように出力されます。

```
[00:00:12.345,678] <dbg> zmk: kscan_matrix_read: Sending event at 2,3 state on
[00:00:12.345,901] <dbg> zmk: zmk_keymap_apply_position_state: layer_id: 0 position: 37, binding name: key_press
[00:00:12.346,010] <dbg> zmk: on_keymap_binding_pressed: position 37 keycode 0x70004
```

（関数名とメッセージは例です。実際の文言はソースで確認してください。）

各フィールドの意味は次のとおりです。

| フィールド | 意味 |
|---|---|
| `[時:分:秒.ミリ,マイクロ]` | 起動からの時間 |
| `<dbg>` | ログレベル |
| `zmk:` | ログモジュール名 |
| `関数名:` | `CONFIG_LOG_FUNC_NAME_PREFIX_DBG` で自動的に付く |

### 2.5 Zephyr ログ API

ZMK の [`main.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/main.c) でモジュールを登録し、他のファイルはそれを宣言して共有します。

```c
/* app/src/main.c */
LOG_MODULE_REGISTER(zmk, CONFIG_ZMK_LOG_LEVEL);

/* その他のファイル (例: rgb_underglow.c) */
LOG_MODULE_DECLARE(zmk, CONFIG_ZMK_LOG_LEVEL);
```

| マクロ | レベル | 値 |
|--------|--------|----|
| `LOG_ERR` | エラー | 1 |
| `LOG_WRN` | 警告 | 2 |
| `LOG_INF` | 情報 | 3 |
| `LOG_DBG` | デバッグ | 4 |
| `LOG_HEXDUMP_DBG(buf, len, "label")` | バイト列のダンプ | 4 |

- ログレベルは**コンパイル時**に決まります。設定したレベルより詳細なログは、コードごと消えます。
- Zephyr のサブシステムにも、それぞれ独自のレベル設定があります（例: `CONFIG_BT_LOG_LEVEL_DBG`、`CONFIG_SETTINGS_LOG_LEVEL_DBG`）。
- ZMK Studio には `CONFIG_ZMK_STUDIO_LOG_LEVEL_DBG` があります（`app/src/studio/Kconfig` が `Kconfig.template.log_config` を source しているため）。

> 注意: ログを有効にすると、フラッシュ・RAM・消費電流が増え、タイミングも変わります。**ログを入れると再現しなくなるバグ**（ハイゼンバグ）もあります。リリース用のファームウェアには含めないでください。

---

## 3. RTT ロギング

SEGGER RTT（Real Time Transfer）は、**SWD 経由でターゲットの RAM 上のリングバッファを読み出す**方式です。

| 項目 | USB ログ | RTT ログ |
|---|---|---|
| UART / USB | 不要 | 不要 |
| CPU 負荷 | — | 極小 |
| 起動直後のログ | 取りこぼしやすい | 取れる |
| デバッガ | 不要 | 必要 |

```kconfig
config ZMK_RTT_LOGGING
    bool "Enable RTT logging to help debug"
    select LOG
    select DEBUG
    select ASSERT
    select USE_SEGGER_RTT
    select CONSOLE
    select RTT_CONSOLE
    ...
```

- `DEBUG`（最適化を弱める）と `ASSERT` も同時に有効になる点に注意してください。
- RTT の up バッファ（ターゲット→ホスト）は 8192 バイトに設定されています。
- USB ログ・RTT ログ共通で、`LOG_BUFFER_SIZE` は 8192、`LOG_PROCESS_THREAD_SLEEP_MS` は 100 です。

ホスト側では、次のどれかで読みます。

- J-Link: `JLinkRTTViewer` や `JLinkRTTClient`
- pyOCD: `pyocd rtt`
- OpenOCD: `rtt setup` / `rtt server start`

---

## 4. ビルド成果物を読む（PC のみ）

| ファイル（`build/left/zephyr/`） | 何が分かるか |
|---|---|
| `.config` | 最終的に確定した Kconfig。CI でも `grep -vE '(^#|^$)'` で出力している |
| `zephyr.dts` | すべての overlay をマージした最終 DT |
| `include/generated/devicetree_generated.h` | DT マクロの展開結果 |
| `zephyr.map` | リンカマップ。シンボルごとのアドレスとサイズ |
| `zmk.elf`（= `zephyr.elf` 相当） | デバッグシンボル付きの実行形式（GDB で使う） |
| `zmk.hex` / `zmk.bin` / `zmk.uf2` | 書き込み用の各形式 |

```bash
# 例: 本当に効いている設定を確認
grep -E "ZMK_RGB_UNDERGLOW|ZMK_BACKLIGHT|BT_CTLR_TX_PWR|ZMK_STUDIO" build/left/zephyr/.config

# サイズのツリー表示 (Zephyr footprint ツール)
west build -d build/left -t rom_report
west build -d build/left -t ram_report

# 大きいシンボルの上位
arm-zephyr-eabi-nm --size-sort -S build/left/zephyr/zmk.elf | tail -20
```

> ⚠ Clique 版の左ファームウェアは Studio（nanopb、RPC スレッドのスタック 4096 など）を含むので、RAM / ROM の使用量が多くなります。README_JA に載っている例でも、left 541,696 B / right 362,496 B と、`.uf2` のサイズに大きな差があります（UF2 は 256 B のデータごとに 512 B のブロックになるので、実際のバイナリ量はおよそ半分です）。

---

## 5. SWD デバッガ

### 5.1 SWD の信号

| 信号 | 役割 |
|------|------|
| SWDIO | 双方向データ |
| SWDCLK | クロック |
| RESET（nRESET） | リセット（nRF52 では P0.18 を RESET として設定可能） |
| VTref | ターゲットの電圧の参照（デバッガ側の I/O レベルを合わせる） |
| GND | 共通グラウンド |

> ⚠ **要実機確認 / 未公開**: Adv360 Pro の基板に SWD テストパッドやコネクタがあるかどうか、その位置とピン配置は**公開されていません**。筐体を開ける作業は保証の対象外になる可能性があり、リチウム電池の短絡事故の危険もあります。自己責任で行い、作業前に必ず電池を外してください。

### 5.2 デバッガと west ランナー

| デバッガ | west ランナー | 備考 |
|---------|--------------|------|
| SEGGER J-Link（EDU / EDU Mini 含む） | `jlink`、`nrfjprog` | `--device nRF52840_xxAA` が必要 |
| nRF52840-DK / nRF52-DK の搭載デバッガ（J-Link OB） | `jlink`、`nrfjprog` | "Debug out" コネクタで外部ターゲットを書き込める |
| CMSIS-DAP（DAPLink、Pico debugprobe 等） | `pyocd`、`openocd` | `pyocd` は `--target nrf52840` |
| Black Magic Probe | `blackmagicprobe` | GDB サーバー内蔵。`--gdb-serial` で指定 |
| ST-Link（改造品含む） | `openocd` | nRF との組み合わせは非推奨（参考） |

このボードの [`board.cmake`](../../config/boards/arm/adv360/board.cmake) は uf2 と nrfjprog の 2 つだけを設定しています（[Step19](./step19_bootloader_flashing.md) §4.3）。

```cmake
board_runner_args(nrfjprog "--nrf-family=NRF52" "--softreset")
include(${ZEPHYR_BASE}/boards/common/uf2.board.cmake)
include(${ZEPHYR_BASE}/boards/common/nrfjprog.board.cmake)
```

`west flash -r nrfjprog` 以外のランナー（`jlink` / `pyocd` / `openocd`）は、`board.cmake` に設定がないので、コマンドラインで必要な引数を渡す必要があります。実験のためにローカルで `board.cmake` へ次の行を追記する方法もあります（**コミットしない**）。

```cmake
board_runner_args(jlink "--device=nRF52840_xxAA" "--speed=4000")
include(${ZEPHYR_BASE}/boards/common/jlink.board.cmake)
```

### 5.3 nrfjprog ランナーの消去モード（最重要）

Zephyr の `scripts/west_commands/runners/nrfjprog.py` / `nrf_common.py` を読むと、消去オプションによって nrfjprog に渡される引数が次のように変わります。

| west のオプション | nrfjprog の引数 | 消える範囲 | ブートローダー |
|---|---|---|---|
| （なし） | `--program … --sectorerase` | 書き込むセクタだけ | **残る** |
| `--erase` | `--chiperase` | フラッシュ全体と UICR | **消える** |
| `--recover` | `--recover` | 全消去と保護解除 | **消える** |

ブートローダーを保持したいなら、**`--erase` と `--recover` は絶対に使わない**ことです。

また、`--softreset` は書き込み後にソフトリセットするための指定です。nRF52 の RESET ピンを使わずに済みます。

> 推定: SWD で `zmk.hex` を 0x26000 以降に書いたあとも、Adafruit ブートローダーは自分の設定ページにある「アプリ有効フラグ」を見てアプリを起動するかどうか判断します。以前に UF2 で正常に書き込んでいれば、このフラグはそのまま残っているはずです。起動しない場合は、一度 UF2 で書き込み直してください。

### 5.4 フラッシュのバックアップ（作業前に必ず）

```bash
# 現在の全フラッシュ(1MB)とUICRをHEXで保存 (nrfjprog / nRF Command Line Tools)
nrfjprog -f NRF52 --readcode adv360_left_full_backup.hex
nrfjprog -f NRF52 --readuicr adv360_left_uicr_backup.hex

# J-Link Commander の場合
# J-Link> connect (device nRF52840_xxAA, SWD)
# J-Link> savebin adv360_left_full.bin 0x0 0x100000
```

- `APPROTECT`（読み出し保護）が有効だと、読み出しはできません。この場合は `--recover` で全消去するしかなくなり、**ブートローダーを失います**。
- Adv360 Pro の量産品で APPROTECT が有効かどうかは**未公開・要実機確認**です。読み出しに失敗したら、その時点で作業を中止する判断も必要です。
- nRF Command Line Tools（nrfjprog）は Nordic によって非推奨化が進んでいます。後継は `nrfutil device` です。ZMK が使う Zephyr 3.5 には `nrfutil` ランナーもあります。

---

## 6. GDB でデバッグする

### 6.1 起動

```bash
# 方法A: west (ランナー設定済みの場合)
west debug -d build/left -r jlink

# 方法B: GDB サーバーを別に起動して手動接続
JLinkGDBServer -device nRF52840_xxAA -if SWD -speed 4000 -port 2331 &
arm-zephyr-eabi-gdb build/left/zephyr/zmk.elf
(gdb) target remote :2331
(gdb) monitor reset halt
```

GDB には、Zephyr SDK の `arm-zephyr-eabi-gdb` を使います（`zmk-build-arm` イメージに同梱）。Arm GNU Toolchain の `arm-none-eabi-gdb` も使えます。

`west attach` を使うと、リセットせずに実行中のターゲットへ接続できます。`west debugserver` はサーバーだけを起動します。

### 6.2 よく使うコマンド

```gdb
(gdb) break zmk_rgb_underglow_effect_kinesis      # 関数にブレーク
(gdb) break rgb_underglow.c:330                   # 行にブレーク
(gdb) continue
(gdb) print led_data                              # 構造体の表示
(gdb) print/x pixels                              # 16進で配列表示
(gdb) watch led_data.layer                        # 値が変わったら停止
(gdb) bt                                          # バックトレース
(gdb) info threads                                # Zephyr スレッド (要 RTOS awareness)
(gdb) x/8xw 0xE000ED28                            # SCB レジスタを直接読む
```

> 注意: **BLE 接続中にブレークポイントで CPU を止めると、BLE のリンクが切れます**。BLE コントローラの処理が時間通りに動けなくなるためです。split の左右接続もホストとの接続も切れるので、「停止したら再接続から観察し直す」前提で使います。

### 6.3 HardFault の解析

Zephyr は、フォルトが起きると例外フレームと SCB レジスタをログに出します（`CONFIG_LOG` 有効時）。

```
E: ***** BUS FAULT *****
E:   Precise data bus error
E:   BFAR Address: 0x0
E: r0/a1:  0x00000000  r1/a2:  0x...  ...
E: Faulting instruction address (r15/pc): 0x0003a1b4
E: >>> ZEPHYR FATAL ERROR 0: CPU exception on CPU 0
```

（出力は例です）

| レジスタ | アドレス | 意味 |
|---------|---------|------|
| CFSR | 0xE000ED28 | 構成可能フォルトステータス（MMFSR / BFSR / UFSR を含む） |
| HFSR | 0xE000ED2C | HardFault ステータス（FORCED ビット = 上位のフォルトがエスカレートした） |
| MMFAR | 0xE000ED34 | MemManage フォルトのアドレス |
| BFAR | 0xE000ED38 | BusFault のアドレス |

PC の値からソースの行を引くには、次のコマンドを使います。

```bash
arm-zephyr-eabi-addr2line -e build/left/zephyr/zmk.elf -f -C 0x0003a1b4
```

ZMK でよくある原因は次のとおりです。

- **スタックオーバーフロー**: 調べるには `CONFIG_THREAD_ANALYZER`、`CONFIG_MPU_STACK_GUARD` を使います。ZMK はワークキューに処理を多く載せるので、独自ビヘイビアで大きなローカル変数を使うと危険です。
- **NULL デバイス**: `device_is_ready()` を確認しないまま使っているケースです。
- **配列範囲外**: フォークのコミット "fix overflow in key position"（8611488）、"fix overflow"（#3205）がこの種類の修正例です。

---

## 7. ネイティブテスト（PC のみ）

ZMK には、`native_posix_64` ボード（PC 上で動く Zephyr）でキーマップの動作を検証するテスト群があります。

```
app/tests/
├── backlight/        ← フォークは BRT_SCALE=100 を指定して上流スナップショットを維持
├── caps-word/
├── combo/
├── hold-tap/
├── macros/
├── ...
```

各テストディレクトリには、次のファイルがあります。

| ファイル | 役割 |
|---------|------|
| `native_posix_64.keymap` | テスト用キーマップ。`kscan-mock` でキー押下の列を定義する |
| `events.patterns` | ログから比較対象の行だけを抜き出す `sed` パターン |
| `keycode_events.snapshot` | 期待される出力 |
| `*.conf` | 追加の Kconfig |

### 7.1 実行

```bash
cd zmk/app
./run-test.sh tests/hold-tap/tap-preferred/1-dn-up   # 単体
./run-test.sh all                                     # 全部 (時間がかかる)
west test tests/hold-tap                              # west 拡張コマンド版
```

`run-test.sh` は、おおよそ次の処理をしています（要約）。

```bash
build_cmd="west build ${ZMK_SRC_DIR:+-s $ZMK_SRC_DIR} -d ${ZMK_BUILD_DIR}/tests/$testcase \
    -b native_posix_64 -p -- -DCONFIG_ASSERT=y -DZMK_CONFIG="$(realpath $path)" \
    ${ZMK_EXTRA_MODULES:+-DZMK_EXTRA_MODULES="$(realpath ${ZMK_EXTRA_MODULES})"}"
...
${ZMK_BUILD_DIR}/tests/$testcase/zephyr/zmk.exe |
    sed -e "s/.*> //" |
    tee ${ZMK_BUILD_DIR}/tests/$testcase/keycode_events_full.log |
    sed -n -f $path/events.patterns >${ZMK_BUILD_DIR}/tests/$testcase/keycode_events.log

diff -auZ $path/keycode_events.snapshot ${ZMK_BUILD_DIR}/tests/$testcase/keycode_events.log
```

テストディレクトリに `pending` ファイルがある場合、差分が出ても PENDING 扱いになり、失敗にはなりません。

| 環境変数 | 効果 |
|---------|------|
| `ZMK_TESTS_AUTO_ACCEPT=1` | 差分が出たらスナップショットを更新する |
| `ZMK_TESTS_VERBOSE=1` | 詳細を表示する |
| `J=8` | 並列数（既定 4） |
| `ZMK_EXTRA_MODULES` | 外部モジュールを含めてテストする（[Step22](./step22_capstone_customization.md)） |

BLE 関連は `run-ble-test.sh`（`nrf52_bsim` = BabbleSim によるシミュレーション）で別に実行します。

> 注意: テストは**ホスト PC の Linux 環境**（Docker の `zmk-build-arm` イメージ、または開発コンテナ）で実行します。Windows では WSL2 の中で実行してください。

---

## 8. 計測器を使ったデバッグ

### 8.1 ロジックアナライザ

| 対象 | 観測点 | 確認内容 |
|------|--------|----------|
| WS2812 | P0.20（MOSI） | 250 ns / 750 ns の High パルス、50 ms 周期（[Step18](./step18_lighting_kinesis.md)） |
| バックライト | P0.17 | 100 kHz、duty 5%（起動時） |
| キーマトリクス | 行 / 列の GPIO | スキャン周期、デバウンス 15 ms（フォーク既定） |

安価な 24 MHz の 8ch ロジアナ（fx2 系）と PulseView（sigrok）でも、WS2812 のデコーダが使えます。ただし 250 ns のパルスを正確に測るには、サンプリングレートがぎりぎりです。

### 8.2 BLE スニファ

- **nRF Sniffer for Bluetooth LE**（nRF52840 Dongle など）+ Wireshark で、アドバタイズや接続確立を観察できます。
- ペアリング後の通信は暗号化されています。中身を見るには LTK が必要です。split の左右間の通信内容を見るのは困難です。
- アドバタイズ名（`CONFIG_ZMK_KEYBOARD_NAME` = "Adv360 Pro"）と、接続パラメータの交渉を見るだけでも、接続トラブルの切り分けに有効です。

### 8.3 電流計測

Nordic の **Power Profiler Kit II（PPK2）** をバッテリーの位置に入れ、電源として（ソースモード）使うのが定番です。詳しくは [Step22](./step22_capstone_customization.md) 演習 6 と [Step17](./step17_power_management.md) を参照してください。

---

## 9. コードリーディング

| 場所 | 読むポイント |
|------|-------------|
| [`app/snippets/zmk-usb-logging/`](https://github.com/refil/zmk/tree/adv360-z3.5-2/app/snippets/zmk-usb-logging) | overlay と conf |
| [`app/Kconfig`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/Kconfig) | `ZMK_USB_LOGGING`、`ZMK_RTT_LOGGING`、`ZMK_LOG_LEVEL` |
| [`app/src/main.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/main.c) | `LOG_MODULE_REGISTER` |
| [`app/run-test.sh`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/run-test.sh) | テストの流れ |
| [`app/scripts/west_commands/test.py`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/scripts/west_commands/test.py) | `west test` |
| [`runners/nrfjprog.py`](https://github.com/zmkfirmware/zephyr/blob/v3.5.0%2Bzmk-fixes/scripts/west_commands/runners/nrfjprog.py) | 消去モードとコマンドの組み立て |
| [`runners/nrf_common.py`](https://github.com/zmkfirmware/zephyr/blob/v3.5.0%2Bzmk-fixes/scripts/west_commands/runners/nrf_common.py) | `--erase` / `--recover` / `--softreset` |
| [`runners/jlink.py`](https://github.com/zmkfirmware/zephyr/blob/v3.5.0%2Bzmk-fixes/scripts/west_commands/runners/jlink.py) | `--device`、debugserver |
| [`runners/pyocd.py`](https://github.com/zmkfirmware/zephyr/blob/v3.5.0%2Bzmk-fixes/scripts/west_commands/runners/pyocd.py) | `--target` |
| [`runners/blackmagicprobe.py`](https://github.com/zmkfirmware/zephyr/blob/v3.5.0%2Bzmk-fixes/scripts/west_commands/runners/blackmagicprobe.py) | `--gdb-serial` |
| [`.github/workflows/build.yml`](../../.github/workflows/build.yml) | CI が `.config` を出力している箇所 |

---

## 図解

### SWD 接続（概念図）

```
  ┌──────────────┐          ┌──────────────────────────────┐
  │ PC           │  USB     │ デバッガ (J-Link / DK / DAP)  │
  │ GDB          ├─────────►│                              │
  │ west debug   │          │ SWDIO ───────────────┐       │
  │ RTT Viewer   │          │ SWDCLK ──────────────┼──┐    │
  └──────────────┘          │ nRESET ──────────────┼──┼─┐  │
                            │ VTref ◄──────────────┼──┼─┼─┐│
                            │ GND ─────────────────┼──┼─┼─┼┼─┐
                            └──────────────────────┼──┼─┼─┼┘ │
                                                   ▼  ▼ ▼ ▼  ▼
                                      Adv360 基板上の SWD パッド (位置: 未公開/要実機確認)
                                                   nRF52840
```

### 問題の切り分けフロー

```mermaid
flowchart TD
    S[症状] --> Q1{ビルドは通る?}
    Q1 -- No --> B1[エラー全文 / .config / zephyr.dts を確認]
    Q1 -- Yes --> Q2{書き込み後に起動する?<br/>LED/USB 認識}
    Q2 -- No --> B2[UF2 で既知の良いFWに戻す → 差分を二分探索]
    Q2 -- Yes --> Q3{キー入力が出る?}
    Q3 -- No --> B3[USB ログで kscan → keymap → hid を追跡]
    Q3 -- 片側だけ --> B4[split 接続: 右LEDの赤点滅 / settings-reset]
    Q3 -- Yes --> Q4{特定の挙動だけおかしい}
    Q4 --> B5[native_posix テストで再現 → 修正 → スナップショット]
```

---

## ハンズオン

### 演習 1: `.config` を比較する（PC のみ・必須）

GitHub Actions の Clique ジョブと Legacy ジョブのログから、"Adv360 Left Kconfig file" ステップの出力をコピーし、`diff` で比較します。`CONFIG_ZMK_STUDIO*`、`CONFIG_NANOPB`、`CONFIG_USB_CDC_ACM` の違いを確認してください。

### 演習 2: USB ログでキー押下を見る

1. §2.3 の手順で左をビルドし、書き込みます。
2. シリアルターミナルを開いて任意のキーを押し、kscan → keymap → behavior → HID の順にログが流れることを確認します（[Step11](./step11_zmk_input_pipeline.md)）。
3. Mod キーを押して離し、`layer_changed` 系のログを確認します。同時に、LED の色が 50 ms 以内に変わることを目視で確認します。

### 演習 3: ネイティブテストを走らせる

```bash
cd zmk/app
./run-test.sh tests/backlight/basic
```

`tests/backlight/basic/native_posix_64.conf` に `CONFIG_ZMK_BACKLIGHT_BRT_SCALE=100` があることを確認してください（同じファイルの `CONFIG_ZMK_BACKLIGHT_BRT_START=40` にも注目）。この行を消すとスナップショットとの差分が出るはずです。その理由を説明してください（ヒント: [Step18](./step18_lighting_kinesis.md) §3.3）。

### 演習 4: サイズレポート

```bash
west build -d build/left -t rom_report | head -50
```

`studio` 関連（`zmk_studio_*`、`pb_*`）のサイズの合計を求めます。Legacy ビルドと比べて、どれだけ増えているかを計算してください。

### 演習 5: （上級・要機材）SWD バックアップ

デバッガを持っている場合だけ行います。§5.4 の手順で `--readcode` によるバックアップを取り、0xF4000 以降に何かが書き込まれていること（ブートローダーが存在すること）を `hexdump` で確認します。

**消去系のコマンドは実行しないこと。**

---

## 理解度チェック

**Q1.** `ZMK_USB_LOGGING` を有効にすると、USB ドライバと CDC ACM ドライバのログレベルが OFF になるのはなぜですか。

<details><summary>解答</summary>

ログを USB CDC ACM で送ると、USB と CDC のドライバ自身がログを生成します。そのログをまた USB で送るので、**ログがログを生む無限ループ**が起きます。これを防ぐためです。

</details>

**Q2.** USB ログでは起動直後の初期化ログを取りこぼしやすいのはなぜですか。その対策を 2 つ挙げてください。

<details><summary>解答</summary>

**理由**: USB の列挙が完了してホストがポートを開くまでに時間がかかるので、それまでのログが失われます（ZMK は `LOG_PROCESS_THREAD_STARTUP_DELAY_MS=1000` で少し待つ設定にしていますが、それでも十分ではありません）。

**対策**:

1. SWD + RTT を使う
2. 調査したい処理の前に遅延を入れる

ほかに、ログバッファを大きくする、という方法もあります。

</details>

**Q3.** `west flash -r nrfjprog --erase` がこのキーボードで危険なのはなぜですか。

<details><summary>解答</summary>

`--erase` は nrfjprog の `--chiperase` になり、**フラッシュ全体と UICR を消去**します。

その結果、0xF4000 にある Adafruit UF2 ブートローダーと、UICR の `BOOTLOADERADDR` が消えます。以後、USB ドラッグ＆ドロップでの書き込みができなくなります。

オプションを付けなければ `--sectorerase` になり、書き込むセクタだけが消去されます。

</details>

**Q4.** BLE 接続中に GDB でブレークポイントを使うときの注意点は何ですか。

<details><summary>解答</summary>

CPU を止めると BLE コントローラのタイミング処理も止まります。そのため、ホストとの接続や左右の split 接続が切れます。

停止したあとは再接続が必要です。タイミングが関係する不具合は、ブレークポイントではなく、ログやトレース（GPIO トグル + ロジアナなど）で観察するほうが適しています。

</details>

**Q5.** ZMK のネイティブテストは、何を入力として何と何を比較していますか。

<details><summary>解答</summary>

**入力**: `native_posix_64.keymap` の `kscan-mock`（`events` に定義したキー押下と解放の列）

**比較**: `zmk.exe` の出力ログを `events.patterns`（sed）で抽出した結果と、`keycode_events.snapshot` を `diff` で比較します。

差分があれば失敗です。`ZMK_TESTS_AUTO_ACCEPT` を設定すると、スナップショットが更新されます。

</details>

---

## 参考資料

- ZMK: [Development Setup / Debugging](https://zmk.dev/docs/development/usb-logging)、[Tests](https://zmk.dev/docs/development/tests)
- Zephyr: [Logging](https://docs.zephyrproject.org/3.5.0/services/logging/index.html)、[Flash & debug host tools](https://docs.zephyrproject.org/3.5.0/develop/flash_debug/host-tools.html)、[Fatal errors](https://docs.zephyrproject.org/3.5.0/kernel/services/other/fatal.html)
- Arm: Cortex-M4 Devices Generic User Guide（SCB、CFSR、HFSR）
- Nordic: nRF Command Line Tools、nRF Util、Power Profiler Kit II、nRF Sniffer for Bluetooth LE
- SEGGER: J-Link / RTT ドキュメント

---

## 次のステップ

デバッグの道具がそろったので、次は ZMK Studio の内部を探ります。USB 経由の RPC、キーマップの書き換え、ロック・アンロックの仕組みを学びます。

👉 [Step21: ZMK Studio](./step21_zmk_studio.md)
