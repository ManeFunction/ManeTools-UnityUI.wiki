In terms of localization and UI counters, base Unity tools let you either define a static layout and vary the font size (which leads to inconsistent text, weird spacing and a different font size for every label)

![Defined by Layout](https://raw.githubusercontent.com/wiki/ManeFunction/ManeTools-UnityUI/Images/defined-by-layout.png)

or let you size the text's parent by the length of the text (which makes it inconsistent with other layout elements).

![Defined by Text](https://raw.githubusercontent.com/wiki/ManeFunction/ManeTools-UnityUI/Images/defined-by-text.png)

In some cases it even blows up your UI, making it impossible to make different controls work together.

![Layout blowup](https://raw.githubusercontent.com/wiki/ManeFunction/ManeTools-UnityUI/Images/layout-blowup.png)

`MaxTMProSize` minimizes the downsides of these two approaches by combining them.
Layout size is still driven by the text label, but now you can set a Maximum Width:

![Max Width](https://raw.githubusercontent.com/wiki/ManeFunction/ManeTools-UnityUI/Images/max-width.png)

and Maximum Height, if you need it.

![Max Size both](https://raw.githubusercontent.com/wiki/ManeFunction/ManeTools-UnityUI/Images/max-size-both.png)

`MaxTMProSize` caps a `TextMeshProUGUI`'s preferred size. It is a layout element itself with layout priority 2, so the capped value wins over the text and over a `LayoutElement` with the default priority (1). **Zero on an axis means no cap**: the text's own preferred size, or a `LayoutElement`'s, applies.

Requires `TextMeshProUGUI` on the same GameObject (`ExecuteAlways`, one instance per object). Disabling or removing the component removes the caps.

```csharp
using Mane.Unity.UI;

maxSize.MaxWidth = 240;  // pixels
maxSize.MaxHeight = 0;   // unlimited height
```

## Inspector

Custom `ManeEditor` (UXML). Width/height fields use `LimitedFloatField` (decimal values are allowed): **0** shows as **Unlimited** rather than a raw zero.

![Max Size Inspector](https://raw.githubusercontent.com/wiki/ManeFunction/ManeTools-UnityUI/Images/max-size-inspector.png)
