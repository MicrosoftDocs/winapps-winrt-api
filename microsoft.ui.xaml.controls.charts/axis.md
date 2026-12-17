---
-api-id: T:Microsoft.UI.Xaml.Controls.Charts.Axis
-api-type: winrt class
---

# Microsoft.UI.Xaml.Controls.Charts.Axis

## -description

Provides common visibility and labeling properties for chart axes.

## -remarks

> [!IMPORTANT]
> These APIs are experimental and might change or be removed in a future release. Don't use them in production apps.

Use [CategoryAxis](categoryaxis.md) for categories, [DateTimeAxis](datetimeaxis.md) for date-time categories, or [LinearAxis](linearaxis.md) for numeric values. `Axis` is the common base class and has a protected constructor.

Hiding an axis with [Axis.IsVisible](axis_isvisible.md) hides its line, title, tick marks, and tick labels, but does not hide the grid lines controlled by [CartesianAxis.GridLines](cartesianaxis_gridlines.md).

## -see-also

[Chart control for WinUI apps](/windows/apps/develop/ui/controls/chart)
