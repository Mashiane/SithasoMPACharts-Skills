# Radial, polar, pie/donut and radar charts

Scope: SithasoMPACharts v10.20. This reference covers the circular chart families, their data contracts, styling, gauges, hit testing and reuse. All data uses the DataSet API.

## Chart families

| `ChartType` | Underlying view | Data contract |
|---|---|---|
| `CHART_RADIAL` | `PieChart` + radial renderer | One **0–100** value per series; each series becomes a concentric ring |
| `CHART_POLAR_AREA` | `PieChart` + polar-area renderer | One value per category; equal sector angles, radius scaled by value |
| `CHART_PIE` | `PieChart` | One value per category; pie, donut or half-donut via properties |
| `CHART_RADAR` | `RadarChart` | One value per dimension; all series share the same ordered dimensions |

Pie, polar and radial use a single dataset per chart in normal use. Radar uses one dataset per series.

## Radial gauges

Radial charts are concentric progress rings. `AddDataSet` creates a ring; each ring takes one 0–100 value.

| Property | Default | Meaning |
|---|---:|---|
| `RingWidth` | 16 | Stroke width of each ring |
| `RingGap` | 8 | Gap between rings |
| `RadialDashed` | False | Dash the value arcs |
| `RingDashLength` | 4 | Dash segment length |
| `RingDashSpace` | 4 | Gap between dashes |
| `RingGradient` | False | Fade each arc from its color to a lighter tint |
| `RingLineCap` | `RING_CAP_ROUND` | `RING_CAP_BUTT` or `RING_CAP_ROUND` |
| `RingEndLabels` | False | Draw name and value at the top-left in series colors (v10.10) |
| `RingCenterImage` | Null | Bitmap in the center; code-only runtime property (v10.10) |
| `RingCenterImageSize` | 64 | Center image size; `0` hides it |
| `CenterText` | "" | Center headline |
| `CenterSubtext` | "" | Center secondary line |
| `CenterOffsetY` | 0 | Vertical shift of the center text |
| `MaxAngle` | 360 | Sweep; use 180 or 270 for semi/270° gauges |
| `RotationAngle` | 0 | Start angle |
| `ValueFontSize`, `ValueTextColor` | 7 / 0 | Value label style |

`LegendEnabled = LEGEND_AUTO` hides the legend for radial charts. Use `LEGEND_SHOW` if a multi-ring legend is required, or `LEGEND_HIDE` for a single ring.

### Single ring

```basic
Chart.BeginUpdate
Chart.ChartType = Chart.CHART_RADIAL
Chart.RingLineCap = Chart.RING_CAP_BUTT
Chart.CenterText = "68%"
Chart.CenterSubtext = "Completion"
Chart.LegendEnabled = Chart.LEGEND_HIDE
Dim DS As Int = Chart.AddDataSet("Completion", 0)
Chart.AddLabels(Array As String("Completion"))
Chart.AddValues(DS, Array As Double(68))
Chart.EndUpdate
```

### Multi-ring

```basic
Dim CPU As Int = Chart.AddDataSet("CPU", 0)
Chart.AddValues(CPU, Array As Double(80))
Dim Memory As Int = Chart.AddDataSet("Memory", 0)
Chart.AddValues(Memory, Array As Double(60))
Dim Disk As Int = Chart.AddDataSet("Disk", 0)
Chart.AddValues(Disk, Array As Double(45))
Chart.AddLabels(Array As String("CPU", "Memory", "Disk"))
```

### Semi or 270° gauge

```basic
Chart.MaxAngle = 180          ' half dial; 270 for a gauge
Chart.RotationAngle = 270     ' half dial start; 315 for a 270° gauge
Chart.RingLineCap = Chart.RING_CAP_BUTT
```

### Dashed or gradient rings

```basic
Chart.RadialDashed = True
Chart.RingDashLength = 6

' or:
Chart.RingGradient = True
```

### Center image and end labels (v10.10)

```basic
Chart.RingCenterImage = LoadBitmap(File.DirAssets, "gauge.png")
Chart.RingEndLabels = True
```

`RingCenterImage` accepts a B4A Bitmap or Null. It is a code-only runtime property, not a Visual Designer field.

### Gauge semantics

A radial gauge is only meaningful with a stated range and target. Use 0–100 values, put the target/denominator in `CenterText`/`CenterSubtext` or the title, and avoid decorative gauges that do not answer a question.

## Pie, donut and half-donut

These are `CHART_PIE` with properties, not separate chart types.

