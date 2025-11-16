# Installation

## Requirements

```bash
sudo apt install btrfs-progs stow pv zstd
```

## Step 1: Place SnapStream under stow

```
/usr/local/stow/snapstream/
  bin/
  libexec/snapstream/
  etc/snapstream/
  var/lib/snapstream/state/
```

## Step 2: Activate with stow

```bash
cd /usr/local/stow
sudo stow snapstream
```

This creates:

```
/usr/local/bin/snapstream
/usr/local/etc/snapstream/
/usr/local/libexec/snapstream/
/usr/local/var/lib/snapstream/state/
```

## Step 3: Initialize

```bash
sudo snapstream init
sudo snapstream init series opt @opt
sudo snapstream init series home @home
```
