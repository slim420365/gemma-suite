# Gemma Suite — v11.2.1

> **Local-first AI workstation, cross-device compute mesh, and portable hardware diagnostics suite — powered by 100% Gemma & Gemini models.**

[[https://img.shields.io/github/v/release/slim420365/gemma-suite?label=Gemma%20Suite&color=14b8a6]](https://github.com/slim420365/gemma-suite/releases/latest)
[[https://img.shields.io/github/v/release/slim420365/gemmaturbo-os?label=GemmaTurbo%20OS&color=38bdf8]](https://github.com/slim420365/gemmaturbo-os/releases/latest)

## Current Suite Versions
| Component | Version | Download |
| :--- | :--- | :--- |
| **Gemma Studio** | `v11.2.1` | [`gemma-studio-v11.2.1.zip`](https://github.com/slim420365/gemma-suite/releases/download/v11.2.1/gemma-studio-v11.2.1.zip) |
| **Gemma Bench** | `v5.1.0` | [`gemma-bench-v5.1.0.zip`](https://github.com/slim420365/gemma-suite/releases/download/v11.2.1/gemma-bench-v5.1.0.zip) |
| **GemmaTurbo OS** *(Companion ARM64 OS)* | `v3.2.0` *(overlay `v11.2.1`)* | [GemmaTurbo OS Releases](https://github.com/slim420365/gemmaturbo-os/releases/latest) |

## What's New in v11.2.1
- **Guaranteed 2-Way LAN & USB-C Pairing:** Built-in UDP `48420` LAN discovery beacon, 4-layer sweep (UDP + USB-C NCM + Tailscale + ARP + mDNS), multi-port `:8420`/`:8421`/`:8790` probing, verified reciprocal handshake (`/api/mesh/pair-handshake`), deduplicated peer list, and inline 6-digit pairing codes with no zip files required.
- **Zero-Command Automatic Firewall Setup:** Automatically opens `8420/tcp`, `8421/tcp`, and `48420/udp` on `firewalld`, `ufw`, and Windows Defender during install/update (native `pkexec` on desktop Linux, in-app password unlock in Game Mode / Gamescope, and a persistent one-time stamp so you never see repeat password prompts).
- **Universal Responsive Scaling & Full Controller Support:** Fluid `clamp()` scaling from gaming handhelds to 1080p/1440p desktops and 4K/ultrawide displays, a 5-step **UI Scale** switcher in Settings (`Auto / 90% / 100% / 112% / 124%`), and full W3C Gamepad API 2D spatial navigation (`D-Pad / L-Stick`, `R-Stick` scroll, `A/B/X/Y/LB/RB/Start/Select` + auto-hiding Controller Legend HUD).
- **Unified Desktop & Handheld Icon Set:** Consistent high-contrast dark-glass icons across Gemma Studio, Gemma Studio Updater, Gemma Bench `v5.1.0`, and GemmaTurbo OS Game Mode / AI Mode.
- **Refreshed v11 Core Experience:** Dark-glass Settings & working Theme Switcher, Bazzite/SteamOS Game Mode Power Management fix, guided Autonomous 3D Lab with mm presets, streamlined Accounts & Cloud key portals, and Model Advisor auto-import of saved Gemini API keys.
- **Reorganized Gemma Bench `v5.1.0`:** Clean root launchers (`Launch-Gemma-Bench-*`), top-level `Bench_Reports/`, 3-step Quick Flow bar, standalone app window, and full controller + responsive scaling support.

## Quick Install
### Linux / SteamOS / Bazzite / macOS
1. Download [`gemma-studio-v11.2.1.zip`](https://github.com/slim420365/gemma-suite/releases/download/v11.2.1/gemma-studio-v11.2.1.zip) from [Releases](https://github.com/slim420365/gemma-suite/releases/latest) and extract it.
2. Run `./Install-Gemma-Studio.sh` (Linux) or double-click `Install-Gemma-Studio-macOS.command` (macOS).
3. Future updates install in 1 click via **Gemma Studio Updater**.

### Windows
1. Download and extract [`gemma-studio-v11.2.1.zip`](https://github.com/slim420365/gemma-suite/releases/download/v11.2.1/gemma-studio-v11.2.1.zip).
2. Double-click `Install-Gemma-Studio-Windows.bat` (creates Desktop shortcuts and configures Windows Firewall automatically).

## Recommended Local Models (100% Gemma / Gemini)
- **Fast Everyday / Handhelds (8–16 GB RAM):** `gemma3:4b` or `gemma4:e4b`
- **Deep Coding, 3D CAD & Analysis (16 GB+ RAM):** `gemma3:12b-it-q4_K_M`
- **Cloud Escalation (Optional):** Google Gemini API via **Accounts & Cloud** (auto-imported into Model Advisor)

## Documentation
All up-to-date manuals are attached directly to the [v11.2.1 Release](https://github.com/slim420365/gemma-suite/releases/tag/v11.2.1):
- `Gemma-Suite-v11.2.1-Complete-Manual.pdf`
- `Gemma-Suite-v11.2.1-Counterpart-Build-Guide.pdf`
- `Gemma-Suite-v11.2.1-Android-APK-Build-Blueprint.pdf`
