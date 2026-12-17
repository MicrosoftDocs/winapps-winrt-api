---
-api-id: T:Microsoft.UI.Xaml.Controls.Charts.Samples
-api-type: winrt class
---

# Microsoft.UI.Xaml.Controls.Charts.Samples

## -description

Provides a replaceable data-source handle for one chart-series dimension.

## -remarks

> [!IMPORTANT]
> These APIs are experimental and might change or be removed in a future release. Don't use them in production apps.

`Samples` is a handle to a collection referenced by [Samples.ItemsSource](samples_itemssource.md), not a collection itself. It has no count, indexer, enumeration, or `Name` property. Several series can share one handle; replacing the handle's source updates the series that use it.

In XAML, name the handle with `x:Name` and reference the object with `{x:Bind}`. In code, assign the object directly. A series does not find a handle by a string key.

## -see-also

[Chart control for WinUI apps](/windows/apps/develop/ui/controls/chart)
