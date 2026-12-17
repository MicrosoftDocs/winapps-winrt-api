---
-api-id: T:Microsoft.UI.Xaml.Controls.Charts.CategoryAxis
-api-type: winrt class
---

# Microsoft.UI.Xaml.Controls.Charts.CategoryAxis

## -description

Represents a Cartesian axis that plots and optionally sorts category values.

## -remarks

> [!IMPORTANT]
> These APIs are experimental and might change or be removed in a future release. Don't use them in production apps.

Assign this axis to [CartesianSeries.XAxis](cartesianseries_xaxis.md), the category slot. Categories can be strings or numbers. Sorting by value uses ordinal, case-sensitive comparison for strings and numeric comparison for numbers.

`SortKey` defaults to `Index` and `SortOrder` defaults to `Ascending`; together these defaults preserve source-collection order.

## -see-also

[Chart control for WinUI apps](/windows/apps/develop/ui/controls/chart)
