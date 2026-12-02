# Installation Guide

Repository branch: https://github.com/MathiyazhaganRJ/ArdupilotSITL/tree/feature/lxnav-hud

Follow the step-by-step instructions below for your operating system to clone the `feature/lxnav-hud` branch, create an isolated Python virtual environment, install all dependencies, and launch **ArdupilotSITL** as a standalone desktop app.

## Prerequisites

- **Python**: 3.10 or newer
- **Git**: Command-line Git client
- **Native Desktop WebView Backend**:
  - **Windows 10 / 11**: Edge WebView2 Runtime (built into modern Windows 10/11; automatically falls back to Microsoft Edge or Google Chrome `--app=` window mode if unavailable).
  - **Linux (Ubuntu / Debian / WSL)**: GTK3 and WebKit2 GObject introspection libraries (installed manually in Step 2 below).
  - **macOS**: Built-in Cocoa WebKit (used automatically by `pywebview`).

---

## Windows (PowerShell)

### Step 1: Clone the Repository (`feature/lxnav-hud`)

```powershell
git clone -b feature/lxnav-hud https://github.com/MathiyazhaganRJ/ArdupilotSITL.git
cd ArdupilotSITL
```

### Step 2: Create and Activate a Python Virtual Environment

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

If PowerShell blocks activation scripts, run this once and retry activation:

```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

(If using Command Prompt instead of PowerShell, activate with `.\.venv\Scripts\activate.bat`.)

### Step 3: Upgrade `pip` and Install Dependencies

```powershell
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### Step 4: Verify the Installation

```powershell
python -c "import pymavlink, websockets, webview, PIL, serial, requests; print('All dependencies ready')"
```

### Step 5: Run the Standalone App

```powershell
python server/server.py
```

---

## Linux (Ubuntu / Debian / WSL)

### Step 1: Clone the Repository (`feature/lxnav-hud`)

```bash
git clone -b feature/lxnav-hud https://github.com/MathiyazhaganRJ/ArdupilotSITL.git
cd ArdupilotSITL
```

### Step 2: Install Required System Libraries (`venv`, GTK3, WebKit2)

`pywebview` uses the system GTK3 and WebKit2 bindings (`gi`) on Linux. Install them before creating the virtual environment:

```bash
sudo apt update
sudo apt install -y python3-venv python3-pip python3-dev python3-gi python3-gi-cairo gir1.2-gtk-3.0 gir1.2-webkit2-4.1
```

If you are on **Ubuntu 20.04 LTS**, replace `gir1.2-webkit2-4.1` with `gir1.2-webkit2-4.0`:

```bash
sudo apt install -y python3-venv python3-pip python3-dev python3-gi python3-gi-cairo gir1.2-gtk-3.0 gir1.2-webkit2-4.0
```

### Step 3: Create and Activate a Python Virtual Environment

Use `--system-site-packages` so the virtual environment can access the apt-installed `python3-gi` GTK/WebKit bindings while keeping all pip packages isolated inside `.venv`:

```bash
python3 -m venv --system-site-packages .venv
source .venv/bin/activate
```

### Step 4: Upgrade `pip` and Install Dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### Step 5: Verify the Installation

```bash
python -c "import pymavlink, websockets, webview, PIL, serial, requests; print('All dependencies ready')"
```

### Step 6: Run the Standalone App

```bash
python server/server.py
```

On WSL or headless Linux servers without a desktop display, run in headless mode so the server opens in a browser window (`wslview` / Chrome / Edge):

```bash
python server/server.py --headless
```

---

## macOS

### Step 1: Clone the Repository (`feature/lxnav-hud`)

```bash
git clone -b feature/lxnav-hud https://github.com/MathiyazhaganRJ/ArdupilotSITL.git
cd ArdupilotSITL
```

### Step 2: Create and Activate a Python Virtual Environment

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### Step 3: Upgrade `pip` and Install Dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### Step 4: Verify the Installation

```bash
python -c "import pymavlink, websockets, webview, PIL, serial, requests; print('All dependencies ready')"
```

### Step 5: Run the Standalone App

```bash
python server/server.py
```

---

## Installed Packages (`requirements.txt`)

| Package | Version Constraint | Purpose |
| :--- | :--- | :--- |
| `pymavlink` | `>=2.4.0` | MAVLink telemetry parsing and parameter/mission protocol |
| `websockets` | `>=11.0` | Real-time telemetry WebSocket bridge (`ws_port`, default `8766`) |
| `pywebview` | `>=5.0` | Standalone native desktop window (`Shark Hawk Digital Twin`) |
| `Pillow` | `>=9.0.0` | Map tile / DEM processing and offline cache helpers |
| `pyserial` | `>=3.5` | Serial COM port enumeration and hardware telemetry links |
| `requests` | `>=2.28.0` | Map tile / elevation / OpenSky HTTP fetches and pre-caching |

## Runtime Options

`server/server.py` works from any directory and exposes the following options:

```bash
# Force standalone browser app tab / browser mode without native pywebview window
python server/server.py --headless

# Override default HTTP (8000) or WebSocket (8766) starting ports
python server/server.py --http-port 8080 --ws-port 8780

# Connect directly to a MAVLink UDP, TCP, or Serial COM target
python server/server.py --connect tcp:127.0.0.1:5762
python server/server.py --udp 14550
python server/server.py --com COM3 --baud 115200
```

See [MAVLINK_CONNECTIONS_GUIDE.md](MAVLINK_CONNECTIONS_GUIDE.md) for full SITL, MAVProxy, and radio telemetry connection examples.

### Offline Flight Log Viewer

To inspect recorded `.bin` or `.tlog` logs offline with the same virtual environment active:

```bash
python log_viewer.py
```

## Troubleshooting

- **Ports `8000` or `8766` already in use**: `server/server.py` automatically scans up to 10 consecutive fallback ports (`8000-8010` HTTP, `8766-8776` WebSocket) and appends `?ws_port=<port>` when launching the HUD and 3D Cesium viewer. You can also choose base ports manually with `--http-port` and `--ws-port`.
- **`No module named 'gi'` on Linux inside `.venv`**: Recreate the virtual environment with `--system-site-packages` (`python3 -m venv --system-site-packages .venv`) after installing `python3-gi`, `gir1.2-gtk-3.0`, and `gir1.2-webkit2-4.1` (`4.0` on Ubuntu 20.04).
- **Custom taskbar icon not visible on Windows**: Ensure `app_icon.ico` is present in the repository root and launch directly inside your virtual environment using `python server/server.py`.
- **Re-activating `.venv` later**: Always activate `.venv` in any new terminal session before running `python server/server.py`:
  - Windows PowerShell: `.\.venv\Scripts\Activate.ps1`
  - Linux / macOS: `source .venv/bin/activate`
