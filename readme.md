# ratatui-json-editor — Project Summary

Short description

- A small terminal-based Demo JSON editor built with Rust and ratatui from offical Document.
- Lets the user interactively create key/value pairs in a TUI and optionally print them as JSON on exit.

Key metadata

- Name: ratatui-json-editor
- Version: 0.1.0
- Rust edition: 2024

Primary dependencies

- ratatui = 0.29.0 — terminal UI toolkit (with crossterm backend usage in this project)
- serde = 1.0 (derive feature enabled) — serialization/deserialization
- serde_json = 1.0 — JSON handling and serialization

Project structure (important files)

- `Cargo.toml` — crate metadata and dependencies.
- `src/main.rs` — application entrypoint: terminal setup, event loop, and app lifecycle. Key functions:
  - `main()` sets up the terminal, runs the app, restores the terminal, and prints JSON buffer on success.
  - `run_app()` contains the main event loop handling keyboard events and screen transitions.
- `src/app.rs` — core application state and logic:
  - `App` struct holds `key_input`, `value_input`, `pairs` (HashMap<String, String>), `current_screen`, and `currently_editing`.
  - Methods: `new()`, `save_key_value()`, `toggle_editing()`, and `print_json()`.
- `src/ui.rs` — rendering code using `ratatui`:
  - `ui()` draws the title, key/value list, footer hints, and modal popups for editing and exit confirmation.
  - `centered_rect()` helper for centering popups.

User experience / UI behavior

- Normal mode shows a list of added key/value pairs and a bottom status bar with hints.
- Press `e` to enter editing mode (starts editing the key); typing adds characters to the key or value.
- Press `Tab` to toggle between editing the key and value.
- Press `Enter` to commit the key/value pair to the in-memory `pairs` map.
- Press `q` to trigger exit confirmation; confirm with `y` to print the JSON buffer to stdout.

Build & run

- Build with: `cargo build --release`
- Run with: `cargo run --release`

Notes, assumptions, and next steps

- The project uses stderr as the terminal backend (likely to avoid interfering with stdout JSON output). When the user chooses to output JSON, the app restores the terminal and prints to stdout.
- There is no tests folder or CI configured in the repository root.

Potential improvements

- Add command-line flags to load/save files, choose output path, or edit existing JSON.
- Add basic error handling and logging.
- Add unit tests for `App` methods and UI snapshot tests if desired.

Verification performed

- Read source files and `Cargo.toml` to extract metadata and runtime behavior.

End of summary.
