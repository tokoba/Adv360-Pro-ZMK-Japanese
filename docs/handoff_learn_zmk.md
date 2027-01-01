# Handoff: Adv360 Pro / ZMK / Zephyr 学習

作成日: 2027-01-01（セッション日時）

このファイルは、次セッションに作業を引き継ぐためのものです。
本ファイルは未コミット（untracked）であり、調査・解説フェーズの記録です。
ファイル作成はこのハンドオフが初めてです（それ以前は「方針だけ述べてファイルを作成しない」という指示のもと調査のみを行いました）。

---

## 1. 目的

1. WSL 内部に個人リポジトリ `tokoba/Adv360-Pro-ZMK-Japanese` を取り込み、Docker（WSL 内）でビルドできる状態にする。
2. Zephyr OS および ZMK のソースコードを理解する（カスタムレイヤー変更だけでなく、ZMK 本体の理解も含む）。
3. 左右 2 種の ROM（UF2: left / right）を作成できるようになる。
4. 次の 3 つの差分を切り分ける:
   - ZMK 本流（`zmkfirmware/zmk`） vs ReFil フォーク（`ReFil/zmk`）
   - Japanese（`V3.0-Japanese`） vs V3.0 既定
   - 個人カスタム（tokoba） vs 上流

ハードウェア前提: Advantage 360 Pro = Kinesis 製、左右 2 基の nRF52840 SoC。

---

## 2. 環境（実測）

- WSL: Ubuntu-24.04（WSL2）、作業ディレクトリ `~/work`（`\\wsl.localhost\Ubuntu-24.04\home\maru\work`）
- git 2.56.1、GNU Make 4.3
- Docker 29.9.2 / Docker Compose v5.6.1（Docker Desktop 連携）
- メモリ 31GiB、空きディスク約 942GB
- 既存 Docker イメージ:
  - `zmk:latest`（9.18GB）… このリポジトリの Dockerfile でビルド済み
  - `zmkfirmware/zmk-build-arm:stable`（3.12GB）… ベースイメージ
- `~/work/nrf52840dk` は Rust プロジェクトで、今回の対象とは無関係。

注意: MSYS2/UCRT64 から `//wsl.localhost/...` 経由で clone すると所有者が Windows 側になり、後で Docker/make の権限問題になりやすい。clone・ビルドは WSL の Ubuntu ターミナル側で行うこと。

---

## 3. ディレクトリ構成（2027-01-01 監査時点）

作業本体は `~/work/kinesis/` 直下。

| ディレクトリ | ブランチ / コミット | 内容 |
|---|---|---|
| `Adv360-Pro-ZMK/` | `V3.0` / `97f5d73` | 上流 Kinesis 設定リポジトリ。`origin/V3.0-Japanese`（`9b337cd`）も取得済みだが未チェックアウト |
| `Adv360-Pro-ZMK-Japanese/` | `V3.0-Japanese` / `903cc21` | 個人用（tokoba）。`config/west.yml` は `refil / adv360-z3.5-2` を指定 |
| `refil-zmk/` | `adv360-z3.5-2` / `d93499bb` | ReFil フォーク。`app/west.yml` は Zephyr `v3.5.0+zmk-fixes` |
| `zephyr-3.5-zmk/` | `v3.5.0+zmk-fixes` / `dacab487` | Zephyr 3.5（`zmkfirmware/zephyr`） |
| `zmk-upstream/` | `main` / `603bc3c7` | ZMK 本流。`app/west.yml` は Zephyr `v4.1.0+zmk-fixes` |
| `zmk-study/` | — | 調査用に作った重複 clone（`kinesis` / `refil-zmk` / `tokoba`）。整理対象 |

`~/work/kinesis/Adv360-Pro-ZMK-Japanese/docs/` には元々 `learn/`（22 ステップ学習資料）のみがあった。

---

## 4. 調査結果

### 4.1 ZMK 本流 vs ReFil フォーク

- ReFil `adv360-z3.5-2`（先端 `d93499bb`）と本流 `main`（`603bc3c7`）の共通祖先は `3377ed02`（2025-01-04 時点の本流）。
- 共通祖先からの ReFil 固有の差は **36 コミット・37 ファイルのみ**。本流側はその後 307 コミット進んでいる。
- 世代差: ReFil は Zephyr `v3.5.0+zmk-fixes`、本流 `main` は `v4.1.0+zmk-fixes`。
- 既存 Docker イメージ `zmk:latest` 内の ZMK は `d93499bb` で、ReFil ブランチ先端と一致を確認済み。イメージ内 Zephyr は `dacab487`（`clone-depth: 1` のためタグ情報なし）。
- ReFil 固有 37 ファイルの内訳（読解の優先順位）:
  - Kinesis 点灯: `app/src/rgb_underglow.c`、`app/src/backlight.c`、新規 `app/src/behaviors/behavior_stp_indicators.c`、`app/src/ext_power_generic.c`
  - Split/BLE: `app/src/split/bluetooth/central.c`、`service.c`
  - Keymap: オーバーフロー修正（#3205）、レイヤー名生成の取り込みと一部 Revert
  - その他: デバウンス 15ms 固定、NKRO 選択、電池処理、Behavior キュー 128、CI/サンプル
