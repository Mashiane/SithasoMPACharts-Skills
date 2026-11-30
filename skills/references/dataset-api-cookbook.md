# DataSet API cookbook (v10.20)

This library uses the **DataSet API** for creating, updating and reading chart data.
All chart data is created through `AddDataSet`, `AddLabels`, `AddValues`, and the typed entry methods.

Every signature below was verified against the v10.20 XML descriptor.

## Golden rules

1. Create each series with `AddDataSet` (or a combo-specific variant) and keep the
   returned `DataSetIndex`.
2. Add categories with `AddLabels` / `AddLabel`.
3. Add values with `AddValues` or the typed entry methods.
4. Put configuration and population inside `BeginUpdate` / `EndUpdate`.
5. Use an explicit color when a series must be identifiable; pass `0` to take the
   next palette color.
6. Keep label order and value order identical.
7. Use named constants, never numeric enum values.
8. For a full reuse (new chart type or configuration) call `ResetProperties` first.
   It restores designer defaults, resets `ChartType`, and clears data, labels, custom
   limit lines and custom legend while keeping the host view. `ClearValues` is a
   data-only reset; `ClearData` removes labels/series but keeps visual settings.
9. `AddLabels` and `AddValues` **append**; they do not replace. Clear the relevant
   data first when replacing an existing chart.

## Method reference

