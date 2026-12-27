# URFD-NG Node-RED Dashboard

A Node-RED Dashboard 2.0 flow for monitoring an URFD-NG reflector in real time and controlling a local hotspot (WPSD) from the same dashboard.

<img width="484" height="783" alt="image" src="https://github.com/user-attachments/assets/338b6431-86b0-404d-a167-917a74194621" />

> **Note:** The instructions and documentation in this repository were generated with assistance from Grok.

## Features
- Live module status bar (linked / talking / your own link highlighted in yellow)
- Reflector name header
- Module descriptions from the reflector
- Click a module to link your local hotspot to it (DCS)
- Setup page for:
  - Reflector Preset dropdown (pre-fills URL and callsign for known reflectors)
  - Reflector URL (drives both the live WebSocket and the (*) links)
  - Reflector callsign (cleaned automatically; accepts `NA9`, `DCSNA9`, `DCSNA9_A`, etc.)
  - Your callsign
  - Hotspot IP, SSH username, SSH password
- Hotspot reachability check (ping) with periodic refresh
- State reset on Save so the dashboard clears and rebuilds from the new reflector

## Requirements
- Node-RED
- Dashboard 2.0: `@flowfuse/node-red-dashboard`
- `ws` module (required for the dynamic WebSocket):
  ```bash
  cd ~/.node-red
  npm install ws
  ```
  Then restart Node-RED.

  Also ensure `functionExternalModules: true` is set in `~/.node-red/settings.js` (or declare `ws` in the WebSocket function node’s Setup tab).

## Installation
1. In Node-RED, install `@flowfuse/node-red-dashboard` from the palette.
2. Install the `ws` module as shown above and restart Node-RED.
3. Download or copy the contents of [`flow.json`](flow.json).
4. In Node-RED: **Menu → Import → Clipboard** and paste the JSON.
5. Deploy.
6. Open the dashboard and go to the **Setup** page (`/dashboard/setup`).
7. Choose a Reflector Preset (or enter URL/callsign manually), enter your callsign and hotspot details, then click **Save**.
   - Tip: Press Enter (or tab out) in each text field so the value is captured before clicking Save. The Save function also falls back to previously saved values if a field is not re-triggered.

## Notes
- The WebSocket connection is opened dynamically from the Reflector URL saved in Setup. Changing the URL and clicking Save closes the old connection and opens a new one.
- The `(*)` link on the status page also follows the saved Reflector URL.
- Hotspot linking currently uses the DCS-style `remotecontrold` command with the cleaned reflector callsign.
- All configuration is stored in flow context and takes effect without restarting Node-RED (except the initial `ws` module install).
- The device running Node-RED must be able to reach the hotspot over the network via SSH.
- After Save the dashboard briefly clears until the next WebSocket message arrives and rebuilds the module list.
- The yellow ★ “You” indicator matches your callsign against linked stations (spaces are ignored).
- Presets are defined in the function node wired from the Reflector Preset dropdown. Edit that object to add more reflectors.

## Credits
Built for monitoring URFD-NG reflectors and controlling local hotspots.

Documentation generated with assistance from Grok.
