# Geometry and drawing

## Oriented bounding boxes

An oriented bounding box stores a center, half-size extents, and rotation:

```cpp
#include <DirectXCollision.h>
#include <CLibUtilsQTR/BoundingBox.hpp>

bool ReadBounds(RE::TESObjectREFR* object,
                DirectX::BoundingOrientedBox& bounds) {
    return object && BoundingBox::GetOBB(object, bounds);
}
```

Use `skyrim` and provide DirectXMath/DirectXCollision headers in your build. The helper needs engine declarations from your PCH.

The reference overload uses local bounds and the loaded model's world scale and transform. Without current 3D, it uses the reference's scale, position and angles. It returns false when no bounds are obtained.

### Optional bounds

The three boolean options below default to false, in this argument order. The two fallback options are available from QTR 2.8.0.

| Argument | When enabled |
| --- | --- |
| `allowAABB` | Try the Havok world axis-aligned bounding box before model bounds |
| `allowWorldBoundFallback` | If model bounds are missing, use a cube centered on the loaded model's bounding sphere, with half-extents equal to its positive radius |
| `allowPositionFallback` | If no preceding enabled source succeeds, use a cube centered on the reference's position, with half-extents of one Skyrim unit |

For a valid `object`, enable both estimates while keeping model bounds first:

```cpp
const bool found = BoundingBox::GetOBB(
    object, bounds, /*allowAABB=*/false,
    /*allowWorldBoundFallback=*/true, /*allowPositionFallback=*/true);
```

Each fallback can be enabled independently. With both enabled, the world-bound cube takes precedence over the position cube.

A separate `GetOBB(RE::bhkRigidBody*, ...)` uses the body's shape and transform; its default converts Havok units to Skyrim units.

`ClosestPointOnOBB()` can return an interior point. `ClosestPointOnOBBSurface()` finds a surface point. Both use a box you already obtained.

## Diagnostic shapes

Once your plugin has a debug overlay running, enqueue a line. `DrawDebug.hpp` also expects `namespace logger = SKSE::log;` in your PCH:

```cpp
#include <DirectXCollision.h>
#include <CLibUtilsQTR/DrawDebug.hpp>

constexpr int lifetimeMilliseconds = 1000;
DebugAPI_IMPL::DebugAPI::GetSingleton()->DrawLineForMS(
    from, to, lifetimeMilliseconds,
    DebugAPI_IMPL::DrawDebug::Colors::RED);
```

`from` and `to` are `RE::NiPoint3` world positions. Circles and spheres are also available; `DebugAPI_IMPL::DrawDebug` contains capsule and oriented-box helpers.

`DebugOverlayMenu` expects the movie `BetterThirdPersonSelection/overlay_menu`, which these headers do not supply, and registers under `"HUD Menu"`. Provide the movie and check that menu name before installing the overlay.

`Register()` registers and requests showing the menu. Its `AdvanceMovie()` calls `DebugAPI::Update()` to render and expire lines. `Show()` and `Hide()` send menu messages.

Keep engine/UI operations in the appropriate game-thread lifecycle. Queue locking does not make arbitrary engine/UI access safe from workers.
