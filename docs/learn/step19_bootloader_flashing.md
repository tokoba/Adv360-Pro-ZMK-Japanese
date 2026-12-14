# Step 19: ブートローダーとファームウェア書き込み — UF2・メモリマップ・復旧

> 前提: [Step02](./step02_hardware_nrf52840.md) / [Step08](./step08_west_build_system.md) / [Step16](./step16_storage_nvs_settings.md)  
> 所要時間目安: 3〜4 時間  
> 難易度: ★★★☆☆

Adv360 Pro のファームウェア更新は、次の手順で行います。

1. Mod + マクロキーを押す
2. USB ドライブとして認識されたら `.uf2` ファイルをコピーする

このステップでは、この簡単な操作の裏で起きていることを、電源投入から ZMK の `main()` に到達するまで、そしてビルドから `.uf2` を生成するまで、すべてソースで確認します。

---

## 学習目標

1. nRF52840 のフラッシュ 1 MB のメモリマップ（MBR / 予約領域 / アプリ / storage / ブートローダー）を Devicetree から描ける。
2. アプリが 0x26000 から始まる理由を説明できる。
3. Adafruit nRF52 Bootloader（UF2）の起動条件と USB MSC の動作を説明できる。
4. UF2 ブロック形式（512 バイト、マジック番号、family ID 0xADA52840）を読み解ける。
5. Zephyr / ZMK のビルドが `zmk.uf2` を生成する CMake の流れを追える。
6. `&bootloader` キー → `sys_reboot(0x57)` → GPREGRET → ブートローダー、の流れを説明できる。
7. `settings-reset.uf2` の正体と、左右それぞれの書き込み手順、文鎮化からの復旧方法を理解する。

---

## 1. フラッシュメモリマップ

[`adv360.dtsi`](../../config/boards/arm/adv360/adv360.dtsi) のパーティション定義は次のとおりです。

```dts
&flash0 {
    /* (元ファイルのコメントは省略) */
    partitions {
        compatible = "fixed-partitions";
        #address-cells = <1>;
        #size-cells = <1>;

        sd_partition: partition@0 {
            reg = <0x00000000 0x00026000>;
        };
        code_partition: partition@26000 {
            reg = <0x00026000 0x000c6000>;
        };
        storage_partition: partition@ec000 {
            reg = <0x000ec000 0x00008000>;
        };
        boot_partition: partition@f4000 {
            reg = <0x000f4000 0x0000c000>;
        };
    };
};
```

```
 0x0010_0000 ┌────────────────────────────┐ 1 MB 終端
             │ boot_partition  48 KB      │ Adafruit nRF52 Bootloader (UF2)
 0x000F_4000 ├────────────────────────────┤
             │ storage_partition 32 KB    │ NVS: settings (BLE ボンド, keymap, backlight …)
 0x000E_C000 ├────────────────────────────┤
             │                            │
             │ code_partition  792 KB     │ ZMK アプリ (zephyr.bin / zmk.uf2 の書込先)
             │                            │
 0x0002_6000 ├────────────────────────────┤
             │ sd_partition    152 KB     │ MBR (先頭 4 KB) + SoftDevice 互換の予約領域
 0x0000_0000 └────────────────────────────┘
```

`chosen { zephyr,code-partition = &code_partition; }` が設定されているので、`CONFIG_USE_DT_CODE_PARTITION` を通じて `CONFIG_FLASH_LOAD_OFFSET = 0x26000` になります。リンカは、ベクタテーブルを 0x26000 に配置します（[Step06](./step06_zephyr_devicetree.md) / [Step07](./step07_zephyr_kconfig.md)）。

### 1.1 なぜ 0x26000 なのか

Adafruit nRF52 Bootloader は、もともと Nordic の **SoftDevice S140**（BLE スタックのバイナリ）と組み合わせて使う前提で作られています。

| 領域 | 内容（Adafruit の標準構成。**推定**） |
|------|------|
| 0x00000〜0x00FFF | **MBR**（Master Boot Record。リセット直後に最初に実行され、ブートローダーへ制御を渡す） |
| 0x01000〜0x25FFF | S140 v6.x の SoftDevice 本体が入る領域 |
| 0x26000〜 | アプリ |

