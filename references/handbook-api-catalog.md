# Handbook API catalog — v10.20

**Source:** *SithasoMPACharts: Native Android Charts for B4A Developers*, Appendix A, verified against `SithasoMPACharts.xml` (v10.20) and `SithasoMPACharts.java`. Target: B4A 12+, Android API 23+, MPAndroidChart 4.0.1.

This is a navigational catalog of the handbook's designer API, constants, events and application methods. It is not a substitute for the installed `SithasoMPACharts.xml`: that descriptor and the installed binary remain authoritative. The v10.20 designer dictionary contains **250** properties (**258** runtime `<property>` descriptors including 8 code-only properties), **131** constants, **684** XML `<method>` entries (**150** application methods), and **11** events. Property names below are grouped by Appendix A sections.

## Constants

Use named constants, never numeric enum values.

- Chart types: `CHART_LINE`, `CHART_COLUMN`, `CHART_BAR`, `CHART_PIE`, `CHART_SCATTER`, `CHART_BUBBLE`, `CHART_RADAR`, `CHART_COMBO`, `CHART_CANDLE`, `CHART_POLAR_AREA`, `CHART_RADIAL`.
- Series draw types: `SERIES_DEFAULT`, `SERIES_LINE`, `SERIES_BAR`, `SERIES_SCATTER`, `SERIES_BUBBLE`, `SERIES_CANDLE`.
- Themes: `THEME_DEFAULT`, `THEME_NIGHTFALL`, `THEME_NIGHTFALL_DARK`, `THEME_MATERIAL`, `THEME_PASTEL`, `THEME_CYBERPUNK`, `THEME_LIBERTY`.
- Nightfall palette constants: `NIGHTFALL_ACCENT`, `NIGHTFALL_CORAL`, `NIGHTFALL_AMBER`, `NIGHTFALL_VIOLET`, `NIGHTFALL_GREEN`, `NIGHTFALL_CARD`, `NIGHTFALL_TEXT`, `NIGHTFALL_MUTED`, `NIGHTFALL_GRID`, `NIGHTFALL_TRACK`.
- Line modes: `MODE_LINEAR`, `MODE_STEPPED`, `MODE_CUBIC_BEZIER`, `MODE_HORIZONTAL_BEZIER`.
- Scatter shapes: `SHAPE_SQUARE`, `SHAPE_CIRCLE`, `SHAPE_TRIANGLE`, `SHAPE_CROSS`, `SHAPE_X`, `SHAPE_CHEVRON_UP`, `SHAPE_CHEVRON_DOWN`.
- Axis side: `AXIS_LEFT`, `AXIS_RIGHT`.
- Legend: `LEGEND_AUTO`, `LEGEND_SHOW`, `LEGEND_HIDE`, `LEGEND_RIGHT`, `LEGEND_LEFT`, `LEGEND_BOTTOM`, `LEGEND_TOP`, `LEGEND_FORM_DEFAULT`, `LEGEND_FORM_SQUARE`, `LEGEND_FORM_CIRCLE`, `LEGEND_FORM_LINE`, `LEGEND_ORIENT_AUTO`, `LEGEND_ORIENT_HORIZONTAL`, `LEGEND_ORIENT_VERTICAL`, `LEGEND_DIR_AUTO`, `LEGEND_DIR_LEFT_TO_RIGHT`, `LEGEND_DIR_RIGHT_TO_LEFT`.
- Title alignment: `TITLE_ALIGN_LEFT`, `TITLE_ALIGN_CENTER`, `TITLE_ALIGN_RIGHT`.
- Y title: `YTITLE_TOP`, `YTITLE_LEFT`, `YTITLE_RIGHT`.
- X axis: `XAXIS_BOTTOM`, `XAXIS_TOP`, `XAXIS_BOTH_SIDED`, `XAXIS_TOP_INSIDE`, `XAXIS_BOTTOM_INSIDE`.
- Y label: `YLABEL_OUTSIDE`, `YLABEL_INSIDE`.
- Value position: `VALUE_POS_INSIDE`, `VALUE_POS_OUTSIDE`; value alignment: `VALUE_ALIGN_LEFT`, `VALUE_ALIGN_CENTER`, `VALUE_ALIGN_RIGHT`.
- Bar corners: `BAR_CORNER_ALL`, `BAR_CORNER_TIP`; radial cap: `RING_CAP_BUTT`, `RING_CAP_ROUND`.
- Limit line label position: `LIMIT_LINE_POS_LEFT_TOP`, `LIMIT_LINE_POS_LEFT_BOTTOM`, `LIMIT_LINE_POS_RIGHT_TOP`, `LIMIT_LINE_POS_RIGHT_BOTTOM`.
- Highlight indicator span: `HIGHLIGHT_SPAN_FULL`, `HIGHLIGHT_SPAN_TO_ENTRY`, `HIGHLIGHT_SPAN_FROM_ENTRY`.
- Animation easing: `EASING_LINEAR`, `EASING_EASE_IN_QUAD`, `EASING_EASE_OUT_QUAD`, `EASING_EASE_IN_OUT_QUAD`, `EASING_EASE_IN_CUBIC`, `EASING_EASE_OUT_CUBIC`, `EASING_EASE_IN_OUT_CUBIC`, `EASING_EASE_IN_QUART`, `EASING_EASE_OUT_QUART`, `EASING_EASE_IN_OUT_QUART`, `EASING_EASE_IN_SINE`, `EASING_EASE_OUT_SINE`, `EASING_EASE_IN_OUT_SINE`, `EASING_EASE_IN_EXPO`, `EASING_EASE_OUT_EXPO`, `EASING_EASE_IN_OUT_EXPO`, `EASING_EASE_IN_CIRC`, `EASING_EASE_OUT_CIRC`, `EASING_EASE_IN_OUT_CIRC`, `EASING_EASE_IN_ELASTIC`, `EASING_EASE_OUT_ELASTIC`, `EASING_EASE_IN_OUT_ELASTIC`, `EASING_EASE_IN_BACK`, `EASING_EASE_OUT_BACK`, `EASING_EASE_IN_OUT_BACK`, `EASING_EASE_IN_BOUNCE`, `EASING_EASE_OUT_BOUNCE`, `EASING_EASE_IN_OUT_BOUNCE`.
- Gestures: `GESTURE_NONE`, `GESTURE_DRAG`, `GESTURE_X_ZOOM`, `GESTURE_Y_ZOOM`, `GESTURE_PINCH_ZOOM`, `GESTURE_ROTATE`, `GESTURE_SINGLE_TAP`, `GESTURE_DOUBLE_TAP`, `GESTURE_LONG_PRESS`, `GESTURE_FLING`.

