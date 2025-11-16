# FAQ

## Why single timeline instead of separate hourly/daily series?

SnapStream uses one linear series of snapshots per SERIES.  
Retention tiers (hourly/daily/weekly/...) are applied by time ranges over the same timeline,  
which simplifies management and pruning.

## Is btrfs receive atomic?

Yes. If a receive fails mid-stream, the partial subvolume is discarded by btrfs.  
The previous snapshots remain intact.

## Can I send to multiple backup devices?

Yes. Each destination has its own state file (`<series>.<id>.last_common`).  
All are respected by retain.

## If a USB backup disk is offline for 2 weeks?

When the disk returns, SnapStream will:

- read its last_common
- find the corresponding snapshot locally (if still present)
- send incremental snapshots since that point