| Method | Exact signature | Returns |
|---|---|---|
| `AddDataSet` | `(Name As String, Color As Int)` | `Int` DataSetIndex |
| `AddLabels` | `(Labels As List)` | — |
| `AddLabel` | `(Label As String)` | — |
| `AddValues` | `(DataSetIndex As Int, Values As List)` | — |
| `AddDataSetStack` | `(DataSetIndex As Int, StackValues As List)` | — |
| `AddDataSetEntry` | `(DataSetIndex As Int, XValue As Double, YValue As Double)` | — |
| `AddDataSetBubble` | `(DataSetIndex As Int, XValue As Double, YValue As Double, SizeValue As Double)` | — |
| `AddDataSetCandle` | `(DataSetIndex As Int, High As Double, Low As Double, Open As Double, Close As Double)` | — |
| `AddMapEntries` | `(DataSetIndex As Int, EntriesMap As Map)` | — |
| `AddBarDataSet` | `(Name As String, Color As Int)` | `Int` DataSetIndex |
| `AddLineDataSet` | `(Name As String, Color As Int)` | `Int` DataSetIndex |
| `AddScatterDataSet` | `(Name As String, Color As Int)` | `Int` DataSetIndex |
| `AddCandleDataSet` | `(Name As String, Color As Int)` | `Int` DataSetIndex |
| `AddBubbleDataSet` | `(Name As String, Color As Int)` | `Int` DataSetIndex |
| `AddEntry` | `(X As Float, Y As Float, SeriesIndex As Int)` | — |
| `AddRealtimeEntry` | `(X As Float, Y As Float, SeriesIndex As Int, MaxVisiblePoints As Float)` | — |
| `AddRealtimeValue` | `(Value As Float, SeriesIndex As Int, MaxVisiblePoints As Float)` | — |
| `UpdateEntry` | `(DataSetIndex As Int, EntryIndex As Int, XValue As Double, YValue As Double)` | — |
| `SetDataSetType` | `(DataSetIndex As Int, SeriesType As Object)` | — |
| `GetDataSetType` | `(DataSetIndex As Int)` | `String` |
| `SetDataSetName` | `(DataSetIndex As Int, Name As String)` | — |
| `SetDataSetVisible` | `(DataSetIndex As Int, Visible As Boolean)` | — |
| `GetDataSetVisible` | `(DataSetIndex As Int)` | `Boolean` |
| `SetDataSetColor` | `(DataSetIndex As Int, Color As Int)` | — |
| `SetDataSetColors` | `(DataSetIndex As Int, Colors As List)` | — |
| `SetDataSetAxis` / `SetDataSetYAxis` | `(DataSetIndex As Int, Axis As String)` | — |
| `GetDataSetYAxis` | `(DataSetIndex As Int)` | `String` |
| `SetDataSetShape` | `(DataSetIndex As Int, Shape As Int)` | — |
| `SetDataSetMarkerShape` | `(DataSetIndex As Int, Shape As Object)` | — |
| `SetDataSetMarkerFilled` | `(DataSetIndex As Int, Filled As Boolean)` | — |
| `SetDataSetLineWidth` | `(DataSetIndex As Int, Width As Float)` | — |
| `SetDataSetPointRadius` | `(DataSetIndex As Int, Radius As Float)` | — |
| `SetDataSetShowPoints` | `(DataSetIndex As Int, Visible As Boolean)` | — |
| `SetDataSetShowValues` | `(DataSetIndex As Int, Visible As Boolean)` | — |
| `SetDataSetValueLabelColor` | `(DataSetIndex As Int, Color As Int)` | — |
| `SetDataSetValueLabelSize` | `(DataSetIndex As Int, Size As Float)` | — |
| `SetDataSetFillVisible` | `(DataSetIndex As Int, Visible As Boolean)` | — |
| `SetDataSetFillColor` | `(DataSetIndex As Int, Color As Int)` | — |
| `SetDataSetFillAlpha` | `(DataSetIndex As Int, Alpha As Int)` | — |
| `SetDataSetFillGradient` | `(DataSetIndex As Int, Enabled As Boolean)` | — |
| `SetDataSetFillBaseline` | `(DataSetIndex As Int, Baseline As Float)` | — |
| `SetDataSetLineMode` | `(DataSetIndex As Int, Mode As Object)` | — |
| `SetDataSetCubicIntensity` | `(DataSetIndex As Int, Intensity As Float)` | — |
| `SetDataSetLineStyle` | `(DataSetIndex As Int, Style As String)` | — |
| `SetDataSetDashPattern` | `(DataSetIndex As Int, DashLength As Float, GapLength As Float)` | — |
| `SetDataSetDashed` | `(DataSetIndex As Int, Dashed As Boolean)` | — |
| `SetDataSetHighlightEnabled` | `(DataSetIndex As Int, Enabled As Boolean)` | — |
| `SetDataSetHighlightColor` | `(DataSetIndex As Int, Color As Int)` | — |
| `SetDataSetCandleColors` | `(DataSetIndex As Int, IncreasingColor As Int, DecreasingColor As Int)` | — |
| `ResetProperties` | `()` | — |
| `ResetToDefaults` | `()` | — |
| `ClearValues` | `()` | — |
| `ClearData` | `()` | — |
| `Refresh` | `()` | — |
| `BeginUpdate` | `()` | — |
| `EndUpdate` | `()` | — |
| `GetSeriesCount` / `GetDataSetCount` | `()` | `Int` |
| `GetLabels` | `()` | `List` |
| `GetSeriesData` | `(Index As Int)` | `List` |
| `GetSeriesName` / `GetDataSetName` | `(Index As Int)` | `String` |
| `GetEntryCount` | `(DataSetIndex As Int)` | `Int` |
| `GetEntry` | `(DataSetIndex As Int, EntryIndex As Int)` | `Object` |
| `RemoveSeries` | `(Index As Int)` | — |
| `RemoveEntry` | `(SeriesIndex As Int, EntryIndex As Int)` | — |
| `RemoveDataSet` | `(Index As Int)` | — |

`SetDataSetAxis` / `SetDataSetYAxis` accept `"left"` or `"right"`. `SetDataSetType` accepts `"BAR"`, `"LINE"`, `"SCATTER"`, `"CANDLE"`, `"BUBBLE"`, or `SERIES_*` / `CHART_*` constants. `SetDataSetShape` / `SetDataSetMarkerShape` accept `SHAPE_*` constants (or shape names). `SetDataSetLineStyle` accepts `"SOLID"`, `"DASHED"`, or `"DOTTED"`. Note: `SetDataSetShowValues` is honored on cartesian/pie charts, while `CHART_RADAR` currently uses chart-wide `DrawValues`.

## Data shape by chart type

| Chart type | Value shape | Method |
|---|---|---|
| Line, column, horizontal bar, radar | a number | `AddValues` |
| Radial | a 0–100 number, one ring per series | `AddValues` |
| Stacked column/bar | a list of stack segments, e.g. `[10, 6]` | `AddDataSetStack` |
| Scatter | `x, y` | `AddDataSetEntry` |
| Bubble | `x, y, size` | `AddDataSetBubble` |
| Candlestick | `high, low, open, close` | `AddDataSetCandle` |
| Combo | a number per layer | `AddValues` after a layer-specific `Add*DataSet` |
| Realtime | one new value per tick | `AddRealtimeValue` |

