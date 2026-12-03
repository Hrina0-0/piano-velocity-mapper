<div align="center">

# Piano Velocity Remapper

**Remap a "weak" MIDI keyboard's velocity to the full 1–127 range, in real time.**

Windows desktop tool · System-wide · One setup for every DAW and instrument

<p>
  <a href="https://github.com/Hrina0-0/piano-velocity-mapper/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/Hrina0-0/piano-velocity-mapper?label=release"></a>
  <a href="https://github.com/Hrina0-0/piano-velocity-mapper/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/Hrina0-0/piano-velocity-mapper/total?label=downloads"></a>
  <a href="LICENSE"><img alt="License" src="https://img.shields.io/github/license/Hrina0-0/piano-velocity-mapper"></a>
  <a href="https://github.com/Hrina0-0/piano-velocity-mapper/actions/workflows/build-windows.yml"><img alt="Build status" src="https://github.com/Hrina0-0/piano-velocity-mapper/actions/workflows/build-windows.yml/badge.svg"></a>
</p>

<p>
  <img alt="Windows 10 / 11" src="https://img.shields.io/badge/Windows-10%20%2F%2011-0078D4?logo=windows">
  <img alt="Python 3.10 – 3.13" src="https://img.shields.io/badge/Python-3.10--3.13-blue?logo=python">
  <img alt="UI language: Chinese / English" src="https://img.shields.io/badge/UI-Chinese%20%2F%20English-lightgrey">
</p>

<p>
  <a href="https://github.com/Hrina0-0/piano-velocity-mapper/releases/latest"><img alt="Download the latest release" src="https://img.shields.io/badge/Download-Releases-2ea043?style=for-the-badge"></a>
  <a href="README.md"><img alt="中文 README" src="https://img.shields.io/badge/%E4%B8%AD%E6%96%87-README-0078D4?style=for-the-badge"></a>
</p>

<img src="docs/screenshot-en.png" width="880" alt="Main window: velocity mapping, live velocity, curve, ports and log">

</div>

---

## Contents

