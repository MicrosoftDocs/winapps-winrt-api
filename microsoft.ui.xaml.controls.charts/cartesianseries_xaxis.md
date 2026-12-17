---
-api-id: P:Microsoft.UI.Xaml.Controls.Charts.CartesianSeries.XAxis
-api-type: winrt property
---

# Microsoft.UI.Xaml.Controls.Charts.CartesianSeries.XAxis

## -description

Gets or sets the axis used for the x dimension; the axis must belong to the same chart.

## -property-value

The category axis, or `null` to let the chart supply an axis. The default is `null`.

## -remarks

The axis must be compatible with the data slot and physical layout. Use `CategoryAxis` or `DateTimeAxis` for the category slot and `LinearAxis` for the value slot. For an attached series, the axis must be in the same chart's axes collection. Invalid assignments fail with `E_INVALIDARG` without changing the property.

A detached series validates the axis type and slot when assigned, then chart ownership when added to a chart. Sharing an axis requires compatible data dimensions and physical layouts.

This is not a dependency property. Use `{x:Bind}` or code assignment, not `{Binding}`, style setters, or animation.

## -see-also

[Chart control for WinUI apps](/windows/apps/develop/ui/controls/chart)