**ZMK は SoftDevice を使いません。** Zephyr 自前の BLE コントローラ（`CONFIG_BT_CTLR`）を使います。それでもアプリを 0x26000 から配置するのは、**ブートローダーが想定するレイアウトとの互換性**を保つためです（推定）。

- ブートローダーは「アプリは 0x26000 から始まる」と決め打ちしてジャンプします。
- 書き込み時の UF2 アドレスもこの位置を前提にしています。

> 補足: ZMK には `nrf52840-nosd` スニペット（`app/snippets/nrf52840-nosd`）があります。これは SoftDevice 領域を前提としないボード向けで、Adv360 Pro では使いません。

> ⚠ 要実機確認: Adv360 Pro に実際に書き込まれているブートローダーのバージョンと、0x1000〜0x25FFF に SoftDevice の残骸が残っているかどうかは未公開です。§7 の `INFO_UF2.TXT` で確認できます。

### 1.2 storage と boot の境界

- `storage_partition` は 0xEC000〜0xF3FFF の 32 KB です。NVS（[Step16](./step16_storage_nvs_settings.md)）がここを使います。
- その直後の 0xF4000 からがブートローダーです。**アプリやデバッガでこの領域を消すと、USB での書き込みができなくなります**（§8）。
- Adafruit のブートローダーは、0xFF000 付近に自分の設定ページ、0xFE000 付近に MBR パラメータページを置く構成が一般的です（推定）。

---

## 2. 起動シーケンス

```mermaid
flowchart TD
    A[電源投入/リセット] --> B[MBR @0x0<br/>ベクタからリセットハンドラ]
    B --> C[Bootloader @0xF4000<br/>UICR.BOOTLOADERADDR で指定]
    C --> D{DFU に入る条件?}
    D -- GPREGRET==0x57 --> E[UF2 モード<br/>USB MSC ドライブ表示]
    D -- ダブルリセット検出 --> E
    D -- アプリ無効 --> E
    D -- それ以外 --> F[アプリへジャンプ @0x26000]
    F --> G[Zephyr 起動<br/>z_cstart → 各 SYS_INIT]
    G --> H[ZMK main / ワークキュー開始]
    E -- UF2 書込完了 --> A
```

1. **MBR**: Cortex-M4 はリセット時に 0x0 のベクタテーブルを読みます。MBR は UICR の `BOOTLOADERADDR` にブートローダーのアドレスが登録されていれば、そこへ制御を渡します（推定。Nordic MBR の標準動作）。
2. **ブートローダー**: DFU（書き込みモード）に入るかどうかを判断します。入らない場合はアプリのベクタ（0x26000）へジャンプします。
3. **Zephyr**: `z_cstart` からカーネルを初期化し、`SYS_INIT` の優先度順にドライバとアプリを初期化します（[Step05](./step05_zephyr_kernel.md)）。

---

## 3. Adafruit nRF52 Bootloader の動作

| 機能 | 内容 | 確度 |
|------|------|------|
| DFU に入る方法 1 | アプリが `GPREGRET = 0x57`（`DFU_MAGIC_UF2_RESET`）をセットしてリセット | ソース確認（ZMK 側） |
| DFU に入る方法 2 | リセットボタンを素早く 2 回押す（ダブルリセット検出） | Adafruit 仕様（推定、要実機確認） |
| USB MSC | FAT12 の仮想ドライブとして見える | Adafruit 仕様 |
| `INFO_UF2.TXT` | ブートローダーのバージョン、Model、Board-ID が書かれている | Adafruit 仕様 |
| `CURRENT.UF2` | 現在のフラッシュ内容を UF2 として読み出せる仮想ファイル | Adafruit 仕様（推定） |
| `INDEX.HTM` | 製品ページへのリンク | Adafruit 仕様（推定） |
| 書き込み | `.uf2` をコピーすると、各ブロックの `targetAddr` へ書き込み、完了後に自動リセット | UF2 仕様 |

README には、次の記載があります。

