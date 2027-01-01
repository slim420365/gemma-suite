# Gemma Suite v12.5.0 (Studio v12.5.0 · Bench v5.1.1)

Local-first AI workstation and multi-device compute mesh built for Gemma and Gemini.

## What's New in v12.5.0
- **True Independent Native Linux App**: Automatically configures `include-system-site-packages` + `pywebview` with native GTK/WebKitGTK (zero Chrome or Firefox tab fallback).
- **Complete `gemma_core` Sync & Installer Fix**: Fixes local update path resolution and ensures `gemma_core/` is always synced cleanly alongside `backend/` and `frontend/`.
- **Updater & Desktop Launcher Polish**: Sets `StartupNotify=false` on desktop launchers so the desktop cursor never hangs.
- **Gamepad Drawer Navigation Fix**: Activity & Notifications drawer (`Mark read`, `Clear`, `Rescan Apps`) scopes controller focus and dispatches full pointer/mouse click events.
- **Synced with GemmaTurbo OS v5.1.0** (AYN Thor Native `bootc` Edition).