| Property | Default | Meaning |
|---|---:|---|
| `IsDonut` | True | Turn the pie into a donut |
| `DrawHoleEnabled` | True | Code-only toggle synchronized with `IsDonut` |
| `HoleRadius` | 50 | Hole radius as a percentage |
| `TransparentCircleRadius` | 55 | Transparent ring radius |
| `TransparentCircleColor`, `TransparentCircleAlpha` | 0 / 105 | Transparent ring style |
| `TransparentCircleClippedToSlices` | False | Clips the transparent inner ring strictly to drawn slices (v10.20+) |
| `HoleColor` | 0 | Hole color |
| `DrawSlicesUnderHole` | False | Draw slices under the hole |
| `UsePercentValues` | False | Render values as percentages |
| `SliceSpace` | 0 | Gap between slices |
| `AutomaticallyDisableSliceSpacing` | False | Disables slice spacing automatically when space exceeds smallest slice angle (v10.20+) |
| `SliceCornerRadius` | 0 | Rounded slice corners |
| `PadAngle` | 0 | Angular gap |
| `BorderRadius` | 0 | Universal slice/corner radius |
| `DrawRoundedSlices` | False | Rounded slice rendering |
| `RoundedSlicesReversed` | False | Reverses rounded slice end caps so the leading edge rounds (v10.20+) |
| `SliceGradient` | False | Slice gradient |
| `MinAngleForSlices` | 0 | Minimum drawn angle |
| `PieMaxVisibleCount` | 0 | Hide value labels past this slice count |
| `SelectionShift` | 9 | Pop-out distance for a tapped slice |
| `PieHighlightColor` | 0 | Tap highlight color |
| `XValuePosition`, `YValuePosition` | `VALUE_POS_INSIDE` | Inside or outside labels |
| `ValueLine*` | — | Leader-line color/width/length |
| `DrawEntryLabels`, `EntryLabelColor` | True / 0 | Slice labels |
| `RotationEnabled` | True | Allow rotation |
| `MaxAngle`, `RotationAngle` | 360 / -999999 | Sweep and start angle (-999999 = auto) |
| `CenterText`, `CenterSubtext`, `CenterOffsetY`, `DrawCenterText` | "" / "" / 0 / True | Center text and visibility toggle (v10.20+) |

### Pie

```basic
Chart.ChartType = Chart.CHART_PIE
Chart.SliceCornerRadius = 6
Chart.PadAngle = 2
Dim DS As Int = Chart.AddDataSet("Browser share", 0)
Chart.AddLabels(Array As String("Chrome", "Safari", "Firefox", "Other"))
Chart.AddValues(DS, Array As Double(52, 24, 14, 10))
```

### Donut

```basic
Chart.ChartType = Chart.CHART_PIE
Chart.HoleRadius = 55
Chart.CenterText = "2024"
```

### Half-donut gauge

```basic
Chart.ChartType = Chart.CHART_PIE
Chart.HoleRadius = 65
Chart.MaxAngle = 180
Chart.RotationAngle = 180
Chart.CenterText = "85%"
Chart.CenterSubtext = "SCORE"
```

### Percent donut and slice leaders

```basic
Chart.UsePercentValues = True

' leaders:
Chart.XValuePosition = Chart.VALUE_POS_OUTSIDE
Chart.YValuePosition = Chart.VALUE_POS_OUTSIDE
Chart.ValueLineColor = Colors.Gray
```

Pie integrity: use a pie/donut only for a small number of categories with a common denominator. For many categories or close comparisons, use a ranked horizontal bar chart.

## Polar area / Nightingale rose

`CHART_POLAR_AREA` draws equal sector angles with the radius scaled by value.

```basic
Chart.ChartType = Chart.CHART_POLAR_AREA
Chart.HoleRadius = 28
Chart.SliceCornerRadius = 8
Chart.PadAngle = 4
Chart.SliceGradient = True
Dim DS As Int = Chart.AddDataSet("Visits", 0)
Chart.AddValues(DS, Array As Double(42, 38, 33, 29, 25, 21, 17, 13))
Chart.AddLabels(Array As String("Direct", "Email", "Affiliate", "Video", "Search", "Social", "Display", "Brand"))
```

The web rings are controlled by `DrawWebEnabled`, `WebLineWidth`, `WebColor`, `WebLineWidthInner`, `WebColorInner`, `WebAlpha` and `SkipWebLineCount`.

## Radar

Radar compares a small number of entities across the same ordered dimensions.

```basic
Chart.ChartType = Chart.CHART_RADAR
Chart.AxisMinimum = 0
Chart.AxisMaximum = 100
Chart.LabelCount = 5
Chart.ForceLabels = True
Chart.FillAlpha = 56
Chart.LineWidth = 2.5
Chart.WebLineWidthInner = 3
Chart.WebColorInner = Colors.RGB(45, 212, 191)
Chart.WebAlpha = 120
Chart.SkipWebLineCount = 1

Dim A As Int = Chart.AddDataSet("Product A", 0)
Chart.AddValues(A, Array As Double(80, 65, 72, 90, 68))
Dim B As Int = Chart.AddDataSet("Product B", 0)
Chart.AddValues(B, Array As Double(62, 88, 55, 72, 86))
Chart.AddLabels(Array As String("Speed", "Quality", "Price", "Support", "Range"))
```

Radar web and tap halo: `DrawWebEnabled`, `WebLineWidth`, `WebColor`, `WebLineWidthInner`, `WebColorInner`, `WebAlpha`, `SkipWebLineCount`, `RadarCornerRadius`. The tap halo uses `RadarHaloFillColor`, `RadarHaloStrokeColor`, `RadarHaloAlpha`, `RadarHaloInnerRadius`, `RadarHaloOuterRadius` and `RadarHaloStrokeWidth`.

