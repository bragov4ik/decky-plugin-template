# Project Context

## What This Is
A Decky Loader plugin for Steam Deck, built on the official Decky Plugin Template.

## Architecture

```
src/index.tsx  →  Rollup (@decky/rollup)  →  dist/index.js   (frontend bundle)
main.py                                                         (Python backend)
```

- **Frontend:** React 19 + TypeScript, bundled with Rollup via `@decky/rollup`
- **Backend:** Python 3 async class (`Plugin` in `main.py`), executed by Decky Loader
- **IPC:** `callable()` (frontend → backend RPC), `decky.emit()` (backend → frontend events)
- **Package manager:** pnpm v9

## Key Files

| File | Role |
|------|------|
| `main.py` | Python backend — `Plugin` class with async lifecycle + public callable methods |
| `src/index.tsx` | React frontend — `definePlugin()` entry point |
| `plugin.json` | Metadata: name, author, api_version, flags |
| `package.json` | Frontend deps & build scripts |
| `rollup.config.js` | Minimal rollup config (delegates to `@decky/rollup`) |
| `decky.pyi` | Python type stubs for Decky API — reference only, do not modify |
| `.vscode/tasks.json` | Build/deploy automation tasks |
| `.vscode/settings.json` | Local: deckip, deckport, deckuser, pluginname — gitignored |

## Build & Deploy
- `pnpm run build` → compiles frontend to `dist/index.js`
- VSCode task "builddeploy" → rsync to Steam Deck + `systemctl restart plugin_loader`
- `.vscode/settings.json` must have `deckip`, `deckport`, `deckuser`, `pluginname` set

## plugin.json
```json
{
  "name": "Plugin Name",
  "author": "Author",
  "flags": ["debug"],
  "api_version": 1
}
```
Flags: `"debug"` enables debug mode, `"_root"` makes backend run as root (needed for system-level ops).
