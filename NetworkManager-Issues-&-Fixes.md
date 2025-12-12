Issues:

* Blocks monitor mode
* Immediately re-enables managed mode
* Conflicts with hostapd

Fix:

```bash
sudo systemctl stop NetworkManager
```

or:

```bash
sudo nmcli radio wifi off
```