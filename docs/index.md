# SnapStream Documentation

Welcome to SnapStream — a TimeMachine-like snapshot and multi-destination  
backup system for btrfs on Linux.

SnapStream provides:

- A single linear snapshot history
- Multi-range retention (hourly, daily, weekly, monthly, yearly)
- Multi-destination incremental backup (USB / NAS / SSH)
- Automatic safe pruning with common-parent protection
- Clean stow-based installation
- systemd automation

## Documentation Index

- [Installation](installation.md)
- [Configuration](configuration.md)
- [Snapshot Management](snapshot.md)
- [Backup (send/receive)](send.md)
- [Retention (pruning)](retain.md)
- [Keep List & Safety Rules](keep-list.md)
- [Systemd Automation](systemd.md)
- [FAQ](faq.md)

## Quick Example

```bash
sudo snapstream snapshot --series opt
sudo snapstream send     --series opt
sudo snapstream retain   --series opt
sudo snapstream keep-list --series opt
```
