# Verified API patterns

These patterns are demonstrated in the repository README and inspected B4A examples. Confirm them against the target installation's XML/API descriptor before using them in a different library version.

> **Data API:** all chart data is created and managed through the DataSet API. See [dataset-api-cookbook.md](dataset-api-cookbook.md) for the complete recipe set.

## Initialize and add the host view

```basic
Sub Globals
    Private Chart As SithasoMPACharts
End Sub

Sub Activity_Create(FirstTime As Boolean)
    Chart.Initialize("Chart")
    Activity.AddView(Chart, 0, 0, 100%x, 300dip)
End Sub
```

## Method versus property syntax

The v10.20 XML declares `DisableScroll` and `EnableScroll` as parameterless methods returning `void`, not Boolean properties. Invoke them without assignment:

```basic
Chart.DisableScroll
Chart.EnableScroll
```

Do not write `Chart.DisableScroll = True`. The XML element determines B4A syntax: `<property>` is assigned/read as a property, while `<method>` is called as a method.

## DataSet lifecycle

```basic
Chart.BeginUpdate
Chart.XAxisPosition = Chart.XAXIS_BOTTOM
Chart.DrawValues = False
Dim DS As Int = Chart.AddDataSet("Visitors", 0)
Chart.AddLabels(Array As String("Jan", "Feb", "Mar"))
Chart.AddValues(DS, Array As Double(12, 19, 15))
Chart.EndUpdate
```

A second argument of `0` is used in examples to select the next palette color. A color value can be passed to explicitly select a dataset color.

## Stacked series

Example 016 demonstrates:
```basic
Chart.ChartType = Chart.CHART_COLUMN
Chart.Stacked = True
Chart.StackLabels = Array("Product", "Services")
Dim DS As Int = Chart.AddDataSet("North", 0)
Chart.AddDataSetStack(DS, Array As Double(10, 6))
Chart.AddDataSetStack(DS, Array As Double(12, 8))
Chart.AddDataSetStack(DS, Array As Double(14, 7))
Chart.AddDataSetStack(DS, Array As Double(16, 10))
Chart.AddLabels(Array As String("Q1", "Q2", "Q3", "Q4"))
```

## Designer metadata versus runtime property type

`StackLabels` is declared as a `String` in the Visual Designer, but the v10.20 runtime property is typed as `Object` in XML. The Java setter accepts a B4A List, a String array or a comma-separated String; the getter returns a B4A List. This is why the documented pattern below is valid even though the Designer field type is String:

```basic
Chart.StackLabels = Array("Product", "Services")
```

Use the XML runtime property signature and Java setter implementation when determining what Basic code may pass. Do not infer runtime setter types from the Designer field type alone.

## Combo layers

Example 011:
```basic
Chart.ChartType = Chart.CHART_COMBO
Dim Bars As Int = Chart.AddBarDataSet("Revenue", 0)
Chart.AddValues(Bars, Array As Double(12, 18, 14, 25, 29))
Dim Trend As Int = Chart.AddLineDataSet("Trend", 0)
Chart.AddValues(Trend, Array As Double(10, 13, 17, 19, 24))
Chart.AddLabels(Array As String("Jan", "Feb", "Mar", "Apr", "May"))
```

Example 124 adds `AddScatterDataSet` and sets `DrawOrder = "BAR,SCATTER,LINE"`. Inspect it before extending the layer mix.

## Specialized entries

- Scatter: `AddDataSetEntry(dataset, x, y)` — example 023.
- Bubble: `AddDataSetBubble(dataset, x, y, size)` — example 008.
- Candlestick: `AddDataSetCandle(dataset, high, low, open, close)` — example 010. Preserve this exact argument order.
- Realtime: example 054 uses `AddRealtimeValue(value, datasetIndex, maxVisible)`.
- Dual Y-axis: example 037 enables `ShowRightAxis = True` and assigns a dataset with `SetDataSetAxis(DS1, "right")`.

## Signed values and point colours

Example 038 retains positive and negative values and applies an array of colours with `SetDataSetColors`. Do not remove the sign from values to make a chart render.

