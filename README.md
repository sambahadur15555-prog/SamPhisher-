# SamPhisher-

Termux-based multi-mode server with Cloudflare Tunnel support and live dashboard.

## Folder Structure

- `server.py` — Main Flask + SocketIO server and Cloudflare tunnel launcher (root).
- `installed.sh` — Setup script for Termux packages, Python dependencies, storage, and server start (root).
- `web_modes/` — Contains `sw.js`, dashboard, and mode templates (`01`–`04`).

## Setup & Run in Termux

```bash
git clone [https://github.com/sambahadur15555-prog/SamPhisher-.git](https://github.com/sambahadur15555-prog/SamPhisher-.git)
cd SamPhisher-
chmod +x installed.sh
./installed.sh
