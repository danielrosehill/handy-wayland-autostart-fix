# Handy Wayland Autostart Fix

**Part of the [Patches Index](https://github.com/danielrosehill/Patches-Repos-Index).**

Fix for [Handy](https://github.com/cjpais/Handy) (speech-to-text app) failing to register global hotkeys when auto-started on KDE Plasma Wayland.

## The Problem

Handy v0.8.1 uses [Tauri's global-hotkey crate](https://github.com/tauri-apps/global-hotkey) for keyboard shortcut registration and [Enigo](https://github.com/enigo-rs/enigo) for keyboard simulation. Both rely on a display server connection.

When Handy is configured to launch at login via a `.desktop` autostart entry on KDE Plasma Wayland, the `DISPLAY` environment variable may not be present in the process environment. Enigo requires an X11 connection (via XWayland) and fails without it.

A secondary issue is that even when `DISPLAY` is available system-wide, KDE may not propagate it to autostart entries, or the XWayland server may not be ready yet at autostart time.

Additionally, other applications (e.g. Claude Desktop) can steal the Pause key by registering it as a global shortcut in `~/.config/kglobalshortcutsrc`, preventing Handy from receiving the hotkey.

### Symptoms

- Pressing the configured hotkey (e.g. `Pause`) does nothing — no recording starts
- Handy appears to be running (visible in `ps`, tray icon may or may not appear)
- The app worked fine when launched manually from a terminal

### Log Evidence

In `~/.local/share/com.pais.handy/logs/handy.log`:

```
[ERROR] DisplayParsingError(DisplayNotSet)
[WARN] failed to establish x11 connection: no connection could be established: (failed to establish the connection)
[ERROR] no successful connection
[WARN] Failed to initialize Enigo: Failed to initialize Enigo: no connection could be established: (no successful connection)
```

### Root Cause

Two separate issues can cause this:

1. **Missing DISPLAY variable**: The autostart `.desktop` file launches Handy without the `DISPLAY` environment variable. On KDE Plasma Wayland, `DISPLAY` (pointing to XWayland) may not be inherited by autostart processes. Enigo requires X11 and fails without it.

2. **Hotkey conflict**: Another application (e.g. Claude Desktop's Electron shortcut) registers the Pause key as a global shortcut in `~/.config/kglobalshortcutsrc`, intercepting it before Handy can receive it.

You can verify the DISPLAY issue by checking the running process environment:

```bash
cat /proc/$(pgrep handy)/environ | tr '\0' '\n' | grep -E "DISPLAY|WAYLAND"
```

If `DISPLAY` is missing, this is the issue.

You can check for hotkey conflicts with:

```bash
grep -i "Pause" ~/.config/kglobalshortcutsrc
```

## Environment

- **OS:** Ubuntu 25.10
- **Desktop:** KDE Plasma on Wayland
- **Handy version:** v0.8.1 (Tauri-based, installed via `.deb`)
- **Hotkey:** `Pause` key
- **Typing tool:** ydotool

## The Fix

### Fix 1: Set DISPLAY explicitly in autostart (recommended)

Edit `~/.config/autostart/Handy.desktop` and set `DISPLAY=:0` explicitly:

```ini
[Desktop Entry]
Type=Application
Version=1.0
Name=Handy
Comment=Handy startup script
Exec=env DISPLAY=:0 /usr/bin/handy
StartupNotify=false
Terminal=false
```

This ensures Enigo can connect to XWayland regardless of what the autostart environment provides.

### Fix 2: Remove hotkey conflicts

If another application has grabbed the Pause key, remove it. For example, Claude Desktop may register Pause as an alternative binding:

```bash
# Check for conflicts
grep -B5 "Pause" ~/.config/kglobalshortcutsrc

# Remove Pause from Claude Desktop's shortcut (example)
kwriteconfig6 --file kglobalshortcutsrc --group "claude-desktop" \
  --key "Ctrl+Space" "Ctrl+Alt+Space,Ctrl+Alt+Space,Electron shortcut Ctrl+Space"

# Reload shortcuts
systemctl --user restart plasma-kglobalaccel.service
```

### Fix 3: Restart Handy manually (current session)

If it's already broken in the current session:

```bash
kill $(pgrep handy)
DISPLAY=:0 /usr/bin/handy &
```

### Fix 4: Use systemd user service with graphical-session.target

For a more robust solution, create a systemd user service that waits for the graphical session:

```ini
# ~/.config/systemd/user/handy.service
[Unit]
Description=Handy Speech-to-Text
After=graphical-session.target
Requires=graphical-session.target

[Service]
Type=simple
Environment=DISPLAY=:0
ExecStart=/usr/bin/handy --start-hidden
Restart=on-failure
RestartSec=3

[Install]
WantedBy=graphical-session.target
```

Then enable it:

```bash
systemctl --user enable handy.service
systemctl --user start handy.service
```

And disable the `.desktop` autostart to avoid double-launching.

## Verification

After applying the fix, confirm Handy has the display variables:

```bash
cat /proc/$(pgrep handy)/environ | tr '\0' '\n' | grep -E "DISPLAY|WAYLAND"
```

Expected output:

```
DISPLAY=:0
WAYLAND_DISPLAY=wayland-0
```

And check the log for successful Enigo initialization:

```bash
grep -E "Enigo" ~/.local/share/com.pais.handy/logs/handy.log | tail -5
```

Expected:

```
[INFO] Enigo initialized successfully after permission grant
```

## Related

- [Handy GitHub repo](https://github.com/cjpais/Handy)
- [Tauri global-hotkey crate](https://github.com/tauri-apps/global-hotkey)
- [Enigo keyboard automation](https://github.com/enigo-rs/enigo)
- [KDE Wayland and virtual-keyboard-v1 protocol limitations](https://bugs.kde.org/)
