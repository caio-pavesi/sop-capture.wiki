# Privacy and Platforms

## Sensitive data

SOP Capture records **everything typed**, including passwords, and its screenshots can show confidential content (emails, documents, personal data).

- Do not record while entering credentials or secrets. There is no password-field masking.
- Recordings are written to `sessions/`, which is listed in `.gitignore`. Do not commit them or share them without reviewing the screenshots and `events.json` first.
- Keep recordings on a protected location and delete them when no longer needed.
- Tell anyone whose activity is being recorded, and follow your organization's rules on monitoring and data protection.

## Platform support

| | Windows | macOS | Linux |
|---|---|---|---|
| Keyboard/mouse recording | Yes | Yes, with permissions | X11 only (no Wayland) |
| Screenshots | Yes | Yes, with permission | Yes (X11) |
| Active window lookup | Native (`user32`) | `osascript` | `xdotool` if installed |
| Border excluded from screenshots | Yes | No | No |
| Border click-through | Yes | No | No |

Windows is the most tested platform. The macOS and Linux code paths follow the same design but have not been exercised as much.

### macOS

Grant the terminal (or the app running Python) these permissions in **System Settings > Privacy & Security**:

- *Accessibility* and *Input Monitoring*, so global key and mouse events can be observed,
- *Screen Recording*, so screenshots are not blank,
- *Automation* for System Events, so `osascript` can read the active window.

### Linux

- Global input hooks require an **X11** session. Wayland does not allow them.
- Install `xdotool` to record the active window title and process; without it `window` is `null`.
- Tk is needed for the red border (`python3-tk` on Debian/Ubuntu). Without it the app runs with no border.

### Windows

- Windows can show UAC prompts or elevated applications that ignore hooks from a non-elevated process. To record inside elevated applications, run the terminal as administrator.
- Corporate security tools may block global keyboard hooks.
- The border excluded from capture needs a Windows version that supports `WDA_EXCLUDEFROMCAPTURE` (Windows 10 version 2004 or later).

## Known limitations

- One monitor per recording. Clicks outside the capture monitor are recorded with their coordinates, but the screenshot only shows the capture monitor.
- The `fn` key is handled by keyboard firmware and cannot be captured on its own.
- AltGr is reported by Windows as Ctrl+Alt.
- Scroll wheel and mouse movement paths are not recorded.
- Keys are stored raw. Detecting typed text and shortcuts from the key steps is left to later processing, for example an agent reviewing the recording.
