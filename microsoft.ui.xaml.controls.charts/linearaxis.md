---
-api-id: T:Microsoft.UI.Xaml.Controls.Charts.LinearAxis
-api-type: winrt class
---

# Microsoft.UI.Xaml.Controls.Charts.LinearAxis

## -description

Represents a Cartesian axis that plots numeric values on a linear scale.

## -remarks

> [!IMPORTANT]
> These APIs are experimental and might change or be removed in a future release. Don't use them in production apps.

Assign this axis to [CartesianSeries.YAxis](cartesianseries_yaxis.md), the value slot. The nullable `Minimum`, `Maximum`, and `Spacing` properties select their values automatically when null.

Non-null bounds must be finite, and the minimum must be less than the maximum. Non-null spacing must be finite and positive, and cannot exceed the range when both bounds are set. Invalid assignments fail with `E_INVALIDARG` and leave the axis unchanged.

These three properties are ordinary WinRT properties, not dependency properties. Use code, `{x:Bind}`, or supported XAML attribute syntax; do not use `{Binding}`, style setters, or animation for these properties.

## -see-also

[Chart control for WinUI apps](/windows/apps/develop/ui/controls/chart)
