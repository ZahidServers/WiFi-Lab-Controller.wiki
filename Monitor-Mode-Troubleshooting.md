Common errors:

### ❌ "Error: device busy"

NetworkManager is interfering.

Fix:

```bash
sudo airmon-ng check kill
```

### ❌ Interface does not support monitor mode

Only certain chipsets support:

* injection
* monitor
* frequency switching

### ❌ "phy not found"

Drivers missing.