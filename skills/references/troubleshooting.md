# Troubleshooting checklist

1. Log `Chart.GetVersion` and confirm it matches the version targeted by the code/handbook.
2. Recheck the current repository README for the correct JAR/XML files and `#AdditionalJar` declarations.
3. Confirm the view is initialized and added to the parent exactly once (unless intentionally using multiple chart views).
4. Confirm configuration/data calls are bracketed by `BeginUpdate` and `EndUpdate`.
5. Validate labels and values: same category cardinality, correct ordering, numeric types and missing-value policy.
6. Check whether the chart expects category-indexed values or explicit numeric coordinates.
7. For stacked/combo/dual-axis charts, compare dataset registration order, stack order, draw order and axis assignment against the closest module.
8. For a blank chart, inspect the no-data behavior in example 051 and compare whether the dataset was actually populated.
9. For radial charts, verify the chosen chart type and ring/range/angle configuration against examples 109–119.
10. For release-only failures, apply the supplied ProGuard/R8 rules and test a minified build.
11. When a reused chart keeps settings from the previous chart, call `Chart.ResetProperties` before reconfiguring; `ClearValues` only clears values and `ClearData` only removes labels/series.
12. Do not call an unavailable property a library defect until checking the installed XML/API descriptor and version gates.
13. If data labels overlap, set `Chart.ValueAngle` (for example `-45`), reduce `ValueFontSize`, and add right/bottom offsets. `XLabelAngle` rotates axis labels, not the labels attached to data points.
14. If the last data label sits on limit-line text, set `Chart.LimitLinePosition = Chart.LIMIT_LINE_POS_LEFT_TOP` (or call `Chart.AddLimitLinePosition` with a `LIMIT_LINE_POS_LEFT_*` constant), or pass an empty label and put the threshold in the subtitle.
15. For a dual-axis chart in v10.20, check the wrapper limitation: one `YTitle`, one shared `AxisPrefix`/`AxisSuffix` formatter, and the same `AxisMinimum`/`AxisMaximum` values on both Y axes. If both units must be labeled independently, use two aligned single-scale charts or state the limitation.
16. Do not use B4A reserved words as variable names. `Dim Step As Int` fails with “Missing parameter”; use `StepVal` or `Delta`.
17. If a chart title/subtitle is clipped at the top under the ActionBar, add a top offset or use `#IncludeTitle: False` with a custom header. Keep the x-axis title and labels above the navigation/gesture area; verify on a device, not only in the Designer.
18. For a pie/donut center total, keep the string short and space-free. Setting `CenterSubtext` applies a `2.0x` span on the main line; without `CenterSubtext`, `ValueFontSize` controls `CenterText` size. Toggle visibility with `DrawCenterText` (v10.20+) and enlarge `HoleRadius` if needed.
19. `SetCustomLegend` calls `legend.setExtra(...)`, which **adds** entries to the default dataset legend rather than replacing it. Hide the chart legend and use a colour-keyed category list, or account for the extra group entry.
20. A custom header at 12 dip may still overlap the status bar. Use a larger top inset (for example 32 dip) or measure the status-bar height; verify the header and chart title on a device.
21. A B4A Activity module needs both `Sub Process_Globals` and `Sub Globals`. A missing block produces “Sub globals is missing” or “Sub process_globals is missing”.
22. Activity views/controls belong in `Sub Globals`. Declaring `SithasoMPACharts`, `Panel`, `ScrollView` or `Timer` in `Process_Globals` produces “Cannot access activity object from sub Process_Globals”.
23. Declare a custom `Type` inside a globals block. A module-level `Type` produces “Unknown type”.
24. `ScrollView.Initialize` takes the virtual height, not an event name. Passing a String causes a runtime `NumberFormatException`.
25. Initialize a `List` and use `.Add`; do not assign an `Array(...)` literal to a `List`. For scatter/bubble, add entries in ascending X order; unsorted X can render only one point.
26. If a scatter or bubble chart shows one point, log the collection size and sort X before blaming the wrapper; `AddDataSetEntry`/`AddDataSetBubble` append correctly.
27. `#TargetSdkVersion`/`#MinSdkVersion` are not B4A project attributes; put them in the Manifest Editor. The compiler says “Attribute not supported”.
28. `SubString` takes one start index. Use `SubString2(start, end)` for a range; `SubString(5, 7)` is a compile error.
29. A radar request for `AxisMaximum = 100` may still render a larger auto range (0–150 was observed); verify the axis labels at runtime and do not claim 0–100 without seeing them.
30. A pie/donut default legend includes the dataset name; custom category entries are additional. Hide the chart legend or label the group entry so the series name does not look like a sixth category.

## Analytical and dashboard troubleshooting

- **KPI card disagrees with chart total:** align period boundaries, filter predicates and normalization (for example, monthly vs daily proration) in one data-mapping routine, and display the formula or period scope in the subtitle rather than rounding values with `CInt`.
- **Directional color inversion ("down is good"):** for metrics where lower values mean improvement (error rate, churn, latency, response time), do not color downward deltas red. Pair color with explicit arrows (`▼`/`▲`) or text status so state never relies on red/green hue alone.
- **Dashboard is green while users experience issues:** technical availability metrics (uptime, CPU) can stay green while user-facing quality degrades. Pair resource metrics with user-perceived indicators (latency percentiles, task failures, queue wait) on operational screens.
- **Threshold and alert fatigue on gauges/live charts:** static arbitrary limits cause constant visual alarms. Calibrate `AddLimitLinePosition` / gauge zones to a documented baseline or target, and place labels on the non-colliding corner.
- **Dual-axis visual correlation trap:** overlapping two unrelated scales creates false correlation. Verify both units are justified, remember v10.20 shares one `YTitle`/`AxisMinimum`/`AxisMaximum`, and split into two aligned single-scale charts when scales differ materially.

## Evidence boundaries

The handbook targets v10.20 / B4A 12+ / MPAndroidChart 4.0.1. The demo registration order maps the 133 pack modules (127 chart examples + 6 challenges) to their source files. The source audit inspected examples 001–054, specialized examples 109–127, challenges 01–06, and representative theme modules; not every theme module was individually audited. No compilation/runtime validation is implied by this skill.