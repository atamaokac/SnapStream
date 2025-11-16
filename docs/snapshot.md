# Snapshot Management

## Create a snapshot

```bash
sudo snapstream snapshot --series opt
```

Snapshots are named:

```
2025-02-10T120000
2025-02-10T130000
...
```

## Snapshot directory

`$TOP_MNT/$SNAP_ROOT/$SERIES/`

Example:

`/mnt/btrfs/@snapshots/opt/`