For scatter and bubble data, initialize the `List` and add typed entries in **ascending X order**. Do not assign an `Array(...)` literal to a `List`; unsorted X or a collapsed collection can render only one point.

## Recipes

### 1. Line or area

```basic
Chart.BeginUpdate
Chart.XAxisPosition = Chart.XAXIS_BOTTOM
Chart.DrawValues = False
Chart.Title = "Monthly revenue"
Chart.ShowTitle = True
Chart.XTitle = "Month"
Chart.YTitle = "Revenue (R)"
Chart.LegendEnabled = Chart.LEGEND_AUTO

Dim DS As Int = Chart.AddDataSet("Revenue", 0)
Chart.AddLabels(Array As String("Jan", "Feb", "Mar", "Apr", "May", "Jun"))
Chart.AddValues(DS, Array As Double(12, 19, 15, 28, 24, 35))
Chart.EndUpdate
```

Area is not a separate chart type: set `Chart.DrawFilledEnabled = True` and optionally
`Chart.FillColor` / `Chart.FillAlpha`.

### 2. Column or horizontal bar

```basic
Chart.ChartType = Chart.CHART_COLUMN    ' vertical
' Chart.ChartType = Chart.CHART_BAR   ' horizontal
Chart.XAxisPosition = Chart.XAXIS_BOTTOM
Chart.FitBars = True                    ' half-bar X padding so edge bars do not clip

Dim DS As Int = Chart.AddDataSet("Share", 0)
Chart.AddLabels(Array As String("Desktop", "Mobile", "Tablet", "Other"))
Chart.AddValues(DS, Array As Double(42, 31, 18, 9))
```

For long category labels, prefer `CHART_BAR` and sort categories and values together
before populating.

With many columns and `DrawValues = True`, rotate the data labels with
`Chart.ValueAngle = -45` and add `ExtraRightOffset` / `ExtraBottomOffset`.
`XLabelAngle` rotates category labels, not the numbers drawn on the data points.

### 3. Multiple / grouped series

```basic
Dim Actual As Int = Chart.AddDataSet("Actual", Colors.RGB(230, 81, 0))
Chart.AddValues(Actual, Array As Double(120, 95, 140, 110))
Dim Budget As Int = Chart.AddDataSet("Budget", Colors.RGB(30, 136, 229))
Chart.AddValues(Budget, Array As Double(130, 100, 130, 120))
Chart.AddLabels(Array As String("Q1", "Q2", "Q3", "Q4"))
```

Grouped bars use one `AddValues` call per dataset. Do not stack values that the viewer
must compare independently.

### 4. Stacked column or bar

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

Each `AddDataSetStack` call supplies one category's segments, in the same order as
`StackLabels`.

### 5. Pie or donut

```basic
Chart.ChartType = Chart.CHART_PIE
Chart.CenterText = "Total"

Dim DS As Int = Chart.AddDataSet("Browser share", 0)
Chart.AddLabels(Array As String("Chrome", "Safari", "Firefox", "Other"))
Chart.AddValues(DS, Array As Double(52, 24, 14, 10))
```

A single dataset is normal for a pie. Each value maps to the label at the same index.
Avoid pies with many categories or close values.

### 6. Polar area / Nightingale rose

```basic
Chart.ChartType = Chart.CHART_POLAR_AREA

Dim DS As Int = Chart.AddDataSet("Sectors", 0)
Chart.AddLabels(Array As String("North", "East", "South", "West"))
Chart.AddValues(DS, Array As Double(40, 65, 30, 50))
```

### 7. Radial gauge

```basic
Chart.ChartType = Chart.CHART_RADIAL
Chart.CenterText = "72%"
Chart.CenterSubtext = "Target progress"
Chart.LegendEnabled = Chart.LEGEND_HIDE

Dim DS As Int = Chart.AddDataSet("Progress", 0)
Chart.AddLabels(Array As String("Progress"))
Chart.AddValues(DS, Array As Double(72))
```

One 0–100 value per series. Each series becomes a ring. State the range and target in
the title or subtitle; a gauge without its denominator is not self-explanatory.

### 8. Scatter

