---
-api-id: P:Microsoft.UI.Xaml.Controls.Charts.CartesianAxis.GridLineMajorBrush
-api-type: winrt property
---

# Microsoft.UI.Xaml.Controls.Charts.CartesianAxis.GridLineMajorBrush

## -description

Gets or sets the brush from which the major grid-line color is resolved.

## -property-value

The solid-color brush for major grid lines. The default is `null`, which resolves the corresponding chart theme resource.

## -remarks

The fallback resource is `ChartsGridLineMajorBrush`. Only `SolidColorBrush` supplies a rendered color. A null or unsupported brush falls back to this resource; an unsupported brush value is retained and produces a debug diagnostic. Resource lookup checks the chart's resources before application resources.

## -see-also

[Chart control for WinUI apps](/windows/apps/develop/ui/controls/chart)
