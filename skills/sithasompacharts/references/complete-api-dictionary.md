# Complete Designer API dictionary — handbook v10.20

**Source:** *SithasoMPACharts: Native Android Charts for B4A Developers*, Appendix A, verified against `SithasoMPACharts.xml` (v10.20) and `SithasoMPACharts.java`. It is not a guarantee that every member exists in an older/newer installation. The installed `SithasoMPACharts.xml` and runtime `Chart.GetVersion` remain authoritative.

The v10.20 Designer dictionary contains **250** properties (up from 229 in v10.19). Tables below preserve property names, types, defaults, ranges and descriptions. A dash means no additional values or description are specified.

## Installed v10.20 XML delta

The handbook inventory below contains the **250** Visual Designer properties. The installed v10.20 XML contains **258** B4A `<property>` descriptors: the same 250 Designer properties plus eight code-only runtime properties, **131** fields/constants, **684** XML `<method>` entries (516 property getters/setters, 18 B4A/engine hooks, and **150** application methods), and **11** events. This is the intended distinction between XML `<designerProperty>` metadata and XML `<property>` getter/setter descriptors; the eight code-only entries are not missing Designer properties:

| Property | XML type | XML description |
|---|---|---|
| `DragOffsetX` | Float | Horizontal drag offset |
| `DragOffsetY` | Float | Vertical drag offset |
| `DrawHoleEnabled` | Boolean | Direct toggle for the pie/donut hole, independent of `IsDonut` |
| `DrawOrder` | String | Combo draw order; comma-separated subset of BAR, BUBBLE, LINE, SCATTER, CANDLE |
| `RingCenterImage` | Object | B4A Bitmap displayed in the radial centre; pass Null to clear |
| `TouchEnabled` | Boolean | Master switch for touch gestures and taps |
| `VisibleYRangeMax` | Float | Live visible Y-window ceiling |
| `VisibleYRangeMin` | Float | Live visible Y-window floor |

These eight entries are confirmed in `SithasoMPACharts.xml` for class `com.sithaso.mpacharts.SithasoMPACharts`, version 10.20. Each has a Java getter/setter pair and an XML `<property>` descriptor, but no `@DesignerProperties` declaration / XML `<designerProperty>` entry. Across the full surface, all 258 XML property descriptors have a setter parameter and matching Java getter/setter pair. The Appendix A Designer dictionary is specifically the complete 250-property Visual Designer inventory, while the runtime surface adds these eight code-only properties.

## Special runtime type contracts

- `StackLabels` is a Designer `String` field, but its Java runtime setter accepts `Object` (B4A List, String array or comma-separated String) and its getter returns a B4A List. The XML runtime property type is `Object`; this is intentional flexibility, not a missing setter.
- `RingCenterImage` is code-only (not a Visual Designer property). Its setter accepts `Object` (B4A Bitmap or Null) and its getter returns Bitmap; the XML runtime property type is `Object`.
- `Palette` is a Designer `String` field (pipe-separated colors), but its runtime property is a B4A `List`. `applyDesignerProps` and `Spec.fromProps` both accept either a List or a pipe/comma-separated String. This keeps `fieldType` within B4X's supported set (String, Int, Float, Boolean, Color).

## Reading this reference

- Types and defaults are transcribed from the handbook, not inferred from the Java engine.
- Integer values shown in ranges are documented enum encodings. In B4A code, prefer the corresponding named constant.
- Color value `0` often means a library default, transparent, or a documented fallback; consult the row description rather than assuming one universal meaning.
- In v10.20, each of the 250 Designer properties also has a Java getter/setter pair and an XML `<property>` descriptor, so it is available through B4A property syntax at runtime. The separate `<designerProperty>` entry supplies Visual Designer metadata. For another library version, verify both XML entries and the matching Java source.
- The handbook targets SithasoMPACharts v10.20, B4A 12+, Android API 23+ and MPAndroidChart 4.0.1.

## Chart identity and title row