> There are also physical reset buttons on both keyboards which can be used to enter and exit the bootloader mode. Their location is described in section 2.7 on page 9 in the User Manual

物理リセットボタンでブートローダーに入れることが、公式に説明されています。

---

## 4. UF2 フォーマット

### 4.1 ブロック構造

UF2（USB Flashing Format）は Microsoft が MakeCode 用に設計した形式で、**512 バイト固定長ブロックの連続**です。512 バイトは USB MSC の 1 セクタと同じ大きさです。

```
オフセット  サイズ  内容
0x000      4      magicStart0 = 0x0A324655  ("UF2\n")
0x004      4      magicStart1 = 0x9E5D5157
0x008      4      flags       (0x00002000 = familyID present, 0x1 = not main flash)
0x00C      4      targetAddr  (書込先フラッシュアドレス)
0x010      4      payloadSize (通常 256)
0x014      4      blockNo     (0 始まり)
0x018      4      numBlocks   (総ブロック数)
0x01C      4      familyID    (nRF52840 = 0xADA52840)
0x020    476      data        (先頭 payloadSize バイトのみ有効、残りは 0)
0x1FC      4      magicEnd    = 0x0AB16F30
```

各ブロックが**自分の書き込み先アドレスを持っている**のが特徴です。OS がブロックをどの順で書き込んでも、正しく復元できます。

- FAT のクラスタ配置に依存しないので、ブートローダーは FAT を解釈する必要がありません。「512 バイトの書き込みが来たら、マジック番号を見てフラッシュへ書く」だけで済みます。
- family ID が違うブロック（他のマイコン用の UF2）は無視されます。そのため誤った書き込みをある程度防げます。

### 4.2 Zephyr での生成

Zephyr の `Kconfig.zephyr` には、次の定義があります。

```kconfig
config BUILD_OUTPUT_UF2
	bool "Build a uf2 file"
	...
config BUILD_OUTPUT_UF2_FAMILY_ID
	string "UF2 device family ID"
	default "0xada52840" if SOC_NRF52840_QIAA
	...
```

Zephyr のトップレベル `CMakeLists.txt` は、`CONFIG_BUILD_OUTPUT_UF2` のとき次の処理を行います（要約）。

```cmake
if(CONFIG_BUILD_OUTPUT_UF2)
  set(flash_addr "${CONFIG_FLASH_LOAD_OFFSET}")   # = 0x26000
  ...
  list(APPEND post_build_commands
    COMMAND ${PYTHON_EXECUTABLE} ${ZEPHYR_BASE}/scripts/build/uf2conv.py
            -c -f ${CONFIG_BUILD_OUTPUT_UF2_FAMILY_ID}
            -b ${flash_addr}
            -o ${KERNEL_UF2_NAME}
            ${KERNEL_BIN_NAME}
  )
endif()
```

| 設定 | 値 | 由来 |
|------|----|------|
| `CONFIG_BUILD_OUTPUT_UF2` | y | [`adv360_left_defconfig`](../../config/boards/arm/adv360/adv360_left_defconfig) / [`adv360_right_defconfig`](../../config/boards/arm/adv360/adv360_right_defconfig) |
| `CONFIG_FLASH_LOAD_OFFSET` | 0x26000 | `code_partition`（DT） |
| `CONFIG_KERNEL_BIN_NAME` | "zmk" | ZMK `app/Kconfig`（`default "zmk"`） |
| `KERNEL_UF2_NAME` | `zmk.uf2` | Zephyr `cmake/modules/kernel.cmake`（`${KERNEL_NAME}.uf2`） |

ビルドの成果物は `build/left/zephyr/zmk.uf2` です。[`bin/build.sh`](../../bin/build.sh) がこれを `firmware/${TIMESTAMP}-${COMMIT}-left-clique.uf2` にコピーします。

```bash
west build -s zmk/app -p -d build/left -b adv360_left -S studio-rpc-usb-uart -- -DZMK_CONFIG="${PWD}/config" -DCONFIG_ZMK_STUDIO=y
...
cp build/left/zephyr/zmk.uf2 "./firmware/${TIMESTAMP}-${COMMIT}-left-clique.uf2"
```

