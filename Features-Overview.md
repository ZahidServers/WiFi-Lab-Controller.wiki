# Features Overview

WiFi Lab Controller provides:

### 🔹 Safe Disconnect

Restarts WiFi adapter safely (down → up).

### 🔹 Fake AP

Starts/stops:

* hostapd
* dnsmasq

### 🔹 DNS Redirection

Automatically writes rules into `/etc/dnsmasq.conf`.

### 🔹 Network Tools

Show network interfaces and enable NAT routing.

### 🔹 WiFi Scanning (Modes 3 & 4)

Uses airodump-ng to scan:

* 2.4 GHz
* 5 GHz

### 🔹 Educational Deauthentication

Runs aireplay-ng after user confirmation.

> ⚠ Warning: Use ONLY in lab environments!