- 本流 `main` には Adv360 Pro のボード定義が入っている: `app/boards/kinesis/adv360pro/`。一方 ReFil 系ではボード定義は設定リポジトリ側の `config/boards/arm/adv360/` が担う。
- 本流 `main` との直接 diff（1488 ファイル）は上流 307 コミットのノイズになるため、**必ず共通祖先 `3377ed02` からの差で見る**こと。

### 4.2 Japanese vs V3.0 既定

上流 Kinesis にも `V3.0` と `V3.0-Japanese` の 2 ブランチがある。差は設定のみで、ボード定義・DTS・ZMK フォークは同一。

- `config/adv360.keymap` の Base / Kp レイヤーの JIS 化:
  - `EQUAL→GRAVE`、`BSLH→LEFT_BRACKET`、`SEMI/SQT→SEMICOLON/SINGLE_QUOTE`
  - 親指ブロック: `HOME/PG_UP→INT2/INT1`、`END/PG_DN→INT4/INT5`、`CAPS→INT3`、右端 `LBKT/RBKT→RIGHT_BRACKET/NON_US_HASH` 等
- `config/boards/arm/adv360/adv360_left_defconfig`: `CONFIG_ZMK_HID_KEYBOARD_EXTENDED_REPORT=n → y`（INT1〜INT5 を NKRO で送るための必須条件）
- `keymap.json` は同じ内容のミラー。

### 4.3 個人カスタム（tokoba）

- あなたの著者コミットは 7 件で、キー配列ではなくドキュメント・CI・学習資料が中心。
- 上流 `V3.0-Japanese`（`9b337cd`）とあなたの `V3.0-Japanese`（`903cc21`）の差:
  - `config/adv360.keymap` … **差分ゼロ（完全一致）**
  - `config/keymap.json` … 空白 1 行のみ
  - `config/keymap_default_adv360_ja.json` … 新規追加（エディタ出力）
  - `config/version.dtsi` … 追加
  - それ以外は `README_JA.md`、`CLAUDE.md`、`docs/learn/`（22 ステップ）、`doc/` 配下の資料・PDF 等
- 変換／無変換の入れ替えについて:
  - 現在の `config/adv360.keymap` 37 行目は `&kp BSPC &kp DEL &kp INT4 &kp INT5 &kp ENTER &kp SPACE`。
    `INT4`（変換）= 左側モジュールの内側親指キー、`INT5`（無変換）= 右側モジュールの内側親指キー。
  - 上流 `origin/V3.0-Japanese` の 37 行目も完全に同一。
  - `git log --all -S INT4 / -S INT5` ではあなたのコミットは出ず、日本語レイアウトを入れた上流の `d5b097c Japanese layout` のみ。
  - **結論: リポジトリ上では変換／無変換は入れ替えていない。** 入れ替えの記憶がある場合、ZMK Studio で実機（NVS）のみ変更した可能性が高い（`.keymap` に残らない）。`patch-1` ブランチは dylan-jh / keymap-editor の変更で、あなたではない。
- 既存の `docs/learn/`（step01〜22: nRF52840 → Zephyr → ZMK → BLE/split → Studio → 総合演習）は作り直さず地図として使う前提。

### 4.4 ビルド実証（成功）

当時 `~/work/zmk-study/tokoba`（現 `~/work/kinesis/zmk-study/tokoba`）で `script -qec make /dev/null` を実行し、以下が生成された:

```text
202701010651-903cc21-left-clique.uf2   530K  (Studio 付き)
202701010651-903cc21-right-clique.uf2  355K
```

- `make` = 左右両方、`make left` = 左のみ。キーマップ変更の反復には左のみで十分（右は位置情報だけ送り、キーマップ解決は左側）。
- 非対話環境では `docker run -it` が失敗するため `script` で pty を付けた。
- ビルド後 `config/version.dtsi` は自動復元され、`git status` はクリーンだった。

---

## 5. Zephyr 理解の進め方（合意済みの方針）

Zephyr カーネルから入らず、**生成物から逆向き**に読む。

1. `build/left/zephyr/.config` と `zephyr.dts` で「何が有効か」を確定する
   （例: 右は `CONFIG_BOARD_ADV360_RIGHT`、peripheral 側）。
2. `adv360_left.dts → adv360.dtsi`（`nrf52840_qiaa`、flash partition）→ `*_defconfig` → Kconfig。
3. `west build`（CMake/Ninja）の流れ。
4. ZMK 中核: `kscan` → `event_manager` → `keymap.c` → `behavior` → `hid` → USB/BLE。split は `central.c` / `service.c`。
5. ReFil 固有 37 ファイルを最後に読む。

既存 `docs/learn/step01〜22` はこの順序とほぼ一致しているので、生成物と突合しながら進める。

---

## 6. 未完了・欠けているもの

