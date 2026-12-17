---
-api-id: T:Microsoft.UI.Xaml.Controls.Charts.Chart
-api-type: winrt class
---

# Microsoft.UI.Xaml.Controls.Charts.Chart

## -description

Displays one or more Cartesian data series with configurable axes and a legend.

## -remarks

> [!IMPORTANT]
> These APIs are experimental and might change or be removed in a future release. Don't use them in production apps.

Use [LineSeries](lineseries.md), [AreaSeries](areaseries.md), or [BarSeries](barseries.md) to display data. [Chart.Data](chart_data.md) retains [Samples](samples.md) handles, [Chart.Axes](chart_axes.md) contains explicitly configured axes, and [Chart.Series](chart_series.md) contains the plotted series. `Series` is the XAML content property.

Merge [XamlChartsResources](xamlchartsresources.md) into your application resources after `XamlControlsResources` before displaying a chart. Chart resources are separate from the standard WinUI control resources.

An axis or series can belong to at most one chart at a time. The axes and series collections reject null entries and duplicate objects. An explicitly assigned axis must belong to the same chart, and an axis cannot be removed while a series still uses it.

## -see-also

[Chart control for WinUI apps](/windows/apps/develop/ui/controls/chart)
