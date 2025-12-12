# Installation Guide

WiFi Lab Controller supports:

✔ Kali Linux  
✔ Parrot OS  
✔ Ubuntu / Debian  
✔ Raspberry Pi OS  

---

## 🔧 Install System Dependencies

```bash
sudo apt update
sudo apt install python3 python3-tk aircrack-ng hostapd dnsmasq network-manager xdg-utils

---

## 📦 Install via pip (recommended)

```bash
pipx install wifilab
```

Or using virtual environment:

```bash
python3 -m venv venv
source venv/bin/activate
pip install wifilab
```

---

## 🚀 Run the application

```bash
wifilab
```

Or:

```bash
python -m wifilab
```

---

## ⚠️ Debian-based systems (PEP 668)

Global pip installs may show:

```
error: externally-managed-environment
```

Fix by using virtualenv or pipx.

### ▶️ Option 1 — Using pipx (Best)

```bash
sudo apt install pipx
pipx ensurepath
pipx install wifilab
wifilab
```

---

### ▶️ Option 2 — Using Virtual Environment

```bash
python3 -m venv venv
source venv/bin/activate
pip install wifilab
python -m wifilab
```