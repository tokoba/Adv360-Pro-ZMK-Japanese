# Step 09: ビルド環境 ― Docker・Makefile・GitHub Actions

> 前提: [Step 08](step08_west_build_system.md) で `west init` / `west update` / `west build` の役割と、`bin/build.sh` の `west build` 引数を理解していること。Docker のイメージとコンテナの違い、GitHub Actions のワークフローの概要を知っていると読みやすくなります。

---

## 学習目標

1. `Dockerfile` の各行と、Docker レイヤーキャッシュが効く条件を説明できる。
2. `Makefile` の各ターゲット（`all` / `left` / `clean*`）と、Podman / Docker の自動選択、ボリュームマウント、SELinux の `:z` を説明できる。
3. `bin/build.sh` がコンテナ内で何をするかを説明できる。
4. `bin/get_version*.sh` が `config/version.dtsi` を生成し、`Mod` + `V` でバージョン文字列が入力される仕組みを説明できる。
5. `.github/workflows/build.yml` の 2 つのジョブ（Legacy / Clique）、キャッシュ、成果物の違いを説明できる。
6. ローカルビルドと CI ビルドの違いを表にまとめられる。
7. Windows（WSL2）でビルドする手順と、よくあるトラブルの対処ができる。

---

## 1. 全体像

このリポジトリには 2 つのビルド方法があります。

```mermaid
flowchart LR
    subgraph Local["ローカル（make）"]
        M[Makefile] --> V1["bin/get_version_local.sh clique<br/>→ config/version.dtsi"]
        M --> DB["docker/podman build<br/>(Dockerfile → イメージ zmk)"]
        M --> DR["docker/podman run<br/>config を読み取り専用マウント"]
        DR --> BS["bin/build.sh（コンテナ内）"]
        BS --> FW["firmware/*-left-clique.uf2<br/>firmware/*-right-clique.uf2"]
        M --> GC["git checkout config/version.dtsi"]
    end
    subgraph CI["GitHub Actions"]
        P[push / PR / 手動] --> J1["Build (Legacy)"]
        P --> J2["Build (Clique)"]
        J1 --> A1["artifact: firmware-no-clique"]
        J2 --> A2["artifact: firmware-clique"]
    end
```

どちらも **同じベースイメージ `zmkfirmware/zmk-build-arm:stable`** の中で `west` を実行します。

---

## 2. Dockerfile

[Dockerfile](../../Dockerfile):

```dockerfile
FROM docker.io/zmkfirmware/zmk-build-arm:stable

WORKDIR /app

COPY config/west.yml config/west.yml

# West Init
RUN west init -l config
# West Update
RUN west update
# West Zephyr export
RUN west zephyr-export

COPY bin/build.sh ./

CMD ["./build.sh"]
```

