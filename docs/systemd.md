# Systemd Automation

## Snapshot timer (hourly)

Example service:

```ini
[Service]
Type=oneshot
ExecStart=/usr/local/bin/snapstream snapshot --series opt
```

Example timer:

```ini
[Timer]
OnUnitActiveSec=1h
Persistent=true
```

## Send timer (NAS)

```ini
[Service]
Type=oneshot
ExecStart=/usr/local/bin/snapstream send --series opt
```

## Retain timer (daily)

```ini
[Service]
Type=oneshot
ExecStart=/usr/local/bin/snapstream retain --series opt
```