- [The problem it solves](#the-problem-it-solves)
- [How it works](#how-it-works)
- [Features](#features)
- [Quick start](#quick-start)
- [Requirements](#requirements)
- [FAQ](#faq)
- [Documentation](#documentation)
- [Building from source](#building-from-source)
- [License](#license)

## The problem it solves

Plenty of entry-level and portable MIDI keyboards have a narrow velocity range: no matter how hard you hit them, the **measured maximum tops out around 95–110**, while your instrument supports the full 127. Everything plays a bit soft and the top end of the dynamic range is gone.

This tool re-calibrates the keyboard's real maximum to 127 at the system level and forwards the result through a virtual MIDI port. Every DAW and every instrument benefits at once — you don't have to redraw a velocity curve in each piece of software.

| Approach | Scope | Repetition |
| --- | --- | --- |
| Draw a velocity curve in each DAW | Only that software, sometimes only that project | Redo it for every host and project |
| A MIDI plugin inside the host | Only the tracks that carry the plugin | Install per host, insert per track |
| **This tool** | System-wide: every DAW and instrument at once | Set it up once |

## How it works

```mermaid
flowchart LR
    A["MIDI keyboard<br/>velocity 1 – 95"] -->|USB-MIDI| B["Piano Velocity Remapper<br/>1 – max → 1 – 127"]
    B -->|virtual port loopMIDI| C["DAW / instrument"]
```

Velocity is remapped with the formula below, rounded and clamped to 1–127; anything at or above the maximum is output as 127:

```
v' = 1 + 126 × ((v − 1) / (max − 1)) ^ exp
```

With the default settings (max velocity 100, linear curve):

| Keyboard sends | 1 | 20 | 40 | 60 | 80 | 100 | 110 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Remapped to | 1 | 25 | 51 | 76 | 102 | 127 | 127 |

Curve presets (also continuously adjustable between 0.2 and 3.0):

| Preset | Exponent | Feel |
| --- | --- | --- |
| Linear (default) | 1.0 | Stretches 1–max evenly — the most natural feel |
| Soft | 1.7 | A light touch plays light, wide dynamic range |
| Punchy | 0.6 | Even the lightest touch sounds; detail lives in the lower range |

Forwarding rules:

- Only **Note On velocity** is rewritten; a Note On with velocity 0 passes through untouched (in MIDI it is equivalent to note-off)
- Note Off / CC (including sustain pedal CC64) / pitch bend / channel messages are **passed through unchanged**
- Notes travel through a virtual MIDI port, so **your DAW always receives the remapped velocity**

## Features

**Mapping**

| Feature | What it does |
| --- | --- |
| Smart calibration | Play a few notes and it suggests the right max velocity — one click to apply |
| Velocity curve | Linear / Soft / Punchy presets, continuously adjustable 0.2–3.0, applied live |
| Live feedback | Shows `raw → mapped` velocity per note plus the recent range |
| Velocity only | Every MIDI message other than Note On passes through untouched |

**Connectivity**

| Feature | What it does |
| --- | --- |
| Port discovery | Picks the input that looks most like a keyboard; output defaults to `loopMIDI Port` |
| Hot-plug | The port list is re-scanned every second, so a late keyboard or a late loopMIDI connects on its own |
| Auto-reconnect | Retries every 2 seconds after a device drops — no restart needed |
| Virtual port takeover | Starts your installed loopMIDI automatically when no virtual port is found |
| Single instance | Only one instance may run, so two processes never fight over the same port |

**Interface**

| Feature | What it does |
| --- | --- |
| Desktop GUI | Double-click to run, no console window; velocity, curve, ports and log in one place |
| System tray | Closing the window lets you keep forwarding from the tray |
| Chinese / English | One-click language switch (top right), Chinese by default |
| Run log | Port changes, connection state and mapping results are all logged |
| Anti-aliased drawing | Curves, dots and slider handles are smooth, not stair-stepped |
| Low overhead | The interface costs almost no CPU while idle |
| Optional web console | The command-line forwarding mode ships a web console; `--no-web` turns it off |

## Quick start

### 1. Set up a virtual MIDI port

Hardware MIDI ports are exclusive: once this tool holds the keyboard's input, your DAW has to listen to a **virtual port** instead. On Windows the usual choice is [loopMIDI](https://www.tobias-erichsen.de/software/loopmidi.html) (free for personal use):

1. Download and install it from the official site
2. Open loopMIDI, right-click its tray icon → *Add Port*, any name you like (e.g. `Piano`)
3. Leave it running with the port active

> Once loopMIDI is installed this tool **starts it for you** — you usually don't have to do anything else.

### 2. Install this tool

Grab the latest archive from **[Releases](https://github.com/Hrina0-0/piano-velocity-mapper/releases/latest)** (≈18 MB), unzip it and double-click `PianoVelocityMapper.exe` — **no Python needed**. The first launch unpacks its dependencies, so a second or two is normal.

The archive contains this tool and its documentation only — **no third-party software**:

| File | Purpose |
| --- | --- |
| `PianoVelocityMapper.exe` | The application, single file |
| `使用说明.md` / `README-EN.md` | Bundled guide (Chinese / English) |
| `创建桌面快捷方式.cmd` | Optional: create a desktop shortcut (calls `make_shortcut.ps1`) |
| `app.ico` | Application icon |
| `third_party_licenses.txt` | Third-party licenses |

### 3. Wire it into your DAW

Pick the **same** port for this tool's *Output (virtual port)* and for your DAW's MIDI input.

- **FL Studio:** `Options > MIDI settings` (F10) → tick the virtual port
- **Cubase:** `Studio > Studio Setup > MIDI Ports` → tick it → and pick the same one as this tool's output
- **Other hosts:** find the MIDI input settings and tick the same virtual port

> ⚠️ Remember to **disable the keyboard's direct input** in your DAW, otherwise every note fires twice (double notes).

### What happens on the first launch

- **Input port**: the tool picks one for you, preferring real keyboards whose name contains `piano` / `keys` / `keyboard`. If it can't find one (your keyboard isn't plugged in yet) it shows `(no ports available)` — it never binds to a device that isn't there.
- **Output port**: defaults to `loopMIDI Port`. Without loopMIDI installed that row shows `⚠ loopMIDI Port · not found`, and it connects on its own as soon as you start loopMIDI.
- **The port list is re-scanned every second**: starting loopMIDI late or plugging the keyboard in late is picked up automatically — no need to hit *Refresh ports*.
- The line under the Ports card spells out the current state, and the log panel lists the **actually available** port names for you to pick from.

## Requirements

| Item | Requirement |
| --- | --- |
| OS | Windows 10 / 11 (64-bit) |
| Running the exe | No Python required, unzip and run |
| Running from source | Python 3.10 – 3.13 (3.12 recommended: python-rtmidi ships a prebuilt wheel for 3.12) |
| Dependencies | mido, pygame; python-rtmidi is optional and falls back to the pygame backend |
| Virtual MIDI port | One is required, e.g. loopMIDI (install it yourself) |
| Host | Any DAW or instrument that accepts MIDI input |

## FAQ

**Q: The window says "output port not found".**
Your virtual MIDI port isn't up yet. Install and start loopMIDI — the tool retries every 2 seconds, no restart needed. The port list is re-scanned every second, so starting loopMIDI **late** works too: the window updates on its own.

**Q: How do I know whether I'm using a virtual port?**
The line under the *Ports* card tells you directly:

- 🟢 green `Virtual port "loopMIDI Port" · pick the same one in your DAW` — correct
- 🟠 orange `"xxx" is a hardware port — your DAW won't get the remapped velocity` — wrong one, pick another

**Q: I'm getting double notes.**
Your DAW still has the keyboard's direct input enabled — turn it off.

**Q: What's my keyboard's real maximum velocity?**
Play a few notes; the window suggests a *Suggested max velocity*. Click *Use* to apply it.

**Q: Can I remap only certain keys?**
This tool does a global velocity remap (a value scaling). To tweak individual keys, use your DAW's velocity curve or a MIDI plugin.

**Q: Does it keep forwarding after I close the window?**
Closing asks whether to quit completely. *Keep running in background* hides it to the system tray and forwarding continues (look in the notification area, it may be behind the `^` overflow arrow). *Quit completely* ends the process.

**Q: Why doesn't it bundle loopMIDI?**
Tobias Erichsen requires written consent before his software is redistributed. This tool only *launches the copy you installed yourself* — it never bundles it.

**Q: Do I need to change my configuration after an upgrade?**
No. The config file and port names carry over, and port names are matched as substrings. Unzip the new archive into the same folder and overwrite the exe to keep your settings.

## Documentation

| Document | Contents |
| --- | --- |
| [`docs/DETAILS_EN.md`](docs/DETAILS_EN.md) | Full guide: install, interface, configuration, DAW wiring, troubleshooting, uninstall |
| [`docs/详细说明.md`](docs/详细说明.md) | Full guide (Chinese) |
| [`docs/使用说明-EN.md`](docs/使用说明-EN.md) | Short guide bundled in the archive (English) |
| [`docs/使用说明.md`](docs/使用说明.md) | Short guide bundled in the archive (Chinese) |
| [`docs/release-notes.md`](docs/release-notes.md) | Release notes for the latest version |
| [`docs/RELEASE_NOTES_v1.3.0.md`](docs/RELEASE_NOTES_v1.3.0.md) · [v1.3.1](docs/RELEASE_NOTES_v1.3.1.md) · [v1.3.2](docs/RELEASE_NOTES_v1.3.2.md) · [v1.3.3](docs/RELEASE_NOTES_v1.3.3.md) | Release notes for older versions |

## Building from source

```powershell
# run it
python -m venv .venv
.venv\Scripts\pip install -r requirements.txt
.venv\Scripts\python app.py

# command line
.venv\Scripts\python velocity_mapper.py --list       # list the current MIDI ports
.venv\Scripts\python velocity_mapper.py --monitor    # calibration mode: print raw → mapped, no forwarding
.venv\Scripts\python velocity_mapper.py --no-web     # pure command-line forwarding, no web console

# build the standalone exe
.venv\Scripts\pip install pyinstaller
.venv\Scripts\python build_exe.py

# assemble the distribution archive (release\PianoVelocityMapper-v<version>.zip)
powershell -ExecutionPolicy Bypass -File make_release.ps1 -Version 1.3.3

# regression tests
.venv\Scripts\python dev\test_port_hotplug.py
.venv\Scripts\python dev\test_port_defaults.py
```

GitHub Actions is included too: push a `v*` tag and it builds the package on Windows and attaches it to the matching Release automatically.

Project layout:

| File | What it does |
| --- | --- |
| `app.py` | Desktop entry point |
| `gui.py` | The GUI (hand-drawn with tkinter) |
| `engine.py` | Background MIDI thread |
| `velocity_mapper.py` | Core mapping logic, port lookup, command-line mode |
| `midi_ports.py` | Detects virtual ports, finds loopMIDI, starts it |
| `tray.py` | System tray icon (pure ctypes, no third-party dependency) |
| `i18n.py` | Interface language (Chinese / English) |
| `paths.py` | Separates read-only resources from writable data (needed when packaging) |
| `aa.py` | Anti-aliased drawing |
| `webui.py` / `webui.html` | Optional web console |
| `build_exe.py` / `make_release.ps1` | Build the exe / assemble the archive |

## License

[MIT](LICENSE).

Third-party components bundled into the exe:

| Component | License |
| --- | --- |
| [mido](https://github.com/mido/mido) | MIT |
| [pygame](https://www.pygame.org) | LGPL-2.1-or-later |
| [python-rtmidi](https://github.com/SpotlightKid/python-rtmidi) (includes RtMidi) | MIT |

See [`third_party_licenses.txt`](third_party_licenses.txt) for details. A virtual MIDI port tool such as loopMIDI is **not** included in the archive — get it from its official site.

## Credits

- [loopMIDI](https://www.tobias-erichsen.de/software/loopmidi.html) — Tobias Erichsen, a free and excellent virtual MIDI port tool
- [mido](https://github.com/mido/mido) — a friendly MIDI message library
- [python-rtmidi](https://github.com/SpotlightKid/python-rtmidi) — the MIDI backend that can enumerate ports live
- [pygame](https://www.pygame.org) — powers the anti-aliased drawing here

---

If this tool helps you, a star is appreciated.
