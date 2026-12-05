<div align="center">

<img src="assets/hero-banner.png" alt="LIMBO — Monochrome Tactical Console for Diablo IV" width="100%" />

<br />
<br />

[![Release](https://img.shields.io/github/v/release/uh616/limbo?style=for-the-badge&color=f4f4f5&labelColor=09090b&label=RELEASE)](https://github.com/uh616/limbo/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/uh616/limbo/total?style=for-the-badge&color=27272a&labelColor=09090b&label=DOWNLOADS)](https://github.com/uh616/limbo/releases)
[![Platform](https://img.shields.io/badge/Windows-x64-181a1f?style=for-the-badge&labelColor=09090b)](https://github.com/uh616/limbo/releases/latest)
[![Stack](https://img.shields.io/badge/Rust-Tauri_v2-181a1f?style=for-the-badge&labelColor=09090b)](https://github.com/uh616/limbo/releases/latest)
[![Website](https://img.shields.io/badge/6i6.lol-LIMBO-f4f4f5?style=for-the-badge&labelColor=09090b)](https://6i6.lol)
[![Telegram](https://img.shields.io/badge/Telegram-@solnechniyre6enok-181a1f?style=for-the-badge&labelColor=09090b)](https://t.me/solnechniyre6enok)
[![Twitch](https://img.shields.io/badge/Twitch-solnechniyre6enok-181a1f?style=for-the-badge&labelColor=09090b)](https://www.twitch.tv/solnechniyre6enok)

<h3>Monochrome tactical console for <b>Diablo IV</b> built with native Rust &amp; Tauri v2 — independent 6-slot CD rotation, Barrier/Fortify/Poison HP vision, automatic chat &amp; vendor guard, resolution-scaled farm/craft tools, live Helltide map, and signed auto-updates.</h3>

[**Download LIMBO for Windows (.exe)**](https://github.com/uh616/limbo/releases/latest) · [**6i6.lol**](https://6i6.lol) · [**Telegram**](https://t.me/solnechniyre6enok) · [**Twitch**](https://www.twitch.tv/solnechniyre6enok) · [**YouTube**](https://www.youtube.com/@616minutes)

<sub><b>English</b> · <a href="README.ru.md">Русский</a></sub>

</div>

---

## Why LIMBO?

| Capability | LIMBO (Rust + Tauri v2) | Typical AHK Scripts & Clickers |
|---|:---:|:---:|
| **Native Rust engine (~2 MB installer, <1% CPU)** | Yes | No (interpreted script overhead) |
| **Independent 6-slot scheduler (`DPS · CD · Timer · HP% · Off`)** | Yes | Linear blocking delays |
| **HP Vision through Barrier, Fortify, Poison & Colorblind filters** | Yes | Breaks under shields or shaders |
| **Auto-pause on World Map, Stash, Blacksmith, Occultist, Codex & Chat** | Yes | Hijacks typing and breaks clicks |
| **150 ms RMB hold grace — short clicks never double-fire** | Yes | Breaks Show Materials, equip & map pins |
| **Auto-scaled farm & craft across `1080p / 1440p / 4K / 21:9`** | Yes | Hardcoded single-resolution pixels |
| **Live World Boss / Helltide / Legion timers + overlay map (`Alt+M`)** | Yes | None |
| **Non-activating click-through HUD overlay** | Yes | Flickers or steals game focus |
| **1-click Ed25519 cryptographically signed auto-updates** | Yes | Manual re-download every release |
| **Zero memory reading or DLL injection (screen pixels + Win32 input only)** | Yes | Varies |

---

## Core Modules

### 1. 3×2 Tactical Skill Deck & Independent 6-Channel Rotation
Each Diablo IV skill slot runs on its own independent scheduling channel (`DPS`, `CD`, `Timer`, `HP%`, `Off`) with configurable cadence, randomized **Humanize (±ms)** jitter, optional secondary `Send` keyboard bindings (preventing mouse interference during looting), and dedicated **Hold & Weave macros** (e.g. `Perma-TP R + Q` or `Hold Hydra RMB` with a 150 ms hold grace so normal single right-clicks stay crisp and native).

<div align="center">
  <img src="assets/shot-builder.png" alt="LIMBO — 6-Slot Skill Deck & Hold Macros" width="96%" />
</div>

---

### 2. Vision Engine: Barrier / Fortify / Poison HP + 4-Layer Input Guard
Zero-allocation Win32 GDI strip capture (~0.03 ms) accurately separates live combat, town idle, menus, and UI overlays without touching game memory:
- **Health Orb & Auto-Potion:** reads real HP underneath translucent blue **Ice Armor Barrier**, dark **Fortify** shadow seams, and lethal **Poison DoT** (**Anti-Poison**). Includes built-in colorblind presets (`Standard`, `Protanopia`, `Deuteranopia`, `Tritanopia`) plus 1-click custom HSV color sampling.
- **4-Layer Automatic Input Guard (no manual `F6` toggle required):**
  1. **Dual-Panel Detection:** automatically recognizes **Blacksmith, Stash, Occultist, Jeweler, Purveyor & Horadric Cube** from keystroke #1 — typing in search/filter fields and right-clicking (`Show Materials`, equip) pass through natively while craft F-keys remain active.
  2. **Fullscreen Menu Guard:** pauses rotation, hides the top-left HUD, and unblocks typing on **World Map, Codex of Power, Collections, Social & Shop**.
  3. **Automatic Typing Flow:** typing 2 consecutive non-macro letters or `Backspace` opens a rolling 2.4 s safe typing window for **Skill Tree, Paragon Board**, and any other search box without pressing `Enter`.
  4. **Chat Guard (`Enter`):** pressing `Enter` switches to `CHAT` mode immediately and exits cleanly on `Enter`, `Esc`, clicking the game world, or pressing your rotation trigger.

<div align="center">
  <img src="assets/shot-calibration.png" alt="LIMBO — Live Vision Monitor & HSV Calibration" width="96%" />
</div>

---

### 3. Resolution-Independent Farm Utilities & Auto-Craft
All UI coordinates normalize automatically via Diablo IV anchor ratios across **1080p, 1440p, 4K, and 21:9 Ultrawide** (with a built-in eyedropper for fine per-point overrides):
- **Farm Utilities:** Vacuum Loot (hold LMB spam), Fast Drop (`Ctrl + LMB`), Fast Stash (full 33-slot inventory transfer), 1-key Reset Dungeons, and Hold LMB/RMB spam.
- **Auto-Craft:** 4 **Horadric Cube** modes (strip magic, common → unique, full craft cycle, Transfigure), **Blacksmith** forging, **Purveyor (Obols)** with visual **Greater Affix / Ancestral** filtering, and **Jeweler** gem crafting. Press the hotkey again or hit `Esc` to abort immediately.

<div align="center">
  <img src="assets/shot-craft.png" alt="LIMBO — Farm Utilities & Auto-Craft Suite" width="96%" />
</div>

---

### 4. Live World Events & Interactive Helltide Map
Real-time synchronization with Sanctuary event feeds — accurate countdowns for **World Boss** (boss name, location & Whisper badge), **Helltide** (auto-selecting the live zone), and **Legion**, paired with LIMBO's dark 44.1 kHz analog audio alerts and an interactive 7-zone map toggleable over the game with `Alt + M`.

<div align="center">
  <img src="assets/shot-events.png" alt="LIMBO — World Events & Interactive Helltide Map" width="96%" />
</div>

---

### 5. Monochrome HUD Overlay, Build Share Codes & Signed Auto-Updates (`Ed25519`)
- **Click-through HUD Overlay:** matte monochrome status strip (`ACTIVE` / `STANDBY` / `CHAT` / `PANEL` / `PAUSE`), 6 live skill-ready indicators, `WB / HT` timers, active profile, and `% HP` — zero focus stealing and auto-hides on the World Map.
- **1-Line Build Sharing:** copy and import complete rotation profiles via `LMB1:...` share codes (backwards compatible with legacy `HG1:...`).
- **1-Click Signed Updates:** verifies every release against an embedded **Ed25519** public key and updates seamlessly without touching your profiles or calibration.

<div align="center">
  <img src="assets/shot-system.png" alt="LIMBO — System Settings & Ed25519 Auto-Updater" width="96%" />
</div>

---

## Default Hotkeys

| Key | Action |
|---|---|
| `F11` | Toggle **LIMBO** always-on-top over Diablo IV (no Alt+Tab) |
| `F6` | Manual engine pause / resume |
| `Alt + M` | Toggle interactive Helltide Map overlay |
| `Mouse5` | Start / stop combat rotation (Toggle or Hold) |
| `Enter` | Auto-enter Chat Typing mode (`Enter` / `Esc` / world click exits) |
| `V` / `F4` | Vacuum Loot (hold) |
| `F3` | Fast Drop (`Ctrl + LMB`, hold) |
| `F5` | Fast Stash full inventory (press again to stop) |
| `4` | 1-key Reset Dungeons |
| `Esc` | Abort any active craft cycle or close map overlay |

*(Every keybind can be remapped directly in the UI by clicking its keycap.)*

---

## Installation & Auto-Updates (Windows x64)

1. Open [**Releases → Latest**](https://github.com/uh616/limbo/releases/latest) and download **`LIMBO_x.y.z_x64-setup.exe`**.
2. Run the installer — installs cleanly per-user into `%LOCALAPPDATA%` (**no administrator rights required**).
3. Whenever a new release ships, a stark white **`vX.Y.Z`** pill appears in the LIMBO titlebar — one click downloads, verifies the `Ed25519` signature, installs, and relaunches with all settings preserved.

> **Windows SmartScreen Note:**
> Independent releases are not signed with a commercial EV Authenticode certificate, so Windows may display a SmartScreen prompt on the very first run — click **More info → Run anyway**. Subsequent in-app auto-updates are verified via Ed25519 and run smoothly inside LIMBO.

<details>
<summary><b>Safety, Architecture & Local Configuration</b></summary>

- **How it works:** LIMBO relies solely on standard Win32 screen pixel reading (GDI) and hardware-style synthetic input (`SendInput`). It never reads or writes `Diablo IV.exe` memory, never injects DLLs, and never intercepts game network traffic. Use any automation in online games at your own discretion.
- **Local storage:** all profiles, keybinds, and calibration points live locally in `%APPDATA%\LIMBO\config.json` (existing `HELLGRID` configs migrate automatically on first launch).
- **Privacy:** zero telemetry, zero analytics; the only network requests are public event timers (`helltides.com`) and signed update checks on `github.com/uh616/limbo`.
- **Language:** full **English & Russian** UI built in (`RU / EN` switch in the titlebar).

</details>

---

<div align="center">
  <sub>Made with pain and love by 616 · <a href="https://6i6.lol">6i6.lol</a> · <a href="https://t.me/solnechniyre6enok">@solnechniyre6enok</a></sub>
</div>
