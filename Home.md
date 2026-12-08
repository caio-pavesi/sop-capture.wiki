Welcome to the **SOP Capture** wiki!

SOP Capture is a Python application that records a person performing a process on their computer, so the process can later be documented as a Standard Operating Procedure (SOP). While it runs it captures:

- every **key press and release**,
- every **mouse click** and **drag** (with x,y positions, start and end),
- a **screenshot** of the monitor on every click and at the start and end of every drag, with a red circle drawn where the mouse action happened,
- the **active window** (title and process) for each step.

Each recording is saved in its own session folder with a machine-readable `events.json` and a human-readable `process.md`.

## Pages

| Page | What it covers |
|---|---|
| [Getting Started](Getting-Started) | Install, run, start/stop recording, a typical workflow |
| [Configuration](Configuration) | CLI options, environment variables and `.env` settings |
| [Output Format](Output-Format) | Session folder layout and the `events.json` structure |
| [Process Document](Process-Document) | `process.md`, its templates and how to customize them |
| [Architecture](Architecture) | Modules, threading model and capture semantics |
| [Privacy and Platforms](Privacy-and-Platforms) | Sensitive data, OS permissions and known limitations |
| [Development](Development) | Tests, linting, adding features |
| [References](References) | Standards this repository follows |
