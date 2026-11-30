# Axes, labels and formatting

Scope: SithasoMPACharts v10.20. This reference covers cartesian axes, number/label formatting, grid chrome, limit lines and dual axes. All data uses the DataSet API.

## Axis model

Cartesian charts (`CHART_LINE`, `CHART_COLUMN`, `CHART_BAR`, `CHART_COMBO`, `CHART_CANDLE`, `CHART_SCATTER`, `CHART_BUBBLE`) have:

- an X axis (category or numeric),
- a left Y axis,
- an optional right Y axis (`ShowRightAxis = True`).

Pie, polar, radial and radar charts do not use the same cartesian axis model; configure their labels and styles through their own properties.

Useful position constants:

| Group | Constants |
|---|---|
| X axis position | `XAXIS_BOTTOM`, `XAXIS_TOP`, `XAXIS_BOTH_SIDED`, `XAXIS_TOP_INSIDE`, `XAXIS_BOTTOM_INSIDE` |
| Y label position | `YLABEL_OUTSIDE`, `YLABEL_INSIDE` |
| Y title position | `YTITLE_TOP`, `YTITLE_LEFT`, `YTITLE_RIGHT` |
| Limit line label position | `LIMIT_LINE_POS_LEFT_TOP`, `LIMIT_LINE_POS_LEFT_BOTTOM`, `LIMIT_LINE_POS_RIGHT_TOP`, `LIMIT_LINE_POS_RIGHT_BOTTOM` |
| Value alignment | `VALUE_ALIGN_LEFT`, `VALUE_ALIGN_CENTER`, `VALUE_ALIGN_RIGHT` |

## Core axis properties

| Property | Type | Use |
|---|---|---|
| `XTitle`, `YTitle` | String | Axis captions and units |
| `XTitleColor`, `YTitleColor` | Color | Caption color; `0` keeps the theme |
| `XTitleSize`, `YTitleSize` | Float | Caption size |
| `YTitlePosition` | Int | `YTITLE_TOP`, `YTITLE_LEFT`, `YTITLE_RIGHT` |
| `XAxisPosition` | Int | `XAXIS_*` constant (defaults to `XAXIS_TOP` = `1`; set `XAXIS_BOTTOM` = `0` for standard bottom X labels) |
| `ShowRightAxis` | Boolean | Enable the right Y axis |
| `YLabelPosition` | Int | `YLABEL_OUTSIDE` / `YLABEL_INSIDE` |
| `YLabelAngle` | Float | Y-axis label rotation angle in degrees (v10.20+) |
| `AxisMinimum`, `AxisMaximum` | Float | Fixed bounds; leave sentinels for automatic scaling |
| `AxisGranularity` | Float | Minimum tick interval; `0` = automatic |
| `GranularityEnabled` | Boolean | Enforce the granularity |
| `LabelCount` | Int | Requested tick count (2–20; default 6) |
| `AxisMinLabels`, `AxisMaxLabels` | Int | Automatic axis label count bounds (default `2`–`25`, v10.20+) |
| `ForceLabels` | Boolean | Force the exact label count |
| `AvoidFirstLastClipping` | Boolean | Keep the first/last label inside the plot |
| `XLabelAngle` | Float | Clockwise label rotation; negative rotates counter-clockwise |
| `FitBars` | Boolean | Half-bar X-axis padding so edge bars are not clipped (v10.20+) |
| `SpaceTop`, `SpaceBottom` | Float | Headroom above/below the data |
| `SpaceMin`, `SpaceMax` | Float | Extra space at the axis extrema |
| `Decimals` | Int | `-1` = automatic, `0–8` = fixed decimals |
| `ThousandSeparator` | Boolean | Group thousands |
| `AxisPrefix`, `AxisSuffix` | String | Currency/unit prefix or suffix |

## Value labels

`DrawValues` draws a numeric label at every data point, bar segment or slice. These labels are separate from the axis tick labels.

| Property | Type | Use |
|---|---|---|
| `DrawValues` | Boolean | Draw the data labels |
| `ValueAngle` | Float | Data-label rotation; negative rotates counter-clockwise |
| `ValueFontSize` | Float | Data-label size |
| `ValueTextColor` | Color | Override the value-label color |
| `ValueAlign` | Int | `VALUE_ALIGN_*` anchor for in-bar and point labels |

`XLabelAngle` rotates category/axis labels; `ValueAngle` rotates the labels attached to data points. They are not interchangeable.

At the default `ValueAngle = 0`, eight or more labels on a narrow column/bar chart can overlap. Rotate them, reduce the font, or reduce the number of labels.

## Grid and chrome