| Property | Type | Default | Values / range | Description |
|---|---|---:|---|---|
| BackgroundColor | Color | 0 | — | 0 = transparent |
| ChartType | Int | 0 | 0–10 | 0=Line, 1=Column, 2=Bar horizontal, 3=Pie, 4=Scatter, 5=Bubble, 6=Radar, 7=Combo, 8=CandleStick, 9=Polar Area, 10=Radial |
| CornerRadius | Float | 0 | — | Rounds the chart card itself; 0 = square; content clips to rounded outline |
| Elevation | Float | 0 | — | Shadow lift in dips; 0 = flat; shows best with BackgroundColor set |
| HeaderPaddingBottom | Float | 4 | — | Space below title row |
| HeaderPaddingHorizontal | Float | 12 | — | Left and right inset of title row |
| HeaderPaddingTop | Float | 8 | — | Space above title row |
| NoDataText | String | No data yet | — | — |
| Palette | String | "" | - | Pipe-separated series colors; empty = built-in palette. The runtime B4A property is a List. |
| ShowSubtitle | Boolean | False | — | — |
| ShowTitle | Boolean | False | — | — |
| Subtitle | String | "" | — | — |
| SubtitleBold | Boolean | False | — | — |
| SubtitleColor | Color | 0 | — | 0 = library default, otherwise ARGB color |
| SubtitleGravity | Int | 0 | 0 / 1 / 2 | 0=Left, 1=Center, 2=Right |
| SubtitleSize | Float | 11 | — | — |
| Theme | Int | 0 | 0–6 | 0=Default, 1=Nightfall Light, 2=Nightfall Dark, 3=Material, 4=Pastel, 5=Cyberpunk, 6=Liberty |
| Title | String | "" | — | — |
| TitleBold | Boolean | False | — | — |
| TitleColor | Color | 0 | — | 0 = library default, otherwise ARGB color |
| TitleGravity | Int | 0 | 0 / 1 / 2 | 0=Left, 1=Center, 2=Right |
| TitleSize | Float | 12 | — | — |

## Badge

| Property | Type | Default | Values / range | Description |
|---|---|---:|---|---|
| BadgeBackgroundColor | Color | 0 | — | — |
| BadgeText | String | "" | — | — |
| BadgeTextColor | Color | 0 | — | — |

## Legend

| Property | Type | Default | Values / range | Description |
|---|---|---:|---|---|
| LegendDirection | Int | 0 | 0 / 1 / 2 | 0=Auto, 1=Left to right, 2=Right to left |
| LegendDrawInside | Boolean | False | — | Draws legend over plot; takes no layout space and does not shrink chart |
| LegendEnabled | Int | 1 | 0 / 1 / 2 | 0=Auto (one series and all radial charts hide), 1=Always, 2=Never |
| LegendFontSize | Float | 10 | — | — |
| LegendForm | Int | 1 | 0 / 1 / 2 / 3 | 0=Default, 1=Square, 2=Circle, 3=Line; engine does not support ovals/custom glyphs |
| LegendFormSize | Float | 8 | — | — |
| LegendFormToTextSpace | Float | 5 | — | — |
| LegendOrientation | Int | 0 | 0 / 1 / 2 | 0=Auto by position, 1=Horizontal, 2=Vertical |
| LegendPosition | Int | 2 | 0 / 1 / 2 / 3 | 0=Right, 1=Left, 2=Bottom, 3=Top |
| LegendStackSpace | Float | 3 | — | — |
| LegendTextColor | Color | 0 | — | — |
| LegendXEntrySpace | Float | 6 | — | — |
| LegendYEntrySpace | Float | 0 | — | — |

## Axes and grid

