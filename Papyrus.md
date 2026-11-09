# Papyrus

Use the `skyrim` feature and your engine PCH. Call these helpers when the VM is available.

## Global functions

Call a global function in your plugin's script:

```cpp
#include <CLibUtilsQTR/Papyrus.hpp>

const bool dispatched =
    Papyrus::CallFunction("MyPluginUtils", "NotifyReady");
```

`MyPluginUtils.psc` contains:

```papyrus
Scriptname MyPluginUtils

Function NotifyReady() Global
    Debug.Trace("MyPlugin is ready")
EndFunction
```

Compile it and install `Scripts/MyPluginUtils.pex` with your mod. The call writes `MyPlugin is ready` to the Papyrus log when Papyrus logging is enabled. Change the script and function names to call your own function; pass its arguments after the function name.

## Instance methods

From QTR 2.8.0, `CallMethod()` calls a method on a form's script object. For a valid `RE::BGSKeyword* keyword`:

```cpp
RE::BGSLocation* location = nullptr;
RE::TESObjectREFR* ref1 = nullptr;
RE::TESObjectREFR* ref2 = nullptr;

const bool dispatched = Papyrus::CallMethod(
    keyword, "Keyword", "SendStoryEvent",
    location, ref1, ref2, std::int32_t{0}, std::int32_t{0});
```

Pass the form, its Papyrus class (`"Keyword"`), the method (`"SendStoryEvent"`), then the event's location, two references and two integers. Replace the null objects and zero values with your event data. Keep null pointers typed so the VM receives the correct types. The helper finds or creates and binds the script object.

Both call helpers return whether dispatch was accepted, not the script's result or completion. Argument types and order must match the Papyrus declaration.

## Bound script objects

A bound script object is the VM's script instance associated with a form.

| Operation | Use |
| --- | --- |
| `GetHandle(form)` | Obtain a VM handle |
| `GetObjectPtr(form, class_name, create)` | Find the bound object; optionally create and bind one |
| `GetAttachedScript(script_name, form)` | Inspect an attached script entry |

Supply a valid form. Use `create = false` for inspection. Keep the smart pointer from `GetObjectPtr()` while using it; do not retain `GetAttachedScript()`'s raw pointer across VM state changes.