## Events

Declare optional event subs as `Sub Chart_<EventName>` in the Activity. The handbook lists:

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

## Designer properties by functional group

The following is the handbook's property-name inventory, grouped by its Appendix A sections. For type, default, enum range, and detailed semantics, consult the corresponding table in Appendix A and verify the installed XML.

### Identity, title and badge
`BackgroundColor`, `ChartType`, `CornerRadius`, `Elevation`, `HeaderPaddingBottom`, `HeaderPaddingHorizontal`, `HeaderPaddingTop`, `NoDataText`, `Palette`, `ShowSubtitle`, `ShowTitle`, `Subtitle`, `SubtitleBold`, `SubtitleColor`, `SubtitleGravity`, `SubtitleSize`, `Theme`, `Title`, `TitleBold`, `TitleColor`, `TitleGravity`, `TitleSize`, `BadgeBackgroundColor`, `BadgeText`, `BadgeTextColor`.

### Legend
`LegendDirection`, `LegendDrawInside`, `LegendEnabled`, `LegendFontSize`, `LegendForm`, `LegendFormSize`, `LegendFormToTextSpace`, `LegendOrientation`, `LegendPosition`, `LegendStackSpace`, `LegendTextColor`, `LegendXEntrySpace`, `LegendYEntrySpace`.

### Axes, labels and grid
`AvoidFirstLastClipping`, `AxisGranularity`, `AxisLineColor`, `AxisLineWidth`, `AxisMaxLabels`, `AxisMaximum`, `AxisMinLabels`, `AxisMinimum`, `AxisPrefix`, `AxisSuffix`, `BorderColor`, `BorderWidth`, `ClipDataToContent`, `ClipValuesToContent`, `Decimals`, `DrawAxisLine`, `DrawAxisValues`, `DrawBorders`, `DrawDashedGrid`, `DrawGrid`, `DrawGridBackground`, `DrawXGrid`, `DrawYGrid`, `DrawZeroLine`, `ExtraBottomOffset`, `ExtraLeftOffset`, `ExtraRightOffset`, `ExtraTopOffset`, `ForceLabels`, `GranularityEnabled`, `GridBackgroundColor`, `GridColor`, `GridDashLength`, `GridDashSpace`, `GridLineWidth`, `InvertedY`, `KeepPositionOnRotation`, `LabelCount`, `ShowRightAxis`, `SpaceBottom`, `SpaceMax`, `SpaceMin`, `SpaceTop`, `ThousandSeparator`, `XAxisPosition`, `XLabelAngle`, `XTitle`, `XTitleColor`, `XTitleSize`, `YLabelAngle`, `YLabelPosition`, `YTitle`, `YTitleColor`, `YTitlePosition`, `YTitleSize`, `ZeroLineColor`, `ZeroLineWidth`.