| Property | Type | Default | Values / range | Description |
|---|---|---:|---|---|
| AvoidFirstLastClipping | Boolean | False | — | — |
| AxisGranularity | Float | 0 | — | Minimum interval between axis ticks; 0=auto, 1.0=whole numbers |
| AxisLineColor | Color | 0 | — | — |
| AxisLineWidth | Float | 0.5 | — | — |
| AxisMaxLabels | Int | 25 | 1 to 500 | Maximum automatic label count for axes |
| AxisMaximum | Float | 999999 | — | Leave default for automatic scaling |
| AxisMinLabels | Int | 2 | 1 to 100 | Minimum automatic label count for axes |
| AxisMinimum | Float | -999999 | — | Leave default for automatic scaling |
| AxisPrefix | String | "" | — | — |
| AxisSuffix | String | "" | — | — |
| BorderColor | Color | 0 | — | — |
| BorderWidth | Float | 1 | — | — |
| ClipDataToContent | Boolean | True | — | Clips drawn chart data to the content area |
| ClipValuesToContent | Boolean | False | — | — |
| Decimals | Int | -1 | -1 to 8 | -1=automatic |
| DrawAxisLine | Boolean | True | — | — |
| DrawAxisValues | Boolean | True | — | — |
| DrawBorders | Boolean | False | — | — |
| DrawDashedGrid | Boolean | False | — | — |
| DrawGrid | Boolean | True | — | — |
| DrawGridBackground | Boolean | False | — | — |
| DrawXGrid | Boolean | True | — | — |
| DrawYGrid | Boolean | True | — | — |
| DrawZeroLine | Boolean | False | — | — |
| ExtraBottomOffset | Float | 0 | — | — |
| ExtraLeftOffset | Float | 0 | — | — |
| ExtraRightOffset | Float | 0 | — | — |
| ExtraTopOffset | Float | 0 | — | — |
| ForceLabels | Boolean | False | — | — |
| GranularityEnabled | Boolean | False | — | — |
| GridBackgroundColor | Color | 0 | — | — |
| GridColor | Color | 0 | — | — |
| GridDashLength | Float | 10 | — | — |
| GridDashSpace | Float | 5 | — | — |
| GridLineWidth | Float | 0.5 | — | Axis grid line stroke width in dips |
| InvertedY | Boolean | False | — | — |
| KeepPositionOnRotation | Boolean | False | — | — |
| LabelCount | Int | 6 | 2 to 20 | — |
| ShowRightAxis | Boolean | False | — | — |
| SpaceBottom | Float | 10 | — | — |
| SpaceMax | Float | 0 | — | — |
| SpaceMin | Float | 0 | — | — |
| SpaceTop | Float | 10 | — | — |
| ThousandSeparator | Boolean | False | — | — |
| XAxisPosition | Int | 1 | 0–4 | 0=Bottom, 1=Top, 2=Both Sides, 3=Top Inside, 4=Bottom Inside |
| XLabelAngle | Float | 0 | — | Clockwise degrees; negative values rotate counter-clockwise |
| XTitle | String | "" | — | — |
| XTitleColor | Color | 0 | — | — |
| XTitleSize | Float | 11 | — | — |
| YLabelAngle | Float | 0 | — | Y-axis label rotation angle in degrees |
| YLabelPosition | Int | 0 | 0 / 1 | 0=Outside chart, 1=Inside chart |
| YTitle | String | "" | — | — |
| YTitleColor | Color | 0 | — | — |
| YTitlePosition | Int | 1 | 0 / 1 / 2 | 0=Top left, 1=Left vertical, 2=Right vertical |
| YTitleSize | Float | 11 | — | — |
| ZeroLineColor | Color | 0 | — | — |
| ZeroLineWidth | Float | 0.5 | — | — |

## Value labels

| Property | Type | Default | Values / range | Description |
|---|---|---:|---|---|
| DrawValues | Boolean | True | — | — |
| ValueAlign | Int | 1 | 0 / 1 / 2 | Horizontal anchor: 0=Left, 1=Center, 2=Right; pie and radar always center |
| ValueAngle | Float | 0 | — | Clockwise degrees; negative values rotate counter-clockwise |
| ValueFontSize | Float | 7 | — | — |
| ValueTextColor | Color | 0 | — | — |

## Line, fill and markers

| Property | Type | Default | Values / range | Description |
|---|---|---:|---|---|
| CircleHoleColor | Color | 0 | — | 0 = white (MPAndroidChart default) |
| CircleHoleRadius | Float | 2 | — | Point hole radius in dips |
| CircleRadius | Float | 4 | — | — |
| CubicIntensity | Float | 0.2 | — | — |
| DrawCirclesEnabled | Boolean | True | — | — |
| DrawFilledEnabled | Boolean | False | — | — |
| DrawHighlightCircle | Boolean | False | — | — |
| DrawHorizontalHighlightIndicator | Boolean | True | — | Enables horizontal highlight crosshair line |
| DrawVerticalHighlightIndicator | Boolean | True | — | Enables vertical highlight crosshair line |
| FillAlpha | Int | 85 | 0 to 255 | — |
| FillBaseline | Float | 0 | — | — |
| FillBaselineEnabled | Boolean | False | — | Fills to FillBaseline instead of zero |
| FillColor | Color | 0 | — | 0 = reuse series color |
| FillGradient | Boolean | False | — | — |
| HighlightCircleRadius | Float | 5 | — | — |
| HighlightColor | Color | 0 | — | Highlight indicator stroke/overlay color (0 = default) |
| HighlightLineWidth | Float | 0.5 | — | Crosshair highlight line width in dips |
| LineMode | Int | 0 | 0 / 1 / 2 / 3 | 0=Linear, 1=Stepped, 2=Cubic Bezier, 3=Horizontal Bezier |
| LineWidth | Float | 1 | — | — |

## Bars

