# Configuration

Defaults live in `src/settings.py` and can be overridden in the `.env` file (never committed) or with environment variables. CLI options override the settings for a single run.

## Settings

| Setting (`.env`) | CLI option | Default | Description |
|---|---|---|---|
| `SOP_OUTPUT_DIR` | `--output-dir` | `sessions/` in the repository | Folder where session folders are created |
| `SOP_TOGGLE_HOTKEY` | `--hotkey` | `<ctrl>+<shift>+<f9>` | Hotkey that starts and stops recording |
| `SOP_MONITOR_INDEX` | `--monitor` | `1` | Monitor to screenshot. `1` is the primary monitor |
| `SOP_DRAG_THRESHOLD_PX` | `--drag-threshold` | `5` | Pixels the pointer must move with a button held for a press to count as a drag |
| `SOP_SHOW_BORDER` | `--no-border` (disables) | `true` | Show the red border around the captured monitor while recording |
| `SOP_FLUSH_INTERVAL_SECONDS` | none | `2.0` | How often `events.json` and `process.md` are rewritten while recording |

Other CLI options:

| Option | Description |
|---|---|
| `--wait` | Do not record immediately; wait for the hotkey |
| `--render SESSION_FOLDER` | Rebuild `process.md` from the `events.json` of that session and exit |

Example `.env`:

```
SOP_MONITOR_INDEX=2
SOP_TOGGLE_HOTKEY=<ctrl>+<alt>+r
SOP_SHOW_BORDER=true
```

## Hotkey syntax

The hotkey uses [pynput's hotkey format](https://pynput.readthedocs.io/en/latest/keyboard.html#global-hotkeys): special keys in angle brackets and printable keys as single characters, joined with `+`. Examples: `<ctrl>+<shift>+<f9>`, `<alt>+x`.

Choose a combination that is not used by the applications in your process, because the hotkey is swallowed from the recording but still reaches the active application.

## Choosing the monitor

Monitor numbers come from the `mss` library and start at 1 (the primary monitor). They are not guaranteed to match the numbers in the Windows display settings. Every session lists all detected monitors in `environment.monitors` of `events.json`, so a short test recording tells you which index is which. If the number does not exist the application exits with `Monitor N not found`.

## Screenshot marker

The red circle drawn on each screenshot has a 30 px radius and a 6 px stroke by default. These are the `marker_radius_px` and `marker_width_px` arguments of `MssScreenshotter` in `src/screenshots.py`; they are not exposed as settings.