### 4.3 `west flash` の uf2 ランナー

[`board.cmake`](../../config/boards/arm/adv360/board.cmake) の内容は次のとおりです。

```cmake
board_runner_args(nrfjprog "--nrf-family=NRF52" "--softreset")
include(${ZEPHYR_BASE}/boards/common/uf2.board.cmake)
include(${ZEPHYR_BASE}/boards/common/nrfjprog.board.cmake)
```

`uf2.board.cmake` は `board_set_flasher_ifnset(uf2)` を呼びます。先に include されたものが優先されるので、**`west flash` の既定ランナーは uf2** になります。

uf2 ランナー（`scripts/west_commands/runners/uf2.py`）は、次の処理を行います。

1. マウント済みの FAT ドライブから `INFO_UF2.TXT` を含むものを探す（`--board-id` で絞り込みも可能）
2. 見つかったドライブに `zmk.uf2` をコピーする

ドラッグ＆ドロップを自動化したものです。nrfjprog ランナーについては [Step20](./step20_debugging.md) で扱います。

---

## 5. `&bootloader` キーの内部動作

### 5.1 ビヘイビア定義

キーマップの Mod レイヤーでは、`&bootloader` が左右の内側上段（README でいう macro1 / macro3 の位置）にあります。

```dts
/* app/dts/behaviors/reset.dtsi (フォーク) */
/ {
    behaviors {
        // Behavior can be invoked on peripherals, so name must be <= 8 characters.
        sys_reset: sysreset {
            compatible = "zmk,behavior-reset";
            #binding-cells = <0>;
            display-name = "Reset";
        };

        // Behavior can be invoked on peripherals, so name must be <= 8 characters.
        bootloader: bootload {
            compatible = "zmk,behavior-reset";
            type = <RST_UF2>;
            #binding-cells = <0>;
            display-name = "Bootloader";
        };
    };
};
```

ノード名が `bootload`（8 文字）と短いのは、コメントにあるとおり、split でペリフェラルへ転送するときにビヘイビア名の長さに制限があるためです（[Step15](./step15_split_architecture.md)）。

```c
/* app/include/dt-bindings/zmk/reset.h */
#define RST_WARM 0x00
#define RST_COLD 0x01

// AdaFruit nrf52 Bootloader Specific. See
// https://github.com/adafruit/Adafruit_nRF52_Bootloader/blob/d6b28e66053eea467166f44875e3c7ec741cb471/src/main.c#L107

#define RST_UF2 0x57
```

### 5.2 `behavior_reset.c`

```c
static int on_keymap_binding_pressed(struct zmk_behavior_binding *binding,
                                     struct zmk_behavior_binding_event event) {
    const struct device *dev = zmk_behavior_get_binding(binding->behavior_dev);
    const struct behavior_reset_config *cfg = dev->config;

    // TODO: Correct magic code for going into DFU?
    // See
    // https://github.com/adafruit/Adafruit_nRF52_Bootloader/blob/d6b28e66053eea467166f44875e3c7ec741cb471/src/main.c#L107
    sys_reboot(cfg->type);
    return ZMK_BEHAVIOR_OPAQUE;
}

static const struct behavior_driver_api behavior_reset_driver_api = {
    .binding_pressed = on_keymap_binding_pressed,
    .locality = BEHAVIOR_LOCALITY_EVENT_SOURCE,
#if IS_ENABLED(CONFIG_ZMK_BEHAVIOR_METADATA)
    .get_parameter_metadata = zmk_behavior_get_empty_param_metadata,
#endif // IS_ENABLED(CONFIG_ZMK_BEHAVIOR_METADATA)
};

#define RST_INST(n)                                                                                \
    static const struct behavior_reset_config behavior_reset_config_##n = {                        \
        .type = DT_INST_PROP(n, type)};                                                            \
    BEHAVIOR_DT_INST_DEFINE(n, behavior_reset_init, NULL, NULL, &behavior_reset_config_##n,        \
                            POST_KERNEL, CONFIG_KERNEL_INIT_PRIORITY_DEFAULT,                      \
                            &behavior_reset_driver_api);

DT_INST_FOREACH_STATUS_OKAY(RST_INST)
```

