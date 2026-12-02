# Installation and Setup Guide

This guide covers setting up **ArdupilotSITL** on a fresh system and running the visualizer as a standalone desktop application (`python server/server.py`).

## Prerequisites

- **Python**: 3.10 or newer (`python --version` / `python3 --version`)
- **Git**: To clone the repository
- **Desktop / WebView Backend**:
  - **Windows 10 / 11**: Edge WebView2 Runtime (built into modern Windows 10/11; fallback uses Microsoft Edge or Google Chrome in `--app=` window mode).
  - **Ubuntu / Debian / WSL**: GTK3 and WebKit2 GObject introspection packages (`setup_ubuntu.sh` installs these automatically).
  - **macOS**: Built-in Cocoa WebKit (used automatically by `pywebview`).

## 1. Clone the Repository

```bash
git clone https://github.com/MathiyazhaganRJ/ArdupilotSITL.git
cd ArdupilotSITL
```

## 2. Install Dependencies

### Windows (PowerShell or Command Prompt)

Using a virtual environment is recommended so dependencies stay isolated:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

If PowerShell blocks script activation, run `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` once or activate using `.\.venv\Scripts\activate.bat` in Command Prompt.

### Ubuntu / Debian / WSL

An automated setup script is included at the repository root:

```bash
chmod +x setup_ubuntu.sh
./setup_ubuntu.sh
```

Or install manually:

1. Install native GTK3 / WebKit2 system libraries:
   ```bash
   sudo apt update
   # Ubuntu 22.04 / 24.04+ and Debian 12+:
   sudo apt install -y python3-pip python3-dev python3-gi python3-gi-cairo gir1.2-gtk-3.0 gir1.2-webkit2-4.1
   # Ubuntu 20.04 LTS uses gir1.2-webkit2-4.0 instead of gir1.2-webkit2-4.1
   ```
2. Install Python packages (either inside a virtual environment or system-wide):
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   python3 -m pip install --upgrade pip
   pip install -r requirements.txt
   ```

> **WSL Note**: If launching inside WSL without GUI/WSLg support, `server/server.py` falls back to headless browser launch (`wslview` / `--headless`). To use Python's `--system-site-packages` venv with apt-installed `python3-gi`, create the venv with `python3 -m venv --system-site-packages .venv`.

### macOS

```bash
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install --upgrade pip
pip install -r requirements.txt
```

## 3. Installed Packages (`requirements.txt`)

| Package | Version Constraint | Purpose |
| :--- | :--- | :--- |
| `pymavlink` | `>=2.4.0` | MAVLink telemetry parsing and parameter/mission protocol |
| `websockets` | `>=11.0` | Real-time telemetry WebSocket bridge (`ws_port`, default `8766`) |
| `pywebview` | `>=5.0` | Standalone native desktop window (`Shark Hawk Digital Twin`) |
| `Pillow` | `>=9.0.0` | Map tile / DEM processing and offline cache helpers |
| `pyserial` | `>=3.5` | Serial COM port enumeration and hardware telemetry links |
| `requests` | `>=2.28.0` | Map tile / elevation / OpenSky HTTP fetches and pre-caching |

## 4. Verify the Installation

Run the quick dependency import check from the repository root:

```bash
python -c "import pymavlink, websockets, webview, PIL, serial, requests; print('All dependencies ready')"
```

## 5. Running the Application

Start the standalone desktop application from anywhere (repository root shown):

```bash
python server/server.py
```

By default, `server/server.py`:
- Starts the local HTTP asset server on `http://127.0.0.1:8000` (auto-probing `8000-8010` if occupied).
- Starts the MAVLink WebSocket gateway on port `8766` (auto-probing `8766-8776` if occupied and passing `?ws_port=<port>` to the UI).
- Opens the native desktop window (`Shark Hawk Digital Twin`) with the repository app icon (`app_icon.ico` on Windows, `app_icon.png` on Linux/macOS).
- Falls back automatically to a standalone browser window (`--app=` mode on Edge/Chrome, or default browser) if `pywebview` cannot initialize a native GUI window.

### Common CLI Options

```bash
# Force browser / standalone app-tab mode without pywebview GUI window
python server/server.py --headless

# Override starting HTTP or WebSocket ports
python server/server.py --http-port 8080 --ws-port 8780

# Connect directly to a MAVLink UDP, TCP, or Serial COM target
python server/server.py --connect tcp:127.0.0.1:5762
python server/server.py --udp 14550
python server/server.py --com COM3 --baud 115200
```

See [MAVLINK_CONNECTIONS_GUIDE.md](MAVLINK_CONNECTIONS_GUIDE.md) for full SITL, MAVProxy, and radio telemetry connection examples.

### Offline Flight Log Viewer

To inspect recorded `.bin` or `.tlog` logs offline:

```bash
python log_viewer.py
```

## Troubleshooting

- **Ports `8000` or `8766` already in use**: `server/server.py` automatically scans up to 10 consecutive ports (`8000-8010` HTTP, `8766-8776` WebSocket) and wires the HUD and 3D Cesium view to the active WebSocket port. You can also specify custom base ports with `--http-port` and `--ws-port`.
- **Native window fails on Linux with `gi` / `WebKit2` error**: Ensure `python3-gi`, `gir1.2-gtk-3.0`, and `gir1.2-webkit2-4.1` (or `4.0` on Ubuntu 20.04) are installed, or recreate the virtual environment with `--system-site-packages` so `gi` is visible inside the venv. Otherwise run with `--headless`.
- **Custom taskbar icon not showing on Windows**: Verify `app_icon.ico` exists in the repository root and launch directly with `python server/server.py`.
- **Running from outside the repository folder**: `python /path/to/ArdupilotSITL/server/server.py` resolves `visualizer/`, `tile_cache/`, and cache files relative to `server/server.py`, so changing directories first is optional.