| Property | Type | Default | Values / range | Description |
|---|---|---:|---|---|
| BarBorderColor | Color | 0 | — | — |
| BarBorderWidth | Float | 0 | — | — |
| BarCornerRadius | Float | 0 | — | — |
| BarCornerStyle | Int | 0 | 0 / 1 | 0=Rounds every corner, 1=Rounds outer tip only and keeps axis foot square |
| BarGradient | Boolean | False | — | — |
| BarShadowColor | Color | 0 | — | — |
| BarSpace | Float | 0.05 | — | — |
| BarWidth | Float | 0.85 | 0.0 to 1.0 | Width relative to category slot |
| DrawBarShadow | Boolean | False | — | — |
| DrawValueAboveBar | Boolean | True | — | True=values above bars; False=inside |
| DrawWholeStack | Boolean | True | — | False=label only total on top of stacked bar |
| FitBars | Boolean | False | — | Adds half-bar width padding to X-axis bounds so edge bars are not clipped |
| GroupSpace | Float | 0.2 | — | — |
| HighlightAlpha | Int | 120 | 0 to 255 | — |
| HighlightFullBar | Boolean | False | — | Tapping a stacked bar highlights the entire bar |
| PillShape | Boolean | False | — | Bars, columns and stacked sections as rounded pill/capsule shapes |
| Stacked | Boolean | False | — | False: list value is summed into one bar |
| StackGap | Float | 0 | — | Gap between stacked sections in dips; handbook notes 3.5 default when PillShape enabled |
| StackLabels | String | "" | — | Comma-separated legend labels for stacked bars |
| StackSectionsRounded | Boolean | False | — | Rounds every section instead of only the tip |

## Pie, donut and polar

| Property | Type | Default | Values / range | Description |
|---|---|---:|---|---|
| AutomaticallyDisableSliceSpacing | Boolean | False | — | Disables slice spacing automatically when space exceeds smallest slice angle |
| BorderRadius | Float | 0 | — | Universal corner radius for bar corners and pie/polar slice corners in dips |
| CenterOffsetY | Float | 0 | — | Shifts center text block vertically; positive moves down |
| CenterSubtext | String | "" | — | — |
| CenterText | String | "" | — | — |
| DrawCenterText | Boolean | True | — | Controls whether pie/radial center text is drawn |
| DrawEntryLabels | Boolean | True | — | — |
| DrawRoundedSlices | Boolean | False | — | — |
| DrawSlicesUnderHole | Boolean | False | — | — |
| EntryLabelColor | Color | 0 | — | — |
| HoleColor | Color | 0 | — | — |
| HoleRadius | Float | 50 | 0 to 90 | — |
| IsDonut | Boolean | True | — | — |
| MaxAngle | Float | 360 | — | — |
| MinAngleForSlices | Float | 0 | — | Slices smaller than this angle still draw at this size |
| PadAngle | Float | 0 | — | Angular gap between pie/polar slices in degrees |
| PieHighlightColor | Color | 0 | — | — |
| PieMaxVisibleCount | Int | 0 | — | Hides value labels past this slice count; 0=no limit |
| RotationAngle | Float | -999999 | — | -999999 = auto (270 for Pie/Polar/Radar, 0 for Radial) |
| RotationEnabled | Boolean | True | — | — |
| RoundedSlicesReversed | Boolean | False | — | Reverses rounded slice end caps so the leading edge rounds instead |
| SelectionShift | Float | 9 | — | Distance tapped pie slice pops out |
| SliceCornerRadius | Float | 0 | — | Rounded corner radius for pie/polar slices in dips |
| SliceGradient | Boolean | False | — | — |
| SliceSpace | Float | 0 | — | — |
| TransparentCircleAlpha | Int | 105 | 0 to 255 | — |
| TransparentCircleClippedToSlices | Boolean | False | — | Clips the pie transparent inner ring strictly to the drawn slices |
| TransparentCircleColor | Color | 0 | — | — |
| TransparentCircleRadius | Float | 55 | — | — |
| UsePercentValues | Boolean | False | — | Pie values render as percentages of total |
| UseValueColorForLine | Boolean | False | — | — |
| ValueLineColor | Color | 0 | — | — |
| ValueLinePart1Length | Float | 0.3 | — | — |
| ValueLinePart1OffsetPercentage | Float | 75 | — | — |
| ValueLinePart2Length | Float | 0.4 | — | — |
| ValueLineVariableLength | Boolean | True | — | — |
| ValueLineWidth | Float | 1 | — | — |
| XValuePosition | Int | 0 | 0 / 1 | 0=Inside slice, 1=Outside with leader line |
| YValuePosition | Int | 0 | 0 / 1 | 0=Inside slice, 1=Outside with leader line |

## Scatter and bubble

| Property | Type | Default | Values / range | Description |
|---|---|---:|---|---|
| NormalizeBubbleSize | Boolean | True | — | — |
| ScatterHoleColor | Color | 0 | — | — |
| ScatterHoleRadius | Float | 0 | — | — |
| ScatterShape | Int | 0 | 0–6 | 0=Square, 1=Circle, 2=Triangle, 3=Cross, 4=X, 5=Chevron Up, 6=Chevron Down |
| ScatterShapeSize | Float | 7.5 | — | — |