`DT_INST_FOREACH_STATUS_OKAY` によって、`sys_reset` と `bootloader` の 2 インスタンスがそれぞれの `type` を持つ config 付きで生成されます。`type` を省略した `sys_reset` には、バインディングの既定値 0（`RST_WARM`）が入ります。

**`BEHAVIOR_LOCALITY_EVENT_SOURCE`** なので、キーが押された側のハーフで実行されます（[Step15](./step15_split_architecture.md)）。

- 右の `&bootloader` を押すと、キーイベントは右から左（central）へ送られます。
- 左のキーマップ処理で locality を判定し、ビヘイビアを**右へ送り返して右で実行**します。

キーマップで左右両側に `&bootloader` を置いているのは、このためです。

### 5.3 GPREGRET へ

ZMK の `app/Kconfig` には、次の定義があります。

```kconfig
# (if SOC_SERIES_NRF52X ブロック内)
# Default on for our usage until boards implement retained bootmode.
config NRF_STORE_REBOOT_TYPE_GPREGRET
    bool
    default y

endif # SOC_SERIES_NRF52X
```

Zephyr の `soc/arm/nordic_nrf/nrf52/soc.c` は、次のように実装されています。

```c
#ifdef CONFIG_NRF_STORE_REBOOT_TYPE_GPREGRET
/* Overrides the weak ARM implementation:
 * Set general purpose retention register and reboot
 * This is deprecated and has been replaced with the boot mode retention
 * subsystem
 */
void sys_arch_reboot(int type)
{
	nrf_power_gpregret_set(NRF_POWER, 0, (uint8_t)type);
	NVIC_SystemReset();
}
#endif
```

```mermaid
sequenceDiagram
    participant U as ユーザー
    participant K as ZMK keymap
    participant B as behavior_reset
    participant Z as Zephyr sys_reboot
    participant P as NRF_POWER.GPREGRET
    participant BL as Adafruit Bootloader
    U->>K: Mod + macro1 押下
    K->>B: binding_pressed (EVENT_SOURCE)
    B->>Z: sys_reboot(0x57)
    Z->>P: GPREGRET = 0x57
    Z->>Z: NVIC_SystemReset()
    Note over P: GPREGRET はソフトリセットで保持される
    BL->>P: 起動時に読む → 0x57
    BL->>U: USB MSC ドライブとして出現
```

GPREGRET（General Purpose Retention Register）は、**ソフトリセットでは値が消えない**レジスタです。これを使って、アプリからブートローダーへ「次は DFU モードで起動して」と伝えます。

> 補足: Zephyr 3.5 ではこの Kconfig は deprecated 扱いですが、ZMK は互換性のため既定で有効にしています。

---

## 6. `settings-reset.uf2`

リポジトリのルートにある [`settings-reset.uf2`](../../settings-reset.uf2) を解析すると、次のことが分かります（ハンズオン 1 のスクリプトで確認できます）。

```
ファイルサイズ   312,320 bytes = 610 ブロック × 512
flags           0x2000 (familyID あり)
targetAddr      0x26000 〜 0x4C1FF  (最初のブロックが 0x26000)
payloadSize     256
familyID        0xADA52840
```

つまり、これは**データ消去用のファイルではなく、0x26000 に書き込まれる「別のアプリ」**です。

- ZMK の `settings_reset` シールドでビルドされたファームウェアと考えられます（推定）。
- 起動すると `storage_partition`（NVS）を消去します。

結果として、BLE ボンド情報、Studio で行ったキーマップ変更、バックライト設定などがすべて消えます。

使い方は次のとおりです（README_JA の手順）。

1. 左右それぞれに `settings-reset.uf2` を書き込む
2. 再起動したら、改めて通常の ZMK ファームウェアを書き込む
3. 左右を再ペアリングする（左右とも消去すること。片方だけ消すとボンド情報が食い違います）