1. **Zephyr 4.1 のホスト側 clone がない**（`zmk-upstream` の `west update` 未実行）。補完コマンド:
   ```bash
   cd ~/work/kinesis
   git clone --depth 1 --branch 'v4.1.0+zmk-fixes' \
     https://github.com/zmkfirmware/zephyr.git zephyr-4.1-zmk
   ```
2. **3.5 時代の ZMK 本流の単独チェックアウトがない**。`refil-zmk` の履歴に共通祖先 `3377ed02` があるので worktree で切り出せる:
   ```bash
   git -C ~/work/kinesis/refil-zmk worktree add ~/work/kinesis/zmk-3.5-base 3377ed02a8f760d67121c3b82cdd7c03b9e8321c
   ```
3. **4.1 系で Adv360 Pro をビルドできる設定リポジトリがない**。現行の日本語設定は ReFil 経由で 3.5 系。4.1 へ移行するには `config/west.yml` の切り替えだけでなく、ボード定義（`config/boards/arm/adv360` と本家 `app/boards/kinesis/adv360pro` の重複・差分）や Kinesis 固有機能の有無を再確認する必要がある。
4. **現行 `Makefile` は `docker run --rm` のため `build/` 生成物が消える**。学習用には `build/` をホストへ残す実行方法への変更が必要（未実施）。
5. **`~/work/kinesis/zmk-study/` の重複 clone** の整理（削除は未承認）。
6. **変換／無変換の入れ替えが実機（Studio/NVS）に残っているか未確認**。リポジトリ上には無い。
7. ブートローダの実態（MCUboot か Adafruit nRF52 UF2 系か）は未確定。`zephyr.dts` / west manifest で確認すべき。

---

## 7. 次セッションでやること（優先順）

1. 上記 6.1・6.2 の 2 コマンドで 3.5 / 4.1 両世代の読解下地を完成させる。
2. 実機で INT4 / INT5（変換・無変換）の挙動を確認し、Studio 経由の変更が残っていないか切り分ける。
3. 必要なら「変換・無変換の入れ替え」を最初のカスタム実験として実施する:
   `config/adv360.keymap` 37 行目の `INT4` と `INT5` を入れ替え、`keymap.json` の対応箇所も揃えて `make left` し、左側 ROM のみ書き込む。
4. `build/` 生成物を残す学習用ビルド手順を整え、`.config` / `zephyr.dts` から Zephyr 理解に入る。
5. ReFil 固有 37 ファイルの diff を共通祖先 `3377ed02` 基準で読む。
6. `zmk-study/` の重複整理をユーザーに確認する。

---

## 8. 注意事項・落とし穴

- `Makefile` は `docker run --rm -it` を使う。非対話実行では `-it` が失敗する（`script -qec make /dev/null` が有効）。
- `config` は `:ro` マウントなのに、`bin/get_version_local.sh` がホスト側で `config/version.dtsi` を書き換え、終了後に `git checkout` で戻す。途中中断すると作業ツリーが汚れる。
- ZMK Studio で変更した内容は NVS に保存され、`.keymap` には反映されない。戻すには「Restore Stock Settings」または `settings-reset.uf2`。
- 左右の UF2 の取り違えに注意。左は `Mod + macro1`、右は `Mod + macro3` でブートローダ化。Studio 付きは左のみ。
- `zmkfirmware/zmk-build-arm:stable` とブランチ名 `adv360-z3.5-2` は浮動的。再現性を固定したい場合はイメージのダイジェストと `west manifest --freeze` の出力を記録する。
- 回路図は公開されていない。DTS 上のピン定義は「読み取り専用」として扱い、安易に変更しない。

---

## 9. 再現用コマンド集（検証済み）

```bash
# clone（WSL の Ubuntu ターミナル側で実行）
cd ~/work/kinesis
git clone https://github.com/zmkfirmware/zmk.git zmk-upstream
git clone --single-branch --branch adv360-z3.5-2 \
  https://github.com/ReFil/zmk.git refil-zmk
git clone --depth 1 --branch 'v3.5.0+zmk-fixes' \
  https://github.com/zmkfirmware/zephyr.git zephyr-3.5-zmk
git clone --depth 1 --branch 'v4.1.0+zmk-fixes' \
  https://github.com/zmkfirmware/zephyr.git zephyr-4.1-zmk

# 差分確認
git -C ~/work/kinesis/Adv360-Pro-ZMK diff origin/V3.0...origin/V3.0-Japanese -- config/
git -C ~/work/kinesis/refil-zmk diff --name-only 3377ed02a8f760d67121c3b82cdd7c03b9e8321c adv360-z3.5-2
git -C ~/work/kinesis/Adv360-Pro-ZMK-Japanese log --all --oneline -S INT4 -- config/adv360.keymap

# ビルド（pty 付き）
cd ~/work/kinesis/Adv360-Pro-ZMK-Japanese
script -qec make /dev/null          # 左右両方
script -qec 'make left' /dev/null   # 左のみ

# イメージ内の west 状態の非破壊検査
docker run --rm --entrypoint bash zmk -c \
  'git -C /app/zmk log --oneline -1; git -C /app/zephyr log --oneline -1'
```