| Property | Effect |
|---|---|
| `DrawGrid`, `DrawXGrid`, `DrawYGrid` | Toggle grid lines |
| `GridColor`, `GridLineWidth` | Color / Float | Grid color and stroke width in dips (`0.5` default) |
| `DrawDashedGrid`, `GridDashLength`, `GridDashSpace` | Dashed grid |
| `DrawAxisLine`, `AxisLineColor`, `AxisLineWidth` | Axis line |
| `DrawAxisValues` | Axis tick labels |
| `DrawZeroLine`, `ZeroLineColor`, `ZeroLineWidth` | Zero baseline |
| `DrawGridBackground`, `GridBackgroundColor` | Plot background |
| `DrawBorders`, `BorderColor`, `BorderWidth` | Plot border |
| `ExtraLeftOffset`, `ExtraTopOffset`, `ExtraRightOffset`, `ExtraBottomOffset` | Chart chrome offsets |
| `ClipValuesToContent`, `ClipDataToContent` | Clip value labels (`False`) or drawn data (`True`) to plot area |
| `KeepPositionOnRotation` | Preserve viewport across rotation |

`SetExtraOffsets(Left, Top, Right, Bottom)` is the method form of the four `Extra*Offset` properties.

## Limit lines

`AddLimitLine(Label, Value, Color, LineWidth, Dashed)` adds a threshold line to the primary Y axis using `LimitLinePosition` (default `LIMIT_LINE_POS_RIGHT_TOP`). `AddLimitLinePosition(Label, Value, Color, LineWidth, Dashed, Position)` sets the label corner per line using `LIMIT_LINE_POS_LEFT_TOP`, `LIMIT_LINE_POS_LEFT_BOTTOM`, `LIMIT_LINE_POS_RIGHT_TOP`, or `LIMIT_LINE_POS_RIGHT_BOTTOM` (v10.20+). `RemoveLimitLine(Label)` removes matching lines by label, and `ClearLimitLines` removes all of them. `DrawLimitLinesBehindData` controls layering. `ResetProperties` also clears custom limit lines.

```basic
Chart.BeginUpdate
Chart.LimitLinePosition = Chart.LIMIT_LINE_POS_LEFT_TOP
Chart.AddLimitLine("Target", 25, Colors.RGB(46, 125, 50), 2, False)
Chart.AddLimitLinePosition("Warning", 15, Colors.RGB(255, 152, 0), 1.5, True, Chart.LIMIT_LINE_POS_RIGHT_BOTTOM)
Chart.DrawLimitLinesBehindData = True
Chart.EndUpdate
```

**Label placement:** if a limit-line label collides with the last data-point value label at `RIGHT_TOP`, switch `LimitLinePosition` (or pass a `LIMIT_LINE_POS_LEFT_*` constant to `AddLimitLinePosition`), or pass an empty label and state the threshold in the subtitle or axis title.

## Recipes

### Currency, decimals and units

```basic
Chart.BeginUpdate
Chart.ChartType = Chart.CHART_COLUMN
Chart.XAxisPosition = Chart.XAXIS_BOTTOM
Chart.Decimals = 1
Chart.ThousandSeparator = True
Chart.AxisPrefix = "R "
Chart.AxisSuffix = "k"
Chart.LabelCount = 5
Dim DS As Int = Chart.AddDataSet("Revenue", 0)
Chart.AddLabels(Array As String("Q1", "Q2", "Q3", "Q4"))
Chart.AddValues(DS, Array As Double(1200.5, 950.0, 1400.0, 1100.0))
Chart.EndUpdate
```

Do not manually round values to integers to make labels fit; use `Decimals` and `ThousandSeparator`.

### Fixed bounds and headroom

```basic
Chart.AxisMinimum = 0
Chart.AxisMaximum = 100
Chart.LabelCount = 5
```

`AxisMinimum` and `AxisMaximum` have broad sentinel defaults. Leave them alone unless a fixed range is analytically required.

### Rotated or dense category labels

```basic
Chart.XLabelAngle = -45
Chart.AvoidFirstLastClipping = True
```

Prefer fewer categories, horizontal bars (for many categories), or aggregation over forcing 45° labels onto a phone.

### Dense data labels

```basic
Chart.ValueAngle = -45
Chart.ValueFontSize = 9
Chart.ExtraRightOffset = 12
Chart.ExtraBottomOffset = 12
```

Use `ValueAngle`, not `XLabelAngle`, when the numeric labels on the data points overlap. Keep one decimal for percentages and prefer a fixed `AxisMaximum` with headroom so the top labels do not clip.

### Dual axes