## Radar and web

| Property | Type | Default | Values / range | Description |
|---|---|---:|---|---|
| DrawWebEnabled | Boolean | True | — | — |
| RadarCornerRadius | Float | 0 | — | — |
| RadarHaloAlpha | Int | 76 | 0 to 255 | — |
| RadarHaloFillColor | Color | 0 | — | — |
| RadarHaloInnerRadius | Float | 3 | — | — |
| RadarHaloOuterRadius | Float | 4 | — | — |
| RadarHaloStrokeColor | Color | 0 | — | — |
| RadarHaloStrokeWidth | Float | 2 | — | — |
| SkipWebLineCount | Int | 0 | — | — |
| WebAlpha | Int | 150 | 0 to 255 | — |
| WebColor | Color | 0 | — | — |
| WebColorInner | Color | 0 | — | 0 = mirror WebColor |
| WebLineWidth | Float | 1.5 | — | — |
| WebLineWidthInner | Float | 0.75 | — | — |

## Radial and rings

| Property | Type | Default | Values / range | Description |
|---|---|---:|---|---|
| RadialDashed | Boolean | False | — | Dashes value arcs using RingDashLength/RingDashSpace; False=solid |
| RingCenterImageSize | Float | 64 | — | Center image size in hollow; 0=hide |
| RingDashLength | Float | 4 | — | Dash segment length; applies only when RadialDashed=True |
| RingDashSpace | Float | 4 | — | Gap between dashes; applies only when RadialDashed=True |
| RingEndLabels | Boolean | False | — | Draws name and value stacked top-left in series colors |
| RingGap | Float | 8 | — | Space between radial rings |
| RingGradient | Boolean | False | — | Fades each value arc from series color to lighter tint along sweep |
| RingLineCap | Int | 1 | 0 / 1 | 0=Butt, 1=Round; dashed arcs always use butt |
| RingWidth | Float | 16 | — | Stroke width of each radial ring |

## Candlestick

| Property | Type | Default | Values / range | Description |
|---|---|---:|---|---|
| CandleBarSpace | Float | 0.1 | — | — |
| CandleDecreasingColor | Color | 0 | — | 0=red |
| CandleIncreasingColor | Color | 0 | — | 0=green |
| CandleIncreasingFill | Boolean | False | — | — |
| CandleNeutralColor | Color | 0 | — | — |
| CandleShadowColor | Color | 0 | — | 0=default/neutral; see CandleShadowColorSameAsCandle |
| CandleShadowColorSameAsCandle | Boolean | False | — | Draws candlestick wicks in each candle's increasing/decreasing/neutral color |
| CandleShadowWidth | Float | 1.5 | — | — |
| ShowCandleBar | Boolean | True | — | False draws wicks only |

## Touch, zoom and animation

| Property | Type | Default | Values / range | Description |
|---|---|---:|---|---|
| AllowZoom | Boolean | True | — | — |
| Animate | Boolean | False | — | — |
| AnimateXYEnabled | Boolean | False | — | — |
| AnimationDuration | Int | 650 | — | — |
| AnimationEasing | Int | 5 | 0–27 | 5=EaseOutCubic default; 3=EaseInOutQuad; 23=EaseOutBack; 26=EaseOutBounce |
| AutoScaleMinMax | Boolean | False | — | Rescales Y to visible window while panning |
| DecimationEnabled | Boolean | False | — | Enables decimation of points sharing a pixel column on large datasets |
| DoubleTapZoom | Boolean | True | — | — |
| DragDecelerationEnabled | Boolean | True | — | Fling momentum after drag; False stops chart immediately |
| DragDecelerationFriction | Float | 0.9 | — | — |
| DragEnabled | Boolean | True | — | — |
| DragXEnabled | Boolean | True | — | — |
| DragYEnabled | Boolean | True | — | — |
| DrawMarkers | Boolean | True | — | — |
| HardwareAcceleration | Boolean | True | — | — |
| HighlightPerDrag | Boolean | True | — | — |
| Loading | Boolean | False | — | — |
| LoadingText | String | "" | — | — |
| MaxHighlightDistance | Float | 500 | — | — |
| MinOffset | Float | -1 | — | -1 = engine default (15dp Cartesian, 0dp Pie/Radar) |
| PillMarkerEnabled | Boolean | False | — | — |
| PinchZoom | Boolean | False | — | Enables two-finger simultaneous X/Y pinch zoom on cartesian charts |
| ScaleXEnabled | Boolean | True | — | — |
| ScaleYEnabled | Boolean | True | — | — |

## Highlight and selection

