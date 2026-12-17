---
-api-id: P:Microsoft.UI.Xaml.Controls.Charts.Chart.Axes
-api-type: winrt property
---

# Microsoft.UI.Xaml.Controls.Charts.Chart.Axes

## -description

Gets the collection of axes available to the chart's series.

## -property-value

The observable collection of explicitly configured chart axes.

## -remarks

An explicitly assigned series axis must be in this chart's axes collection. Adding an axis owned by another chart or removing an axis still referenced by a series fails with `E_INVALIDARG`. The collection also rejects null and duplicate entries.

## -see-also

[Chart control for WinUI apps](/windows/apps/develop/ui/controls/chart)
