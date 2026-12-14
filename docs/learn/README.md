# Adv360 Pro ファームウェア完全理解カリキュラム（全 22 ステップ）

Kinesis Advantage360 Pro（日本語 JIS 配列）の ZMK ファームウェアを、**ハードウェアからファームウェア設計、無線・I/O・ストレージ・不揮発メモリ・デバッグ**まで、段階的に理解するための学習教材です。

- 対象リポジトリ: このリポジトリ（`config/` のユーザー設定と `config/boards/arm/adv360/` のボード定義）
- 実際にビルドされる ZMK: [`refil/zmk` ブランチ `adv360-z3.5-2`](https://github.com/refil/zmk/tree/adv360-z3.5-2)（Kinesis 系フォーク。[`config/west.yml`](../../config/west.yml) で指定）
- その下の RTOS: [`zmkfirmware/zephyr` `v3.5.0+zmk-fixes`](https://github.com/zmkfirmware/zephyr/tree/v3.5.0%2Bzmk-fixes)
- 既存の概要資料: [`doc/kinesis_advantage360_pro.md`](../../doc/kinesis_advantage360_pro.md)、[`doc/plan1.md`](../../doc/plan1.md)（本カリキュラムはこれらを深掘りしたもの）

## 全体構造

```mermaid
flowchart TB
    subgraph L6["ビルド・配布"]
        CI["GitHub Actions / Docker / Makefile<br/>Step 08–09"]
    end
    subgraph L5["ユーザー設定（このリポジトリ）"]
        KM["adv360.keymap / macros.dtsi / version.dtsi<br/>Step 12, 21"]
        BD["boards/arm/adv360 (dts, defconfig)<br/>Step 03, 06, 07"]
    end
    subgraph L4["ZMK（Kinesis フォーク）"]
        ZMK["イベント駆動アプリ / Behavior / HID / Split<br/>Step 10–15, 18, 21"]
    end
    subgraph L3["Zephyr RTOS"]
        ZK["カーネル / デバイスモデル / DT / Kconfig<br/>BLE スタック / USB / NVS / Settings<br/>Step 04–07, 14, 16, 17"]
    end
    subgraph L1["ハードウェア"]
        HW["nRF52840 ×2 / キーマトリクス / WS2812 / PWM / ADC<br/>UF2 ブートローダ / SWD<br/>Step 02–03, 19–20"]
    end
    L6 --> L5 --> L4 --> L3 --> L1
```

## 学習ロードマップ

| Phase | Step | 教材 | テーマ |
|---|---|---|---|
| **0. 導入** | 01 | [step01_overview.md](./step01_overview.md) | 全体像・リポジトリ地図・学習の進め方 |
| **1. ハードウェア** | 02 | [step02_hardware_nrf52840.md](./step02_hardware_nrf52840.md) | nRF52840 SoC（CPU、メモリマップ、周辺機能、クロック、電源） |
| | 03 | [step03_hardware_adv360_board.md](./step03_hardware_adv360_board.md) | Adv360 基板とピン配置の解析 |
| **2. RTOS / Zephyr** | 04 | [step04_rtos_fundamentals.md](./step04_rtos_fundamentals.md) | RTOS 全般（スケジューリング、割り込み、同期） |
| | 05 | [step05_zephyr_kernel.md](./step05_zephyr_kernel.md) | Zephyr カーネル（スレッド、ワークキュー、デバイスモデル、ロギング） |
| | 06 | [step06_zephyr_devicetree.md](./step06_zephyr_devicetree.md) | Devicetree（本リポジトリの dts を全行読解） |
| | 07 | [step07_zephyr_kconfig.md](./step07_zephyr_kconfig.md) | Kconfig（defconfig の全設定を解説） |
| **3. ビルド** | 08 | [step08_west_build_system.md](./step08_west_build_system.md) | West / CMake / Ninja によるビルドの流れ |
| | 09 | [step09_build_env_docker_ci.md](./step09_build_env_docker_ci.md) | Docker / Makefile / GitHub Actions / バージョンマクロ |
| **4. ZMK コア** | 10 | [step10_zmk_architecture.md](./step10_zmk_architecture.md) | ZMK アーキテクチャとイベントマネージャ |
| | 11 | [step11_zmk_input_pipeline.md](./step11_zmk_input_pipeline.md) | キー入力パイプライン（kscan から HID まで） |
| | 12 | [step12_zmk_keymap_behaviors.md](./step12_zmk_keymap_behaviors.md) | キーマップと Behavior、日本語キー |
| **5. 通信・I/O** | 13 | [step13_usb_hid.md](./step13_usb_hid.md) | USB と HID（NKRO、JIS の INT/LANG キー） |
| | 14 | [step14_ble_wireless.md](./step14_ble_wireless.md) | BLE 無線（GAP/GATT/HOGP、プロファイル、ペアリング） |
| | 15 | [step15_split_architecture.md](./step15_split_architecture.md) | 左右スプリット通信と Kinesis の拡張 |
| **6. 不揮発・電源** | 16 | [step16_storage_nvs_settings.md](./step16_storage_nvs_settings.md) | Flash パーティション / NVS / Settings |
| | 17 | [step17_power_management.md](./step17_power_management.md) | 電源管理・スリープ・バッテリ |
| **7. Kinesis 固有** | 18 | [step18_lighting_kinesis.md](./step18_lighting_kinesis.md) | WS2812 / PWM バックライト / Kinesis のインジケータ実装 |
| | 19 | [step19_bootloader_flashing.md](./step19_bootloader_flashing.md) | UF2 ブートローダと書き込み、リカバリ |
| **8. 開発・デバッグ** | 20 | [step20_debugging.md](./step20_debugging.md) | ログ、SWD デバッガ接続、GDB、テスト |
| | 21 | [step21_zmk_studio.md](./step21_zmk_studio.md) | ZMK Studio / Clique |
| | 22 | [step22_capstone_customization.md](./step22_capstone_customization.md) | 総合演習（カスタム Behavior / Module / フォーク改造） |

## 進め方

1. **順番どおりに読む**のが基本です。各ステップ冒頭の「前提」に、先に読むべきステップを書いています。
2. 各ステップには **コードリーディング → ハンズオン → 理解度チェック** があります。理解度チェックの解答は折りたたみで記載しています。
3. ZMK / Zephyr のソースは、ビルド後のコンテナ内（`/app/zmk`、`/app/zephyr`）か、上記の GitHub リンクから読めます。
4. ハードウェアの回路図は公開されていません。教材中の「推定」「要実機確認」と書いた箇所は、断定せずに実機やメーカー情報で確認してください。

## 目的別ショートカット

| やりたいこと | 読むステップ |
|---|---|
| キー配列を変えたい | 12 → 21 |
| ビルドが通らない | 08 → 09 → 20 |
| 無線が切れる・ペアリングできない | 14 → 15 → 16 |
| 電池の持ちを改善したい | 17 → 18 |
| LED の色や挙動を変えたい | 18 → 07 |
| 動かなくなったキーボードを復旧したい | 19 → 16 |
| C コードを改造したい | 10 → 11 → 22 |
| デバッガをつないで解析したい | 02 → 20 |
