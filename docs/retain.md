# Retention (Pruning)

Retention rules are defined in policy files:

```text
EVERY=<interval> FOR=<window>
```

Example:

```text
EVERY=1h   FOR=24h
EVERY=1d   FOR=14d
EVERY=1w   FOR=8w
EVERY=1mth FOR=2y
EVERY=1y   FOR=forever
```

## Run retain

```bash
sudo snapstream retain --series opt
```

SnapStream will NOT delete:

- manual keep entries (name or uuid)
- last_common snapshots
- last_sent snapshots
- snapshots required by retention policy