```basic
Chart.ChartType = Chart.CHART_SCATTER

Dim DS As Int = Chart.AddDataSet("Cities", 0)
Dim Pts As List = Array(Array As Double(2, 18), Array As Double(3, 25), _
    Array As Double(5, 22), Array As Double(7, 39))
For i = 0 To Pts.Size - 1
    Dim Pt() As Double = Pts.Get(i)
    Chart.AddDataSetEntry(DS, Pt(0), Pt(1))
Next
```

Preserve real numeric X coordinates. Do not turn them into category indices.

### 9. Bubble

```basic
Chart.ChartType = Chart.CHART_BUBBLE

Dim DS As Int = Chart.AddDataSet("Campaigns", 0)
Dim Pts As List = Array(Array As Double(1, 3, 8), Array As Double(2, 5, 14), _
    Array As Double(4, 4, 11))
For i = 0 To Pts.Size - 1
    Dim Pt() As Double = Pts.Get(i)
    Chart.AddDataSetBubble(DS, Pt(0), Pt(1), Pt(2))
Next
```

The third value is the bubble size. Explain what size encodes and verify the
installed XML's `NormalizeBubbleSize` behavior. Render the chart and inspect the
smallest/largest bubbles; raw values can produce points that are too small to
compare. If a scale transformation is needed, keep the original measurement for
labels/selection, state the transformation, and do not imply that bubble area is
an exact ratio unless that has been verified.

### 10. Candlestick

```basic
Chart.ChartType = Chart.CHART_CANDLE

Dim DS As Int = Chart.AddDataSet("Stock", 0)
Dim Cs As List = Array(Array As Double(125, 95, 100, 120), _
    Array As Double(135, 110, 122, 115))
For i = 0 To Cs.Size - 1
    Dim C() As Double = Cs.Get(i)
    Chart.AddDataSetCandle(DS, C(0), C(1), C(2), C(3))
Next
Chart.AddLabels(Array As String("Mon", "Tue"))
```

Argument order is **High, Low, Open, Close**. Validate that High ≥ max(Open, Close)
and Low ≤ min(Open, Close) before adding each candle.

### 11. Radar

```basic
Chart.ChartType = Chart.CHART_RADAR

Dim A As Int = Chart.AddDataSet("Product A", 0)
Chart.AddValues(A, Array As Double(80, 65, 72, 90, 68))
Dim B As Int = Chart.AddDataSet("Product B", 0)
Chart.AddValues(B, Array As Double(62, 88, 55, 72, 86))
Chart.AddLabels(Array As String("Speed", "Quality", "Price", "Support", "Range"))
```

All series must share the same ordered dimensions and a comparable scale.

### 12. Combo with layers and dual axes

```basic
Chart.ChartType = Chart.CHART_COMBO
Chart.ShowRightAxis = True

Dim Bars As Int = Chart.AddBarDataSet("Energy", Colors.RGB(230, 81, 0))
Chart.AddValues(Bars, Array As Double(12, 18, 14, 25))
Dim Line As Int = Chart.AddLineDataSet("Revenue", Colors.RGB(30, 136, 229))
Chart.AddValues(Line, Array As Double(10, 13, 17, 19))
Chart.SetDataSetAxis(Line, "right")

Chart.AddLabels(Array As String("Jan", "Feb", "Mar", "Apr"))
```

Optional: `Chart.DrawOrder = "BAR,LINE"` (code-only runtime property) controls layer
order. `AddScatterDataSet`, `AddCandleDataSet`, and `AddBubbleDataSet` add additional layers. Label both axes with their units and
do not imply correlation merely because the series overlap.

### 13. Realtime

```basic
Chart.DrawCirclesEnabled = False

Dim DS As Int = Chart.AddDataSet("Live sensor", Colors.RGB(3, 169, 244))
' Timer tick:
Chart.AddRealtimeValue(NewValue, 0, 60)
```

`AddRealtimeValue` takes `(Value, SeriesIndex, MaxVisiblePoints)`. Use a bounded
`MaxVisiblePoints`, a justified interval, and stop the timer on `Activity_Pause`.
`ClearValues` resets the stream while keeping the configuration.

### 14. Reuse the chart for a new type or configuration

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

`ResetProperties` is the preferred reuse path. It restores all visual/behavioral
defaults, resets `ChartType` to `CHART_LINE`, and clears data, labels, series, custom
limit lines and custom legend; it does not recreate the view. Do not reinitialize the
chart or add a second view.

