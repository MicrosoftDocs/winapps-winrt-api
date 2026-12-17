---
-api-id: P:Microsoft.UI.Xaml.Controls.Charts.DateTimeAxis.Maximum
-api-type: winrt property
---

# Microsoft.UI.Xaml.Controls.Charts.DateTimeAxis.Maximum

## -description

Gets or sets the optional latest date and time on the axis; null selects the bound automatically.

## -property-value

The optional latest date and time. The default is `null`, which selects the bound automatically.

## -remarks

Set this nullable date-time bound in code. It is an ordinary WinRT property, not a dependency property. When both bounds are set, the minimum must precede the maximum. Invalid assignments fail with `E_INVALIDARG` without changing the axis.

## -see-also

[Chart control for WinUI apps](/windows/apps/develop/ui/controls/chart)