> 注: README には「settings-reset 書き込み後に OS が『正しく取り出されなかった』と警告することがあるが、失敗ではない」とあります。これはブートローダーが書き込み完了直後に自分でリセットし、USB デバイスが突然消えるためです。

---

## 7. 書き込み手順（左右）

```mermaid
flowchart LR
    subgraph 左
    L1[Mod + macro1] --> L2[ADV360PRO 等のドライブ出現] --> L3[*-left*.uf2 をコピー] --> L4[自動再起動]
    end
    subgraph 右
    R1[Mod + macro3] --> R2[ドライブ出現] --> R3[*-right*.uf2 をコピー] --> R4[自動再起動]
    end
    L4 --> R1
```

| 手順 | 左 | 右 |
|------|----|----|
| 1 | 左を USB でつなぐ | 右を USB でつなぐ（左は外してよい） |
| 2 | Mod + 左内側上段（`&bootloader`） | Mod + 右内側上段（`&bootloader`） |
| 3 | `*-left-clique.uf2` をコピー | `*-right-clique.uf2` をコピー |
| 4 | 自動再起動を待つ | 自動再起動を待つ |

> ⚠ 左右のファイルを取り違えないでください。どちらも family ID が同じ（0xADA52840）なので、**ブートローダーは取り違えを検出できません**。左に右用のファームウェアを入れると、右用（peripheral）として起動します。そのため、USB HID として認識されなくなります。慌てずにブートローダーへ入り直し（物理リセットボタンのダブルクリック、要実機確認）、正しいファイルを書き込めば復旧します。

> 注意（CLAUDE.md の記述について）: CLAUDE.md の「ブートローダーモード」の説明は README と同じで正しいです。ただし「macro1 / macro3」は、キーマップ上では Mod レイヤーの `&bootloader` バインドです（`keymap.json` の位置でいう row1 col6 / row1 col13、`info.json` のラベルでいう "mod3" / "mod4"）。名前が違うだけで、同じキーを指しています。

---

## 8. リスクと復旧

| 状況 | 原因 | 復旧 |
|------|------|------|
| キーボードが無反応 | アプリがクラッシュ、または誤ったファームウェア | 物理リセットのダブルクリックで UF2 モードに入り（要実機確認）、正しい UF2 を書く |
| 左右がつながらない | ボンド情報の不整合 | 左右とも `settings-reset.uf2` → 通常ファームウェア |
| Studio の変更を戻したい | NVS にキーマップの上書きがある | Studio の "Restore Stock Settings"、または settings-reset |
| UF2 モードにも入れない | ブートローダー領域の破損 | **SWD デバッガが必須**（[Step20](./step20_debugging.md)） |

ブートローダーを壊す可能性があるのは、主に次の操作です。

- SWD で `nrfjprog --eraseall` や `west flash -r nrfjprog --erase` などのチップ全消去を行う
- 自作ファームウェアのパーティション定義を変えて、0xF4000 以降に書き込む UF2 を作る（ブートローダーは自分自身を守る実装になっていることが多いですが、保証はありません）
- UICR の消去（`BOOTLOADERADDR` が消える）

> ⚠ Adv360 Pro のブートローダーのイメージは Kinesis から公開されていません（未公開）。SWD で作業する前に、必ず**フラッシュ全体と UICR をバックアップ**してください（[Step20](./step20_debugging.md) §6）。

---

## 9. コードリーディング

