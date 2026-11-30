# Interactions, gestures and animation

Scope: SithasoMPACharts v10.20. This reference covers selection, touch, zoom/pan, hit testing, animation and realtime lifecycle. All data uses the DataSet API.

## Event signatures

Declare handlers as `Sub Chart_<EventName>`:

| Event | Exact parameters |
|---|---|
| `ValueSelected` | `SeriesIndex As Int, EntryIndex As Int, Value As Float` |
| `ValueSelectedEx` | `SeriesIndex As Int, EntryIndex As Int, Value As Float, StackIndex As Int, Axis As Int` |
| `NothingSelected` | none |
| `ChartClicked` | `X As Float, Y As Float` |
| `ChartLongClicked` | `X As Float, Y As Float` |
| `ChartDoubleTapped` | `X As Float, Y As Float` |
| `ChartScaled` | `ScaleX As Float, ScaleY As Float` |
| `ChartTranslated` | `Dx As Float, Dy As Float` |
| `ChartFlung` | `VelocityX As Float, VelocityY As Float` |
| `GestureStart` | `Gesture As Int` |
| `GestureEnd` | `Gesture As Int` |

`ValueSelected` stays 3 parameters for compatibility. `ValueSelectedEx` adds the stack index (`-1` when not stacked) and the axis side (`AXIS_LEFT` / `AXIS_RIGHT`).

## Selection and highlight

```basic
Sub Chart_ValueSelected (SeriesIndex As Int, EntryIndex As Int, Value As Float)
    Dim Name As String = Chart.GetSeriesName(SeriesIndex)
    Dim Labels As List = Chart.GetLabels
    Dim Label As String = ""
    If EntryIndex < Labels.Size Then Label = Labels.Get(EntryIndex)
    ToastMessageShow(Name & ": " & Label & " = " & Value, False)
End Sub

Sub Chart_ValueSelectedEx (SeriesIndex As Int, EntryIndex As Int, Value As Float, StackIndex As Int, Axis As Int)
    If StackIndex >= 0 Then Log("Stack " & StackIndex & " on axis " & Axis)
End Sub

Sub Chart_NothingSelected
    Log("Selection cleared")
End Sub
```

- `ClearHighlight` clears a highlight.
- `IsHighlightActive` reports whether one exists.
- `GetSelectedStackIndex` and `GetSelectedAxis` read the last selection.

Programmatic highlight:

```basic
Chart.BeginUpdate
Chart.PillMarkerEnabled = True
Chart.HighlightIndex = 3
Chart.DashedHighlightLine = True
Chart.EndUpdate
```

Programmatic highlight draws the marker but **does not raise `ValueSelected`**. If an external panel depends on selection, update it directly.

Related properties: `HighlightFullBar`, `HighlightAlpha`, `HighlightColor`, `HighlightLineWidth`, `DrawHorizontalHighlightIndicator`, `DrawVerticalHighlightIndicator`, `VerticalHighlightSpan`, `HorizontalHighlightSpan` (`HIGHLIGHT_SPAN_FULL`, `HIGHLIGHT_SPAN_TO_ENTRY`, `HIGHLIGHT_SPAN_FROM_ENTRY`), `MaxHighlightDistance`, `HighlightPerDrag`.

Note: setting `DashedHighlightLine = True` enables a dashed vertical highlight line and highlight circle, overriding `HighlightColor`, `HighlightLineWidth`, `DrawHorizontalHighlightIndicator`, and `CircleHoleColor` on line datasets.

## Touch and gesture configuration

| Property | Meaning |
|---|---|
| `AllowZoom` | Enable zoom (Boolean property) |
| `PinchZoom` | Two-finger simultaneous X/Y pinch zoom on cartesian charts (v10.20+) |
| `DragEnabled` | Enable panning |
| `DragXEnabled`, `DragYEnabled` | Axis-specific panning |
| `ScaleXEnabled`, `ScaleYEnabled` | Axis-specific zoom |
| `DoubleTapZoom` | Double-tap zoom |
| `HighlightPerDrag` | Highlight while dragging |
| `TouchEnabled` | Master touch switch (code-only runtime property) |
| `DragDecelerationEnabled`, `DragDecelerationFriction` | Fling momentum |
| `MaxHighlightDistance` | Tap tolerance in dips |
| `DecimationEnabled` | Decimate points sharing a pixel column on dense datasets (v10.20+) |

`DisableScroll` and `EnableScroll` are **parameterless methods**, not Boolean properties:

```basic
Chart.DisableScroll
Chart.EnableScroll
Chart.AllowZoom = False
```

Touch matrix for common dashboard layouts:

| Use case | AllowZoom | DragEnabled | DragX | DragY | ScaleX | ScaleY | HighlightPerDrag |
|---|---|---|---|---|---|---|---|
| Read-only dashboard | False | False | False | False | False | False | False |
| Explore static data | True | True | True | True | True | True | True |
| Horizontal pan only | True | True | True | False | True | False | True |
| Realtime streaming | False | True | True | False | False | False | True |

### Point-count readability and performance cutoffs

| Visible points | Values & markers | Zoom/pan & decimation |
|---|---|---|
| ≤ 12 | `DrawValues = True` if uncrowded; `AllowZoom = False` | Keep static inside a `ScrollView` (`Chart.DisableScroll`) |
| 13–60 | `DrawValues = False`; use `PillMarkerEnabled = True` + `ValueSelected` on tap | `SetVisibleXRangeMaximum` + horizontal pan when dense |
| > 60 (or dense telemetry) | `DrawValues = False`; `SetDataSetShowPoints(DS, False)` | Enable `DecimationEnabled = True` and/or cap `MaxVisiblePoints` |

