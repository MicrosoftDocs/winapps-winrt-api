---
-api-id: P:Microsoft.UI.Xaml.Controls.Charts.LinearAxis.Minimum
-api-type: winrt property
---

# Microsoft.UI.Xaml.Controls.Charts.LinearAxis.Minimum

## -description

Gets or sets the optional lower bound of the axis; null selects the bound automatically.

## -property-value

The optional lower bound. The default is `null`, which selects the bound automatically.

## -remarks

Non-null bounds must be finite, and the minimum must be less than the maximum. Non-null spacing must be finite and positive, and cannot exceed the range when both bounds are set. Invalid assignments fail with `E_INVALIDARG` and leave the axis unchanged.

These three properties are ordinary WinRT properties, not dependency properties. Use code, `{x:Bind}`, or supported XAML attribute syntax; do not use `{Binding}`, style setters, or animation for these properties.

## -see-also

[Chart control for WinUI apps](/windows/apps/develop/ui/controls/chart)