| 行 | 命令 | 説明 |
|----|------|------|
| 1 | `FROM ...zmk-build-arm:stable` | ZMK 公式のビルド用イメージ。Ubuntu ベースで、Zephyr のビルドに必要な apt パッケージ、Python 依存（west など）、Zephyr SDK の ARM ツールチェーン（`arm-zephyr-eabi-gcc`）、CMake、Ninja、DTC などを含む（[zmk-docker の README](https://github.com/zmkfirmware/zmk-docker)） |
| 3 | `WORKDIR /app` | 以降の作業ディレクトリ。west ワークスペースのトップになる |
| 5 | `COPY config/west.yml config/west.yml` | **`west.yml` だけ** をコピー |
| 8 | `RUN west init -l config` | `/app/config` をマニフェストリポジトリとしてワークスペースを初期化 |
| 10 | `RUN west update` | ZMK フォーク、Zephyr、モジュールをダウンロード（数百 MB） |
| 12 | `RUN west zephyr-export` | Zephyr の CMake パッケージを登録 |
| 14 | `COPY bin/build.sh ./` | ビルドスクリプトを `/app/build.sh` に配置 |
| 16 | `CMD ["./build.sh"]` | `docker run` 時の既定コマンド |

### 2.1 レイヤーキャッシュの設計

Docker は命令ごとにレイヤーを作り、**入力が変わらなければ前回のレイヤーを再利用** します。

```text
FROM zmk-build-arm:stable          ← ベースイメージが更新されない限りキャッシュ
WORKDIR /app                       ← キャッシュ
COPY config/west.yml               ← west.yml の内容が同じならキャッシュ
RUN west init -l config            ← ↑が同じならキャッシュ
RUN west update                    ← ↑が同じならキャッシュ（数分かかる処理をスキップ）
RUN west zephyr-export             ← キャッシュ
COPY bin/build.sh                  ← build.sh を変えるとここから再実行
```

キーマップやボード定義（`config/` の他のファイル）はイメージに **コピーしません**。実行時にボリュームとしてマウントするため、キーマップを何度変更してもイメージの再ビルドは一瞬で終わります。

> ⚠️ 注意: `west.yml` の `revision` はブランチ名（`adv360-z3.5-2`）です。`west.yml` を変えない限り `west update` のレイヤーはキャッシュされるため、**ZMK フォーク側が更新されてもローカルのイメージには取り込まれません**。最新を取り込みたいときは `make clean_image` でイメージを削除するか、`docker build --no-cache` を使います。

### 2.2 `:stable` タグについて（要確認）

`:stable` は **動くタグ** で、指す中身は時期によって変わります。本稿執筆時点で Docker Hub の API を確認したところ、`zmkfirmware/zmk-build-arm` の `stable` タグは `4.1` / `4.1.0-0.16.9` タグと同じダイジェスト（Zephyr 4.1 向け、Zephyr SDK 0.16.9）を指していました。一方、このリポジトリが使う ZMK フォークは **Zephyr 3.5** ベースで、Zephyr 3.5 向けのイメージは `3.5`（`3.5.0-0.16.3`、SDK 0.16.3）タグとして提供されています。

| タグ | 想定 Zephyr | SDK | 備考 |
|------|------------|-----|------|
| `stable` | 時期により変わる（執筆時点で 4.1 と同一） | 同左 | Dockerfile と CI が使用 |
| `3.5` | 3.5.0 | 0.16.3 | このフォークの Zephyr バージョンに一致 |

新しい SDK でも Zephyr 3.5 をビルドできることは多いですが、Python パッケージのバージョン差などでビルドが失敗する可能性があります。ビルドが通らなくなった場合は、`Dockerfile` と `build.yml` の `:stable` を `:3.5` に固定することを検討してください（実際の互換性は **要確認**）。

---

## 3. Makefile

[Makefile](../../Makefile):

```makefile
DOCKER := $(shell { command -v podman || command -v docker; })
TIMESTAMP := $(shell date -u +"%Y%m%d%H%M")
COMMIT := $(shell git rev-parse --short HEAD 2>/dev/null)
ifeq ($(shell uname),Darwin)
SELINUX1 :=
SELINUX2 :=
else
SELINUX1 := :z
SELINUX2 := ,z
endif
```

| 行 | 変数 | 内容 |
|----|------|------|
| 1 | `DOCKER` | `podman` があればそれを、無ければ `docker` を使う（**Podman 優先**）。`command -v` はコマンドのフルパスを返す |
| 2 | `TIMESTAMP` | UTC の `YYYYMMDDHHMM`。成果物のファイル名に使う |
| 3 | `COMMIT` | 現在の HEAD の短縮ハッシュ。Git リポジトリでなければ空 |
| 4〜10 | `SELINUX1/2` | macOS 以外では SELinux 用のボリュームオプション `:z` / `,z` を付ける |

### 3.1 `all` ターゲット（両手ビルド）

```makefile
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

| 手順 | 説明 |
|------|------|
| `$(shell bin/get_version_local.sh clique ...)` | **ホスト側** で `config/version.dtsi` を生成（後述）。`$(shell)` はレシピ展開時に実行される |
| `build --tag zmk` | Dockerfile からイメージ `zmk` を作成（キャッシュが効けば数秒） |
| `run --rm` | 終了後にコンテナを削除（ビルドディレクトリ `build/` も消える） |
| `-it` | 対話端末を割り当てる（色付きログ、Ctrl+C で中断可能） |
| `--name zmk` | コンテナ名。同名のコンテナが残っているとエラーになる |
| `-v $(PWD)/firmware:/app/firmware:z` | 成果物の出力先。**書き込み可能** |
| `-v $(PWD)/config:/app/config:ro,z` | 設定ディレクトリを **読み取り専用** でマウント。イメージ内の `config/west.yml` を上書きする形になる |
| `-e TIMESTAMP / COMMIT` | ファイル名用の値をコンテナに渡す |
| `-e BUILD_RIGHT=true` | 右手もビルドする |
| `git checkout config/version.dtsi` | 生成した `version.dtsi` をコミット済みの状態に戻す（作業ツリーを汚さないため） |

> 💡 **SELinux の `:z`**: Fedora や RHEL などで SELinux が有効だと、コンテナはホストのファイルに通常アクセスできません。`:z` を付けると、Docker / Podman がそのディレクトリに「複数のコンテナで共有可能」なラベルを付け直し、アクセスできるようになります。SELinux が無効な Ubuntu や WSL2 では単に無視されます。macOS の Docker Desktop ではエラーになるため外しています。

### 3.2 `left` ターゲット

`all` と同じですが `-e BUILD_RIGHT=false` で、左手だけをビルドします。キーマップの変更はセントラル（左手）にだけ影響するため、**キーマップを変更しただけなら `make left` で十分** です（[Step 15](step15_split_architecture.md)）。

### 3.3 `clean*` ターゲット

| ターゲット | 処理 |
|-----------|------|
| `clean_firmware` | `rm -f firmware/*.uf2` |
| `clean_image` | `zmk` イメージとベースイメージ `zmk-build-arm:stable` を削除 |
| `clean` | 上の 2 つ |

`firmware/` には `.gitkeep` だけがコミットされ、`.gitignore` に `/firmware/*.uf2` があるため、成果物は Git の管理対象外です。

---

## 4. `bin/build.sh`（コンテナ内）

[bin/build.sh](../../bin/build.sh):

```bash
#!/usr/bin/env bash

set -eu

PWD=$(pwd)
TIMESTAMP="${TIMESTAMP:-$(date -u +"%Y%m%d%H%M")}"
COMMIT="${COMMIT:-$(echo xxxxxx)}"

# West Build (left)
west build -s zmk/app -p -d build/left -b adv360_left -S studio-rpc-usb-uart -- -DZMK_CONFIG="${PWD}/config" -DCONFIG_ZMK_STUDIO=y
# Adv360 Left Kconfig file
grep -vE '(^#|^$)' build/left/zephyr/.config
# Rename zmk.uf2
cp build/left/zephyr/zmk.uf2 "./firmware/${TIMESTAMP}-${COMMIT}-left-clique.uf2"

# Build right side if selected
if [ "${BUILD_RIGHT}" = true ]; then
    # West Build (right)
    west build -s zmk/app -p -d build/right -b adv360_right -- -DZMK_CONFIG="${PWD}/config"
    # Adv360 Right Kconfig file
    grep -vE '(^#|^$)' build/right/zephyr/.config
    # Rename zmk.uf2
    cp build/right/zephyr/zmk.uf2 "./firmware/${TIMESTAMP}-${COMMIT}-right-clique.uf2"
fi
```

| 行 | 説明 |
|----|------|
| `set -eu` | `-e`: コマンドが失敗したら即終了。`-u`: 未定義変数の参照をエラーにする（`BUILD_RIGHT` を渡さずに実行すると 17 行目でエラーになる） |
| `TIMESTAMP` / `COMMIT` | 環境変数が無ければ、それぞれ現在時刻と `xxxxxx` を使う（コンテナ内には `.git` が無いため） |
| 左手ビルド | `-p`（pristine）、スニペット、`CONFIG_ZMK_STUDIO=y` 付き（[Step 08](step08_west_build_system.md)） |
| `grep -vE '(^#\|^$)'` | `.config` からコメントと空行を除いて表示（**ビルドログで設定を確認するため**） |
| `cp ...` | `firmware/`（ホストのディレクトリ）に名前を付けてコピー |
| 右手ビルド | スニペットも Studio も無し。ただしファイル名は `-right-clique.uf2` |

> 💡 右手のファイル名に `clique` と付いていますが、右手のビルド内容は CI の Legacy ジョブの右手と同じです。ZMK Studio はセントラル（左手）にだけ組み込まれます。

---

## 5. バージョンマクロ（`Mod` + `V`）

### 5.1 仕組み

```mermaid
sequenceDiagram
    participant H as ホスト / CI
    participant GV as bin/get_version*.sh
    participant VD as config/version.dtsi
    participant KM as config/adv360.keymap
    participant FW as ファームウェア
    H->>GV: 実行（branch, commit, clique）
    GV->>VD: #define VERSION_MACRO + macro_ver ノードを書き出し
    KM->>VD: behaviors { #include "version.dtsi" }
    KM->>KM: layer_mod の V の位置に &macro_ver
    H->>FW: west build（DT として取り込み）
    Note over FW: Mod + V を押すと macro_ver が<br/>キーを順にタップして文字列を入力
```

`config/adv360.keymap` の 12 行目で `behaviors` ノードの中に `version.dtsi` が include され、`layer_mod`（72 行目）の `V` の位置に `&macro_ver` が割り当てられています。

### 5.2 `bin/get_version.sh` と `bin/get_version_local.sh`

| スクリプト | 引数 | 使用者 |
|-----------|------|--------|
| [get_version.sh](../../bin/get_version.sh) | `$1` = ブランチ（省略時は git から）、`$2` = コミット（同）、`$3` = clique（省略時 `"."`） | CI |
| [get_version_local.sh](../../bin/get_version_local.sh) | `$1` = clique（省略時 `"."`）。ブランチとコミットは常に git から | Makefile |

処理内容（両者共通）:

1. `date -u +"%Y%m%d"`（UTC の日付）、ブランチ名の **先頭 4 文字**、短縮コミットハッシュを取得。
2. `transform_char` で 1 文字ずつ ZMK のバインディングに変換。
   - 英字 → `<&kp 大文字>`（例: `f` → `<&kp F>`）
   - 数字 → `<&kp N数字>`（例: `2` → `<&kp N2>`）
   - `.` → `<&kp DOT>`
   - それ以外（`-`、`/`、`_` など） → **出力しない**
3. 日付・ブランチ・コミット・clique を `<&kp MINUS>` で区切り、最後に `<&kp RET>` を付ける。
4. `config/version.dtsi` を上書き生成。

生成例（コミット済みの [config/version.dtsi](../../config/version.dtsi)）:

```dts
#define VERSION_MACRO
macro_ver: macro_ver {
compatible = "zmk,behavior-macro";
#binding-cells = <0>;
bindings = <&kp N2>, <&kp N0>, <&kp N2>, <&kp N5>, <&kp N0>, <&kp N6>, <&kp N0>, <&kp N7>, <&kp MINUS>, <&kp V>, <&kp N3>, <&kp DOT>, <&kp N0>, <&kp MINUS>, <&kp F>, <&kp N6>, <&kp N5>, <&kp E>, <&kp N8>, <&kp A>, <&kp N8>, <&kp MINUS>, <&kp C>, <&kp L>, <&kp I>, <&kp Q>, <&kp U>, <&kp E>, <&kp RET>;
};
```

これは `20250607` - `V3.0`（ブランチ `V3.0-Japanese` の先頭 4 文字）- `F65E8A8` - `CLIQUE` + Enter を表します。

> 💡 `&kp F` は Shift なしで F キーを押すだけなので、ホストには **小文字** で入力されます（実際の表示は `20250607-v3.0-f65e8a8-clique`。Caps Lock 中は大文字）。`MINUS`（HID 0x2D）と `DOT` は JIS 配列でもそれぞれ `-` と `.` になるため、日本語配列のホストでも正しく表示されます。

> 💡 `#define VERSION_MACRO` は、このリポジトリ内では参照されていません（外部ツールが「バージョンマクロがある」ことを判定するための目印と **推定** されます）。

### 5.3 なぜ `git checkout` で戻すのか

`version.dtsi` はビルドのたびに日付とコミットが変わります。戻さないと、ビルドするたびに Git の差分が発生してしまいます。

> ⚠️ 注意: ビルドが失敗すると `make` はそこで止まり、最後の `git checkout config/version.dtsi` は **実行されません**。`git status` で `config/version.dtsi` が変更済みになっていたら、`git checkout config/version.dtsi` で戻してください。

---

## 6. GitHub Actions（`.github/workflows/build.yml`）

[.github/workflows/build.yml](../../.github/workflows/build.yml) には 2 つのジョブがあり、**並列** に実行されます。

### 6.1 トリガー

```yaml
on: [push, pull_request, workflow_dispatch]
```

- `push`: どのブランチへの push でも実行
- `pull_request`: PR の作成・更新時
- `workflow_dispatch`: Actions 画面からの手動実行

### 6.2 ジョブ構成

| 項目 | `build`（Build (Legacy)） | `build-clique`（Build (Clique)） |
|------|--------------------------|----------------------------------|
| ランナー | `ubuntu-latest` | `ubuntu-latest` |
| コンテナ | `zmkfirmware/zmk-build-arm:stable` | 同左 |
| バージョン | `get_version.sh $branch_name $commit`（clique = `.`） | `get_version.sh $branch_name $commit clique` |
| 左手ビルド | スニペット無し、Studio 無し | `-S studio-rpc-usb-uart`、`-DCONFIG_ZMK_STUDIO=y` |
| 右手ビルド | 同一 | 同一 |
| 成果物名 | `firmware-no-clique` | `firmware-clique` |
| ファイル名 | `<timestamp>-<commit>-left.uf2` / `-right.uf2` | 同左（`clique` は付かない） |

「Clique」は ZMK Studio 対応版を指す、このリポジトリ（Kinesis）での呼び名です（名前の由来は **未公開**）。Legacy の左手は ZMK Studio 非対応で、`Mod + V` の出力も末尾が `-.`（clique の代わりに `.`）になります。

### 6.3 ステップの詳細

**Get version data**:

```bash
timestamp=$(date +"%Y%m%d%H%M")
commit=$(echo "${{ github.sha }}" | cut -c1-7)
file_prefix=$timestamp-$commit
branch_name=$(echo "${{ github.ref }}" | awk -F'/' '{print $3}' | cut -c1-4)
echo "file_prefix=$file_prefix" >> $GITHUB_OUTPUT
bin/get_version.sh $branch_name $commit
```

| 変数 | 例 | 注意点 |
|------|----|-------|
| `timestamp` | `202506071230` | `-u` が無いが、GitHub のランナーは UTC |
| `commit` | `f65e8a8` | `github.sha` の先頭 7 文字 |
| `branch_name` | `V3.0` | `refs/heads/V3.0-Japanese` の 3 番目の要素の先頭 4 文字。PR では `refs/pull/123/merge` → `123`。`feature/foo` のようにスラッシュを含むブランチは `feat` になる |
| `$GITHUB_OUTPUT` | — | 後続ステップから `steps.get_info.outputs.file_prefix` で参照 |

**Cache west modules**:

```yaml
- name: Cache west modules
  uses: actions/cache@v5
  env:
    cache-name: cache-zephyr-modules
  with:
    path: |
      modules/
      tools/
      zephyr/
      bootloader/
      zmk/
    key: ${{ runner.os }}-build-${{ env.cache-name }}-${{ hashFiles('config/west.yml') }}
    restore-keys: |
      ${{ runner.os }}-build-${{ env.cache-name }}-
      ${{ runner.os }}-build-
      ${{ runner.os }}-
```

- キャッシュキーは `config/west.yml` のハッシュ。**`west.yml` を変更すると新しいキャッシュ** が作られます。
- 完全一致が無い場合は `restore-keys` の前方一致で古いキャッシュを復元し、その後の `west update` で差分だけ更新します。
- Docker のレイヤーキャッシュと同じく、ブランチ名の `revision` は `west.yml` が変わらないとキーが変わりません。ただし CI では毎回 `west update` が実行されるため、**ZMK フォークの最新コミットは CI では取り込まれます**（キャッシュは高速化のためだけ）。

**West Init / Update / Zephyr export / Build**:

```yaml
- run: west init -l config
- run: west update
- run: west zephyr-export
- run: west build -s zmk/app -d build/left -b adv360_left -- -DZMK_CONFIG="${GITHUB_WORKSPACE}/config"
```

CI では `-p` を付けていませんが、毎回新しいランナーで `build/` はキャッシュされないため、実質的に pristine ビルドです。

**Archive**: `actions/upload-artifact@v7` で 2 つの `.uf2` を ZIP にまとめて保存します。Actions の実行結果ページの「Artifacts」からダウンロードできます。

### 6.4 CI の使い方

1. GitHub でこのリポジトリをフォークする。
2. フォークの「Actions」タブでワークフローを有効にする。
3. `config/adv360.keymap` などを編集して push する。
4. Actions の実行が完了したら `firmware-clique`（通常はこちら）をダウンロードし、ZIP を展開する。
5. `*-left.uf2` を左手に、`*-right.uf2` を右手に書き込む（[Step 19](step19_bootloader_flashing.md)）。

---

## 7. ローカルと CI の比較

| 項目 | ローカル（`make`） | CI Legacy | CI Clique |
|------|------------------|-----------|-----------|
| 実行環境 | ローカルの Docker / Podman | GitHub ランナー + コンテナ | 同左 |
| ベースイメージ | `zmk-build-arm:stable`（**ローカルに残っている版**） | `:stable`（実行時に取得） | 同左 |
| ZMK フォークの更新 | イメージ再作成まで取り込まれない | 毎回 `west update` | 同左 |
| バージョン生成 | `get_version_local.sh clique` | `get_version.sh <ref> <sha>` | `get_version.sh <ref> <sha> clique` |
| ブランチ名 | ローカルの現在のブランチ | `github.ref` の 3 番目の要素 | 同左 |
| 左手 ZMK Studio | **有効** | 無効 | 有効 |
| pristine | `-p` 指定 | 新規ランナー | 新規ランナー |
| 右手ビルド | `make` のみ（`make left` は左だけ） | 常に | 常に |
| ファイル名 | `<ts>-<commit>-left-clique.uf2` | `<ts>-<commit>-left.uf2` | `<ts>-<commit>-left.uf2` |
| 出力先 | `firmware/` | Artifacts `firmware-no-clique` | Artifacts `firmware-clique` |
| `version.dtsi` | 生成後に `git checkout` で戻す | ランナー上で生成（破棄） | 同左 |

> ⚠️ 注意: ローカルでは **常に Clique 版（Studio 有効）** がビルドされます。Legacy 版が必要な場合は、`bin/build.sh` の左手ビルドから `-S studio-rpc-usb-uart` と `-DCONFIG_ZMK_STUDIO=y` を外します（ただし `build.sh` を変えるとイメージの最後のレイヤーが再作成されます）。

---

## 8. Windows（WSL2）でのビルド

[README_JA.md](../../README_JA.md) の手順を、仕組みと合わせて整理します。

```mermaid
flowchart LR
    W["Windows"] --> DD["Docker Desktop<br/>(WSL2 バックエンド)"]
    W --> WSL["WSL2 Ubuntu"]
    WSL -->|"make"| DC["docker CLI"]
    DC -->|"WSL 統合"| DD
    DD --> C["コンテナ zmk<br/>/app/config ← リポジトリの config"]
```

### 8.1 手順

```powershell
# PowerShell（管理者）
wsl --install
```

1. Docker Desktop をインストールし、「Settings → Resources → WSL Integration」で使用する Ubuntu ディストリビューションを有効にする。
2. WSL2 の Ubuntu で:

   ```bash
   sudo apt-get update
   sudo apt-get install make git
   cd ~
   git clone https://github.com/<あなたのユーザー名>/Adv360-Pro-ZMK-Japanese.git
   cd Adv360-Pro-ZMK-Japanese
   make
   ```

3. 成果物は `firmware/` に出力されます。Windows のエクスプローラーからは `\\wsl$\Ubuntu\home\<ユーザー>\Adv360-Pro-ZMK-Japanese\firmware` で開けます。

### 8.2 `/mnt/c` と WSL 内ファイルシステムの違い

README にあるとおり、`/mnt/c/...`（Windows の C ドライブ）上のリポジトリでもビルドできます。ただし、

- `/mnt/c` は 9P プロトコル経由のアクセスのため、ファイル I/O が遅くなります（ボリュームマウントも遅くなります）。
- Windows 側の Git で clone すると、`core.autocrlf=true` の設定により `.sh` ファイルが **CRLF 改行** になることがあり、コンテナ内で `/usr/bin/env: 'bash\r': No such file or directory` のようなエラーが出ます。

可能であれば **WSL 内のファイルシステム（`~/`）に WSL 内の git で clone** するのが確実です。

---

## 9. トラブルシューティング

| 症状 | 原因 | 対処 |
|------|------|------|
| `make: podman: command not found` や `docker: command not found` | どちらも未インストール、または PATH に無い | Docker Desktop の WSL 統合を確認。`command -v docker` で確認 |
| `permission denied while trying to connect to the Docker daemon socket` | ユーザーが `docker` グループに無い（Linux） | `sudo usermod -aG docker $USER` 後に再ログイン |
| `the input device is not a TTY` | `-it` を非対話環境（スクリプト、CI など）で実行 | 対話端末から実行するか、Makefile をコピーして `-it` を外したものを使う |
| `The container name "/zmk" is already in use` | 前回のコンテナが残っている | `docker rm -f zmk` |
| `bash\r: No such file or directory` | スクリプトが CRLF 改行 | WSL 内で clone し直す、または `git config core.autocrlf input` 後に再チェックアウト |
| マウントしたファイルが見えない（Fedora など） | SELinux | Makefile は `:z` を付けているので通常は問題ない。自分で `docker run` するときも `:z` を付ける |
| パスに空白を含むとマウントに失敗 | `$(PWD)` がクォートされていない | 空白を含まないパスに clone する |
| `west update` が失敗 / 遅い | ネットワーク、GitHub のレート制限 | 再実行。プロキシ環境では Docker のプロキシ設定 |
| ディスク不足 | イメージとビルド成果物（数 GB） | `make clean_image`、`docker system prune` |
| メモリ不足でコンパイラが落ちる | Docker / WSL のメモリ制限 | Docker Desktop または `.wslconfig` で 4GB 以上を割り当て |
| Kconfig の警告 `... was assigned the value 'y' but got the value 'n'` | 依存関係が満たされない（右手の `ZMK_USB` など） | 多くは想定どおり（[Step 07](step07_zephyr_kconfig.md)）。自分で追加した設定なら依存を確認 |
| `Failed to locate keymap file!` | キーマップのファイル名がボード名と合わない | `config/adv360_left.keymap` の存在を確認（[Step 08](step08_west_build_system.md)） |
| DT のエラー（`parse error`、`undefined node label`） | キーマップの構文エラー、存在しないビヘイビア | エラー行番号は `zephyr.dts.pre` 基準のことがある。`build/left/zephyr/zephyr.dts.pre` を確認 |
| ビルド後 `config/version.dtsi` が変更済み | ビルド失敗で `git checkout` が実行されなかった | `git checkout config/version.dtsi` |
| 最新の ZMK フォークの修正が入らない（ローカル） | Docker レイヤーキャッシュ | `make clean_image` 後に `make` |
| 突然ビルドが失敗し始めた（設定は変えていない） | `:stable` イメージや ZMK フォークのブランチが更新された | CI のログで差分を確認。必要ならイメージを `:3.5` に固定、`revision` をコミットハッシュに固定（**要確認**） |
| 書き込んだら設定が初期化されない / 挙動がおかしい | 古い設定（NVS）が残っている | リポジトリ直下の `settings-reset.uf2` を書き込んで設定を消去（[Step 16](step16_storage_nvs_settings.md)、[Step 19](step19_bootloader_flashing.md)） |

---

## 10. ハンズオン

### 10.1 Docker のレイヤーキャッシュを観察する

```bash
docker build --tag zmk --file Dockerfile .      # 1 回目: west update に数分
docker build --tag zmk --file Dockerfile .      # 2 回目: すべて CACHED
docker history zmk | head -12                    # レイヤー一覧とサイズ
```

`config/adv360.keymap` を編集してから再度 `docker build` し、**キャッシュが無効にならない** ことを確認してください。

### 10.2 コンテナ内で手動ビルドする

```bash
docker run --rm -it -v "$PWD/config:/app/config:ro" -v "$PWD/firmware:/app/firmware" zmk bash
# コンテナ内
west build -s zmk/app -p -d build/left -b adv360_left -- -DZMK_CONFIG=/app/config
ls -la build/left/zephyr/zmk.*
cp build/left/zephyr/zmk.uf2 firmware/manual-left-legacy.uf2
exit
```

これで Legacy 版（Studio 無し）の左手ファームウェアをローカルで作れます。

### 10.3 バージョンマクロを生成してみる

```bash
bin/get_version.sh test 1234abc clique
cat config/version.dtsi
git checkout config/version.dtsi     # 必ず戻す
```

ブランチ名に `feature/x-1` を渡すと何文字目まで、どの文字が出力されるか予想してから試してください（`cut -c1-4` は呼び出し側の処理なので、スクリプトに直接渡すと全文字が変換されます）。

### 10.4 CI のログを読む

GitHub の Actions タブで最新の実行を開き、次を確認してください。

- `Cache west modules` のステップで `Cache restored from key: ...` が表示されているか
- `Adv360 Left Kconfig file` のステップで `CONFIG_ZMK_STUDIO=y` が **Clique にだけ** あるか
- Artifacts に `firmware-clique` と `firmware-no-clique` の 2 つがあるか

---

## 11. 理解度チェック

**Q1.** Dockerfile が `config/` 全体ではなく `config/west.yml` だけをコピーしているのはなぜですか？

<details><summary>解答</summary>

Docker のレイヤーキャッシュを有効に使うためです。`west update`（数分かかる）のレイヤーは、その前の `COPY` の入力（`west.yml`）が変わらない限り再利用されます。キーマップなど頻繁に変わるファイルはイメージに入れず、実行時に `-v $(PWD)/config:/app/config:ro` でマウントします。

</details>

**Q2.** `make` を実行してもビルドに失敗した場合、作業ツリーに何が残りますか？その理由も答えてください。

<details><summary>解答</summary>

`config/version.dtsi` が変更されたまま残ります。`get_version_local.sh` がホスト側でこのファイルを書き換えた後、`docker run` が失敗すると `make` はレシピの実行を中止するため、最後の `git checkout config/version.dtsi` が実行されないからです。

</details>

**Q3.** CI の Legacy ジョブと Clique ジョブで、成果物の左手ファームウェアにはどのような違いがありますか？右手はどうですか？

<details><summary>解答</summary>

Clique の左手は `-S studio-rpc-usb-uart` と `-DCONFIG_ZMK_STUDIO=y` でビルドされ、ZMK Studio（USB シリアル経由の RPC、全ビヘイビアの保持など）が有効です。また `Mod + V` の出力の末尾が `clique` になります（Legacy は `.`）。右手は両ジョブとも同じコマンドでビルドされるため、違いはありません。

</details>

**Q4.** CI のキャッシュキーに `hashFiles('config/west.yml')` を使う利点と、`revision` がブランチ名であることによる注意点を説明してください。

<details><summary>解答</summary>

`west.yml` が変わる（＝取得するリポジトリや revision が変わる）ときだけ新しいキャッシュが作られるため、無駄な再ダウンロードを避けられます。ただし `revision` がブランチ名だと、フォークのブランチが進んでも `west.yml` は変わらないので、キャッシュキーも変わりません。CI では毎回 `west update` を実行するため最新コミットは取り込まれますが、キャッシュ内容は古いままで差分の取得が毎回発生します。

</details>

**Q5.** Fedora の Linux で `-v $(PWD)/config:/app/config:ro` だけを指定（`,z` なし）してコンテナを起動すると、何が起こる可能性がありますか？

<details><summary>解答</summary>

SELinux が有効な環境では、コンテナプロセスがホストのファイルにアクセスする権限が無く、`config/` の中身を読めずにビルドが失敗する（Permission denied）可能性があります。`:z`（または `,z`）を付けると Docker / Podman が共有用の SELinux ラベルを付け直し、アクセスできるようになります。

</details>

---

## 12. 参考資料

- zmk-docker（ビルドイメージ）: <https://github.com/zmkfirmware/zmk-docker>
- Docker Hub `zmkfirmware/zmk-build-arm`: <https://hub.docker.com/r/zmkfirmware/zmk-build-arm/tags>
- ZMK ローカルツールチェーン（Docker）: <https://zmk.dev/docs/development/local-toolchain/setup/container>
- Docker Desktop の WSL2 バックエンド: <https://docs.docker.com/desktop/features/wsl/>
- Docker ボリュームと SELinux ラベル: <https://docs.docker.com/engine/storage/bind-mounts/#configure-the-selinux-label>
- GitHub Actions のキャッシュ: <https://docs.github.com/ja/actions/writing-workflows/choosing-what-your-workflow-does/caching-dependencies-to-speed-up-workflows>
- GitHub Actions の成果物: <https://docs.github.com/ja/actions/writing-workflows/choosing-what-your-workflow-does/storing-and-sharing-data-from-a-workflow>
- このリポジトリ: [Dockerfile](../../Dockerfile)、[Makefile](../../Makefile)、[bin/](../../bin/)、[.github/workflows/build.yml](../../.github/workflows/build.yml)、[README_JA.md](../../README_JA.md)

---

## 次のステップ

ファームウェアをビルドする環境が整いました。次はいよいよ ZMK ファームウェア本体の中身に入り、イベント駆動アーキテクチャの全体像を学びます。

👉 [Step 10: ZMK アーキテクチャ](step10_zmk_architecture.md)
