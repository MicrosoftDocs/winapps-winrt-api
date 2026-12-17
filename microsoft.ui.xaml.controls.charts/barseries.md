---
-api-id: T:Microsoft.UI.Xaml.Controls.Charts.BarSeries
-api-type: winrt class
---

# Microsoft.UI.Xaml.Controls.Charts.BarSeries

## -description

Represents a Cartesian series that displays values as horizontal bars or vertical columns.

## -remarks

> [!IMPORTANT]
> These APIs are experimental and might change or be removed in a future release. Don't use them in production apps.

Set [BarSeries.Orientation](barseries_orientation.md) to choose horizontal bars or vertical columns. In either orientation, `XValues` supplies categories and `YValues` supplies bar lengths. Explicit axis references follow those data dimensions, not physical screen edges.

If an orientation change conflicts with shared axes, the requested property value is retained and a diagnostic is written, but the last usable rendered orientation remains active.

## -see-also

[Chart control for WinUI apps](/windows/apps/develop/ui/controls/chart)
