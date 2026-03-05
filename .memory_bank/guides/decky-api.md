# Decky API Guide

## Frontend → Backend (callable)
```typescript
const myFn = callable<[arg1: string, n: number], ReturnType>("python_method_name");
const result = await myFn("value", 42);
```
- First type param: tuple of argument types
- Second type param: return type
- String arg must match the Python method name exactly

## Backend → Frontend (events)
```python
await decky.emit("event_name", arg1, arg2)
```
```typescript
const listener = addEventListener<[string, number]>("event_name", (a, b) => { ... });
removeEventListener("event_name", listener); // always clean up in onDismount
```

## Python Backend Skeleton
```python
import decky
import asyncio

class Plugin:
    async def _main(self):
        # Called when plugin loads. Set up state here.
        self.loop = asyncio.get_event_loop()
        decky.logger.info("Plugin loaded")

    async def _unload(self):
        # Called when plugin is stopped. Cancel tasks, close handles.
        pass

    async def _uninstall(self):
        # Called on uninstall. Remove any side effects on the system.
        pass

    async def _migration(self):
        # Called before _main on version upgrade. Migrate settings/data.
        decky.migrate_settings(...)
        decky.migrate_runtime(...)
        decky.migrate_logs(...)

    # Any public async method is callable from the frontend:
    async def my_method(self, arg: str) -> str:
        return arg
```

## Decky Python Constants
```python
decky.DECKY_PLUGIN_SETTINGS_DIR  # persistent config storage
decky.DECKY_PLUGIN_RUNTIME_DIR   # runtime data
decky.DECKY_PLUGIN_DIR           # plugin root directory
decky.DECKY_USER_HOME            # Steam Deck user home (/home/deck)
decky.logger                     # standard logging.Logger
```

## Frontend Plugin Entry Point
```typescript
export default definePlugin(() => {
  const listener = addEventListener<[string]>("some_event", (data) => { ... });

  return {
    name: "My Plugin",
    titleView: <div className={staticClasses.Title}>My Plugin</div>,
    content: <Content />,
    icon: <FaSomeIcon />,
    onDismount() {
      removeEventListener("some_event", listener);
    },
  };
});
```

## UI Components (`@decky/ui`)
| Component | Use for |
|-----------|---------|
| `PanelSection` | Grouped section with optional title |
| `PanelSectionRow` | Row inside a PanelSection |
| `ButtonItem` | Clickable action button |
| `ToggleField` | Boolean on/off toggle |
| `Navigation` | Programmatic routing |
| `staticClasses` | Standard CSS class names |

## Notifications
```typescript
toaster.toast({ title: "My Plugin", body: "Something happened" });
```
