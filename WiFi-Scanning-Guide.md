Scanning uses:

* `airmon-ng`
* `airodump-ng`

### How to scan:

1. Select interface
2. Click "Scan 2.4 GHz" or "Scan 5 GHz"

---

## How it works

* Enables monitor mode (wlan0 → wlan0mon)
* Writes output to CSV
* Parses CSV live
* Updates table with BSSID, channel, ESSID

---

## Auto-stop feature

Scan stops automatically after 10 seconds
to avoid continuous airodump lock.