# Repository Guidelines

## Project Structure & Module Organization

This is a small Godot 4.7 project. The root contains the project configuration (`project.godot`), main scene (`control.tscn`), and gameplay scripts: `main.gd` builds the game flow and UI, `game_state.gd` owns run and round logic, and `items.gd` defines consumable effects. Keep game-specific scenes, scripts, and assets in the root unless a feature merits a clearly named subfolder. `addons/ziva_agent/` is a bundled editor plugin; avoid changing its vendor files for gameplay work. Godot’s generated `.godot/` cache is ignored.

## Build, Test, and Development Commands

Run commands from the repository root with Godot 4.7 available on `PATH`:

- `godot --path .` launches the project using its configured main scene.
- `godot --headless --path . --editor --quit` opens the project in headless editor mode and exits, useful for resource import and project validation.
- `godot --headless --path . --export-release "Windows Desktop" build/game.exe` exports a release build. Create `build/` first; the committed preset otherwise points to a machine-specific path.

There is no configured automated test suite or test directory. Exercise gameplay flows in the running game and check Godot’s debugger for script or resource errors.

## Coding Style & Naming Conventions

Follow `.editorconfig` (UTF-8) and existing GDScript conventions: tabs for indentation, `snake_case` for files, variables, and functions, and `PascalCase` for classes and custom types. Use `@export` for gameplay tuning values intended to be adjusted in the Inspector. Keep reusable game rules in `game_state.gd` or `items.gd`; keep presentation and screen transitions in `main.gd`. Use `res://` resource paths and let Godot maintain paired `.uid` files.

## Testing Guidelines

No test framework or coverage target is configured. For changes to scoring, rounds, shop purchases, or items, manually verify the affected flow in Godot and watch for errors in the debugger. For scene or resource changes, run the headless editor command above to catch import and parse problems.

## Commit & Pull Request Guidelines

This checkout contains no Git history, so repository-specific commit conventions cannot be confirmed. Use a short imperative commit subject (for example, `Fix shop refresh pricing`). Pull requests should describe the player-visible change, list validation performed, link related issues when available, and include screenshots for UI changes.

## Configuration & Generated Files

Do not commit generated `.godot/` cache files or machine-specific export output. Keep export paths local to the developer’s environment or set them when invoking export; review `export_presets.cfg` before sharing changes to platform settings.
