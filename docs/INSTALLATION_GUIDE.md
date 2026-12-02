# Installation Guide

Branch: https://github.com/MathiyazhaganRJ/ArdupilotSITL/tree/feature/lxnav-hud

Requires **Python 3.10+** and **Git**.

---

## Windows (PowerShell)

1. **Clone the repository**
   ```powershell
   git clone -b feature/lxnav-hud https://github.com/MathiyazhaganRJ/ArdupilotSITL.git
   cd ArdupilotSITL
   ```

2. **Create and activate a virtual environment**
   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```
   If PowerShell blocks script execution, run `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` once and retry. (In Command Prompt, use `.\.venv\Scripts\activate.bat`.)

3. **Install dependencies**
   ```powershell
   python -m pip install --upgrade pip
   pip install -r requirements.txt
   ```

4. **Launch the app**
   ```powershell
   python server/server.py
   ```

---

## Linux (Ubuntu / Debian / WSL)

1. **Clone the repository**
   ```bash
   git clone -b feature/lxnav-hud https://github.com/MathiyazhaganRJ/ArdupilotSITL.git
   cd ArdupilotSITL
   ```

2. **Install system packages for virtual environments and desktop windowing (GTK3 / WebKit2)**
   ```bash
   sudo apt update
   sudo apt install -y python3-venv python3-pip python3-dev python3-gi python3-gi-cairo gir1.2-gtk-3.0 gir1.2-webkit2-4.1
   ```
   *(On Ubuntu 20.04 LTS, use `gir1.2-webkit2-4.0` instead of `gir1.2-webkit2-4.1`.)*

3. **Create and activate a virtual environment**
   ```bash
   python3 -m venv --system-site-packages .venv
   source .venv/bin/activate
   ```

4. **Install dependencies**
   ```bash
   python -m pip install --upgrade pip
   pip install -r requirements.txt
   ```

5. **Launch the app**
   ```bash
   python server/server.py
   ```
   For WSL or headless environments without GUI support, launch in browser mode:
   ```bash
   python server/server.py --headless
   ```

---

## macOS

1. **Clone the repository**
   ```bash
   git clone -b feature/lxnav-hud https://github.com/MathiyazhaganRJ/ArdupilotSITL.git
   cd ArdupilotSITL
   ```

2. **Create and activate a virtual environment**
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

3. **Install dependencies**
   ```bash
   python -m pip install --upgrade pip
   pip install -r requirements.txt
   ```

4. **Launch the app**
   ```bash
   python server/server.py
   ```

---

## Next Sessions

Activate `.venv` in new terminals before running `python server/server.py`:
- **Windows PowerShell**: `.\.venv\Scripts\Activate.ps1`
- **Linux / macOS**: `source .venv/bin/activate`
