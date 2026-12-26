<div align="center">
    <h1>📺 Android TV Remote Control Desktop</h1>
    <p>Cross-platform desktop application for controlling Android TV — with PC keyboard input &amp; manual IP fallback</p>

[![Python](https://img.shields.io/badge/Python-3.12%2B-brightgreen)](https://www.python.org/downloads/)
[![PyQt](https://img.shields.io/badge/PyQt-5.15.11-brightgreen)](https://pypi.org/project/PyQt5/)
[![Platform Win32 | Linux | macOS](https://img.shields.io/badge/Platform-Win32%20|%20Linux%20|%20macOS-brightgreen)]()
[![MIT license](https://img.shields.io/badge/license-MIT-brightgreen.svg)](LICENSE)
</div>

## 🌟 Description
**Attention!** This program is designed for **Android TV / Google TV** devices on the same local network!

The application automatically scans your local network using mDNS (`zeroconf`) to discover and connect to your Android TV. If automatic discovery fails (for example due to firewall or router settings), you can enter the TV's IP address manually.

### ✨ Features
* **Basic Remote Controls:** Power, Back, Menu, Home, Mute, Volume (`VOL +/-`), Channel (`CH +/-`), D-Pad (`Up/Down/Left/Right/OK`), and Number Pad (`123`).
* **PC/Laptop Keyboard Typing:**
  * **Direct Typing:** Focus the remote window while connected and type directly on your PC keyboard (supports printable characters, `Backspace`, `Delete`, `Enter`, `Escape`, `Tab`, and Arrow keys).
  * **Keyboard Input Panel:** Click the **Keyboard icon** in the header to type or paste (`Ctrl+V`) full text/URLs/queries and press `Enter` to send.
* **Manual IP Fallback:** Prompts for the Android TV IP address if mDNS auto-discovery does not find the TV.
* **System Tray Support:** Minimizes to the system tray when closed.

<div align="center">
  <img src="https://github.com/MukkiBassist/android-tv-remote-control-desktop/blob/main/resources/screenshot.png?raw=true" alt="Android TV Remote Control Desktop Screenshot" width="800" />
</div>

## 🚀 Quick Start
Download the latest Windows executable from the [Releases page](https://github.com/MukkiBassist/android-tv-remote-control-desktop/releases), extract (if zipped), and run `AndroidTVRemote.exe`.

### First-Time Pairing
1. Make sure your PC and Android TV are on the **same local network**.
2. Click the **Refresh** button (top-right) to scan for your TV.
3. If the scan does not find your TV, enter your TV's **IP Address** manually (check on your TV under *Settings → Network & Internet*).
4. Enter the pairing code shown on your TV screen into the prompt.

## 💻 Run from Source Code
```bash
# Clone project
git clone https://github.com/MukkiBassist/android-tv-remote-control-desktop.git
cd android-tv-remote-control-desktop

# Create and activate virtual environment
python -m venv venv
# Windows (PowerShell):
.\venv\Scripts\Activate.ps1
# Linux / macOS:
# source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Run app
python main.py
```

## 🛠️ Building an Executable (`.exe`)
```bash
pip install pyinstaller

pyinstaller --noconfirm --onefile --windowed --name "AndroidTVRemote" --icon "./resources/icon32.ico" --add-data "resources;resources" --hidden-import "zeroconf._utils.ipaddress" --hidden-import "zeroconf._handlers.answers" "./main.py"
```
The compiled executable will be created at `dist/AndroidTVRemote.exe`.

## 🙏 Credits
Forked from [BushlanovDev/android-tv-remote-control-desktop](https://github.com/BushlanovDev/android-tv-remote-control-desktop).

## 📄 License
This repository's source code is available under the [MIT License](LICENSE).
