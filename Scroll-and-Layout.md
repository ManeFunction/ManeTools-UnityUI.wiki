# Scroll and Layout

Helpers for `ScrollRect` and RectTransform layout callbacks.

## Snap

Moves content so a child sits at the content origin, plus an optional offset. Calls `Canvas.ForceUpdateCanvases()` first.

```csharp
using Mane.Unity.UI;
using UnityEngine.UI;

scroll.SnapTo(row.transform);
scroll.SnapTo(row.transform, new Vector2(0f, 12f));
scroll.SnapXTo(row.transform, 8f);
scroll.SnapYTo(row.transform);
```

`SnapTo` keeps the current position on axes that are **not** enabled (`horizontal` / `vertical`). `SnapXTo` / `SnapYTo` only write that axis.

## ManeUIBehaviour

`UIBehaviour` with a cached `rectTransform` (same idea as `transform`). Requires a `RectTransform`. Subclass this instead of reaching for `GetComponent<RectTransform>()` on every callback.

## RectTransformChangedCatcher

Forwards `OnRectTransformDimensionsChange` as a C# event. One per GameObject.

```csharp
catcher.OnRectTransformDimensionsChanged += rt => Relayout(rt);
```

**Add Component → Mane Tools → UI → RectTransformChanged Catcher**.
