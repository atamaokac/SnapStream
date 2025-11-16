# Backup (send/receive)

SnapStream supports:

- Local backup (USB, another disk)
- Remote backup (SSH / NAS)

## USB backup

```bash
sudo snapstream send \
  --series opt \
  --backup-id usb1 \
  --backup-mnt /run/media/usb1
```

## NAS backup (SSH + sudo)

NAS side:

- User: `backupuser`
- sudoers (example):

```sudoers
backupuser ALL=(root) NOPASSWD: /usr/bin/btrfs receive *, \
                                /usr/bin/btrfs subvolume *, \
                                /usr/bin/btrfs property *, \
                                /usr/bin/btrfs qgroup *
```

Local PC:

```bash
sudo snapstream send \
  --series opt \
  --backup-id nas1 \
  --remote-host backupuser@nas \
  --remote-recv-dir /btrfs/backups/opt
```

## Incremental send model

For each backup destination:

- last_common snapshot is tracked
- SnapStream sends:

```bash
btrfs send -p last_common new_snapshot
```

- On success, last_common is updated to new_snapshot
