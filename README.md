# URFD-NG Node-RED Dashboard

A Node-RED Dashboard 2.0 flow for monitoring an URFD-NG reflector in real time and controlling a local hotspot (WPSD/Pi-Star) from the same dashboard.

## Features
- Live module status bar (linked / talking / your own link highlighted)
- Reflector name header
- Module descriptions from the reflector
- Click a module to link your local hotspot to it
- Setup page for:
  - Reflector URL
  - Your callsign
  - Hotspot IP, SSH username, SSH password
  - Active mode (DCS, YSF, DMR, etc.)

## Requirements
- Node-RED
- Dashboard 2.0: `@flowfuse/node-red-dashboard`
- `ws` module (optional, for fully dynamic WebSocket):
  ```bash
  cd ~/.node-red
  npm install ws
  ```
  Then restart Node-RED.

## Installation
1. In Node-RED, install `@flowfuse/node-red-dashboard` from the palette.
2. (Optional) Install the `ws` module as shown above if you want the dynamic WebSocket.
3. Download or copy the contents of [`flow.json`](flow.json).
4. In Node-RED: **Menu → Import → Clipboard** and paste the JSON.
5. Deploy.
6. Open the dashboard and go to the **Setup** page (`/dashboard/setup`).
7. Enter your reflector URL, callsign, hotspot details, and mode, then click **Save**.

## Notes
- The included flow uses a static websocket-client node. To make the WebSocket fully dynamic from the Setup page URL, replace it with the dynamic function node approach (requires the `ws` module).
- Hotspot linking currently uses the DCS-style `remotecontrold` command. Mode-specific commands can be extended in the linking function.
- All configuration is stored in flow context and takes effect without restarting Node-RED.
- The device running Node-RED must be able to reach the hotspot over the network via SSH.

## Credits
Built for monitoring URFD-NG reflectors and controlling local hotspots.
