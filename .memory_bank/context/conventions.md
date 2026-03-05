# Coding Conventions

## General
- No over-engineering — keep plugins focused and simple
- Don't add features, abstractions, or error handling beyond what's needed
- Only validate at system boundaries (subprocess calls, file I/O, user input)

## Python Backend
- All `Plugin` methods must be `async def`
- Type-annotate all public methods — frontend types must match Python signatures exactly
- Log significant state changes: `decky.logger.info/warning/error(...)`
- Store persistent data in `decky.DECKY_PLUGIN_SETTINGS_DIR`, never hardcoded paths
- Cancel/clean up any running tasks in `_unload()`

## TypeScript Frontend
- Remove event listeners in `onDismount()`
- Keep component state minimal — only what the UI needs
- Use `ToggleField` for boolean settings, `ButtonItem` for actions

## Naming
- Python callable methods: `snake_case`
- Frontend callable wrappers: `camelCase`, matching the Python name
- Event names: `snake_case` strings
