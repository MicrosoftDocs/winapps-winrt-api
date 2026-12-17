---
-api-id: T:Microsoft.UI.Xaml.Controls.Charts.DataLabelOverride
-api-type: winrt class
---

# Microsoft.UI.Xaml.Controls.Charts.DataLabelOverride

## -description

Overrides the text and brush of one data label.

## -remarks

> [!IMPORTANT]
> These APIs are experimental and might change or be removed in a future release. Don't use them in production apps.

Add this immutable object to [CartesianSeries.DataLabelOverrides](cartesianseries_datalabeloverrides.md) in code, keyed by zero-based point index. To change it, replace the map entry. The class has no parameterless constructor and cannot be instantiated from XAML.

A null brush uses the series' `DataLabelBrush`, then `Chart.Foreground`. An empty string specifies an explicit empty label.

## -see-also

[Chart control for WinUI apps](/windows/apps/develop/ui/controls/chart)
