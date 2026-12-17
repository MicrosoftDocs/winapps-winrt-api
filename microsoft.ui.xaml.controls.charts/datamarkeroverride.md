---
-api-id: T:Microsoft.UI.Xaml.Controls.Charts.DataMarkerOverride
-api-type: winrt class
---

# Microsoft.UI.Xaml.Controls.Charts.DataMarkerOverride

## -description

Overrides the shape and brush of one data marker.

## -remarks

> [!IMPORTANT]
> These APIs are experimental and might change or be removed in a future release. Don't use them in production apps.

Add this immutable object to [CartesianSeries.DataMarkerOverrides](cartesianseries_datamarkeroverrides.md) in code, keyed by zero-based point index. The class has no parameterless constructor and cannot be instantiated from XAML.

A null brush uses the series' `DataMarkerBrush`, then its palette marker color. Use `MarkerShape.None` to suppress the marker for one point.

## -see-also

[Chart control for WinUI apps](/windows/apps/develop/ui/controls/chart)
