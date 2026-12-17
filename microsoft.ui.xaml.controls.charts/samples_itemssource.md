---
-api-id: P:Microsoft.UI.Xaml.Controls.Charts.Samples.ItemsSource
-api-type: winrt property
---

# Microsoft.UI.Xaml.Controls.Charts.Samples.ItemsSource

## -description

Gets or sets the collection that supplies values to a chart-series dimension.

## -property-value

The collection used by a series dimension. The default is `null`.

## -remarks

Supported element types are `Double`, `Windows.Foundation.DateTime`, `String`, and `Object`. For each type, collection interfaces are tried in this order: `IObservableVector<T>`, `IVector<T>`, `IVectorView<T>`, and `IIterable<T>`. Non-generic bindable collection interfaces are also supported.

An observable vector notifies the chart when data changes. A source that only provides an iterable is read into a snapshot when bound. For object or non-generic collections, the first item establishes the data type; an empty source is treated as numeric.

Unsupported input leaves the dimension unbound and writes a debug diagnostic rather than throwing from the property assignment. After a failed bind, correct the source and set the series dimension to null and back to the handle, or assign a new handle, to retry.

## -see-also

[Chart control for WinUI apps](/windows/apps/develop/ui/controls/chart)
