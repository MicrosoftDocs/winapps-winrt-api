---
-api-id: P:Microsoft.UI.Xaml.Controls.Charts.Chart.Data
-api-type: winrt property
---

# Microsoft.UI.Xaml.Controls.Charts.Chart.Data

## -description

Gets the collection of data-sample objects retained by the chart for use by its series.

## -property-value

The observable collection of data handles retained by the chart.

## -remarks

Adding a handle to this collection retains it but does not bind it to a series. Assign the handle to a series' `XValues` or `YValues` property to bind it. A series also retains its assigned handles, even if they are not in this collection.

In XAML, use this collection to declare handles with `x:Name`, then reference them with `{x:Bind}`.

## -see-also

[Chart control for WinUI apps](/windows/apps/develop/ui/controls/chart)