| Goal | Call |
|---|---|
| New chart type or full configuration | `ResetProperties` → `BeginUpdate` → configure → data → `EndUpdate` |
| Data-only refresh of the same chart | `ClearValues` → `AddValues(Index, ...)` |
| Remove labels/series, keep the visual setup | `ClearData` |
| Redraw | `Refresh` |

### 15. Update values or rebuild data (same chart)

This is a data update, not a full chart reuse. If the chart type or configuration
changes, use `ResetProperties` (recipe 14) first.

Replace values only — datasets and labels stay:

```basic
Chart.BeginUpdate
Chart.ClearValues
Chart.AddValues(0, NewValues)      ' reuse the existing dataset index
Chart.EndUpdate
```

Replace labels and values — rebuild the series:

```basic
Chart.BeginUpdate
Chart.ClearData
Dim DS As Int = Chart.AddDataSet("Revenue", 0)
Chart.AddLabels(NewLabels)
Chart.AddValues(DS, NewValues)
Chart.EndUpdate
```

`ClearValues` keeps the datasets and labels, so do **not** call `AddDataSet` afterward
unless you actually want another series. `AddLabels` and `AddValues` append; a second
call adds more items instead of replacing them. `Refresh` redraws with the current data
and properties.

### 16. Read back and remove

```basic
Dim Count As Int = Chart.GetSeriesCount        ' or Chart.GetDataSetCount
Dim Labels As List = Chart.GetLabels
Dim Values As List = Chart.GetSeriesData(0)
Dim Name As String = Chart.GetSeriesName(0)    ' or Chart.GetDataSetName(0)
Dim EntryCount As Int = Chart.GetEntryCount(0)
Dim Pt As Object = Chart.GetEntry(0, 2)

Chart.UpdateEntry(0, 2, 2, 42.5)               ' update entry 2 in place
Chart.RemoveEntry(0, 3)     ' remove entry 3 from series 0
Chart.RemoveSeries(1)       ' remove series 1
Chart.RemoveDataSet(1)      ' remove dataset 1
```

### 17. Preserve missing-observation gaps (do not zero-fill)

`AddValues` converts non-numeric values (`Null`, `""`) to `0`, and `IgnoreZero = True` skips zero entries inside one dataset so a line chart still connects across the gap. When an observation is missing (not zero), split contiguous observed runs into separate datasets sharing one color and place post-gap entries at their true X index with `AddDataSetEntry`:

```basic
Dim SeriesColor As Int = Colors.RGB(21, 101, 192)
Chart.BeginUpdate
Chart.XAxisPosition = Chart.XAXIS_BOTTOM
Chart.DrawValues = False
Chart.LegendEnabled = Chart.LEGEND_HIDE
Chart.AddLabels(Array As String("Mon", "Tue", "Wed", "Thu", "Fri"))

Dim Seg1 As Int = Chart.AddDataSet("Sensor", SeriesColor)
Chart.AddDataSetEntry(Seg1, 0, 12.4)
Chart.AddDataSetEntry(Seg1, 1, 14.1)

' Wed (index 2) is missing; start a second segment at X = 3 so the gap stays open
Dim Seg2 As Int = Chart.AddDataSet("Sensor (cont.)", SeriesColor)
Chart.AddDataSetEntry(Seg2, 3, 15.8)
Chart.AddDataSetEntry(Seg2, 4, 16.2)
Chart.EndUpdate
```

Use `LegendEnabled = Chart.LEGEND_HIDE` (or a host caption) so the split segments do not appear as two distinct series in the legend. Keep `IgnoreZero = False` unless genuine zero readings are intentionally suppressed.

## Common mistakes

- Forgetting that `AddDataSet` returns the index; later calls need it.
- Passing `AddValues` before `AddLabels` in an order that does not match.
- Using `AddValues` for scatter, bubble or candlestick instead of the typed methods.
- Reordering candlestick values into Open, High, Low, Close.
- Using `ClearData` when only values changed, or `ClearValues` when labels must change.
- Reusing a chart for a new type or configuration without `ResetProperties`, so settings leak from the previous chart.
- Treating `SampleLabels` / `SampleValues` as runtime data.
- Adding labels for a scatter/bubble chart when real X coordinates are the correct model.
