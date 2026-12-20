# SC Pilot Overlay: Star Citizen Pilot, Nav & Telemetry HUD

![Star Citizen](https://img.shields.io/badge/Star%20Citizen-Live%204.x%20%2F%205.0-00d2ff?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-Windows%20%26%20Linux-informational?style=flat-square)
![License](https://img.shields.io/badge/License-Freeware-gold?style=flat-square)
![Easy Anti-Cheat](https://img.shields.io/badge/Easy%20Anti--Cheat-100%25%20External-brightgreen?style=flat-square)
[![Latest Release](https://img.shields.io/github/v/release/SilencerOne/SC-Pilot-Overlay?style=flat-square)](https://github.com/SilencerOne/SC-Pilot-Overlay/releases)

**SC Pilot Overlay** is a lightweight desktop HUD for **Star Citizen** on Windows and Linux. Target or ping a ship in the verse to see the pilot's public **Roberts Space Industries (RSI) Citizen Profile** right on your screen, pull up an optional **Navigation Shard** for deep space coordinates, and get clear graphical cockpit alerts from **Star Citizen 5.0 live telemetry** without alt tabbing.

## Pilot Intel in Seconds

Lock a target in **Star Citizen** (Borderless Windowed mode) and press your scan key. A clean dark glass pilot card fades onto your HUD with larger, easy to read typography:

- **Pilot Name & Citizen Record `#`**
- **Enlisted Date**
- **Main Organization (`Name (SID)`)**
- **Nation & Languages**

## Navigation Shard & Cockpit Alerts

- **On Demand Navigation Shard (`F6`):** Always starts hidden so your screen stays clean. Press `F6` whenever you want to paste target coordinates (including TripDisruptor lines) or track `/showlocation` fixes from your clipboard using deep space reference points. Lock it into a compact Flight Mode to make it click through while you fly.
- **Star Citizen 5.0 Live Telemetry (Optional):** Connect locally to Star Citizen's built in Game Telemetry stream with your in game passphrase for smoother live distance estimates and instant ship status. If disabled or unavailable, everything falls back quietly to standard fixes.
- **Graphical Cockpit Alerts & Hints:** Enabled by default whenever telemetry is active — opens a sleek, animated Obsidian-Glass HUD card with custom vector emblems, pulsing danger/caution highlights, and graphical status bars only when something needs your attention (such as a missing helmet or dropping oxygen, low fuel, landing gear down, low vitals, or optional Armistice Zone perimeter hints).

## What Makes It Nice to Fly With

- **Stays Out of Your Way:** Transparent when locked so it never steals your mouse, with smooth fade animations, automatic hiding, corner presets, and an optional compact mini mode.
- **Finds Your Cockpit Layout Automatically:** Aligns itself to your ship HUD and MFDs on both 16:9 and ultrawide 21:9 screens, whether your scan MFD sits on the left, center, or right.
- **Ignores Your Wingmen First:** Prefers white neutral and red hostile targets over green party members, so squadmates flying next to you will not hijack your scan unless they are the only ship in view.
- **Ready for Any Stick Setup:** Works with keyboard, mouse, and HOTAS or HOSAS flight sticks (even dual sticks with 128+ buttons). Includes quick manual handle search (`F10`), instant pause (`F9`), and Navigation Shard toggle (`F6`).
- **Session History:** Keeps a clean log of pilots you scanned during your session so you can bring back any card, copy a handle, or open their RSI profile with one click.
- **100% External & EAC Safe:** Runs purely as a desktop overlay with no game hooks, no injection, and no modified game files.

## Privacy & Local Processing

- **100% Local Processing:** Screen capture, name recognition, navigation math, and alert checks happen entirely on your own PC. Screenshots, scan history, and your settings never leave your machine.
- **Only Uses Official RSI Sources:** During gameplay, the app only reads the public **Roberts Space Industries (`robertsspaceindustries.com`)** citizen profile page, optional Star Citizen deep space reference coordinates, and optionally your own local Star Citizen telemetry stream on your PC.
- **No External Dependencies & No Phone Home:** No third party servers, no accounts, no analytics, and no tracking. On launch, it only runs a quiet read only check on GitHub Releases to see if a newer version is out, without sending any user or gameplay data.

## Download

| Platform | Direct Latest Download | All Versions |
| :--- | :--- | :--- |
| **Windows** | [sc-pilot-overlay.exe](https://github.com/SilencerOne/SC-Pilot-Overlay/releases/latest/download/sc-pilot-overlay.exe) | [All Releases](https://github.com/SilencerOne/SC-Pilot-Overlay/releases) |
| **Linux (X11 & Wayland)** | [sc-pilot-overlay](https://github.com/SilencerOne/SC-Pilot-Overlay/releases/latest/download/sc-pilot-overlay) | [All Releases](https://github.com/SilencerOne/SC-Pilot-Overlay/releases) |

## Quick Start

1. **Download** `sc-pilot-overlay.exe` (Windows) or `sc-pilot-overlay` (Linux) from the table above.
2. **Set Star Citizen** to **Borderless Windowed** mode and launch SC Pilot Overlay.
3. **Open Settings** from the system tray icon to bind your scan key or flight stick button, then fly and scan:
   - **`F8`**: Trigger scan (or bind your stick or ping button)
   - **`F9`**: Pause or resume scanning
   - **`F10`**: Open quick manual handle search
   - **`F6`**: Toggle the Navigation Shard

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
