# Architecture

SOP Capture is a flat set of modules in `src/` (not a published package). Hardware-dependent parts sit behind small interfaces so the core can be tested with fakes.

## Modules

| Module | Responsibility |
|---|---|
| `main.py` | CLI entry point (argparse), wires everything together and runs the main loop |
| `settings.py` | Defaults and `.env`-backed settings (via `python-decouple`) |
| `models.py` | Raw input events and the step dataclasses that serialize to `events.json` |
| `input_listeners.py` | pynput wrapper: keyboard/mouse hooks and the toggle hotkey |
| `gesture.py` | Pure state machine that decides click vs. drag |
| `screenshots.py` | `mss` screenshots of one monitor and the red marker (Pillow) |
| `window_info.py` | Active window title and process for Windows, macOS and Linux |
| `environment.py` | OS/monitor information and Windows DPI awareness |
| `storage.py` | Session folder, atomic `events.json` writing |
| `process_doc.py` | Renders `process.md` from `events.json` data and the templates |
| `overlay.py` | Red border around the captured monitor |
| `recorder.py` | Orchestrates the above: queue, worker thread, session lifecycle |

Supporting folders: `schemas/` (JSON Schema of `events.json`), `templates/` (Markdown templates), `tests/`.

## Threading model

```
OS hook threads (pynput)  --raw events-->  queue  -->  recorder worker thread
                                                          |  gesture detection
main thread  (Tk border, Ctrl+C)                          |  screenshots, window lookup
                                                          |  events.json + process.md
```

- **Hook callbacks only stamp and enqueue.** The OS gives hooks very little time, so each callback records the wall-clock and monotonic time and hands the event to a queue. Timestamps therefore reflect when the action happened, not when it was processed.
- **A single worker thread** consumes the queue in order and does all the slow work: screenshots, window lookups and writing files. Order is preserved and nothing blocks the hooks.
- **The main thread** runs the Tk border (Tk requires the main thread) and waits for Ctrl+C. It reads `recorder.recording` to show or hide the border.
- `mss` handles are bound to the thread that created them, so the screenshotter keeps one per thread.

## Capture semantics

- **Click vs. drag.** A press followed by a release is a click, unless the pointer moved further than the drag threshold while the button was held, in which case it is a drag. Mouse moves are only forwarded while a button is down.
- **Screenshot timing.** The screenshot is taken at mouse **press**, so it shows the state the user was about to act on. A click uses it as its screenshot. A drag uses it as `screenshot.start` and takes a second one on release for `screenshot.end`. There can be a small lag between the press and the grab because the grab happens on the worker thread.
- **Marker.** Each screenshot is saved with a red unfilled circle at the position of its mouse action. The absolute screen position is converted to image pixels using the monitor offset and the image scale.
- **Window lookup.** Clicks look up the window fresh. Key steps may reuse a result up to 0.5 s old so slow lookups (`osascript`, `xdotool`) do not delay the worker on every keystroke. A failing lookup yields `null`, never an error.
- **Keys.** Auto-repeat while a key is held is dropped. A release of a key that was not pressed during the session is ignored. On a hotkey stop, the modifier presses that belong to the stop hotkey are removed from the end of the log.
- **Interrupted drag.** If the session stops while a drag is in progress it is saved with `interrupted: true`.
- **DPI.** On Windows the process is made DPI aware at startup, before any listener or screenshot backend exists, so mouse coordinates match screenshot pixels.

## Session lifecycle

1. `start_session` collects the environment, creates the folder, writes the first `events.json` and `process.md`.
2. Input events are converted into steps and appended. The worker flushes `events.json` and `process.md` every flush interval when something changed.
3. `stop_session` (hotkey, Ctrl+C or error) saves interrupted drags, drops the trailing hotkey modifiers, writes the end time, duration and stop reason, and flushes a final time.

## The border overlay

Four thin frameless always-on-top windows, one per edge of the captured monitor. On Windows they are marked click-through (`WS_EX_TRANSPARENT`), non-activating, and excluded from screen capture (`SetWindowDisplayAffinity` with `WDA_EXCLUDEFROMCAPTURE`), so they appear neither in screenshots nor in the way of the mouse. If Tk is unavailable the application runs without it.