### Value labels
`DrawValues`, `ValueAlign`, `ValueAngle`, `ValueFontSize`, `ValueTextColor`.

### Line, fill and markers
`CircleHoleColor`, `CircleHoleRadius`, `CircleRadius`, `CubicIntensity`, `DrawCirclesEnabled`, `DrawFilledEnabled`, `DrawHighlightCircle`, `DrawHorizontalHighlightIndicator`, `DrawVerticalHighlightIndicator`, `FillAlpha`, `FillBaseline`, `FillBaselineEnabled`, `FillColor`, `FillGradient`, `HighlightCircleRadius`, `HighlightColor`, `HighlightLineWidth`, `LineMode`, `LineWidth`.

### Bars and stacks
`BarBorderColor`, `BarBorderWidth`, `BarCornerRadius`, `BarCornerStyle`, `BarGradient`, `BarShadowColor`, `BarSpace`, `BarWidth`, `DrawBarShadow`, `DrawValueAboveBar`, `DrawWholeStack`, `FitBars`, `GroupSpace`, `HighlightAlpha`, `HighlightFullBar`, `PillShape`, `Stacked`, `StackGap`, `StackLabels`, `StackSectionsRounded`.

### Pie, donut and polar
`AutomaticallyDisableSliceSpacing`, `BorderRadius`, `CenterOffsetY`, `CenterSubtext`, `CenterText`, `DrawCenterText`, `DrawEntryLabels`, `DrawRoundedSlices`, `DrawSlicesUnderHole`, `EntryLabelColor`, `HoleColor`, `HoleRadius`, `IsDonut`, `MaxAngle`, `MinAngleForSlices`, `PadAngle`, `PieHighlightColor`, `PieMaxVisibleCount`, `RotationAngle`, `RotationEnabled`, `RoundedSlicesReversed`, `SelectionShift`, `SliceCornerRadius`, `SliceGradient`, `SliceSpace`, `TransparentCircleAlpha`, `TransparentCircleClippedToSlices`, `TransparentCircleColor`, `TransparentCircleRadius`, `UsePercentValues`, `UseValueColorForLine`, `ValueLineColor`, `ValueLinePart1Length`, `ValueLinePart1OffsetPercentage`, `ValueLinePart2Length`, `ValueLineVariableLength`, `ValueLineWidth`, `XValuePosition`, `YValuePosition`.

### Scatter and bubble
`NormalizeBubbleSize`, `ScatterHoleColor`, `ScatterHoleRadius`, `ScatterShape`, `ScatterShapeSize`.

### Radar and web
`DrawWebEnabled`, `RadarCornerRadius`, `RadarHaloAlpha`, `RadarHaloFillColor`, `RadarHaloInnerRadius`, `RadarHaloOuterRadius`, `RadarHaloStrokeColor`, `RadarHaloStrokeWidth`, `SkipWebLineCount`, `WebAlpha`, `WebColor`, `WebColorInner`, `WebLineWidth`, `WebLineWidthInner`.

### Radial and rings
`RadialDashed`, `RingCenterImageSize`, `RingDashLength`, `RingDashSpace`, `RingEndLabels`, `RingGap`, `RingGradient`, `RingLineCap`, `RingWidth`.

### Candlestick
`CandleBarSpace`, `CandleDecreasingColor`, `CandleIncreasingColor`, `CandleIncreasingFill`, `CandleNeutralColor`, `CandleShadowColor`, `CandleShadowColorSameAsCandle`, `CandleShadowWidth`, `ShowCandleBar`.

### Touch, zoom, animation and loading
`AllowZoom`, `Animate`, `AnimateXYEnabled`, `AnimationDuration`, `AnimationEasing`, `AutoScaleMinMax`, `DecimationEnabled`, `DoubleTapZoom`, `DragDecelerationEnabled`, `DragDecelerationFriction`, `DragEnabled`, `DragXEnabled`, `DragYEnabled`, `DrawMarkers`, `HardwareAcceleration`, `HighlightPerDrag`, `Loading`, `LoadingText`, `MaxHighlightDistance`, `MinOffset`, `PillMarkerEnabled`, `PinchZoom`, `ScaleXEnabled`, `ScaleYEnabled`.

