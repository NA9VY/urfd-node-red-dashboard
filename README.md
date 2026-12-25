# URFD-NG Node-RED Dashboard

A Node-RED Dashboard 2.0 flow for monitoring an URFD-NG reflector in real time and controlling a local hotspot (WPSD/Pi-Star) from the same dashboard.

## Features
- Live module status bar (linked / talking / your own link)
- Module descriptions from the reflector
- Click a module to link your local hotspot to it
- Setup page for:
  - Reflector URL (dynamically drives the WebSocket)
  - Your callsign
  - Hotspot IP, SSH username, SSH password
  - Active mode (DCS, YSF, DMR, etc.)
- 24-hour transcoder usage stats (optional)

## Requirements
- Node-RED
- Dashboard 2.0: `@flowfuse/node-red-dashboard`
- `ws` module (for dynamic WebSocket):
  ```bash
  cd ~/.node-red
  npm install ws
  ```
  Then restart Node-RED.

## Installation
1. In Node-RED, install `@flowfuse/node-red-dashboard` from the palette.
2. Install the `ws` module as shown above.
3. Import the flow JSON (see below).
4. Deploy.
5. Open the dashboard and go to the **Setup** page (`/dashboard/setup`).
6. Enter your reflector URL, callsign, hotspot details, and mode, then click **Save**.

## Flow JSON
Export your current flow from Node-RED (**Menu → Export → Clipboard**) and paste it into a file named `flow.json` in this repository, or share it separately.

## Notes
- The WebSocket connection is managed dynamically from the reflector URL saved on the Setup page.
- Hotspot linking currently uses the DCS-style `remotecontrold` command. Mode-specific commands can be extended in the linking function.
- All configuration is stored in flow context and takes effect without restarting Node-RED.

## Credits
Built for monitoring URFD-NG reflectors and controlling local hotspots.