| ファイル | 注目点 |
|---------|--------|
| [`adv360.dtsi`](../../config/boards/arm/adv360/adv360.dtsi) | パーティション 4 つと `zephyr,code-partition` |
| [`board.cmake`](../../config/boards/arm/adv360/board.cmake) | ランナーの優先順 |
| [`bin/build.sh`](../../bin/build.sh) | `zmk.uf2` のコピーとリネーム |
| [`Makefile`](../../Makefile) | Docker の実行と `firmware/` のマウント |
| [`reset.dtsi`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/dts/behaviors/reset.dtsi) | `bootloader` ノード |
| [`behavior_reset.c`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/src/behaviors/behavior_reset.c) | `sys_reboot`、locality |
| [`app/Kconfig`](https://github.com/refil/zmk/blob/adv360-z3.5-2/app/Kconfig) | `NRF_STORE_REBOOT_TYPE_GPREGRET`、`KERNEL_BIN_NAME` |
| [`soc.c`](https://github.com/zmkfirmware/zephyr/blob/v3.5.0%2Bzmk-fixes/soc/arm/nordic_nrf/nrf52/soc.c) | `sys_arch_reboot` |
| [`uf2.board.cmake`](https://github.com/zmkfirmware/zephyr/blob/v3.5.0%2Bzmk-fixes/boards/common/uf2.board.cmake) | `board_set_flasher_ifnset(uf2)` |
| [`uf2.py`](https://github.com/zmkfirmware/zephyr/blob/v3.5.0%2Bzmk-fixes/scripts/west_commands/runners/uf2.py) | `INFO_UF2.TXT` の検索 |
| [`uf2conv.py`](https://github.com/zmkfirmware/zephyr/blob/v3.5.0%2Bzmk-fixes/scripts/build/uf2conv.py) | マジック番号、ブロック生成 |
| [Adafruit_nRF52_Bootloader `src/main.c`](https://github.com/adafruit/Adafruit_nRF52_Bootloader/blob/master/src/main.c) | `DFU_MAGIC_UF2_RESET` |

---

## 図解

### ビルドから書き込みまでの全体像

```
 config/*.keymap, *.dtsi, defconfig
          │ west build (Docker / GitHub Actions)
          ▼
 build/left/zephyr/zmk.elf ──objcopy──► zmk.bin (0x26000 起点の生バイナリ)
          │                                   │ uf2conv.py -c -f 0xada52840 -b 0x26000
          │                                   ▼
          │                              zmk.uf2 (512B ブロック × N)
          ▼                                   │ build.sh で rename
   (Step20: GDB で使う)               firmware/…-left-clique.uf2
                                              │ ドラッグ&ドロップ / west flash (uf2 runner)
                                              ▼
                       ┌──────── Adafruit Bootloader (USB MSC) ────────┐
                       │ 各ブロック: magic 確認 → familyID 確認 →         │
                       │ targetAddr へフラッシュ書込 → 全ブロック後リセット │
                       └────────────────────────────────────────────────┘
```

---

## ハンズオン

### 演習 1: UF2 を解析する（必須・PC のみ）

リポジトリのルートで次を実行します。

```python
import struct, sys
path = sys.argv[1] if len(sys.argv) > 1 else "settings-reset.uf2"
d = open(path, "rb").read()
assert len(d) % 512 == 0
addrs = []
for i in range(0, len(d), 512):
    m0, m1, fl, addr, sz, bn, nb, fam = struct.unpack("<8I", d[i:i+32])
    end, = struct.unpack("<I", d[i+508:i+512])
    assert (m0, m1, end) == (0x0A324655, 0x9E5D5157, 0x0AB16F30)
    addrs.append((addr, sz))
print("blocks:", len(addrs), "family:", hex(fam), "flags:", hex(fl))
print("range: %#x - %#x" % (min(a for a, _ in addrs), max(a + s for a, s in addrs)))
```

`settings-reset.uf2` と、自分でビルドした `firmware/*-left-clique.uf2` を比較してください。

- 開始アドレスはどちらも 0x26000 になるはずです。
- 終了アドレスが 0xEC000（storage の先頭）を超えていないことを確認します。

### 演習 2: `INFO_UF2.TXT` を読む（要実機）

左をブートローダーモードにして、ドライブ内の `INFO_UF2.TXT` を開きます。`UF2 Bootloader`、`Model`、`Board-ID` の値を記録してください。

この値は、`west flash -r uf2 -- --board-id <ID>` で使えます。また、ブートローダーのバージョンを知る唯一の公開手段でもあります。

### 演習 3: パーティションを数値で確認

`build/left/zephyr/zephyr.dts`（ビルド後に生成されるマージ済み DT）と `.config` から、次の値を確認します。

```bash
grep -A2 "code_partition" build/left/zephyr/zephyr.dts
grep FLASH_LOAD_OFFSET build/left/zephyr/.config
grep -E "BUILD_OUTPUT_UF2" build/left/zephyr/.config
```

### 演習 4: リセット種別の実験（思考実験）

`&sys_reset`（`type` 省略 = `RST_WARM` = 0）を押すと、GPREGRET には何が入り、ブートローダーはどう振る舞うでしょうか。

ヒント: 0x57 ではないので、そのままアプリが起動します。

---

## 理解度チェック

**Q1.** ZMK は SoftDevice を使わないのに、アプリが 0x26000 から始まるのはなぜですか。

<details><summary>解答</summary>

Adafruit nRF52 Bootloader は、S140 SoftDevice（約 152 KB）を含むレイアウトを前提にしています。アプリの開始アドレスが 0x26000 に固定されているので、ZMK はその前提に合わせて `code_partition` を 0x26000 からにしています（ブートローダーとの互換性のため）。

</details>

**Q2.** UF2 ブロックが 512 バイトである利点を 2 つ挙げてください。

<details><summary>解答</summary>

1. USB MSC / FAT の 1 セクタと同じ大きさなので、ブートローダーはセクタ書き込みを 1 つ受け取るたびに 1 ブロックを独立して処理でき、FAT の解釈が不要です。
2. 各ブロックが書き込み先アドレスを持つので、OS の書き込み順序やクラスタ配置に依存しません。

ほかに、マジック番号と family ID によって他のファイル（メタデータなど）や他のチップ用のデータを無視できる、という利点もあります。

</details>

**Q3.** 右の `&bootloader` を押したとき、左ではなく右がブートローダーに入るのはなぜですか。

<details><summary>解答</summary>

`behavior_reset` の locality が `BEHAVIOR_LOCALITY_EVENT_SOURCE` だからです。central（左）でキーマップを処理したあと、ビヘイビアはイベントの発生元（右）で実行されます。その結果、右で `sys_reboot(0x57)` が呼ばれます。

</details>

**Q4.** `settings-reset.uf2` はどのアドレスに書き込まれ、どのように設定を消しますか。

<details><summary>解答</summary>

`targetAddr` は 0x26000〜です。つまり、通常のアプリ領域に「設定消去用のアプリ」として書き込まれます。このアプリが起動時に `storage_partition`（NVS）を消去します（推定）。

消去が済んだら、通常のファームウェアを書き戻す必要があります。

</details>

**Q5.** `west flash` を実行したとき、既定で uf2 と nrfjprog のどちらのランナーが使われますか。その理由は何ですか。

<details><summary>解答</summary>

**uf2** が使われます。

`board.cmake` で `uf2.board.cmake` が先に include され、その中の `board_set_flasher_ifnset(uf2)` が既定のフラッシャーを設定します。`ifnset` は「まだ設定されていなければ設定する」という意味なので、後から include される nrfjprog は既定を上書きしません。

nrfjprog を使いたい場合は、`west flash -r nrfjprog` と明示します。

</details>

---

## 参考資料

- リポジトリ: [`README_JA.md`](../../README_JA.md)（書き込み手順）、[`settings-reset.uf2`](../../settings-reset.uf2)、[`bin/build.sh`](../../bin/build.sh)
- [Microsoft UF2 仕様](https://github.com/microsoft/uf2)
- [Adafruit nRF52 Bootloader](https://github.com/adafruit/Adafruit_nRF52_Bootloader)
- [ZMK: Flashing](https://zmk.dev/docs/user-setup#flashing-uf2-files)、[ZMK: Reset behaviors](https://zmk.dev/docs/keymaps/behaviors/reset)
- Nordic: nRF52840 Product Specification（POWER.GPREGRET、UICR）、Master Boot Record ドキュメント
- Kinesis: Advantage360 Pro User's Manual §2.7 / §5.9（リセットボタン）

---

## 次のステップ

書き込みの仕組みが分かったら、次は「動かないとき」の調べ方です。USB ログ、RTT、SWD デバッガ、GDB、テストまで、デバッグの道具をひととおり学びます。

👉 [Step20: デバッグ手法](./step20_debugging.md)
