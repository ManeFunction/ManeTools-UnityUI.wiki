`ThreeStatesToggle` is a `Toggle` with three states: on, off, and undefined. A click cycles **on → off → undefined → on**. `State` is `bool?` (`true` / `false` / `null`).

![ThreeStatesToggle screenshot](https://raw.githubusercontent.com/wiki/ManeFunction/ManeTools-UnityUI/Images/three-states-toggle.gif)

## Usage

```csharp
using Mane.Unity.UI;
using UnityEngine;

public class FilterRow : MonoBehaviour
{
    [SerializeField] private ThreeStatesToggle _include;

    private void OnEnable() => _include.StateValueChanged += OnChanged;
    private void OnDisable() => _include.StateValueChanged -= OnChanged;

    private void OnChanged(bool? value)
    {
        if (value == null)
            ShowAll();
        else
            Filter(value.Value);
    }
}
```

## Graphics

Unity's `Toggle.graphic` is the **on** visual. Assign:

- `offGraphic` — shown while off
- `undefinedGraphic` — shown while undefined

Alpha fades (`CrossFadeAlpha` in play mode; instantly in edit mode). Missing graphics are skipped.

## Events and `isOn`

- `onStateValueChanged` — `UnityEvent<bool?>`
- `StateValueChanged` — the same listeners, as a C# event
- Setting `isOn` also sets `State` to true or false (never undefined).
- Setting `State` updates `isOn` (`true` → on; `false` and `null` → off).

`ToggleGroup` is **not supported** (`group` is obsolete and throws).

Animation: if the `undefinedGraphic` alpha is non-zero, the state is treated as undefined (`OnDidApplyAnimationProperties`).

## Inspector

A predefined composed control is available, like the standard Unity UI controls, under **GameObject → UI (Canvas) → Three States Toggle - Mane Tools**.

![ThreeStatesToggle inspector](https://raw.githubusercontent.com/wiki/ManeFunction/ManeTools-UnityUI/Images/three-states-toggle.png)
