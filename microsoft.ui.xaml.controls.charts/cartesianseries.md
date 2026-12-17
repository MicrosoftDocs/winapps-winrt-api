---
-api-id: T:Microsoft.UI.Xaml.Controls.Charts.CartesianSeries
-api-type: winrt class
---

# Microsoft.UI.Xaml.Controls.Charts.CartesianSeries

## -description

Provides the common data, axis, stroke, label, and marker properties for Cartesian series.

## -remarks

> [!IMPORTANT]
> These APIs are experimental and might change or be removed in a future release. Don't use them in production apps.

Create a [LineSeries](lineseries.md), [AreaSeries](areaseries.md), or [BarSeries](barseries.md); this base class has a protected constructor.

`XValues` and `XAxis` always refer to the category dimension. `YValues` and `YAxis` always refer to the value dimension, including for horizontal bars. They do not name physical screen edges.

`XAxis` and `YAxis` are ordinary WinRT properties, not dependency properties. Use `{x:Bind}` or code assignment rather than `{Binding}`, style setters, or animation.

Brushes supply solid colors rather than general brush painting. Stroke and marker brushes fall back to the chart palette; `DataLabelBrush` falls back to `Chart.Foreground`.

`ShowDataLabels` and `ShowDataMarkers` control default adornments only. Explicit entries in the override maps can be displayed even when the corresponding switch is false.

## -see-also

[Chart control for WinUI apps](/windows/apps/develop/ui/controls/chart)