### Highlight and selection
`DashedHighlightLine`, `HighlightDataSetIndex`, `HighlightIndex`, `HorizontalHighlightSpan`, `IgnoreZero`, `VerticalHighlightSpan`.

### Layering and preview
`DrawGridLinesBehindData`, `DrawLimitLinesBehindData`, `LimitLinePosition`, `SampleLabels`, `SampleValues`.

## Version gates listed in Appendix A

| Feature | Available from |
|---|---|
| `CHART_RADIAL`, `CHART_POLAR_AREA` | v10.0 |
| `CHART_COMBO` | v10.2 |
| `SetViewPortOffsets` | v10.10 |
| `AnimateDataChange` | v10.10 |
| `VisibleYRangeMin` / `VisibleYRangeMax` | v10.12 |
| `RingEndLabels`, `RingCenterImage` | v10.10 |
| `PillShape`, `StackGap` | v10.10 |
| Programmatic `HighlightIndex` | v10.12 |
| `LimitLinePosition`, `AddLimitLinePosition`, `RemoveLimitLine` | v10.20 |
| `VerticalHighlightSpan`, `HorizontalHighlightSpan`, `HighlightColor`, `HighlightLineWidth`, `DrawHorizontalHighlightIndicator`, `DrawVerticalHighlightIndicator` | v10.20 |
| `FitBars`, `PinchZoom`, `DecimationEnabled`, `ClipDataToContent`, `AxisMinLabels`, `AxisMaxLabels`, `GridLineWidth`, `YLabelAngle`, `CircleHoleColor` | v10.20 |
| `AutomaticallyDisableSliceSpacing`, `DrawCenterText`, `RoundedSlicesReversed`, `TransparentCircleClippedToSlices`, `CandleShadowColorSameAsCandle` | v10.20 |
| `AnimateValue`, `CenterViewToY`, `MoveViewTo`, `SetVisibleXRangeMinimum/Maximum`, `UpdateEntry`, `AddMapEntries`, `SetDataSet*` / `GetDataSet*`, `SaveToPath`, `ViewImage` | v10.20 |

## Designer properties versus code-only runtime properties

The handbook's Appendix A property dictionary is the **250-property Visual Designer inventory**. The v10.20 XML has **258** B4A `<property>` descriptors because it also exposes eight code-only runtime properties through Java getter/setter pairs. These eight are not missing Designer entries; they have no `@DesignerProperties` metadata and do not appear as editable Visual Designer fields.

| Code-only runtime property | XML type | Java wrapper contract |
|---|---|---|
| `DragOffsetX` | Float | `getDragOffsetX()` / `setDragOffsetX(float)` |
| `DragOffsetY` | Float | `getDragOffsetY()` / `setDragOffsetY(float)` |
| `DrawHoleEnabled` | Boolean | `getDrawHoleEnabled()` / `setDrawHoleEnabled(boolean)` |
| `DrawOrder` | String | `getDrawOrder()` / `setDrawOrder(String)` |
| `RingCenterImage` | Object | Setter accepts B4A Bitmap or Null; getter returns Bitmap |
| `TouchEnabled` | Boolean | `getTouchEnabled()` / `setTouchEnabled(boolean)` |
| `VisibleYRangeMin` | Float | `getVisibleYRangeMin()` / `setVisibleYRangeMin(float)` |
| `VisibleYRangeMax` | Float | `getVisibleYRangeMax()` / `setVisibleYRangeMax(float)` |

Two type details matter when translating the Designer table into Basic code:

- `StackLabels` is `String` in Designer metadata, but the runtime Java setter accepts `Object` (B4A List, String array or comma-separated String) and the getter returns a B4A List. The XML runtime property type is `Object`.
- `RingCenterImage` is code-only. Its setter accepts `Object` (B4A Bitmap or Null) while its getter returns Bitmap; the XML property type is `Object`.

Do not conflate the XML `<designerProperty>` metadata node with the XML `<property>` node generated from Java getters/setters.

## Interpretation cautions from the handbook

- `LegendEnabled` is a mode, not a Boolean: Auto, Show, Hide. Auto hides the legend for a single series and for radial charts.
- `AxisMinimum` and `AxisMaximum` use broad sentinel defaults; retain automatic scaling unless a fixed range is analytically required.
- `SampleLabels` and `SampleValues` are Designer preview data; they do not populate runtime chart data.
- Feature availability is version-sensitive. Compare the installed library's version and XML descriptor before using any version-gated member.
