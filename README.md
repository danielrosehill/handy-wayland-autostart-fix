# Handy Wayland Autostart Fix

**Part of the [Patches Index](https://github.com/danielrosehill/Patches-Repos-Index).**

Fix for [Handy](https://github.com/cjpais/Handy) (speech-to-text app) failing to register global hotkeys when auto-started on KDE Plasma Wayland.

## The Problem

Handy v0.8.1 uses [Tauri's global-hotkey crate](https://github.com/tauri-apps/global-hotkey) for keyboard shortcut registration and [Enigo](https://github.com/enigo-rs/enigo) for keyboard simulation. Both rely on a display server connection.

When Handy is configured to launch at login via a `.desktop` autostart entry, it can start **before the Wayland session is fully initialized**. This means the `DISPLAY` and `WAYLAND_DISPLAY` environment variables are not yet set in the process environment.

### Symptoms

- Pressing the configured hotkey (e.g. `Pause`) does nothing — no recording starts
- Handy appears to be running (visible in `ps`, tray icon may or may not appear)
- The app worked fine the previous session (when launched manually or after the session was ready)

### Log Evidence

In `~/.local/share/com.pais.handy/logs/handy.log`:

```
[ERROR] DisplayParsingError(DisplayNotSet)
[WARN] failed to establish x11 connection: no connection could be established: (failed to establish the connection)
[ERROR] no successful connection
[WARN] Failed to initialize Enigo: Failed to initialize Enigo: no connection could be established: (no successful connection)
```

### Root Cause

The autostart `.desktop` file launches Handy immediately at login. On KDE Plasma Wayland, the compositor may not have fully exported the display environment variables (`WAYLAND_DISPLAY`, `DISPLAY` via XWayland) by the time Handy's process starts. Enigo falls back to X11, finds no `DISPLAY`, and fails. The Tauri global hotkey registration also fails silently, so no keyboard shortcuts are captured.

You can verify this by checking the running process environment:

```bash
cat /proc/$(pgrep handy)/environ | tr '\0' '\n' | grep -E "DISPLAY|WAYLAND"
```

If the output is empty or missing `WAYLAND_DISPLAY`, this is the issue.

## Environment

- **OS:** Ubuntu 25.10
- **Desktop:** KDE Plasma on Wayland
- **Handy version:** v0.8.1 (Tauri-based, installed via `.deb`)
- **Hotkey:** `Pause` key
- **Typing tool:** ydotool

## The Fix

### Option 1: Add a startup delay (recommended)

Edit `~/.config/autostart/Handy.desktop` and change the `Exec` line to add a delay:

```ini
[Desktop Entry]
Type=Application
Version=1.0
Name=Handy
Comment=Handy startup script
Exec=bash -c 'sleep 5 && /usr/bin/handy --start-hidden'
StartupNotify=false
Terminal=false
```

The 5-second delay gives the Wayland session time to fully initialize before Handy starts. Adjust the delay if needed — 3 seconds may be enough on fast machines, slower systems may need more.

### Option 2: Restart Handy manually

If it's already broken in the current session:

```bash
# Kill the broken instance
kill $(pgrep handy)

# Restart with correct environment (from a working terminal)
/usr/bin/handy --start-hidden &
```

A terminal session launched after login will have the correct display variables inherited automatically.

### Option 3: Use systemd user service with graphical-session.target

For a more robust solution, create a systemd user service that waits for the graphical session:

```ini
# ~/.config/systemd/user/handy.service
[Unit]
Description=Handy Speech-to-Text
After=graphical-session.target
Requires=graphical-session.target

[Service]
Type=simple
ExecStartPre=/bin/sleep 2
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

And check the log for the absence of Enigo errors:

```bash
grep -E "ERROR|WARN" ~/.local/share/com.pais.handy/logs/handy.log | tail -10
```

## Related

- [Handy GitHub repo](https://github.com/cjpais/Handy)
- [Tauri global-hotkey crate](https://github.com/tauri-apps/global-hotkey)
- [Enigo keyboard automation](https://github.com/enigo-rs/enigo)
- [KDE Wayland and virtual-keyboard-v1 protocol limitations](https://bugs.kde.org/)
