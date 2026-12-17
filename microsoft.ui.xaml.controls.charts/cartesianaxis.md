---
-api-id: T:Microsoft.UI.Xaml.Controls.Charts.CartesianAxis
-api-type: winrt class
---

# Microsoft.UI.Xaml.Controls.Charts.CartesianAxis

## -description

Provides tick, grid-line, and brush properties for Cartesian axes.

## -remarks

> [!IMPORTANT]
> These APIs are experimental and might change or be removed in a future release. Don't use them in production apps.

Use a concrete [LinearAxis](linearaxis.md), [CategoryAxis](categoryaxis.md), or [DateTimeAxis](datetimeaxis.md). `CartesianAxis` has a protected constructor.

Axis brush properties accept `SolidColorBrush` colors. A null or unsupported brush falls back to the corresponding theme resource, such as `ChartsTickLabelBrush`, looked up in the chart resources and then application resources. An unsupported brush is retained as the property value and produces a debug diagnostic.

This class derives from `DependencyObject`, not `FrameworkElement`; implicit styles do not apply to it. Set properties on individual axes or override the keyed theme resources.

In Windows App SDK 2.5.4-experimental, axis colors don't refresh automatically when `ActualTheme` changes or when an existing `SolidColorBrush.Color` is changed in place. Assign new solid-color brushes to explicit axes to update their colors. See the conceptual Chart guide for version-specific guidance.

## -see-also

[Chart control for WinUI apps](/windows/apps/develop/ui/controls/chart)
