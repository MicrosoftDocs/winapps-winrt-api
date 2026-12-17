---
-api-id: T:Microsoft.UI.Xaml.Controls.Charts.DateTimeAxis
-api-type: winrt class
---

# Microsoft.UI.Xaml.Controls.Charts.DateTimeAxis

## -description

Represents a Cartesian axis that plots date and time values.

## -remarks

> [!IMPORTANT]
> These APIs are experimental and might change or be removed in a future release. Don't use them in production apps.

Assign this axis to [CartesianSeries.XAxis](cartesianseries_xaxis.md) when its samples contain date-time values. Null bounds are chosen automatically from the data.

Set the `Minimum` and `Maximum` date-time bounds in code; XAML has no text syntax for `Windows.Foundation.DateTime`. These bounds are not dependency properties. When both are set, the minimum must be earlier than the maximum; invalid assignments fail with `E_INVALIDARG` without changing the axis.

`IntervalType` and `LabelFormat` can be set in markup. `LabelFormat` uses `Windows.Globalization.DateTimeFormatting.DateTimeFormatter` templates.

## -see-also

[Chart control for WinUI apps](/windows/apps/develop/ui/controls/chart)
