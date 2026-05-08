# GameFork Godot HTML5 Fixture

Minimal public fixture for GameFork Plan 11c.

This repository is intentionally small. It mimics the file layout and manifest
shape of a Godot 4.3+ HTML5 single-thread export so GameFork can validate:

- `format: "godot"` manifest handling
- `engine: "godot"` / `engine_version` / `web_threads: false`
- local Node Runtime dispatch through `127.0.0.1`
- `.wasm` MIME and optional Brotli sidecar serving

It is not a full Godot export produced by the Godot editor.
