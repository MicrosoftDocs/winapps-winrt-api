---
-api-id: P:Microsoft.UI.Xaml.Controls.Charts.BarSeries.Orientation
-api-type: winrt property
---

# Microsoft.UI.Xaml.Controls.Charts.BarSeries.Orientation

## -description

Gets or sets whether the series requests horizontal bars or vertical columns. Incompatible shared axes leave the last usable rendered orientation active.

## -property-value

The requested bar orientation. The default is `BarOrientation.Horizontal`.

## -remarks

Orientation changes physical layout, not data dimensions: `XValues` and `XAxis` remain categories, and `YValues` and `YAxis` remain values.

If shared axes cannot support a requested layout, no exception is raised and the property retains the request, but the last usable rendered orientation remains active. A diagnostic is written. Make the axes compatible, then change the orientation away and back, or remove and re-add the series.

## -see-also

[Chart control for WinUI apps](/windows/apps/develop/ui/controls/chart)