All series must use the same dimension order and a comparable scale. Radar is for profile comparison, not precise value reading.

**Runtime check:** without `ForceLabels = True`, setting `AxisMinimum = 0` and `AxisMaximum = 100` can still auto-extend the outer web ring to `140` or `150` (seen in batch 03 and v10.20 testing). Set `Chart.LabelCount = 5` (or `6`) together with `Chart.ForceLabels = True` for exact `0–100` ring ticks, and always inspect the rendered axis labels on-device.

## Hit testing and spin

- `GetSliceAngle`, `GetIndexForAngle`, `GetAngleForPoint`, `DistanceToCenter` for pie/polar/radial.
- `GetRadarFactor`, `GetRadarYRange` for radar geometry.
- `Spin(DurationMs, FromAngle, ToAngle, Easing)` / `SpinDefault` animate rotation.
- Radial ring taps arrive through `Chart_ValueSelected`; use the series index to identify the ring.

## Reusing a chart

Switching between radial, pie, polar and radar changes the chart family. Call `ResetProperties` before configuring the next one:

```basic
Chart.ResetProperties
Chart.BeginUpdate
Chart.ChartType = Chart.CHART_PIE
Dim DS As Int = Chart.AddDataSet("Share", 0)
Chart.AddLabels(Array As String("A", "B", "C", "D"))
Chart.AddValues(DS, Array As Double(40, 30, 20, 10))
Chart.EndUpdate
```

`ClearValues` only clears values and keeps the previous type/configuration; it is not a substitute for a reset when changing chart families.

## Version gates

| Feature | Minimum |
|---|---|
| `CHART_RADIAL`, `CHART_POLAR_AREA` | v10.0 |
| `RingEndLabels`, `RingCenterImage` | v10.10 |
| `RadialDashed`, `RingDashLength`, `RingDashSpace`, `RingLineCap` | v10.10 |
| `AutomaticallyDisableSliceSpacing`, `DrawCenterText`, `RoundedSlicesReversed`, `TransparentCircleClippedToSlices` | v10.20 |

Fallbacks for older installations: use `CHART_PIE` with `MaxAngle = 180` for a semi-gauge, `CenterText`/`CenterSubtext` for center labels, and solid rings when dashed rings are unavailable.

## Pitfalls

- **Radial values outside 0–100** do not render a meaningful ring.
- **RingWidth + RingGap** can exceed the available radius; reduce them if rings overlap.
- **Center image missing:** load the bitmap and set `RingCenterImageSize > 0`.
- **Dashed rings not dashed:** set `RadialDashed = True` as well as the dash lengths.
- **Radial legend hidden:** `LEGEND_AUTO` hides it; use `LEGEND_SHOW` for multi-ring legends.
- **Oversized gap between radial rings and bottom legend:** MPAndroidChart `PieChart` defaults (`SelectionShift = 9`, `getRequiredLegendOffset()`) plus SithasoMPACharts adding `+12` to `ExtraBottomOffset` on `LEGEND_BOTTOM` (subtracted twice in `PieRadarChartBase.getDiameter()`) shrink the rings and leave a large orphan gap (~35-45dip) above the legend. Ensure the chart-to-legend distance is just big enough (~8-16dip) by setting `SelectionShift = 0` (when non-tappable), `MinOffset = 0`, `ExtraTopOffset = 0`, `LegendDrawInside = True`, and a small `ExtraBottomOffset` (for example `6`, yielding `18dip` total reserve), then verify visually on device.
- **Donut hole:** set `IsDonut = True` and then `HoleRadius`.
- **Center text offset:** reset `CenterOffsetY` to `0` if the text sits off-center.
- **Pie overload:** avoid many slices or close comparisons; rank with a horizontal bar instead.
- **Radar scale:** dimensions must be comparable; state the scale and units.
- **Reuse:** use `ResetProperties`, not `ClearValues`, when changing chart family.

## Demos

- `demo/B4A/frmExample005.bas` — pie
- `demo/B4A/frmExample006.bas` — donut
- `demo/B4A/frmExample012.bas` — Nightingale rose
- `demo/B4A/frmExample013.bas` — polar area
- `demo/B4A/frmExample014.bas` — half-donut gauge
- `demo/B4A/frmExample109.bas`–`frmExample119.bas` — radial variants
- `demo/B4A/frmExample121.bas` — percent donut
- `demo/B4A/frmExample122.bas` — slice leaders
- `demo/B4A/frmExample127.bas` — radar web
- `demo/B4A/frmChallenge06.bas` — radial gauge anatomy

## Evidence

- Java chart-type handling and custom radial/polar renderers (v10.20).
- v10.20 XML for the property and method names.
- Book Chapters 5 and 6 (pie/donut/polar/radar and radial gauges).
- `references/complete-api-dictionary.md` for property types and defaults.
