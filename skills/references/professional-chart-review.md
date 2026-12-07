# Professional chart review

Use this reference when a chart must look ready for a real app, report or customer-facing demo. A chart can be API-correct and still feel unfinished. Review the whole screen and the analytical message, not only whether the plot drew. Pair this with [Chart craft, B4XDaisyUIKit embedding & anti-slop review](chart-craft-and-anti-slop.md) for the 3-route Creative Brief, bounded `audit`/`polish`/`review`/`distill` triage, and 0–4 Visual Quality Gate.

## Start with a chart brief

Before styling, record:

- the one question the viewer should answer;
- the primary takeaway, if the data supports one;
- the intended audience and phone orientation/size;
- whether data is real, illustrative, sampled, estimated or transformed;
- the required chart family, measures, units, scale/domain, important comparisons and annotations.

Do not invent a takeaway or imply that synthetic measures are related. If sample data is necessary, mark it as illustrative in visible copy and avoid patterns that suggest unsupported causality or correlation.

## Build a visual hierarchy

Design the screen in this order:

1. **Context:** a concise title that says what is measured and over what period or population.
2. **Interpretation:** a short subtitle or summary only when it adds a useful unit, comparison, filter or supported finding.
3. **Evidence:** a plot large enough to read, with a clearly labeled measure, sensible baseline/domain and a restrained grid.
4. **Decoding:** a compact legend or direct labels when series cannot be identified from position alone.
5. **Qualification:** data source, illustrative-data note, target or caveat where it changes interpretation.

Use B4A host labels for title/subtitle when the wrapper's title rendering is missing or clips. Reserve their measured height in the chart bounds. Preserve status/navigation insets and Activity title/action bar space; avoid placing key context inside a plot region that can clip or collide with axes.

## Apply a deliberate visual system

- Match the host app's existing typography, surfaces and spacing when known. For a standalone example, establish a simple consistent system rather than styling each chart element independently.
- Use a small palette with clear roles: neutral context/grid, primary series, comparison series, and alert/target only when needed. Keep the same series color meaning across related charts.
- Make text, axes and marks legible at the target phone size and maintain adequate contrast. Color should not be the only way to distinguish important series or states.
- Remove chart chrome that does not help reading: heavy borders, dense grid lines, unnecessary gradients, shadows, decorative icons and redundant labels.
- Protect plot area. A screen can have a polished header and still fail if the data region becomes too short, labels become tiny, or the legend dominates it.
- Prefer clear spacing and alignment over extra decoration. Avoid placing navigation controls, explanatory copy and the legend in one crowded strip.
- On multi-chart screens, enforce a clear visual hierarchy (headline KPIs -> primary trend -> breakdown/detail) and limit top-level KPI cards to 3–5 per viewport so charts retain readable height.

Use only visual properties supported by the installed wrapper. If a theme is applied, apply it before explicit overrides and verify its behavior for the chosen chart family. Do not assume a theme gallery demonstrates every combination.

## Verify the analytical reading

- Titles and axis captions state the measure, unit and time/category scope as needed.
- Comparable charts measuring the same quantity across segments or panels share explicit `AxisMinimum`/`AxisMaximum`, `Decimals`, `AxisPrefix`/`AxisSuffix` and series color roles rather than relying on per-chart auto-scaling.
- Avoid redundant axis captions when tick labels and nearby context already identify the dimension. In SithasoMPACharts v10.20, the separate XTitle host label is placed after the chart view; with a bottom legend, this puts the X title below that legend. Omit a redundant XTitle on a phone chart, or choose a verified legend placement that gives an essential X title a clear relationship to its tick labels. Keep the Y title beside the appropriate axis and inspect the final order in the screenshot.
- Bar/column comparisons use an honest baseline; bounded measures use a domain matching their semantics (for example, a score defined from 0 to 100 should not silently extend to 150).
- Labels and ticks are sparse enough to read without hiding important categories. Use a horizontal bar chart for long ranked labels when appropriate; do not solve crowding only by shrinking text.
- Legends identify series clearly, do not duplicate direct labels, and remain inside the usable content bounds.
- Dual axes have visibly clear units and a substantive reason to share one plot. If the wrapper cannot label or scale both axes independently, choose aligned separate charts or another representation.
- Data transformations, aggregation, normalization and bubble-size mappings preserve meaning and are explained when they affect reading.
- Sample data is plausible for demonstrating layout but should not make unsupported business claims. Distinguish “example data” from actual results.

## Screenshot acceptance pass

Inspect a real device/emulator render at the target phone viewport. Scroll the full screen if the chart is in a dashboard. Check all of the following:

- title, subtitle and primary takeaway are visible, uncropped and not hidden by system/activity bars;
- plot is large enough to read and its important marks are not clipped at the edges;
- axis titles, tick labels, units and category labels are legible and do not collide;
- legend, notes and data-source/illustrative labels fit without covering the plot; for circular/radial/pie charts with `LEGEND_BOTTOM`, check that the distance between the outer ring/arc and the legend is just big enough (~8-16dip visual gap, balanced with top subtitle-to-arc spacing) and never leaves a large (>= 24dip) floating gap caused by `SelectionShift` (default 9dip), `getRequiredLegendOffset()`, or `+12dip` added to `ExtraBottomOffset` (which `PieRadarChartBase.getDiameter` subtracts twice);
- colors have adequate contrast and series remain distinguishable without relying on hue alone;
- the visual hierarchy directs attention to the intended comparison without misleading emphasis;
- scrolling, touch gestures and system navigation remain usable;
- the full page looks composed, with consistent spacing and no accidental overlaps or large unexplained gaps.

If any check fails, fix the layout or encoding and capture a new screenshot. Keep analytical correctness, visual finish, compilation and runtime behavior as separate evaluation dimensions.
