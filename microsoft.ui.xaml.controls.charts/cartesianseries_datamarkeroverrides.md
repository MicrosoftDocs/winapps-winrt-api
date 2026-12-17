---
-api-id: P:Microsoft.UI.Xaml.Controls.Charts.CartesianSeries.DataMarkerOverrides
-api-type: winrt property
---

# Microsoft.UI.Xaml.Controls.Charts.CartesianSeries.DataMarkerOverrides

## -description

Gets the zero-based data-point marker overrides, keyed by data-point index.

## -property-value

The observable map of marker overrides, keyed by absolute zero-based data-point index.

## -remarks

Populate this get-only map in code, not XAML. Keys are absolute zero-based indices and are not renumbered when data is inserted or removed. Entries beyond the current data are retained and take effect if the data grows.

An override can be displayed even when `ShowDataMarkers` is `false`. Override objects are immutable; replace a map entry to change it.

## -see-also

[Chart control for WinUI apps](/windows/apps/develop/ui/controls/chart)