```basic
Chart.XAxisPosition = Chart.XAXIS_BOTTOM
Chart.DrawValues = False
Chart.ShowRightAxis = True
Chart.YTitle = "Temperature (°C)"

Dim Temp As Int = Chart.AddDataSet("Temperature", 0)
Chart.AddValues(Temp, Array As Double(21, 23, 27, 26, 22))
Dim Pressure As Int = Chart.AddDataSet("Pressure", 0)
Chart.AddValues(Pressure, Array As Double(1012, 1015, 1008, 1010, 1014))
Chart.SetDataSetAxis(Pressure, "right")
Chart.AddLabels(Array As String("Mon", "Tue", "Wed", "Thu", "Fri"))
```

Both units must be labeled. Do not place unrelated scales on two axes merely to make the lines overlap; the visual correlation is otherwise misleading.

**v10.20 dual-axis limitation:** the wrapper exposes one `YTitle` and one shared `AxisPrefix`/`AxisSuffix` formatter, and it applies the same `AxisMinimum`/`AxisMaximum` values to both Y axes. Independent right-axis labels and independent scales are therefore not available through the documented properties. If both units must be labeled independently, two aligned single-scale charts are usually clearer than a dual-axis chart. Verify this against the target XML before promising independent axis labels.

### Axis chrome

```basic
Chart.BeginUpdate
Chart.DrawGridBackground = True
Chart.GridBackgroundColor = 0xFFF8F9FA
Chart.DrawBorders = True
Chart.BorderColor = Colors.RGB(200, 200, 200)
Chart.BorderWidth = 1.5
Chart.AxisLineColor = Colors.RGB(150, 150, 150)
Chart.AxisLineWidth = 1
Chart.DrawZeroLine = True
Chart.ZeroLineColor = Colors.RGB(255, 0, 0)
Chart.ZeroLineWidth = 2
Chart.SpaceTop = 15
Chart.SpaceBottom = 15
Chart.EndUpdate
```

## Formatting pitfalls

- **Axis truncation:** a non-zero `AxisMinimum` on a bar/column chart exaggerates differences unless the truncation is deliberate and obvious.
- **Decimals:** `Decimals = -1` is automatic. Do not use `CInt` on fractional data.
- **Percentages:** use `AxisSuffix = "%"` or precompute percentages; state the denominator.
- **Negative values:** keep the sign. Do not take absolute values to force a render.
- **Time labels:** supply ordered category labels (for example `"24:00"` style strings); the wrapper does not expose a date formatter.
- **Pie/radial/radar:** cartesian axis properties are not the primary way to format their labels; use their value-label/slice properties.
- **Limit lines:** `ResetProperties` clears them; re-add after a full reset.
- **Limit-line label collision:** `AddLimitLine` defaults to `LIMIT_LINE_POS_RIGHT_TOP`. Set `LimitLinePosition = LIMIT_LINE_POS_LEFT_TOP` (or call `AddLimitLinePosition`) when a right-edge label collides with the last value label, or pass an empty label and put the threshold in the subtitle.
- **Data labels vs axis labels:** `XLabelAngle` rotates the category axis; `ValueAngle` rotates the numbers drawn on data points. Changing `XLabelAngle` will not fix overlapping value labels.
- **Label density:** `LabelCount` is a request, not a guarantee (`AxisMinLabels` / `AxisMaxLabels` bound automatic ticks). On a narrow phone, fewer labels are usually better.

## Demos

- `demo/B4A/frmExample026.bas` — currency prefix
- `demo/B4A/frmExample027.bas` — axis limits
- `demo/B4A/frmExample028.bas` — limit lines
- `demo/B4A/frmExample037.bas` — dual Y axis
- `demo/B4A/frmExample044.bas` — 24-hour timeline
- `demo/B4A/frmExample045.bas` — rotated category labels
- `demo/B4A/frmExample059.bas` — rotated data labels (`ValueAngle = -45`)
- `demo/B4A/frmExample068.bas` — rotated data labels (`ValueAngle = -45`)
- `demo/B4A/frmExample125.bas` — full axis chrome

## Evidence

- `references/complete-api-dictionary.md` for property types, defaults and ranges.
- v10.20 XML for the property and method names.
- `library/src/main/java/com/sithaso/mpacharts/SithasoMPACharts.java` — `ValueAngle`, `YLabelAngle`, `GridLineWidth`, `AxisMinLabels`, `AxisMaxLabels`, `FitBars`, `ClipDataToContent`, `LimitLinePosition`, `AddLimitLinePosition` and `RemoveLimitLine`.
- Book Chapter 4 (cartesian recipes) and Chapter 10 (axis chrome, limit lines, offsets).
