# Keep List

Show why each snapshot is kept or deletable:

```bash
sudo snapstream keep-list --series opt
```

Example output:

```text
  CREATED              NAME                 UUID                                  KEEP  REASONS
  --------------------------------------------------------------------------------------------
  2025-01-01 00:00:00  2025-01-01T000000    d5d9c2d1-1111-2222-3333-123456789abc  yes   manual(name) manual(uuid)
  2025-02-09 00:00:00  2025-02-09T000000    ...                                   yes   state:nas1(parent)
  2025-02-10 12:00:00  2025-02-10T120000    ...                                   yes   state:usb1(parent) nas1(last)
  2025-02-11 00:00:00  2025-02-11T000000    ...                                   no
```

Reasons include:

- `manual(name)`
- `manual(uuid)`
- `state:usb1(parent)`
- `state:nas1(last)`
