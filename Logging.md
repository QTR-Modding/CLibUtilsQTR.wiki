# Logging

After initializing SKSE in your plugin's load function, call:

```cpp
#include <CLibUtilsQTR/Logging.hpp>

clib_utilsQTR::SetupLog();
SKSE::log::info("Plugin initialized");
```

Use the `skyrim` feature. `SetupLog()` installs the default spdlog logger and uses your `SKSE::PluginDeclaration` for the filename and version. Logs go in SKSE's log directory.

## Customize defaults

Pass only the fields you want to change:

```cpp
clib_utilsQTR::SetupLog({ .backup_count = 1 });
```

When supplying multiple fields, follow this declaration order:

| Field | Default | Meaning |
| --- | --- | --- |
| `max_file_size` | `2 * 1024 * 1024` | Rotation threshold in bytes |
| `backup_count` | `2` | Backups besides the current log |
| `level` | `trace` without `NDEBUG`, otherwise `info` | Minimum severity recorded |
| `flush_level` | The selected `level` | Minimum severity flushed immediately |

For `MyPlugin`, the default files are `MyPlugin.log`, `MyPlugin.1.log`, and `MyPlugin.2.log`. Rotation happens on opening a session and at the size threshold. Messages below `level` are discarded; recorded messages can remain buffered until a flush. Use `trace` for routine diagnostics.

## Time a scope

From QTR 2.8.0:

```cpp
#include <CLibUtilsQTR/SpeedProfiler.hpp>

{
    clib_utilsQTR::SpeedProfiler timer("Load presets");
    LoadPresets();
}
```

Replace `LoadPresets()` with your work. When the scope ends, the profiler logs elapsed seconds at `info` level, for example:

```text
Load presets: Elapsed time: 0.012
```

It uses the current spdlog logger. Supply spdlog yourself or use the `skyrim` feature.