| Property | Type | Default | Values / range | Description |
|---|---|---:|---|---|
| DashedHighlightLine | Boolean | False | — | — |
| HighlightDataSetIndex | Int | 0 | — | — |
| HighlightIndex | Float | -1 | — | — |
| HorizontalHighlightSpan | Int | 0 | 0 / 1 / 2 | 0=Full (`HIGHLIGHT_SPAN_FULL`), 1=To entry, 2=From entry |
| IgnoreZero | Boolean | False | — | When True, entries with value 0 are omitted |
| VerticalHighlightSpan | Int | 0 | 0 / 1 / 2 | 0=Full (`HIGHLIGHT_SPAN_FULL`), 1=To entry, 2=From entry |

## Limit lines and background layering

| Property | Type | Default | Values / range | Description |
|---|---|---:|---|---|
| DrawGridLinesBehindData | Boolean | True | — | — |
| DrawLimitLinesBehindData | Boolean | False | — | — |
| LimitLinePosition | Int | 2 | 0–3 | Default label position (`LIMIT_LINE_POS_*`): 0=Left Top, 1=Left Bottom, 2=Right Top, 3=Right Bottom |

`AddLimitLine(Label, Value, Color, LineWidth, Dashed)` adds a threshold line using `LimitLinePosition` (default `LIMIT_LINE_POS_RIGHT_TOP`); `AddLimitLinePosition(..., Position)` overrides placement per line, and `RemoveLimitLine(Label)` removes matching lines. See `axes-and-formatting.md`.

## Designer preview

| Property | Type | Default | Values / range | Description |
|---|---|---:|---|---|
| SampleLabels | String | Jan,Feb,Mar,Apr | — | Designer preview data only |
| SampleValues | String | 10,25,18,40 | — | Designer preview data only |

## Constants

All numeric values below are handbook encodings. Use named constants in B4A source.

### Chart types
| Constant | Value |
|---|---:|
| CHART_LINE | 0 |
| CHART_COLUMN | 1 |
| CHART_BAR | 2 |
| CHART_PIE | 3 |
| CHART_SCATTER | 4 |
| CHART_BUBBLE | 5 |
| CHART_RADAR | 6 |
| CHART_COMBO | 7 |
| CHART_CANDLE | 8 |
| CHART_POLAR_AREA | 9 |
| CHART_RADIAL | 10 |

### Themes
| Constant | Value |
|---|---:|
| THEME_DEFAULT | 0 |
| THEME_NIGHTFALL | 1 |
| THEME_NIGHTFALL_DARK | 2 |
| THEME_MATERIAL | 3 |
| THEME_PASTEL | 4 |
| THEME_CYBERPUNK | 5 |
| THEME_LIBERTY | 6 |

