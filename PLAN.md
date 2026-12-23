# WorldOne Development Plan

This plan describes known gaps in the current tracked source and possible future work. Items are proposals, not existing functionality.

## Current Baseline

- A FastAPI server loads `map.json` once at startup and keeps players, houses, and derived tile lists in memory.
- A Pygame client connects over WebSocket, renders tiles with emoji, and requests movement only onto `road` tiles.
- A Pygame editor paints tiles in memory but does not save `map.json`.
- `maps/Proto.json` is an example map not loaded automatically.
- There are no automated tests, no CI workflow, no dependency version pins, and no declared license.

## Near-Term Correctness and Maintainability

1. **Add a test foundation.** Introduce `pytest` tests for map schema shape, tile names, movement bounds and road checks, and WebSocket message formats. Document one command to run them.
2. **Make movement server-authoritative.** The server currently accepts any `x` and `y` sent by a client. Validate bounds, tile alignment, adjacency, and road tiles on the server before broadcasting; keep client checks for responsiveness.
3. **Fix session lifecycle behavior.** Decide how house ownership is released on disconnect or server restart. The current disconnect path removes the player but leaves `house["owner"]` set.
4. **Handle protocol errors visibly.** The client ignores server messages without a `map` key, including the `No available houses` error. Add a clear failure state or retry path.
5. **Add editor save/load.** Implement explicit loading and saving of `map.json` in the editor, preferably with validation and safe write behavior. Also consider resizing maps and avoiding palette clicks outside the palette bounds.
6. **Improve client usability.** The fixed 800x600 window clips maps larger than the window. Consider scaling, a camera, or a resizable window. Add a chat input and rendering if chat is kept as a feature, or remove dead server chat support after a decision.
7. **Document local dependencies and reproducibility.** Pin or constrain dependency versions. Document how contributors obtain the required untracked `NotoEmoji-VariableFont_wght.ttf` file and check its redistribution terms separately from the project code.

## Future Research and Development

- **Map format evolution:** Research whether `map.json` needs validation, versioning, layered data, object metadata, or multiple selectable maps while keeping `maps/Proto.json` and existing experimental maps usable.
- **Gameplay for existing tile types:** The server already collects coordinates for houses, factories, stores, farms, mines, schools, hospitals, police stations, parks, power plants, and water pumps, but they have no mechanics. Research a minimal gameplay loop using these types before adding new ones.
- **Persistence:** If multiplayer state should survive restarts, evaluate simple file snapshots versus a database, including crash safety and concurrent access.
- **Protocol design:** Consider versioned JSON messages, server-side validation, input limits, and connection handling for malformed or abusive clients.
- **Deployment and packaging:** Decide whether the prototype remains local-only or needs configurable host/port settings, packaging, and a deployment path.

## Compatibility and Preservation Notes

- Preserve experimental projects and example assets under `maps/` unless a task explicitly changes them.
- Do not assume the project has a license; any distribution or dependency bundling decision needs owner input.
- Keep changes small and verify edits against actual behavior rather than adding claims of unfinished features to documentation.
