# WorldOne

![Status](https://img.shields.io/badge/status-experimental%20prototype-orange)
![Tests](https://img.shields.io/badge/tests-none-lightgrey)
![CI](https://img.shields.io/badge/CI-none-lightgrey)
![License](https://img.shields.io/badge/license-not%20specified-lightgrey)

WorldOne is a small experimental Python multiplayer map prototype. It consists of a FastAPI WebSocket server, a Pygame desktop client, and a Pygame map editor. The server loads a tile map from `map.json`, assigns each connecting client an unowned house, and relays player positions and optional chat messages. The client renders the tile map with emoji and lets the player move between `road` tiles.

This is a prototype, not a finished game. It has no automated tests, continuous integration, packaged builds, or declared license.

## What currently exists

| Component | Actual behavior | Notable limits |
| --- | --- | --- |
| `WorldOneServer.py` | Serves an HTTP `Hello, world!` response at `/`, accepts WebSocket clients at `/ws`, loads `map.json` at startup, assigns a random unowned house, tracks players in memory, and broadcasts `player_joined`, `player_moved`, `player_left`, and `chat` messages. | State is in memory and resets on restart. Movement coordinates from clients are not checked against roads or bounds. The assigned house's owner is not cleared on disconnect. If no house is free, the server sends an error message instead of starting the session. Chat is relayed but the client has no chat UI. |
| `WorldOneClient.py` | Connects to `ws://localhost:8000/ws`, renders tiles as colored squares with emoji, draws players as blue circles, and sends movement when an arrow key targets a `road` tile inside the map bounds. | Window is fixed at 800x600, so a larger map is clipped. The client depends on a local emoji font file. It has no chat input, no handling for the server's no-house error, and no gameplay beyond movement. |
| `mapeditor.py` | Opens `map.json`, displays the map and emoji palette, and lets the user paint the currently selected tile type by clicking. | There is no save or export action; edits exist only in memory and are lost when the editor closes. |
| `map.json` | Active 50x27 map with `tile_size` 28 used by the server and editor. | Map layout and player state are not persisted back from either tool. |
| `maps/Proto.json` | Small 10x10 example map using the same schema. | It is not loaded automatically by the server or editor. |

Supported tile names are `grass`, `road`, `house`, `factory`, `store`, `farm`, `mine`, `school`, `hospital`, `police`, `park`, `power_plant`, and `water_pump`. The server collects coordinates for many of these tile types, but only house assignment and road movement currently affect behavior.

## Requirements and setup

The dependencies are listed in `requirements.txt` without pinned versions: `fastapi`, `uvicorn`, `pygame`, `websocket-client`, and `websockets`. No Python version is pinned.

```sh
pip install -r requirements.txt
```

Run all scripts from the repository root because the scripts open `map.json` and the font using relative paths.

The client and editor require the emoji font at `./NotoEmoji-VariableFont_wght.ttf`. That file is listed in `.gitignore` and is **not tracked in this repository**, so it must be supplied locally with that exact filename before running the client or editor. The server does not use the font.

## Running

Start the server:

```sh
python WorldOneServer.py
```

It listens on `http://127.0.0.1:8000`; WebSocket clients connect to `ws://localhost:8000/ws`.

In a second terminal, start the client:

```sh
python WorldOneClient.py
```

Use the arrow keys to move one tile at a time. The client only accepts moves onto `road` tiles that fall within the map dimensions. Each new client must have an unowned house available; otherwise the server replies with an error that the client does not currently display.

To edit the active map file:

```sh
python mapeditor.py
```

Click a tile on the map to paint it with the selected palette tile, or click the bottom palette to select a tile type. The editor does not write changes back to `map.json`.

## Project documentation

- `AGENTS.md` contains repository structure and contribution guidelines.
- `PLAN.md` lists known gaps and possible future research and development.
- `CHAT.md` is a Russian-language work log from the project history.

## License

No license file is present in the repository. Reuse and redistribution terms are not specified.
