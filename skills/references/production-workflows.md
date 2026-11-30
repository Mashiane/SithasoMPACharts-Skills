# Production workflow notes

This reference distills the v10.20 handbook's production and interaction guidance. Confirm exact API calls against the installed library XML and source examples.

## Dashboard composition

- Place multiple chart views in a scrollable dashboard or populate tabbed pages when visible.
- Keep data retrieval and mapping separate from chart rendering.
- Provide explicit loading, empty and error/retry states; do not present an empty chart as a successful zero-valued result.
- Build a reusable chart factory around the DataSet API, but keep chart-specific setup explicit where types differ.
- Use a configuration object/map to centralize title, chart type, labels, palette/theme and formatting when many charts share a design system.

## JSON payload to DataSet

Map the API response into a normalized internal representation before populating the chart:
- labels: ordered category/time labels (where applicable)
- series: stable series name, unit, axis assignment and numeric values
- specialized entries: explicit X/Y, bubble size or OHLC fields as required

Validate numeric conversion, null/missing values, cardinality and chronological ordering before calling the chart API. For decimal JSON values, use a conversion that preserves decimal precision (e.g. `CDbl` in B4A).

## Reusing and updating charts

One chart view can serve several chart types. When the type or configuration changes,
call `ResetProperties` before reconfiguring, then `BeginUpdate`, configure, add data and
`EndUpdate`. It resets all visual/behavioral defaults and clears data, labels, limit lines
and custom legend, while keeping the host view and event name. Do not reinitialize the
view or add a second chart.

For a data-only refresh of the same chart, use `ClearValues` then `AddValues` (Example
122 uses this for pie data). `ClearData` removes labels and series but keeps the visual
configuration. `ClearValues` and `ClearData` are not substitutes for `ResetProperties`
when the chart type or configuration changes.

For live dashboards, avoid unnecessarily rebuilding the whole view. Preserve zoom/viewport
state only when the same chart type and the target API support it; a full `ResetProperties`
intentionally clears that state.

## Phone layout and safe areas

- Do not place a chart's title/subtitle tight against the top of the content while the Activity title bar is enabled; the host title row can clip under the ActionBar. Add a top offset or use `#IncludeTitle: False` with a custom header.
- Keep the x-axis title and labels above the system navigation/gesture area; leave bottom padding or size the chart explicitly.
- Test on a narrow portrait emulator and a real device. A full-screen `100%y` chart can render correctly but still clip its title or axis caption.
- Do not use B4A reserved words as identifiers (`Step`, `Next`, `End` and similar). A candidate's `Dim Step As Int` fails to compile; `StepVal`/`Delta` is safe.

## Realtime lifecycle

Example 054 uses a B4A Timer with a 60 ms interval and `AddRealtimeValue(Wave, 0, 35)`. It toggles timer state on chart click and clears values on long-click.

Production adaptation requirements:
- replace the synthetic waveform with the actual data source;
- stop or disable the timer when the Activity is paused/closed;
- avoid overlapping timer callbacks or unbounded history;
- separate transport errors from chart rendering errors;
- do not assume a 60 ms interval is appropriate for every data source or device.

## Interaction and animation

- Examples 052–053 demonstrate `AnimateXYEnabled` and `AnimationDuration`.
- Example 120 demonstrates `AnimationEasing = EASING_EASE_OUT_BOUNCE`.
- Example 054 disables entrance animation for continuous streaming.
- Example 056 demonstrates highlighting and pill marker styling.
- Use only event signatures observed in the wrapper/module; don't infer raw engine callbacks.

## Export and release

The handbook includes bitmap/download export recipes (`GetBitmap`, `GetBitmapWH`, `SaveToGallery`, `SaveToGalleryEx`, `SaveToDownloads`, `SaveToPath`, `ViewImage`) and ProGuard/R8 release packaging. `GetBitmap` allocates an `ARGB_8888` bitmap at the view's pixel dimensions and `GetBitmapWH` clamps to `4096` px per side; when exporting multiple dashboard charts, write/compress each bitmap and release references sequentially rather than holding multiple full-resolution bitmaps in memory. Before shipping:
1. check the required JAR dependencies in the repository README;
2. apply the keep rules supplied with the distribution;
3. build and test a minified release, not just a debug build;
4. verify export permissions/storage behavior on the target Android API;
5. record the wrapper and engine versions.

The README currently lists `mpChartLib` and `kotlin-stdlib-2.0.21` as `#AdditionalJar` dependencies. Recheck the current README when doing a new release. For a new chart implementation, provide a runnable B4A project by default and include these directives in the Main module's Project Attributes. Return a module excerpt only when requested, and name the dependencies explicitly in that case.
