# SnapStream

SnapStream は、btrfs サブボリュームのスナップショット取得・保持・バックアップ(send/receive)を  
Time Machine 風のポリシーベースで自動化するためのシェルスクリプト群です。

- ローカル btrfs ボリューム上に、時系列のスナップショットを作成
- ポリシーファイルに基づき、古いスナップショットを間引き
- 複数のバックアップ先(USB/NASなど)に対して btrfs send/receive で転送
- 「共通親」スナップショットを自動的に選んで増分送信
- どのスナップショットを残すべきか `keep-list` で可視化

## 目次

1. [インストール構成](#インストール構成)
2. [設定ファイル構成](#設定ファイル構成)
3. [サブコマンド概要](#サブコマンド概要)
4. [スナップショットポリシー](#スナップショットポリシー)
5. [ログとデバッグ](#ログとデバッグ)
6. [使用例](#使用例)
7. [systemd 連携例](#systemd-連携例)
8. [注意点](#注意点)

---

## インストール構成

SnapStream は `/usr/local` 配下に以下のように配置する想定です。

- stow を使う場合:

  ```text
  /usr/local/stow/snapstream-1.0/
    bin/snapstream
    libexec/snapstream/
      snapstream-snapshot
      snapstream-send
      snapstream-retain
      snapstream-keep-list
      snapstream-init
    etc/snapstream/
      config/...
      policy/...
      keep/...
  ```

- stow を使わない場合は、適宜:

  ```text
  /usr/local/bin/snapstream
  /usr/local/libexec/snapstream/...
  /usr/local/etc/snapstream/config/...
  /usr/local/etc/snapstream/policy/...
  /usr/local/etc/snapstream/keep/...
  /usr/local/var/lib/snapstream/state/...
  ```

などにコピーして利用できます。

### `bin/snapstream` ラッパー

`bin/snapstream` は単なるラッパーで、サブコマンドを `libexec/snapstream/` の実体にディスパッチします。

```bash
snapstream snapshot ...
snapstream send ...
snapstream retain ...
snapstream keep-list ...
snapstream init ...
```

`PREFIX=/usr/local` 前提で `PREFIX/libexec/snapstream` を見に行くため、  
stow で `/usr/local/stow/snapstream-*/bin/snapstream` を `/usr/local/bin/` にシンボリックリンクする構成がシンプルです。

---

## 設定ファイル構成

### 共通設定: `snapstream.conf`

```bash
# /usr/local/etc/snapstream/config/snapstream.conf

TOP_MNT="/mnt/admin/kitaomiya"  # btrfs をマウントしているトップレベル
SNAP_ROOT="@snapshots"          # スナップショットをぶら下げるルートサブボリューム名

SERIES_LIST="opt home"          # 管理するシリーズ一覧
SERIES_DEFAULT="opt"            # デフォルトシリーズ
```

### シリーズ別設定: `series-*.conf`

```bash
# /usr/local/etc/snapstream/config/series-opt.conf

SERIES="opt"
SRC_SUBVOL="@opt"   # スナップショット元となるサブボリューム
SNAP_DIR_LOCAL="/mnt/admin/kitaomiya/@snapshots/opt"

# 手動 keep ファイル
KEEP_FILE="/usr/local/etc/snapstream/keep/opt.keep"
```

例:

```bash
# /usr/local/etc/snapstream/config/series-home.conf

SERIES="home"
SRC_SUBVOL="@home"
SNAP_DIR_LOCAL="/mnt/admin/kitaomiya/@snapshots/home"
KEEP_FILE="/usr/local/etc/snapstream/keep/home.keep"
```

### retain 用設定: `retain.conf`

```bash
# /usr/local/etc/snapstream/config/retain.conf

STATE_DIR="/usr/local/var/lib/snapstream/state"
KEEP_FILE_DEFAULT=""        # シリーズごとの KEEP_FILE が未設定の場合のデフォルト
KEEP_MIN=3                  # 最低保持数
POLICY_DIR="/usr/local/etc/snapstream/policy"
```

### send 用設定: `send.conf`

```bash
# /usr/local/etc/snapstream/config/send.conf

# 例:
# DEFAULT_TARGET="/mnt/backup"
# BACKUP_ID="usb-backup-1"
```

※ 実際にはシリーズごと、バックアップ先ごとに `BACKUP_ID` や state ファイルを使い分ける構成を想定しています。

---

## サブコマンド概要

### `snapstream init`

ディレクトリ構造を初期化します。

- ベース初期化:

  ```bash
  sudo snapstream init
  ```

  - `TOP_MNT` 直下に `@snapshots` 等を作成
  - `STATE_DIR` や `keep` ディレクトリを作成

- シリーズ別初期化（必要な場合）:

  ```bash
  sudo snapstream init series opt @opt
  ```

  ※ 現行版では主に `series-*.conf` 側でパスを指定する想定なので、
  `init` は最低限のディレクトリ作成に留めています。

---

### `snapstream snapshot`

指定されたシリーズのスナップショットを作成します。

```bash
snapstream snapshot [options]

Options:
  --series NAME       Snapshot series (default: SERIES_DEFAULT)
  --name NAME         Snapshot名 (デフォルト: YYYY-mm-ddTHHMMSS)
  --src-subvol PATH   ソースサブボリュームを強制指定
  --snap-dir DIR      スナップショット出力先を強制指定
  --dry-run           作成せずに計画のみ表示
  --quiet             タイムスタンプ付きログを抑制
  --verbose           通常情報ログを有効化
  --debug             DEBUG=1 と同等（詳細ログ + bash -x）
```

- スナップショットの実体は通常:

  ```text
  $TOP_MNT/@snapshots/opt/2025-02-10T120000
  ```

- デフォルトでは、タイムスタンプ付きログは出ません。
- `retain` 等とは異なり、「一覧表」のような標準出力はありません。

---

### `snapstream send`

ローカルスナップショットをバックアップ先に btrfs send/receive します。

```bash
snapstream send [options]

Options:
  --series NAME   スナップショットシリーズ
  --target PATH   バックアップ先のマウントポイント (例: /mnt/nas/backup)
  --dry-run       実際に送信せずコマンドのみ表示
  --quiet         タイムスタンプ付きログを抑制
  --verbose       通常ログ
  --debug         DEBUG=1 と同等
```

- ローカルスナップショット:  
  `SRC_DIR = $TOP_MNT/$SNAP_ROOT/$SERIES`
- バックアップ先:  
  `DST_DIR = $TARGET/$SERIES`
- `DST_DIR` に既に存在する最新の共通スナップショットを探し、
  - 共通親があれば `btrfs send -p parent latest | btrfs receive`
  - なければフル送信 `btrfs send latest | btrfs receive`

---

### `snapstream retain`

ポリシーファイルにしたがって古いスナップショットを間引きます。

```bash
snapstream retain [options]

Options:
  --series NAME      対象シリーズ
  --snap-dir PATH    スナップショットディレクトリを明示指定
  --policy-file FILE ポリシーファイルを固定指定
  --dry-run          削除せずに計画のみ表示 (デフォルト)
  --quiet            タイムスタンプ付きログ抑制
  --verbose          通常ログ
  --debug            DEBUG=1 と同等
```

- 実際の削除は `DRY_RUN=0` または `--dry-run` を付けない場合のみ行われます。
- 「どれを残してどれを削除するか」の一覧は、ログレベルに関係なく常に表示されます。

---

### `snapstream keep-list`

どのスナップショットが「削除禁止」として保護されるかを一覧表示します。

```bash
snapstream keep-list [options]

Options:
  --series NAME   対象シリーズ
  --snap-dir DIR  スナップショットディレクトリを明示指定
  --quiet         タイムスタンプ付きログを抑制
  --verbose       通常ログ
  --debug         DEBUG=1 と同等
```

- 手動 keep ファイル (`KEEP_FILE` / `KEEP_FILE_DEFAULT`)
- state ファイル (`STATE_DIR/series.BACKUP_ID.last_common` 等)

を両方読み取り、スナップショット一覧と共に「KEEP 理由」を表示します。

---

## スナップショットポリシー

### ポリシーファイルの場所と優先順位

`retain` は以下の優先順位でポリシーファイルを探します:

1. `--policy-file` オプションで指定されたパス
2. `POLICY_DIR/${fs_uuid}.${series}.policy`
3. `POLICY_DIR/${fs_uuid}.policy`
4. `POLICY_DIR/${series}.policy`
5. `POLICY_DIR/snapstream.policy`

`fs_uuid` は `SNAP_DIR` が属する btrfs ファイルシステムの UUID です。

### ポリシーファイル例

```bash
# /usr/local/etc/snapstream/policy/snapstream.policy
# コメントは # から行末まで

# 直近24時間は 1時間ごと
EVERY="1h"   FOR="24h"

# 2週間までは 1日ごと
EVERY="1d"   FOR="14d"

# 8週間までは 1週間ごと
EVERY="1w"   FOR="8w"

# 2年までは 1ヶ月ごと
EVERY="1mth" FOR="24mth"

# それ以降は 1年ごと (実質無期限)
EVERY="1y"   FOR="forever"
```

`EVERY` / `FOR` で、「この期間の中では、この間隔を目安にスナップショットを残す」という意味です。

- 実際には「理想的な時刻グリッド」に近いスナップショットを選びます。
- その結果、古い方から新しい方へ、間隔が極端に広くなりすぎないよう調整されます。

---

## ログとデバッグ

ここからが今回の修正ポイントです 🔧  

SnapStream のサブコマンドは、**2種類の出力**を行います:

1. **人間向けレポート / 一覧**（標準出力）
   - `retain` の「Keep/Deleting 一覧」
   - `keep-list` の「KEEP 理由付き一覧」
   - これらは **ログレベルに関係なく常に表示** されます。
2. **タイムスタンプ付きログ**（標準出力 or 標準エラー）
   - `[YYYY-MM-DD hh:mm:ss [snapstream-XXX] ...]` の行
   - これは環境変数・オプションで ON/OFF できます。

### 共通仕様

サポートされるサブコマンド:

- `snapstream snapshot`
- `snapstream send`
- `snapstream retain`
- `snapstream keep-list`

#### 環境変数

- `DEBUG=1`  
  - **最優先**のデバッグモード。
  - 対象コマンドで:
    - すべての `log_info` / `log_debug` が必ず出力されます。
    - さらに `bash` の `set -x` が有効になり、コマンドトレースも表示されます。
  - 例:

    ```bash
    sudo DEBUG=1 snapstream snapshot --series opt --dry-run 2>&1 | tee /tmp/snap-snapshot-debug.log
    sudo DEBUG=1 snapstream retain --series opt --dry-run 2>&1 | tee /tmp/snap-retain-debug.log
    ```

- `SNAPSTREAM_LOG_LEVEL`  
  - DEBUG=0 の場合に、ログの詳細度を制御します。

  | 値 | 意味                         |
  |----|------------------------------|
  | 0  | ログを出さない（エラー除く） |
  | 1  | info ログを出す              |
  | 2  | info + debug ログを出す      |

  例:

  ```bash
  # info ログを有効にする
  sudo SNAPSTREAM_LOG_LEVEL=1 snapstream send --series opt --target /mnt/backup --dry-run

  # info + debug ログ
  sudo SNAPSTREAM_LOG_LEVEL=2 snapstream snapshot --series opt --dry-run
  ```

> **重要:** `DEBUG=1` が指定されている場合、  
> `SNAPSTREAM_LOG_LEVEL` や `--quiet/--verbose/--debug` よりも優先され、  
> 常に最大レベルのログ + bash トレースが有効になります。

#### コマンドラインオプション

各サブコマンド共通で、次のオプションが追加されています:

- `--quiet`
  - `SNAPSTREAM_LOG_LEVEL=0` 相当  
  - タイムスタンプ付きログを抑制します（人間向けレポートは出ます）。
- `--verbose`
  - `SNAPSTREAM_LOG_LEVEL=1` 相当  
  - 通常の info ログを出力します。
- `--debug`
  - `DEBUG=1` & `SNAPSTREAM_LOG_LEVEL=2` 相当  
  - info + debug ログ + bashトレースを有効にします。

例:

```bash
# snapshot の動作を軽く確認（info ログだけ）
sudo snapstream snapshot --series opt --dry-run --verbose

# send の挙動を詳細に追跡
sudo snapstream send --series opt --target /mnt/nas/backup --dry-run --debug 2>&1 | tee /tmp/snap-send-debug.log
```

---

## 使用例

### 1. スナップショットの作成

```bash
# デフォルトシリーズ (SERIES_DEFAULT) のスナップショット
sudo snapstream snapshot

# 明示的にシリーズ指定
sudo snapstream snapshot --series opt

# dry-run で確認
sudo snapstream snapshot --series opt --dry-run --verbose
```

### 2. バックアップ(NAS/USB)への送信

```bash
# 例: /mnt/nas/kitaomiya-backup をターゲットに opt シリーズを送る
sudo snapstream send --series opt --target /mnt/nas/kitaomiya-backup

# dry-run で btrfs send/receive のコマンドラインだけ確認
sudo snapstream send --series opt --target /mnt/nas/kitaomiya-backup --dry-run --verbose
```

### 3. スナップショットの間引き（retain）

```bash
# ポリシーに基づく間引き計画を確認 (デフォルト DRY_RUN=1)
sudo snapstream retain --series opt

# ログ付きで確認
sudo snapstream retain --series opt --dry-run --verbose

# 本当に削除を適用する場合（慎重に！）
sudo DRY_RUN=0 snapstream retain --series opt --verbose
```

### 4. keep 状態の確認（keep-list）

```bash
# どのスナップショットが KEEP 対象か一覧を表示
sudo snapstream keep-list --series opt

# 詳細ログを見ながら確認
sudo DEBUG=1 snapstream keep-list --series opt 2>&1 | tee /tmp/snap-keep-list-debug.log
```

---

## systemd 連携例

### スナップショット取得タイマー

`/etc/systemd/system/snapstream-snapshot-opt.service`:

```ini
[Unit]
Description=SnapStream snapshot (opt)

[Service]
Type=oneshot
ExecStart=/usr/local/bin/snapstream snapshot --series opt
```

`/etc/systemd/system/snapstream-snapshot-opt.timer`:

```ini
[Unit]
Description=Hourly SnapStream snapshot (opt)

[Timer]
OnCalendar=hourly
Persistent=true

[Install]
WantedBy=timers.target
```

有効化:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now snapstream-snapshot-opt.timer
```

### retain の定期実行例

```ini
# /etc/systemd/system/snapstream-retain-opt.service
[Unit]
Description=SnapStream retain (opt)

[Service]
Type=oneshot
Environment=DRY_RUN=0
ExecStart=/usr/local/bin/snapstream retain --series opt
```

```ini
# /etc/systemd/system/snapstream-retain-opt.timer
[Unit]
Description=Daily SnapStream retain (opt)

[Timer]
OnCalendar=daily
Persistent=true

[Install]
WantedBy=timers.target
```

---

## 注意点

- **btrfs 専用**です。他のファイルシステムでは動作しません。
- `snapstream retain` はデフォルトで DRY-RUN ですが、  
  `DRY_RUN=0` を指定した場合は本当にサブボリュームを削除します。  
  必ず `--dry-run` で挙動を確認してから本番適用してください。
- send/receive の安全性は btrfs の挙動に依存します。  
  ネットワーク切断などに備え、バックアップ先の状態を定期的に `btrfs subvolume list` 等で確認することをおすすめします。

---

## まとめ

- 普段は `snapstream snapshot` と `snapstream retain` を systemd timer 等で自動実行
- バックアップ先が接続されたときだけ `snapstream send`
- 挙動が怪しいときは **とりあえず `DEBUG=1` を付けて実行** すれば詳細ログが必ず出る

という運用スタイルを想定しています。

