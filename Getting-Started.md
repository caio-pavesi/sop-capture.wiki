# Getting Started

## Requirements

- Python (the version declared in `pyproject.toml`) and [uv](https://docs.astral.sh/uv/)
- Windows, macOS or Linux (X11). Windows is the most tested platform, see [Privacy and Platforms](Privacy-and-Platforms)

## Install

```powershell
git clone https://github.com/caio-pavesi/sop-capture.git
cd sop-capture
powershell scripts/dev-setup.ps1   # Linux: scripts/dev-setup.sh, macOS: scripts/dev-setup.zsh
```

The setup script synchronizes the dependencies, creates the `.env` file and initializes the docs submodule. If you only need to install the dependencies, `uv sync` is enough.

## Record a process

From the repository root:

```powershell
uv run python src/main.py
```

Recording starts immediately and a **red border** appears around the captured monitor (like screen sharing in Teams) so you know which monitor is being recorded.

| Action | How |
|---|---|
| Stop recording | Press the toggle hotkey (default `Ctrl+Shift+F9`) |
| Start a new session | Press the hotkey again |
| Quit the application | `Ctrl+C` in the terminal |

Useful variants:

```powershell
uv run python src/main.py --wait                      # do not record yet; wait for the hotkey
uv run python src/main.py --monitor 2                 # capture monitor 2 instead of the primary one
uv run python src/main.py --output-dir D:\recordings  # choose where sessions are saved
uv run python src/main.py --hotkey "<ctrl>+<alt>+r"   # change the toggle hotkey
uv run python src/main.py --help                      # all options
```

See [Configuration](Configuration) for every option.

## Typical workflow

1. Close or minimize the terminal, or start with `--wait` so you can arrange your windows first. Clicks in the terminal are recorded like any other click.
2. Make sure the whole process happens on **one monitor**, the one being captured.
3. Press the hotkey (or just start the app) and perform the process with the keyboard and mouse.
4. Press the hotkey to stop. The console prints the session folder and the number of steps saved.
5. Open `sessions/<id>/process.md`, fill in the goal, prerequisites, success criteria and notes. The steps and screenshots are already there. See [Process Document](Process-Document).

## What is and is not recorded

- The hotkey itself is never recorded. The modifier keys pressed as part of the **stop** hotkey are removed from the end of the recording, and key releases left over from the **start** hotkey are ignored.
- Holding a key records a single `key_down` (OS auto-repeat is ignored) followed by one `key_up`.
- Mouse movement is not recorded, except to detect drags.
- Scroll events are not recorded.

## Rebuild `process.md` for an existing session

```powershell
uv run python src/main.py --render sessions\20261207-153742
```

This regenerates the generated parts of `process.md` from `events.json` (for example after editing a template). Your own text in the file is preserved.