### Other constants
| Group | Constant | Value |
|---|---|---:|
| Line mode | MODE_LINEAR | 0 |
| Line mode | MODE_STEPPED | 1 |
| Line mode | MODE_CUBIC_BEZIER | 2 |
| Line mode | MODE_HORIZONTAL_BEZIER | 3 |
| Scatter shape | SHAPE_SQUARE | 0 |
| Scatter shape | SHAPE_CIRCLE | 1 |
| Scatter shape | SHAPE_TRIANGLE | 2 |
| Scatter shape | SHAPE_CROSS | 3 |
| Scatter shape | SHAPE_X | 4 |
| Scatter shape | SHAPE_CHEVRON_UP | 5 |
| Scatter shape | SHAPE_CHEVRON_DOWN | 6 |
| Legend | LEGEND_AUTO | 0 |
| Legend | LEGEND_SHOW | 1 |
| Legend | LEGEND_HIDE | 2 |
| Legend position | LEGEND_RIGHT | 0 |
| Legend position | LEGEND_LEFT | 1 |
| Legend position | LEGEND_BOTTOM | 2 |
| Legend position | LEGEND_TOP | 3 |
| Legend form | LEGEND_FORM_DEFAULT | 0 |
| Legend form | LEGEND_FORM_SQUARE | 1 |
| Legend form | LEGEND_FORM_CIRCLE | 2 |
| Legend form | LEGEND_FORM_LINE | 3 |
| Legend orientation | LEGEND_ORIENT_AUTO | 0 |
| Legend orientation | LEGEND_ORIENT_HORIZONTAL | 1 |
| Legend orientation | LEGEND_ORIENT_VERTICAL | 2 |
| Legend direction | LEGEND_DIR_AUTO | 0 |
| Legend direction | LEGEND_DIR_LEFT_TO_RIGHT | 1 |
| Legend direction | LEGEND_DIR_RIGHT_TO_LEFT | 2 |
| Title alignment | TITLE_ALIGN_LEFT | 0 |
| Title alignment | TITLE_ALIGN_CENTER | 1 |
| Title alignment | TITLE_ALIGN_RIGHT | 2 |
| Y title | YTITLE_TOP | 0 |
| Y title | YTITLE_LEFT | 1 |
| Y title | YTITLE_RIGHT | 2 |
| X axis | XAXIS_BOTTOM | 0 |
| X axis | XAXIS_TOP | 1 |
| X axis | XAXIS_BOTH_SIDED | 2 |
| X axis | XAXIS_TOP_INSIDE | 3 |
| X axis | XAXIS_BOTTOM_INSIDE | 4 |
| Y label | YLABEL_OUTSIDE | 0 |
| Y label | YLABEL_INSIDE | 1 |
| Value position | VALUE_POS_INSIDE | 0 |
| Value position | VALUE_POS_OUTSIDE | 1 |
| Value alignment | VALUE_ALIGN_LEFT | 0 |
| Value alignment | VALUE_ALIGN_CENTER | 1 |
| Value alignment | VALUE_ALIGN_RIGHT | 2 |
| Bar corner | BAR_CORNER_ALL | 0 |
| Bar corner | BAR_CORNER_TIP | 1 |
| Ring cap | RING_CAP_BUTT | 0 |
| Ring cap | RING_CAP_ROUND | 1 |
| Axis side | AXIS_LEFT | 0 |
| Axis side | AXIS_RIGHT | 1 |
| Series draw type | SERIES_DEFAULT | -1 |
| Series draw type | SERIES_LINE | 0 |
| Series draw type | SERIES_BAR | 1 |
| Series draw type | SERIES_SCATTER | 4 |
| Series draw type | SERIES_BUBBLE | 5 |
| Series draw type | SERIES_CANDLE | 8 |
| Limit line position | LIMIT_LINE_POS_LEFT_TOP | 0 |
| Limit line position | LIMIT_LINE_POS_LEFT_BOTTOM | 1 |
| Limit line position | LIMIT_LINE_POS_RIGHT_TOP | 2 |
| Limit line position | LIMIT_LINE_POS_RIGHT_BOTTOM | 3 |
| Highlight span | HIGHLIGHT_SPAN_FULL | 0 |
| Highlight span | HIGHLIGHT_SPAN_TO_ENTRY | 1 |
| Highlight span | HIGHLIGHT_SPAN_FROM_ENTRY | 2 |
| Nightfall color | NIGHTFALL_ACCENT | 0xFF2FB4B6 |
| Nightfall color | NIGHTFALL_CORAL | 0xFFF97066 |
| Nightfall color | NIGHTFALL_AMBER | 0xFFF5B041 |
| Nightfall color | NIGHTFALL_VIOLET | 0xFF8B7CF6 |
| Nightfall color | NIGHTFALL_GREEN | 0xFF5DD39E |
| Nightfall color | NIGHTFALL_CARD | 0xFFFFFFFF |
| Nightfall color | NIGHTFALL_TEXT | 0xFF0F172A |
| Nightfall color | NIGHTFALL_MUTED | 0xFF64748B |
| Nightfall color | NIGHTFALL_GRID | 0xFFE2E8F0 |
| Nightfall color | NIGHTFALL_TRACK | 0xFFEEF2F7 |

### Animation easing
| Constant | Value |
|---|---:|
| EASING_LINEAR | 0 |
| EASING_EASE_IN_QUAD | 1 |
| EASING_EASE_OUT_QUAD | 2 |
| EASING_EASE_IN_OUT_QUAD | 3 |
| EASING_EASE_IN_CUBIC | 4 |
| EASING_EASE_OUT_CUBIC | 5 |
| EASING_EASE_IN_OUT_CUBIC | 6 |
| EASING_EASE_IN_QUART | 7 |
| EASING_EASE_OUT_QUART | 8 |
| EASING_EASE_IN_OUT_QUART | 9 |
| EASING_EASE_IN_SINE | 10 |
| EASING_EASE_OUT_SINE | 11 |
| EASING_EASE_IN_OUT_SINE | 12 |
| EASING_EASE_IN_EXPO | 13 |
| EASING_EASE_OUT_EXPO | 14 |
| EASING_EASE_IN_OUT_EXPO | 15 |
| EASING_EASE_IN_CIRC | 16 |
| EASING_EASE_OUT_CIRC | 17 |
| EASING_EASE_IN_OUT_CIRC | 18 |
| EASING_EASE_IN_ELASTIC | 19 |
| EASING_EASE_OUT_ELASTIC | 20 |
| EASING_EASE_IN_OUT_ELASTIC | 21 |
| EASING_EASE_IN_BACK | 22 |
| EASING_EASE_OUT_BACK | 23 |
| EASING_EASE_IN_OUT_BACK | 24 |
| EASING_EASE_IN_BOUNCE | 25 |
| EASING_EASE_OUT_BOUNCE | 26 |
| EASING_EASE_IN_OUT_BOUNCE | 27 |

