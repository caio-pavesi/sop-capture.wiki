# Development

The project is managed with [uv](https://docs.astral.sh/uv/), linted and formatted with Ruff and tested with pytest. Always run commands through `uv run`.

## Setup

```powershell
powershell scripts/dev-setup.ps1   # Linux: scripts/dev-setup.sh, macOS: scripts/dev-setup.zsh
```

## Checks

```powershell
uv run ruff check .
uv run ruff format --check .
uv run pytest
```

Apply Ruff fixes and formatting with `uv run ruff check . --fix` and `uv run ruff format .`. Run one test module with `uv run pytest tests/test_recorder.py`.

## Tests

| Module | Covers |
|---|---|
| `test_gesture.py` | Click vs. drag detection |
| `test_recorder.py` | Whole recording flow with fake input and screenshots; output is validated against `schemas/events.schema.json` |
| `test_screenshots.py` | Marker drawing on real pixels, including image scaling |
| `test_input_listeners.py` | Key naming |
| `test_process_doc.py` | `process.md` rendering, preserving user text, `--render` |
| `test_overlay.py` | Border geometry |

Hardware-dependent parts (pynput hooks, real screenshots, window lookup, the Tk border) are covered by manual smoke tests rather than automated tests.

## Dependencies

Runtime dependencies (`[project].dependencies`): `pynput`, `mss`, `pillow`, `python-decouple`. Development tools (Ruff, pytest, `jsonschema`, ...) are in the `dev` group of `[dependency-groups]`.

## Conventions

- Application modules are imported directly (`from recorder import Recorder`). `pythonpath = ["src"]` for pytest and `extraPaths = ["src"]` for Pyright must stay aligned.
- Environment-backed configuration belongs in `src/settings.py`.
- Keep slow work out of the pynput callbacks; they must only stamp and enqueue.
- When changing the `events.json` structure, update `schemas/events.schema.json`, `models.py`, `process_doc.py`, the tests and the [Output Format](Output-Format) page together.
- Record notable changes in `CHANGELOG.md` and use Conventional Commit messages.

## Ideas not implemented yet

Keyboard text aggregation, scroll events, mouse path sampling during drags, delayed after-click screenshots, password-field masking, a GUI and cross-session templates for `process.md`.
