# Configuration

SnapStream stores config files under:

`/usr/local/etc/snapstream/config/`

## Global configuration: `snapstream.conf`

```bash
TOP_MNT="/mnt/btrfs"
SNAP_ROOT="@snapshots"

SERIES_LIST="opt home"
SERIES_DEFAULT="opt"
```

## Series configuration (example: opt)

File: `series-opt.conf`

```bash
SERIES="opt"
SRC_SUBVOL="@opt"
SNAP_DIR_LOCAL="/mnt/btrfs/@snapshots/opt"
KEEP_FILE="/usr/local/etc/snapstream/keep/opt.keep"
```

## Retention policy

File: `policy/opt.policy`

```bash
EVERY=1h   FOR=24h
EVERY=1d   FOR=14d
EVERY=1w   FOR=8w
EVERY=1mth FOR=2y
EVERY=1y   FOR=forever
```

## send.conf（SSH backup）

```bash
SSH_CMD="ssh -oBatchMode=yes -oStrictHostKeyChecking=accept-new"
REMOTE_SUDO="yes"
REMOTE_RECV_ROOT="/btrfs/backups"
SEND_OPTS="-c zstd"
```