### Gestures
| Constant | Value |
|---|---:|
| GESTURE_NONE | 0 |
| GESTURE_DRAG | 1 |
| GESTURE_X_ZOOM | 2 |
| GESTURE_Y_ZOOM | 3 |
| GESTURE_PINCH_ZOOM | 4 |
| GESTURE_ROTATE | 5 |
| GESTURE_SINGLE_TAP | 6 |
| GESTURE_DOUBLE_TAP | 7 |
| GESTURE_LONG_PRESS | 8 |
| GESTURE_FLING | 9 |

## Events

Declare optional handlers as `Sub Chart_<EventName>` in the Activity. The handbook lists these signatures.

| Event | Parameters |
|---|---|
| ValueSelected | SeriesIndex As Int, EntryIndex As Int, Value As Float |
| ValueSelectedEx | SeriesIndex As Int, EntryIndex As Int, Value As Float, StackIndex As Int, Axis As Int |
| NothingSelected | none |
| ChartClicked | X As Float, Y As Float |
| ChartLongClicked | X As Float, Y As Float |
| ChartDoubleTapped | X As Float, Y As Float |
| ChartScaled | ScaleX As Float, ScaleY As Float |
| ChartTranslated | Dx As Float, Dy As Float |
| ChartFlung | VelocityX As Float, VelocityY As Float |
| GestureStart | Gesture As Int |
| GestureEnd | Gesture As Int |

## Version gates listed in Appendix A

| Feature | Available from | Earlier-version alternative |
|---|---|---|
| CHART_RADIAL, CHART_POLAR_AREA | v10.0 | Not available |
| CHART_COMBO | v10.2 | Draw separate charts |
| SetViewPortOffsets | v10.10 | Use ExtraTopOffset |
| AnimateDataChange | v10.10 | Repopulate with `ClearValues` + `AddValues` (no eased data-change animation) |
| VisibleYRangeMin / VisibleYRangeMax | v10.12 | SetVisibleYRange per render |
| RingEndLabels, RingCenterImage | v10.10 | CenterText only |
| PillShape, StackGap | v10.10 | BarCornerRadius with a large value |
| HighlightIndex (programmatic) | v10.12 | Touch only |
| LimitLinePosition, AddLimitLinePosition, RemoveLimitLine | v10.20 | Unlabeled `AddLimitLine` |
| VerticalHighlightSpan, HorizontalHighlightSpan, HighlightColor, HighlightLineWidth | v10.20 | Default highlight crosshair |
| FitBars, PinchZoom, DecimationEnabled, ClipDataToContent, AxisMinLabels, AxisMaxLabels, GridLineWidth, YLabelAngle, CircleHoleColor | v10.20 | Manual offsets / `GetNativeChart` |
| AutomaticallyDisableSliceSpacing, DrawCenterText, RoundedSlicesReversed, TransparentCircleClippedToSlices, CandleShadowColorSameAsCandle | v10.20 | Manual slice spacing / `GetNativeChart` |
| AnimateValue, CenterViewToY, MoveViewTo, SetVisibleXRangeMinimum/Maximum, UpdateEntry, AddMapEntries, SetDataSet* / GetDataSet* helpers, SaveToPath, ViewImage | v10.20 | `GetNativeChart` / manual rebuild |

## Important interpretation notes

- `LegendEnabled` is an integer mode, not Boolean: Auto, Show, Hide. Auto hides the legend for one series and for all radial charts.
- `AxisMinimum` and `AxisMaximum` default to broad sentinel values. Leave automatic scaling unless fixed bounds are analytically required.
- `SampleLabels` and `SampleValues` are Designer preview values; they do not populate runtime chart data.
- The handbook's chart type/property values are not permission to pass numeric magic values in code. Prefer named constants.
- The handbook notes `GetNativeChart` as an escape hatch for MPAndroidChart capabilities not wrapped by SithasoMPACharts. Prefer wrapper APIs for normal work; native escape-hatch code needs separate verification and maintenance consideration.
- Data is created and managed exclusively through the DataSet API: `AddDataSet`, `AddLabels`/`AddLabel`, `AddValues`, `AddDataSetStack`, `AddDataSetEntry`, `AddDataSetBubble`, `AddDataSetCandle`, the combo `Add*DataSet` variants and `AddRealtimeValue`. See `dataset-api-cookbook.md`.