## Single label and read-back

```basic
Chart.AddLabel("Only category")

Dim Count As Int = Chart.GetSeriesCount
Dim Labels As List = Chart.GetLabels
Dim Values As List = Chart.GetSeriesData(0)
Dim Name As String = Chart.GetSeriesName(0)
```

`AddLabel` adds one category label. `GetSeriesData` and `GetSeriesName` read back the
series at the given index.

## Update values without rebuilding the view

```basic
Chart.BeginUpdate
Chart.ClearValues
Chart.AddValues(0, NewValues)      ' reuse the existing dataset index
Chart.EndUpdate
```

`ClearValues` clears values in place and keeps the datasets and labels, so do not call
`AddDataSet` again unless another series is intended. `AddValues` appends; it does not
replace. If labels and series must be rebuilt, use `ClearData` and re-add them. Call
`Refresh` to redraw with the current data and properties when no setter has already
triggered a render.

## Event callbacks

Inspected examples expose:
```basic
Sub Chart_ChartClicked(X As Float, Y As Float)
End Sub

Sub Chart_ChartLongClicked(X As Float, Y As Float)
End Sub
```

Do not assume the entire underlying MPAndroidChart event surface is exposed unchanged by the B4A wrapper.

## Reusing a chart: ResetProperties first

One chart view can serve several chart types. When the type or configuration changes,
reset the existing chart instead of reinitializing it:

```basic
Chart.ResetProperties
Chart.BeginUpdate
Chart.ChartType = Chart.CHART_RADIAL
Chart.Title = "Completion"
Dim DS As Int = Chart.AddDataSet("Completion", 0)
Chart.AddLabels(Array As String("Completion"))
Chart.AddValues(DS, Array As Double(72))
Chart.EndUpdate
```

`ResetProperties` restores every visual/behavioral default, resets `ChartType` to
`CHART_LINE`, and clears data, labels, series, custom limit lines and custom legend. It
keeps the permanent host view and event name; it is **not** a view recreation. Do not
reinitialize the chart or add another view.

Choose the right reset:

| Goal | Call | What it keeps |
|---|---|---|
| Reuse for a new chart type or full configuration | `ResetProperties` → `BeginUpdate` → configure → data → `EndUpdate` | The host view and event name only |
| Refresh data on the same chart | `ClearValues` then `AddValues(Index, ...)` | Chart type, labels and visual configuration |
| Remove labels and series but keep the visual setup | `ClearData` | Visual/behavioral configuration |
| Redraw after external state changes | `Refresh` | Everything |

`ResetToDefaults` is an alias for `ResetProperties`. `SampleLabels` / `SampleValues` are
Designer preview fields, not runtime data, and are not part of the reuse path.

The `ChartPage.bas` gallery and the smoke-test harness call `ResetProperties` before each
reused chart, so settings never leak between examples. The standalone `frmExample*.bas`
activities each create a fresh chart and do not need it.

## Limit lines, in-place entry updates, and image export (v10.20)

```basic
' Configurable limit line corner placement and removal
Chart.LimitLinePosition = Chart.LIMIT_LINE_POS_LEFT_TOP
Chart.AddLimitLine("Target", 25, Colors.RGB(46, 125, 50), 2, False)
Chart.AddLimitLinePosition("Warn", 15, Colors.RGB(255, 152, 0), 1.5, True, Chart.LIMIT_LINE_POS_RIGHT_BOTTOM)
Chart.RemoveLimitLine("Warn")

' Bulk X/Y map population and in-place entry updates
Chart.AddMapEntries(DS, CreateMap("0": 12, "1": 19, "2": 15))
Chart.UpdateEntry(DS, 1, 1, 24)

' Export and open in viewer
Dim SavedPath As String = Chart.SaveToDownloads("sales_chart.png")
If SavedPath <> "" Then Chart.ViewImage(SavedPath)
```

The supplied XML is the authoritative API evidence for this v10.20 installation. Check the target installation's own XML/version before assuming the same methods or semantics exist in another release.
