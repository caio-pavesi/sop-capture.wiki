# Output Format

Every recording creates one folder named after its start time:

```
sessions/<YYYYmmdd-HHMMSS>/
├── events.json        machine-readable history (source of truth)
├── process.md         human-readable version, see Process Document
└── screenshots/
    ├── 0001_click.png
    ├── 0002_drag_start.png
    └── 0002_drag_end.png
```

If two sessions start in the same second, the second folder gets a numeric suffix (`-2`, `-3`, ...). Screenshot names start with the step number, so files sort in step order.

`events.json` is rewritten atomically (temporary file, then replace) every `SOP_FLUSH_INTERVAL_SECONDS` while recording and when the session ends, so a crash loses at most a couple of seconds.

The structure is defined by [`schemas/events.schema.json`](https://github.com/caio-pavesi/sop-capture/blob/main/schemas/events.schema.json) (JSON Schema draft 2020-12). The automated tests validate recorder output against it.

## Top-level structure

```json
{
  "schema_version": 1,
  "session": { },
  "environment": { },
  "capture_settings": { },
  "steps": [ ]
}
```

### `session`

| Field | Description |
|---|---|
| `id` | Session id, same as the folder name |
| `started_at` | ISO 8601 timestamp with time zone |
| `ended_at` | End timestamp, `null` while recording |
| `duration_seconds` | Duration, `null` while recording |
| `app_version` | Version of SOP Capture |
| `stop_reason` | `hotkey`, `keyboard_interrupt`, `error` or `null` while recording |

### `environment`

Describes the machine so the coordinates can be mapped to the screenshots.

```json
"environment": {
  "os": { "name": "Windows", "version": "11 10.0.26200", "machine": "AMD64" },
  "python_version": "3.14.7",
  "dpi_aware": true,
  "capture_monitor": {
    "index": 1, "left": 0, "top": 0, "width": 1920, "height": 1200, "scale_factor": 1.25
  },
  "monitors": [
    { "index": 1, "left": 0, "top": 0, "width": 1920, "height": 1200, "primary": true }
  ]
}
```

The whole process is expected to run on `capture_monitor`; positions are absolute screen coordinates, so subtract `left`/`top` to get a position inside the screenshot. Screenshots are `width` x `height` pixels (on macOS Retina displays the image can be larger than the logical size).

### `capture_settings`

The settings in effect: `toggle_hotkey`, `drag_threshold_px`, `screenshot_on` and `screenshot_format` (`png`).

## Steps

`steps` is a chronological list. Every step has:

| Field | Description |
|---|---|
| `step` | Running counter across all step types, starting at 1 |
| `type` | `key_down`, `key_up`, `mouse_click` or `drag` |
| `timestamp` | ISO 8601 timestamp of the action |
| `elapsed_seconds` | Seconds since the session started |
| `input` | What was pressed, see below |
| `window` | Active window, or `null` if the OS could not report it |

### `input`

Every step uses the same shape:

```json
{ "device": "keyboard", "name": "h", "char": "h" }
{ "device": "keyboard", "name": "enter", "char": null }
{ "device": "mouse", "name": "left" }
```

- Keyboard `name` is the key name (`h`, `enter`, `ctrl_l`, `shift`, `f9`, ...). Printable keys use the lowercase character. When the OS reports a control character (for example while Ctrl is held) the name falls back to the key code, such as `c` or `vk_107`. `char` is the typed character and `null` for non-printable keys.
- Mouse `name` is `left`, `middle`, `right` or `unknown`.
- Modifiers are ordinary keys: pressing Ctrl+C produces `key_down ctrl_l`, `key_down c`, `key_up c`, `key_up ctrl_l`. Combining them into shortcuts or typed text is left to later processing.

### `key_down` / `key_up`

```json
{
  "step": 2,
  "type": "key_down",
  "timestamp": "2026-12-07T15:37:44.118-05:00",
  "elapsed_seconds": 3.981,
  "input": { "device": "keyboard", "name": "h", "char": "h" },
  "window": { "title": "Inbox - Outlook", "process": "OUTLOOK.EXE" }
}
```

### `mouse_click`

```json
{
  "step": 1,
  "type": "mouse_click",
  "timestamp": "2026-12-07T15:37:44.402-05:00",
  "elapsed_seconds": 2.265,
  "input": { "device": "mouse", "name": "left" },
  "position": { "x": 640, "y": 412 },
  "screenshot": "screenshots/0001_click.png",
  "window": { "title": "Inbox - Outlook", "process": "OUTLOOK.EXE" }
}
```

The screenshot is taken when the button is **pressed**, so it shows the screen just before the action, with a red circle at `position`.

### `drag`

A press, a move beyond the drag threshold and a release. Everything that can differ between the press and the release uses a `{ "start", "end" }` shape.

```json
{
  "step": 4,
  "type": "drag",
  "timestamp": "2026-12-07T15:37:50.300-05:00",
  "elapsed_seconds": 8.163,
  "ended_at": "2026-12-07T15:37:51.020-05:00",
  "duration_seconds": 0.72,
  "input": { "device": "mouse", "name": "left" },
  "position": { "start": { "x": 300, "y": 500 }, "end": { "x": 780, "y": 520 } },
  "screenshot": {
    "start": "screenshots/0004_drag_start.png",
    "end": "screenshots/0004_drag_end.png"
  },
  "window": {
    "start": { "title": "Book1 - Excel", "process": "EXCEL.EXE" },
    "end": { "title": "Book1 - Excel", "process": "EXCEL.EXE" }
  }
}
```

- `timestamp` and `elapsed_seconds` refer to the press; `ended_at` and `duration_seconds` to the release.
- The step is written on release, so it receives its number then. Key steps recorded during the drag have lower numbers. To order by when an action began, sort by `elapsed_seconds`.
- If recording stops while the button is still held, the drag is saved with `"interrupted": true` and `null` for `ended_at`, `duration_seconds`, `position.end`, `screenshot.end` and `window.end`.
