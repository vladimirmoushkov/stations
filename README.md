# Stations

Setup manuals, configs, and reusable tools for personal Linux workstations. Each station is a reproducible record of what was actually installed, why a method was chosen, and how to bring the setup back after a reinstall or restore.

The reference systems run **CachyOS**, **GNOME on Wayland**, and **Fish** as the interactive shell. Shell blocks use Fish syntax unless marked Bash or Python.

## Focus

- **Hardware-specific OS bring-up** — firmware settings, kernel quirks, audio and input fixes, and GNOME integration for a specific laptop or desktop.
- **Work and development environments** — VPN access, Remote Desktop, editors, coding assistants, local LLM runtimes, and small desktop productivity customizations.
- **Verified, copy-pasteable procedures** — steps are tested on a live machine rather than written as generic guesses, including failure modes and permission traps.
- **Reversible changes** — checks, backups, and rollback or removal steps where a setting touches drivers, services, or input devices.
- **No secrets in the repository** — VPN profiles, client names, credentials, and machine-specific private metadata stay local and are never committed.

## Repository layout

| Path | Focus |
| --- | --- |
| [`assus_px13/README.md`](assus_px13/README.md) | **ASUS ProArt PX13 on CachyOS** — dual boot baseline, SoundWire speaker fix, VRAM carveout presets and GNOME panel control, infrared face unlock with Gaze, and local LLM hardware notes. |
| [`DEVELOPMENT.md`](DEVELOPMENT.md) | **Development and work access** — OpenVPN, FreeRDP and browser sign-in, developer tools (Node.js, Docker, .NET, and thumb-wheel volume mapping), Zed, Claude/Codex, local dictation, and local LLM serving for OpenCode. |
| [`keyboard-shortcuts/`](keyboard-shortcuts/README.md) | **GNOME keyboard and clipboard extension** — Super+C / Super+V, image-aware clipboard history, and window-menu shortcuts. |

## Using these guides

1. Start from the guide for the machine or topic you are setting up, and check that hardware model, firmware version, kernel, and desktop session match the reference before applying hardware-specific fixes.
2. Prefer the small, standalone sections over bulk-running an entire page. Commands are grouped so each feature can be installed and tested on its own.
3. After changing services, udev rules, or input devices, run the verification commands in that section to confirm the active state — a running daemon alone does not always mean the configuration was applied.