A chart inside a parent `ScrollView` should usually set `Chart.DisableScroll` (or `AllowZoom = False` and `DragEnabled = False`) so vertical drags reach the parent. If the chart is purely decorative, `TouchEnabled = False` is the strongest option.

## Zoom, pan and viewport

```basic
Chart.FitScreen
Chart.ZoomIn
Chart.ZoomOut
Chart.ResetZoom
Chart.ZoomToCenter(1.5, 1.0)
Chart.ZoomAnimated(1.5, 1.0, 180dip, 150dip, 300)    ' Pass explicit center X/Y coordinates (Chart.Width/Height are not in XML)

Chart.MoveViewTo(6, 50)
Chart.MoveViewToX(6)
Chart.MoveViewToAnimated(6, 0, 0, 300)          ' Axis 0 = left, 1 = right
Chart.CenterViewTo(6, 50, 0)
Chart.CenterViewToY(50, Chart.AXIS_LEFT)
Chart.SetVisibleXRange(4, 10)
Chart.SetVisibleXRangeMinimum(2)
Chart.SetVisibleXRangeMaximum(12)
Chart.SetVisibleYRange(0, 100, 0)
Chart.SetScaleMinima(1.0, 1.0)
```

Read back the viewport with `GetLowestVisibleX`, `GetHighestVisibleX`, `GetVisibleXRange`, `GetZoomX`, `GetZoomY` and `IsFullyZoomedOut`. `SetViewPortOffsets(Left, Top, Right, Bottom)` / `ResetViewPortOffsets()` control plot chrome.

## Hit testing

| Method | Returns |
|---|---|
| `GetEntryByTouchPoint(X, Y)` | Map with `seriesindex`, `entryindex`, `value` |
| `GetDataSetByTouchPoint(X, Y)` | dataset index, `-1` on miss |
| `GetValuesByTouchPoint(X, Y, Axis)` | Map with `x`, `y` data coordinates |
| `GetPixelForValues(X, Y, Axis)` | Map with `x`, `y` pixels |
| `GetEntryPosition(Series, Entry, Axis)` | Map with screen `x`, `y` |
| `GetBarBounds(Series, Entry)` | on-screen bar rectangle Map |

Pie/radial/radar geometry: `GetIndexForAngle(Angle)`, `GetAngleForPoint(X, Y)`, `DistanceToCenter(X, Y)`, `GetSliceAngle`, `GetRadarFactor`, `GetRadarYRange`. `Spin(DurationMs, FromAngle, ToAngle, Easing)` and `SpinDefault(DurationMs, FromAngle, ToAngle)` animate pie/radial rotation.

## Animation

Entrance animation:

```basic
Chart.Animate = True
```

- `AnimateXYEnabled` animates X and Y together.
- `AnimateXWithEasing(DurationMs, Easing)`, `AnimateYWithEasing`, `AnimateXYWithEasing`, `AnimateXYWithEasings` provide per-axis eased animation.
- The `EASING_*` constants cover 28 easings.
- `AnimateDataChange(DurationMs)` re-animates from the previous to the current data.
- `AnimateValue(DataSetIndex, EntryIndex, ToY, DurationMillis)` animates a single entry's Y value to `ToY` (v10.20+).
- `StopAnimations` / `IsAnimating` control and inspect state.

For streaming, set `Animate = False`; a per-sample entrance animation competes with touch and wastes frames.

## Realtime lifecycle

```basic
Dim DS As Int = Chart.AddDataSet("Live sensor", 0)

' Timer tick:
Chart.AddRealtimeValue(NewValue, 0, 60)
' Or with explicit X coordinate:
' Chart.AddRealtimeEntry(X, Y, 0, 60)
' Or append without scrolling:
' Chart.AddEntry(X, Y, 0)
```

- `AddRealtimeValue(Value, SeriesIndex, MaxVisiblePoints)` and `AddRealtimeEntry(X, Y, SeriesIndex, MaxVisiblePoints)` use a **series index**, not a dataset index. `UpdateEntry(DataSetIndex, EntryIndex, XValue, YValue)` updates an existing entry in place.
- Bound `MaxVisiblePoints` and the retained history.
- Stop the timer in `Activity_Pause`; do not leave it running in the background.
- `ClearValues` clears values in place and keeps the configuration.
- `ClearData` removes labels/series.
- `ResetProperties` resets the whole configuration before reuse.

## Pitfalls

- **`Chart.DisableScroll = True` is invalid.** `DisableScroll` is a method; use `Chart.DisableScroll`.
- **Programmatic highlight is silent.** Setting `HighlightIndex` does not raise `ValueSelected`.
- **Parent scroll conflicts.** Disable chart scroll/zoom inside a vertical `ScrollView`.
- **Pie/radial hit testing.** Use angle/slice geometry, not bar bounds.
- **Unbounded realtime.** Always cap retained points and stop the timer on pause.
- **Animation during streaming.** Disable entrance animation.
- **Empty-area taps.** Handle `Chart_NothingSelected`; do not assume `ValueSelected` always fires.

## Demos

- `demo/B4A/frmExample052.bas` — animate X and Y
- `demo/B4A/frmExample053.bas` — animated XY columns
- `demo/B4A/frmExample054.bas` — realtime streaming and pause handling
- `demo/B4A/frmExample056.bas` — highlight and pill marker styling
- `demo/B4A/frmExample120.bas` — easing bounce
- `demo/B4A/frmExample109.bas`–`frmExample119.bas` — radial selection

## Evidence

- v10.20 XML event declarations and method signatures.
- Book Chapter 9 (selection, gestures, realtime) and Chapter 10 (offsets, performance).
- `references/complete-api-dictionary.md` for property types and defaults.
