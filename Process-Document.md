# Process Document

Every session folder contains a `process.md`: a readable version of the recording that mixes **your text** with a **generated summary and step list**.

## Layout

```markdown
# Process: 20261207-153742

## Goal                                  <- yours
## Starting conditions / prerequisites   <- yours
## Success criteria                      <- yours
## Notes                                 <- yours

---

## Recording summary
<!-- sop-capture:summary:start -->       <- generated
<!-- sop-capture:summary:end -->

## Steps
<!-- sop-capture:steps:start -->         <- generated
<!-- sop-capture:steps:end -->
```

- The title uses the session id; rename it freely.
- Only the text **between** the `sop-capture:summary` and `sop-capture:steps` markers is regenerated. Everything else is never modified, so you can fill in the goal, prerequisites, success criteria and notes before or after recording. Do not remove the markers.
- The generated blocks are refreshed while recording (together with `events.json`) and once more when the session ends.
- Screenshots are embedded with **relative** paths, so the folder can be moved or zipped and the images still render.
- Avoid saving edits to `process.md` in an editor while a session is recording: the editor could overwrite the latest generated update. Use `--render` afterwards to rebuild it if that happens.

## How steps are rendered

| Step type | Template | Rendering |
|---|---|---|
| `mouse_click` | `process.step.click.md` | Heading, action, position, application and window title, time, embedded screenshot |
| `drag` | `process.step.drag.md` | Same, with from/to positions and a start/end screenshot table. An interrupted drag shows `interrupted` and no end image |
| `key_down`, `key_up` | `process.step.key.md` | One compact list line per key event. Consecutive key steps form one list |

The recording summary uses `process.summary.md` and lists the session id, start time, duration, number of steps, OS, capture monitor, and the applications seen.

If the active window could not be determined the application and window title show `unknown`. For drags that move between windows the values are shown as `start → end`.

## Customizing the templates

The templates live in the `templates/` folder of the repository:

| File | Purpose |
|---|---|
| `process.md` | Page layout copied into each new session |
| `process.summary.md` | Recording summary block |
| `process.step.click.md` | A mouse click |
| `process.step.drag.md` | A drag |
| `process.step.key.md` | A key press or release |

Templates are plain Markdown with `{{PLACEHOLDER}}` fields, replaced by simple string substitution (no template engine). A placeholder the application does not know is left as written.

| Template | Placeholders |
|---|---|
| `process.md` | `SESSION_ID` |
| `process.summary.md` | `SESSION_ID`, `STARTED_AT`, `DURATION`, `STEP_COUNT`, `OS`, `MONITOR_INDEX`, `MONITOR_WIDTH`, `MONITOR_HEIGHT`, `SCALE_FACTOR`, `APPLICATIONS` |
| all step templates | `STEP`, `ELAPSED` (`mm:ss.s`), `ACTION`, `APPLICATION`, `WINDOW_TITLE` |
| click | `POS_X`, `POS_Y`, `IMAGE_PATH` |
| drag | `START_X`, `START_Y`, `END_X`, `END_Y`, `IMAGE_START`, `IMAGE_END` |

Changes to `process.step.*` and `process.summary.md` apply to the next refresh of any session. Changes to `process.md` only affect sessions created afterwards, since existing files keep their text. To apply a changed step template to an old session:

```powershell
uv run python src/main.py --render sessions\<session id>
```
