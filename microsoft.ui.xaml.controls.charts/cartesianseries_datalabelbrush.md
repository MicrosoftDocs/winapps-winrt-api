---
-api-id: P:Microsoft.UI.Xaml.Controls.Charts.CartesianSeries.DataLabelBrush
-api-type: winrt property
---

# Microsoft.UI.Xaml.Controls.Charts.CartesianSeries.DataLabelBrush

## -description

Gets or sets the brush from which the default data-label color is resolved.

## -property-value

The solid-color brush used for default data labels. The default is `null`, which uses `Chart.Foreground`.

## -remarks

Use a `SolidColorBrush`. A null or unsupported brush falls back to `Chart.Foreground`. An individual `DataLabelOverride.Brush` takes precedence over this series-level brush.

## -see-also

[Chart control for WinUI apps](/windows/apps/develop/ui/controls/chart)
