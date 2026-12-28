# SC Pilot Overlay: Star Citizen Pilot, Nav & Telemetry HUD

![Star Citizen](https://img.shields.io/badge/Star%20Citizen-Live%204.x%20%2F%205.0-00d2ff?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-Windows%20%26%20Linux-informational?style=flat-square)
![License](https://img.shields.io/badge/License-Freeware-gold?style=flat-square)
![Easy Anti-Cheat](https://img.shields.io/badge/Easy%20Anti--Cheat-100%25%20External-brightgreen?style=flat-square)
[![Latest Release](https://img.shields.io/github/v/release/SilencerOne/SC-Pilot-Overlay?style=flat-square)](https://github.com/SilencerOne/SC-Pilot-Overlay/releases)

**SC Pilot Overlay** is a lightweight desktop HUD for **Star Citizen** on Windows and Linux. Target or ping a ship in the verse to see the pilot's public **Roberts Space Industries (RSI) Citizen Profile** right on your screen, pull up an optional **Navigation Shard** for deep space coordinates, get clear graphical cockpit alerts from **Star Citizen 5.0 live telemetry**, and automatically capture space-saving **Chat Screenshots** of funny moments without alt tabbing.

## Pilot Intel in Seconds

Lock a target in **Star Citizen** (Borderless Windowed mode) and press your scan key. A clean dark glass pilot card fades onto your HUD with larger, easy to read typography:

- **Pilot Name & Citizen Record `#`**
- **Enlisted Date**
- **Main Organization (`Name (SID)`)**
- **Nation & Languages**

## Screenshots

| Pilot HUD Overlay | Quantum Travel HUD |
| :---: | :---: |
| ![Pilot HUD Overlay](docs/screenshots/pilot_hud.png) | ![Quantum Travel HUD](docs/screenshots/telemetry_quantum.png) |
| **3D Final Approach & ILS Tunnel** | **Beacon Mode (Saved Positions)** |
| ![Navigation Final Approach](docs/screenshots/nav_final_approach.png) | ![Navigation Beacon Mode](docs/screenshots/nav_beacons.png) |
| **Cockpit Telemetry Warning** | **Settings Dialog** |
| ![Telemetry Warning](docs/screenshots/telemetry_alert.png) | ![Settings Dialog](docs/screenshots/settings.png) |

## Navigation Shard, Beacon Mode & Cockpit Alerts

- **On Demand Navigation Shard (Auto Mode Default):** Always starts hidden so your screen stays clean. Open it via your chosen hotkey or the tray menu whenever you want to paste target coordinates (including TripDisruptor lines), track `/showlocation` fixes from your clipboard, or start **Auto-Polling** (with optional **Obfuscation Mode** using random 2–7 s intervals) for live 3D flight-vector guidance — including a **3D ILS glide-path tunnel**, live **CPA miss-distance vector**, automatic zoom scale (`250 km` down to `500 m`), meter countdown below 1 km, and **live Quantum Travel interpolation & drop-out guidance** (`DROP @ ...` / `DROP OUT NOW!`). Switch between clean **Auto Mode** and **Manual Anchor Mode** with one click in the header, or lock into compact Flight Mode.
- **Beacon Mode (Save & Return to Any Position):** Park your ship in deep space, mark a wreck, or drop a loot stash marker with one click (`SAVE` or the `BEACONS` drawer inside the Navigation Shard). Beacons are saved persistently with custom names so you can navigate straight back to them anytime or copy coordinates for wingmen.
- **Star Citizen 5.0 Live Telemetry (Optional):** Connect locally to Star Citizen's built in Game Telemetry stream with your in game passphrase for smoother live distance estimates and instant ship status. If disabled or unavailable, everything falls back quietly to standard fixes.
- **Graphical Cockpit Alerts & Quantum Travel HUD:** Enabled by default whenever telemetry is active — opens a sleek, animated Obsidian-Glass HUD card with custom vector emblems, an animated **Quantum Travel route tracker** (moving arrow, centered progress percentage, remaining distance, and prominent ETE countdown for the entire jump), pulsing danger/caution highlights, and graphical status bars only when needed (**live Helmet On/Off detection** via `Game.log`, O2 drop, low fuel, **airborne landing gear down**, low vitals, or 3-second Armistice Zone notices).

## Chat Screenshot Recording

Never miss a funny or memorable moment in Star Citizen's chat again. **Settings → Chat Recording** automatically captures your calibrated Chat Window (**Zone 4**) while keeping disk usage minimal:

- **Configurable Interval:** Default **3 seconds** (adjustable from `1` to `300` seconds).
- **Space-Saving Format:** Saves compressed **WebP** images (`quality=78`, JPEG fallback) and **automatically skips unchanged frames** when the chat is quiet.
- **Date & Time Filenames:** Every shot is saved cleanly as `chat_YYYY-MM-DD_HH-MM-SS.webp` in your chosen target folder (with **Browse...** and **Open Folder** buttons).
- **Focus-Aware & Flexible Control:** Only records while **Star Citizen** is active (optional). Start or stop anytime via **Settings → Chat Recording**, the **System Tray**, or your own custom hotkey under **Settings → Hotkeys**.

![Chat Screenshot Recording](docs/screenshots/settings_chat_recording.png)

## What Makes It Nice to Fly With

- **Stays Out of Your Way:** Transparent when locked so it never steals your mouse, with smooth fade animations, automatic hiding, corner presets, an optional compact mini mode, and a 1-click **Screenshot / Stream Mode** in the tray & Settings when you want to capture or stream the HUD.
- **Finds Your Cockpit Layout Automatically:** Aligns itself to your ship HUD, MFDs, and Visor Chat on both 16:9 and ultrawide 21:9 screens, whether your scan MFD sits on the left, center, or right.
- **Ignores Your Wingmen First:** Prefers white neutral and red hostile targets over green party members, so squadmates flying next to you will not hijack your scan unless they are the only ship in view.
- **Fully Customizable Hotkeys & Stick Support:** Bind your own preferred keyboard keys, mouse buttons, or HOTAS / HOSAS flight stick buttons (even dual sticks with 128+ buttons) in **Settings → Hotkeys** for scanning, pausing/resuming OCR, quick manual handle search, toggling the Navigation Shard, toggling Auto-Polling, and toggling Chat Screenshot Recording.
- **Session History:** Keeps a clean log of pilots you scanned during your session so you can bring back any card, copy a handle, or open their RSI profile with one click.
- **100% External & EAC Safe:** Runs purely as a desktop overlay with no game hooks, no injection, and no modified game files.

## Privacy, Local Processing & Data Sources

- **100% Local Processing:** Screen capture, name recognition, navigation math, saved beacons, and alert checks happen entirely on your own PC. Screenshots, scan history, and your settings never leave your machine.
- **Transparent Data Sources:**
  - Public **Roberts Space Industries (`robertsspaceindustries.com`)** citizen profile pages for pilot lookups.
  - **[StarCitizenWiki/scunpacked-data](https://github.com/StarCitizenWiki/scunpacked-data)** (`starmap_positions.json`) for Star Citizen deep-space reference coordinates, planets, moons, stations, and orbital markers (cached locally with offline fallback).
  - Your own local Star Citizen telemetry stream (`127.0.0.1:2942`) and read-only local `Game.log` for helmet equip state.
- **No External Dependencies & No Phone Home:** No third party servers, no accounts, no analytics, and no tracking. On launch, it only runs a quiet read only check on GitHub Releases to see if a newer version is out, without sending any user or gameplay data.

## Download

| Platform | Direct Latest Download | All Versions |
| :--- | :--- | :--- |
| **Windows** | [sc-pilot-overlay.exe](https://github.com/SilencerOne/SC-Pilot-Overlay/releases/latest/download/sc-pilot-overlay.exe) | [All Releases](https://github.com/SilencerOne/SC-Pilot-Overlay/releases) |
| **Linux (X11 & Wayland)** | [sc-pilot-overlay](https://github.com/SilencerOne/SC-Pilot-Overlay/releases/latest/download/sc-pilot-overlay) | [All Releases](https://github.com/SilencerOne/SC-Pilot-Overlay/releases) |

## Quick Start

1. **Download** `sc-pilot-overlay.exe` (Windows) or `sc-pilot-overlay` (Linux) from the table above.
2. **Set Star Citizen** to **Borderless Windowed** mode and launch SC Pilot Overlay.
3. **Open Settings → Hotkeys** from the system tray icon and bind **your own preferred keys or flight stick buttons** for:
   - **Trigger Scan** (can also share your in-game target or ping button with a configurable delay)
   - **Pause / Resume Scanning**
   - **Manual Handle Search**
   - **Toggle Navigation Shard**
   - **Toggle Auto-Polling** (`/showlocation`)
   - **Toggle Chat Screenshots** *(optional)*

## Linux Notes (X11 & Wayland)

```bash
chmod +x sc-pilot-overlay
./sc-pilot-overlay --settings
```

- **X11:** Works right away.
- **Wayland Screen Capture:** Make sure your desktop's screenshot tool is installed (`grim` on Hyprland/Sway, `spectacle` on KDE Plasma, `gnome-screenshot` on GNOME, or XDG Desktop Portal) along with standard Qt/Wayland system libraries if using a minimal install.
- **Hotkeys on Linux:**
  - **HOTAS / HOSAS / Joysticks** work out of the box.
  - **Keyboard Hotkeys on Wayland:** Bind a desktop shortcut directly to `./sc-pilot-overlay --trigger-scan`, `./sc-pilot-overlay --toggle-ocr`, and `./sc-pilot-overlay --toggle-nav` (no extra permissions needed), or add your user to the `input` group (`sudo usermod -aG input $USER` and log back in).

## Future Plans

- **Automatic Ship Profiles:** Switch your capture layout automatically whenever you hop into a different ship.
- **Richer Telemetry Hints:** Expand cockpit alerts and flight indicators as Star Citizen exposes more live ship data.
- **Deeper Target Support:** Combine live telemetry context with fast local recognition to keep scans even smoother.

## License (Freeware)

**SC Pilot Overlay** is **Freeware**, completely free to download and use for your personal Star Citizen sessions.

Closed Source, All Rights Reserved. Commercial use, redistribution without permission, or reverse engineering is not permitted.

---

*Unofficial Star Citizen community tool. Not affiliated with, endorsed by, or sponsored by Cloud Imperium Games (CIG) or Roberts Space Industries (RSI). Star Citizen® and Roberts Space Industries® are registered trademarks of Cloud Imperium Rights LLC.*
