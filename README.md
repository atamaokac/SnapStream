# SnapStream
Time Machine-like snapshot management and multi-destination btrfs backup system  
for Linux (Ubuntu) using `btrfs send/receive`.

SnapStream は **単一系列のスナップショットを複数の保持ポリシーで管理し、  
USB・NAS など複数バックアップ先に差分送信できる btrfs バックアップ基盤** です。

- Time Machine のような **マルチレンジ保持（hourly/daily/weekly/...）**
- 同一系列スナップショットを **単一タイムラインで管理**
- 親子関係は send/receive 時にのみ使用
- USB / NAS / SSH バックアップに対応
- 複数バックアップ先ごとの **共通親** を自動追跡
- 共通親・手動 keep・ポリシーの理由により **安全に削除制御**
- systemd タイマーで完全自動 snapshot / send / retain
- 配置は `/usr/local/stow` を推奨（stow 管理）

## Features

- **Single snapshot timeline**
  - `@opt` → `2025-02-10T120000` → `2025-02-10T130000` … の単一系列
- **Multiple retention ranges**
  - Hourly 24h  
  - Daily 14d  
  - Weekly 8w  
  - Monthly 2y  
  - Yearly forever  
- **Multiple backup destinations**
  - USB 1  
  - USB 2  
  - NAS (SSH + sudo で btrfs receive)
- **Stateful incremental send**
  - 各バックアップ先ごとに last_common を記録
- **Always-safe deletion**
  - retain は:
    - 手動 keep（name/uuid）
    - policy keep
    - state keep（last_common/last_sent）
    - これらを保持して**間引き**
- **Zero-interruption atomic receive**
  - receive は必ず原子的に完了し、失敗時は不完全サブボリュームが残らない

## Requirements

- Linux / Ubuntu
- btrfs-progs
- stow（推奨）
- SSH 環境（NAS へ送る場合）
- sudo 権限（ローカル/ NAS）

## Installation

### 1. Install prerequisites

```bash
sudo apt install btrfs-progs stow pv zstd
```

### 2. Place SnapStream under /usr/local/stow

```
/usr/local/stow/snapstream/
  bin/
  libexec/snapstream/
  etc/snapstream/{config,policy,keep}/
  var/lib/snapstream/state/
  docs/
  man/
  systemd/
```

### 3. Activate using stow

```bash
cd /usr/local/stow
sudo stow snapstream
```

This creates:

- `/usr/local/bin/snapstream`
- `/usr/local/etc/snapstream/`
- `/usr/local/libexec/snapstream/`
- `/usr/local/var/lib/snapstream/state/`

## Initialization

### Base initialization

```bash
sudo snapstream init
```

### Add snapshot series

```bash
sudo snapstream init series opt @opt
sudo snapstream init series home @home
```

生成される：

- `series-opt.conf` / `series-home.conf`
- `opt.keep` / `home.keep`
- `snapstream.policy`（デフォルト）

## Directory Structure

```
/usr/local/bin/snapstream

/usr/local/libexec/snapstream/
  snapstream-snapshot
  snapstream-send
  snapstream-retain
  snapstream-keep-list
  snapstream-init

/usr/local/etc/snapstream/
  config/
    snapstream.conf
    send.conf
    retain.conf
    series-opt.conf
    series-home.conf
  policy/
    snapstream.policy
    opt.policy
    home.policy
  keep/
    opt.keep
    home.keep

/usr/local/var/lib/snapstream/
  state/
    opt.usb1.last_common
    opt.nas1.last_common
    home.usb1.last_common
```

## Basic Configuration

### snapstream.conf

```bash
TOP_MNT="/mnt/btrfs"
SNAP_ROOT="@snapshots"

SERIES_LIST="opt home"
SERIES_DEFAULT="opt"
```

### series-opt.conf

```bash
SERIES="opt"
SRC_SUBVOL="@opt"
SNAP_DIR_LOCAL="/mnt/btrfs/@snapshots/opt"
KEEP_FILE="/usr/local/etc/snapstream/keep/opt.keep"
```

### Retention Policy (opt.policy)

```bash
EVERY=1h   FOR=24h
EVERY=1d   FOR=14d
EVERY=1w   FOR=8w
EVERY=1mth FOR=2y
EVERY=1y   FOR=forever
```

## SSH / NAS Setup

### NAS: user & sudo

```bash
sudo adduser --disabled-password backupuser
ssh-copy-id backupuser@nas
```

`/etc/sudoers.d/snapstream`:

```sudoers
backupuser ALL=(root) NOPASSWD: \
    /usr/bin/btrfs receive *, \
    /usr/bin/btrfs subvolume *, \
    /usr/bin/btrfs property *, \
    /usr/bin/btrfs qgroup *
```

### sshd_config

```text
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
```

## Usage

### Create snapshot

```bash
sudo snapstream snapshot --series opt
```

### USB backup

```bash
sudo snapstream send \
  --series opt \
  --backup-id usb1 \
  --backup-mnt /run/media/usb1
```

### NAS backup

```bash
sudo snapstream send \
  --series opt \
  --backup-id nas1 \
  --remote-host backupuser@nas \
  --remote-recv-dir /btrfs/backups/opt
```

### Retain

```bash
sudo snapstream retain --series opt
```

### Keep list

```bash
sudo snapstream keep-list --series opt
```

## Systemd Automation

Example timers and services are in `systemd/`.

## License

MIT
