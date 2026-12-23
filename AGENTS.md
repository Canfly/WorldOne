# Repository Guidelines

## Communication

- Keep repository documentation in English.
- The project owner communicates in Russian; use Russian in conversation unless asked otherwise. Casual humor is acceptable.

## Project Structure and Module Organization

WorldOne is an experimental Python prototype with a FastAPI WebSocket server, a Pygame client, and a Pygame map editor.

- `WorldOneServer.py` runs the FastAPI server and loads `map.json` at startup. It assigns houses, tracks players in memory, and broadcasts player and chat events over WebSocket.
- `WorldOneClient.py` connects to `ws://localhost:8000/ws`, renders the map and players, and sends road-only movement from arrow keys.
- `mapeditor.py` opens `map.json` in a Pygame editor. Edits are in memory only; there is no save or export feature.
- `map.json` is the live 50x27 map consumed by the server and editor. Keep its schema consistent with existing keys (`map_size`, `tile_size`, `tiles`).
- `maps/` contains example maps such as `maps/Proto.json`; these are not loaded automatically.
- `NotoEmoji-VariableFont_wght.ttf` is required by the client and editor at the repository root, but it is ignored by Git and not tracked. Do not assume it is present.
- `requirements.txt` lists unpinned runtime dependencies.
- `PLAN.md` tracks known gaps and proposed work. `CHAT.md` is a historical work log.

## Build, Test, and Development Commands

Run scripts directly with Python from the repository root; the scripts use relative paths for `map.json` and the font.

- `pip install -r requirements.txt` installs runtime dependencies.
- `python WorldOneServer.py` starts the server at `http://127.0.0.1:8000`.
- `python WorldOneClient.py` starts the client and connects to `ws://localhost:8000/ws`.
- `python mapeditor.py` opens the editor for `map.json`.

There is currently no build step, container configuration, or CI workflow.

## Coding Style and Naming Conventions

Follow the current Python style in the repo:

- Use 4-space indentation and keep lines readable.
- Use `snake_case` for functions and variables (examples: `send_move`, `tile_size`).
- Keep script filenames in the existing CamelCase style (examples: `WorldOneServer.py`).
- Match nearby code: the scripts are currently small, top-level, procedural modules; avoid unrelated restructuring in focused changes.
- No formatter or linter is configured; keep changes consistent with nearby code.

## Testing Guidelines

There are no automated tests yet. If you add tests, document the test framework and provide a single command to run them (for example `pytest`). Test map schema validation, movement boundaries, WebSocket protocol messages, and editor behavior without requiring a display where practical.

## Commit and Pull Request Guidelines

Early history uses short version-style messages (for example `0.1.1 WORK`), while later commits use descriptive English messages. Keep messages concise and consistent with recent history unless the team agrees on a convention.

For pull requests, include:

- A short description of the change and affected files.
- Steps to run the server, client, or editor when relevant.
- Screenshots or short clips for visible UI changes.
- A note about any `map.json` schema changes and related script updates.

## Configuration and Data Files

- `map.json` is the live map consumed by the server and editor. Preserve existing keys (`map_size`, `tile_size`, `tiles`) and keep row and column counts consistent with `map_size`.
- Example and experimental files under `maps/` should be preserved unless a change explicitly targets them.
- Do not commit secrets, local environment files, or credentials. `.env` files and virtual environments are ignored.
- No license file is currently present; do not assume licensing terms or add one without owner approval.
