---
name: sithasompacharts
description: Build, style, modify and troubleshoot native Android charts in B4A with SithasoMPACharts. Design and create new charts independently from requirements, use the 133 examples (127 chart examples plus 6 chapter challenges) as optional API evidence, implement interactions and production dashboards, and verify APIs against the installed library.
---

# SithasoMPACharts coding skill

Use this skill whenever a task involves the SithasoMPACharts B4A library.

## Required companion skill — B4X

The upstream `b4x` skill is a required companion for B4X development, including B4A, B4i and B4J tasks. It provides general B4X language, module, lifecycle and target-platform guidance; this skill provides SithasoMPACharts-specific chart APIs, design and data guidance. Keep both skills installed in the same agent environment, and apply both when a task combines B4X code with this chart library. If `b4x` is unavailable, install it and start a new session if needed for the agent to load it. The upstream package is [`Jerryk133/b4x-skill`](https://github.com/Jerryk133/b4x-skill), installed as `b4x` from `skills/b4x`.

**Platform scope:** The companion skill covers B4A, B4i, B4J and other B4X targets. SithasoMPACharts is currently a native Android B4A library; the presence of the companion skill does not imply that this chart library supports B4i or B4J. Confirm the requested target is supported by the chart library before using its APIs.

## Core objective

Enable an agent to work as a competent SithasoMPACharts developer—not merely an assistant that adapts the supplied demos. A new chart must be designable and implementable from requirements even when no matching example exists.

The 133 demo modules (127 chart examples plus 6 chapter challenges) are valuable reference implementations and API evidence. They are optional learning material, not a prerequisite or implementation template for independent chart creation.

## Data API — DataSet API exclusively

All chart data is created, updated and read exclusively through the **DataSet API**:

- `AddDataSet(Name, Color)` returns the `DataSetIndex` used by every later call.
- `AddLabels(Labels)` / `AddLabel(Label)` supply category labels.
- `AddValues(DataSetIndex, Values)` adds numeric values.
- Typed entry methods: `AddDataSetEntry` (scatter X,Y), `AddDataSetBubble` (X,Y,Size),
  `AddDataSetCandle` (High,Low,Open,Close), `AddDataSetStack` (stack segments),
  `AddMapEntries` (map of X→Y entries).
- Combo layers: `AddBarDataSet`, `AddLineDataSet`, `AddScatterDataSet`, `AddCandleDataSet`, `AddBubbleDataSet`.
- Per-dataset styling & inspection: `SetDataSetType`, `GetDataSetType`, `SetDataSetName`, `GetDataSetName`, `SetDataSetVisible`, `GetDataSetVisible`, `SetDataSetColor`, `SetDataSetColors`, `SetDataSetAxis` / `SetDataSetYAxis` / `GetDataSetYAxis`, `SetDataSetShape` / `SetDataSetMarkerShape` / `SetDataSetMarkerFilled`, `SetDataSetLineWidth`, `SetDataSetPointRadius`, `SetDataSetShowPoints`, `SetDataSetShowValues`, `SetDataSetValueLabelColor`, `SetDataSetValueLabelSize`, `SetDataSetFillVisible`, `SetDataSetFillColor`, `SetDataSetFillAlpha`, `SetDataSetFillGradient`, `SetDataSetFillBaseline`, `SetDataSetLineMode`, `SetDataSetCubicIntensity`, `SetDataSetLineStyle`, `SetDataSetDashPattern`, `SetDataSetDashed`, `SetDataSetHighlightEnabled`, `SetDataSetHighlightColor`, `SetDataSetCandleColors`.
- Realtime & in-place entry updates: `AddRealtimeValue(Value, SeriesIndex, MaxVisiblePoints)`, `AddRealtimeEntry(X, Y, SeriesIndex, MaxVisiblePoints)`, `AddEntry(X, Y, SeriesIndex)`, `UpdateEntry(DataSetIndex, EntryIndex, XValue, YValue)`, `GetDataSetCount`, `GetEntryCount`, `GetEntry`.
- Lifecycle: `BeginUpdate` / `EndUpdate`, `ResetProperties`, `ClearValues`, `ClearData`, `Refresh`.

All data operations use the DataSet API exclusively. See
[DataSet API cookbook](references/dataset-api-cookbook.md).

## Reusing a chart instance — ResetProperties first (mandatory)

One chart view can serve several chart types and configurations. When you reuse it:

1. `Chart.ResetProperties` — restores every visual/behavioral default, resets `ChartType` to `CHART_LINE`, and clears data, labels, series, custom limit lines and custom legend.
2. `Chart.BeginUpdate`
3. Set `ChartType` and every property the new chart needs.
4. Add data with the DataSet API (`AddDataSet` → `AddLabels` / `AddValues`, or the typed entry methods).
5. `Chart.EndUpdate`

`ResetProperties` keeps the same host view and event name. Do not reinitialize the chart, add a second view, or call `GetView`. It is not a view recreation. Use `ClearValues` only for a data-only refresh of the same chart (it keeps the type, labels and visual configuration) and `ClearData` only when removing labels/series while keeping the visual configuration. Neither replaces a full `ResetProperties` when the chart type or configuration changes.

## B4A module rules (mandatory before code)

- A B4A **Activity** module needs **both** `Sub Process_Globals` and `Sub Globals`.
- Activity views/controls (`SithasoMPACharts`, `Panel`, `ScrollView`, `Label`, `Timer`, …) belong in `Sub Globals`; never in `Process_Globals`.
- A custom `Type` must be declared inside a globals block, not at module level or inside an ordinary Sub.
- `ScrollView.Initialize` receives the virtual **height** (for example `100%y`), not an event name.
- Initialize every `List`/`Map`; do not assign an `Array(...)` literal to a `List`. Add scatter/bubble entries in ascending X order.
- Use B4X syntax: `Dim x As Int`, `&`, `<>`, `Not()`, `Else If`, `End If`; identifiers are case-insensitive and reserved words such as `Step` are not variables.

See [B4A module structure and syntax](references/b4a-module-structure.md). These are compile/runtime rules, not style preferences.

## Runnable project completeness (default for implementation requests)

When a prompt asks you to create or implement a chart, default to a B4A project that the user can open and run, not only an Activity excerpt. Include the project file/main module and chart library setup:

- Enable `sithasompacharts` in the B4A Libraries tab / project configuration.
- Verify the current repository README and installed library package, then include the documented `#AdditionalJar` directives in the Main module's Project Attributes. The current v10.20 package lists `mpChartLib` and `kotlin-stdlib-2.0.21`.
- Preserve the correct manifest/API settings from the project instructions.
- Return only a module excerpt when the user asks for an excerpt or snippet. Label it as an excerpt and list the exact project-level requirements needed to run it.

A successful compile is not proof of a runnable chart: missing chart JARs may leave references unresolved until runtime. When the user asks for a new chart project, save it in its own B4A app folder, compile it, launch it, inspect AndroidRuntime LogCat and capture a screenshot before claiming it runs.

## Visible title and safe layout

- A `Title` property assignment is not proof that users can see a chart title. Inspect a device/emulator screenshot after rendering. If the wrapper title header is absent, use a separate B4A `Label` above the chart and reduce the chart view height so the title is visible.
- Size the chart to the actual content area. Do not default to `100%y` when it covers Android navigation/gesture insets or hides the legend/axis titles. Reserve measured space for app headers, legends and system bars; the chart does not need to occupy the whole page.
- When using `#IncludeTitle: True`, account for both the status bar and Activity title bar before positioning the content. A 24dip offset may still place the first heading behind these bars; measure the inset on the target layout. With a custom header and `#IncludeTitle: False`, the B4A module reference gives the corresponding top-inset guidance.
- For bubble charts, verify `NormalizeBubbleSize` and inspect the rendered size range. Explain what input size represents; if a monotonic scale transformation is needed for visibility, preserve the original values for labels/selection and state the transformation. Do not claim precise area comparison without validating the rendered encoding.

## Source of truth

- Repository: https://github.com/Mashiane/SithasoMPACharts
- Demo gallery and registration order: demo/B4A/SithasoMPAChartsDemo.b4a
- Working example modules: demo/B4A/frmExample001.bas–demo/B4A/frmExample127.bas
- Challenges: demo/B4A/frmChallenge01.bas–demo/B4A/frmChallenge06.bas
- Handbook target: v10.20, B4A 12+, MPAndroidChart 4.0.1
- Current integration instructions: repository README.md and the installed SithasoMPACharts.xml

Authority order for exact implementation:
1. Target installation's XML/API descriptor and matching wrapper source.
2. Working B4A example module.
3. Handbook API reference and recipes.
4. README overview.

The handbook is specifically versioned for v10.20. Check Chart.GetVersion and the installed XML before using version-sensitive properties. Do not assume the current installation matches the book.

## Java → B4A XML exposure contract (mandatory)

The Java wrapper source, B4A XML and Designer metadata are related but distinct API layers. Never collapse them into one property count.

For the published v10.20 wrapper:

- Java `@DesignerProperties` contains 250 `@Property(key=...)` declarations.
- XML `<designerProperty>` contains the corresponding 250 Visual Designer metadata entries: key, display name, field type, default, list/range and description.
- XML `<property>` contains 258 B4A property descriptors generated from Java getter/setter pairs. The 250 Designer properties are included here, plus eight code-only runtime properties.
- XML also contains 684 method entries (including 516 getter/setter accessors, 18 B4A/engine hooks, and 150 application methods), 131 fields/constants and 11 events. Method entries still need classification because B4A hooks and internal methods are not ordinary app APIs.

### Verifying a Designer property

For every Designer property used or changed in the Java library, verify the complete chain:

1. A Java `@Property(key = "Name", fieldType = ..., defaultValue = ...)` annotation exists inside `@DesignerProperties`.
2. The wrapper has a public `getName()` and `setName(...)` pair. Confirm the actual Java types; do not infer them from the display name.
3. The generated XML has both a matching `<designerProperty>` entry and a matching `<property>` entry.
4. `DesignerCreateView` / `applyDesignerProps` reads the key and maps it to the correct backing field.
5. `ResetProperties` restores the documented default (allow for semantically equivalent representations such as an empty String in Designer metadata becoming an empty List internally).
6. If the property should appear in the Visual Designer preview, verify that the static `build` / `Spec.fromProps` path also consumes it. Runtime application and static Designer preview are separate paths.

A property is not complete merely because its Designer metadata exists. Missing getter/setter exposure, XML generation or backing-field mapping is a real wrapper defect.

### Designer properties versus code-only runtime properties

A Java getter/setter pair can expose a B4A property without a `@DesignerProperties` annotation. Such a member appears as XML `<property>` but not XML `<designerProperty>`; it is settable from Basic code but is not an editable Visual Designer property. Do not report these as missing Designer entries.

The eight code-only properties in v10.20 are `DragOffsetX`, `DragOffsetY`, `DrawHoleEnabled`, `DrawOrder`, `RingCenterImage`, `TouchEnabled`, `VisibleYRangeMin` and `VisibleYRangeMax`.

Three intentional flexible-type cases require source inspection:

- `StackLabels`: Designer `fieldType` is `String`; the runtime setter accepts `Object` (List, String array or comma-separated String) and the getter returns a B4A List. The XML runtime property is therefore `Object`.
- `RingCenterImage`: code-only setter accepts `Object` (B4A Bitmap or Null); getter returns Bitmap; the XML runtime property is `Object`.
- `Palette`: Designer `fieldType` is `String` (pipe-separated colors); the runtime property is a B4A List. `applyDesignerProps` and `Spec.fromProps` accept either representation.

Designer metadata must be B4X-valid: `fieldType` must be one of `String`, `Int`, `Float`, `Boolean` or `Color`, and `displayName`, `defaultValue`, `list` and `description` must not contain commas or colons. `generate_xml.py` sanitizes these values; do not hand-edit the XML to bypass it.

### XML member kinds

- A `<property>` entry is used with B4A property syntax (for example, `Chart.AllowZoom = True`). Check its declared parameter type and the Java getter/setter pair.
- A `<method>` entry is invoked as a method with exactly the declared parameter count and types. Never convert a method into a property assignment based on its name.
- A `<field>` entry is a constant/field (for example, `Chart.CHART_LINE`).
- An `<event>` entry defines the callback name and exact event signature.
- Do not treat `@Hide` methods, generated accessors, leading-underscore methods, or B4A designer/lifecycle hooks as ordinary application APIs.
- Record the XML class name and version. If the XML and binary/runtime version do not match, mark the API status unresolved rather than assuming compatibility.
- If a member is absent from the installed XML, do not invent it from MPAndroidChart documentation or Java naming conventions.

For example, `DisableScroll` is a parameterless method in v10.20 XML, not a Boolean property:
```basic
Chart.DisableScroll
Chart.EnableScroll
```

## Guided workflow

For substantial chart creation tasks, follow the six stages in [Independent chart construction methodology](references/chart-construction-methodology.md):

1. **Environment and project setup:** inspect B4A/library versions, installed XML, dependencies, project structure and view ownership.
2. **Requirements and rules:** extract analytical purpose, data semantics, series, units, volume, interactions, lifecycle and UI states.
3. **Chart design and architecture:** choose the chart family, axes, datasets, formatting, interactions and mobile layout.
4. **Implementation architecture:** plan B4A object ownership, data flow, initialization, events, updates and lifecycle.
5. **Wrapper API and syntax verification:** verify each member's exact signature, type, version gate and wrapper exposure.
6. **Quality inspection and validation:** inspect source, compile, render and exercise runtime/lifecycle behavior when tools are available.

For chart requests where visual quality matters, also use [Professional chart review](references/professional-chart-review.md) and [Chart craft, B4XDaisyUIKit embedding & anti-slop review](references/chart-craft-and-anti-slop.md). Together they define the 3-route Creative Brief, `B4XDaisyCard` / `B4XDaisyPageScroll` embedding, v10.20 default traps, bounded `audit`/`polish`/`review`/`distill` triage, and the 0–4 Visual Quality Gate beyond API correctness.

Small tasks may combine stages, but must not skip API verification or make unsupported testing claims.

## Mode dispatch

Select the mode that matches the user's actual task. A task may pass through more than one mode.

- **Chart Architect:** use when planning a new chart, dashboard, report or visualization. Follow [Chart Architect](references/modes/chart-architect.md). Produce a chart specification before implementation when analytical design is non-trivial.
- **B4A Chart Developer:** use when producing B4A code, a new chart, modification or integration. Follow [B4A Chart Developer](references/modes/b4a-chart-developer.md) and the construction methodology. New chart creation does not require a matching demo.
- **Chart Auditor:** use when debugging, reviewing, optimizing or validating code/chart output. Follow [Chart Auditor](references/modes/chart-auditor.md). Separate confirmed defects from risks and unverified assumptions.

For a substantial dashboard, Architect → Developer → Auditor is the preferred sequence. Do not force the user through all three stages for a small, straightforward task.

## Mandatory implementation workflow

1. Establish analytical purpose, data shape, series count, X-axis semantics (category, time or numeric), units, sign conventions, volume and interaction needs.
2. Select a chart family using references/chart-selection.md.
3. Decide whether a demo is needed. For independent creation, do not search for or require a matching demo as the code template. A demo may be inspected only to verify a specific wrapper pattern.
4. Plan the chart from first principles using references/chart-construction-methodology.md. Plan every series as a DataSet (`AddDataSet` → `AddLabels`/`AddValues` or the typed entry methods).
5. Verify every method, property, constant and event against the target XML or other authoritative evidence. Do not invent wrapper APIs from MPAndroidChart Java APIs. Distinguish ClearValues (clear dataset values in-place), ClearData (remove labels and series), and ResetProperties (restore designer-default visual/behavioral properties and clear custom limit lines/data) when present in the target XML.
6. Implement the smallest maintainable solution that satisfies the specification. Remove demo navigation and sample UI chrome unless requested.
7. Validate labels, values, order, units, missing data, signs, dataset identity, stacking and axis assignment.
8. Inspect the result and report exactly what was source-checked, compiled, rendered and runtime-tested. Clearly mark assumptions and unverified combinations.

## Core DataSet recipe

This verified starter pattern uses clean chrome, smooth trend fill, bottom X labels, and tap markers with an explicit app-matched color while omitting default-matching properties (not a substitute for checking the target installation). No single theme is mandatory—choose a custom `Palette` to match your host UI or apply any optional preset (`ApplyNightfallTheme`, `ApplyNightfallDarkTheme`, `ApplyPastelTheme`, `ApplyLibertyTheme`, `ApplyCyberpunkTheme`, or `ApplyMaterialTheme`):

```basic
Sub Globals
    Private Chart As SithasoMPACharts
End Sub

Sub Activity_Create(FirstTime As Boolean)
    Chart.Initialize("Chart")
    Activity.AddView(Chart, 0, 0, 100%x, 300dip)

    Chart.BeginUpdate
    Chart.Title = "Monthly Visitors"
    Chart.ShowTitle = True
    Chart.XAxisPosition = Chart.XAXIS_BOTTOM
    Chart.DrawAxisLine = False
    Chart.DrawXGrid = False
    Chart.GridColor = 0xFFE2E8F0
    Chart.DrawValues = False
    Chart.YTitle = "Visitors"
    Chart.LineWidth = 3
    Chart.LineMode = Chart.MODE_HORIZONTAL_BEZIER
    Chart.FillGradient = True
    Chart.PillMarkerEnabled = True
    Chart.AvoidFirstLastClipping = True
    Chart.LegendEnabled = Chart.LEGEND_HIDE

    Dim DS As Int = Chart.AddDataSet("Visitors", 0xFF0F766E)
    Chart.SetDataSetFillVisible(DS, True)
    Chart.AddValues(DS, Array As Double(12, 19, 15, 28, 24, 35))
    Chart.AddLabels(Array As String("Jan", "Feb", "Mar", "Apr", "May", "Jun"))
    Chart.EndUpdate
End Sub
```

If you apply an optional preset (`ApplyNightfallTheme` / `ApplyNightfallDarkTheme`), call it first and re-enable `Chart.LegendEnabled = Chart.LEGEND_AUTO` (or `LEGEND_SHOW`) afterward for multi-series charts. For `B4XDaisyCard` / `B4XDaisyPageScroll` dashboard hosting, see [references/chart-craft-and-anti-slop.md](references/chart-craft-and-anti-slop.md).

For Visual Designer placement, add the view in the Designer and declare the generated member; do not also initialize/add a second programmatic view unless intentionally creating another chart.

## Non-negotiable rules

- Use the B4A wrapper, not raw MPAndroidChart Java, for normal chart work.
- Use the DataSet API exclusively for data creation and updates.
- When reusing a chart for a new type or configuration, call `ResetProperties` before reconfiguring; do not create a second view.
- The wrapper is a stable host view. Changing ChartType swaps its inner chart. Do not call GetView or RemoveView to switch chart types.
- Batch setup/data with BeginUpdate and EndUpdate when supported by the target wrapper and verified usage pattern.
- Omit default-valued properties: do not assign a property whose target value already equals the wrapper's default (or chart-family effective default) on a newly initialized or `ResetProperties` chart. Only emit a default-matching value to override a previously applied `Theme` preset or earlier configuration.
- Use named constants, not numeric enum values.
- Preserve negative values and decimals. Do not take absolute values to force a chart to render.
- Keep category labels aligned with each dataset's values. For scatter/bubble, preserve numeric X/Y coordinates instead of pretending they are category positions.
- Preserve specialized argument order: scatter (X,Y); bubble (X,Y,Size); candlestick (High,Low,Open,Close); stacked data uses stack arrays.
- Multi-series, combo and dual-axis charts require explicit dataset identity and axis semantics.
- Theme galleries demonstrate combinations, not universal compatibility of every property with every chart type.
- Designer SampleLabels / SampleValues are preview data, not runtime population.
- Log Chart.GetVersion before diagnosing version-sensitive behavior.
- For minified release builds, include the repository's ProGuard/R8 rules and test the minified artifact.

## Reference map

- Chart selection: references/chart-selection.md
- DataSet API cookbook (DataSet-only recipes for every chart type): references/dataset-api-cookbook.md
- Themes and visual systems: references/themes.md
- Axes, labels and formatting: references/axes-and-formatting.md
- Interactions, gestures and animation: references/interactions.md
- Radial, polar, pie/donut and radar: references/radial-and-gauges.md
- Independent chart construction methodology: references/chart-construction-methodology.md
- 133 example index (optional reference evidence): references/example-index.md
- Verified API patterns: references/verified-api-patterns.md
- Complete Designer API dictionary: references/complete-api-dictionary.md
- Handbook API catalog: references/handbook-api-catalog.md
- Production workflows: references/production-workflows.md
- Professional chart review: references/professional-chart-review.md
- Chart craft, B4XDaisyUIKit embedding & anti-slop review: references/chart-craft-and-anti-slop.md
- Troubleshooting: references/troubleshooting.md
- Chart Architect mode: references/modes/chart-architect.md
- B4A Chart Developer mode: references/modes/b4a-chart-developer.md
- Chart Auditor mode: references/modes/chart-auditor.md
- B4A module structure and syntax: references/b4a-module-structure.md
- Charting-skills research: references/charting-skills-research.md
- Regression evaluations: evals/evals.json (16 cases)
- Regression evaluation procedure: evals/README.md
- Independent chart-creation evaluations: evals/independent-chart-creation.json (12 prompts that prohibit demo-based implementation)
- Independent evaluation procedure: evals/independent-chart-creation-README.md
- Independent evaluation schema: evals/independent-chart-creation.schema.json
- Evaluation runner protocol and clean-room workflow: evals/RUNNER.md
- Machine-readable static checks for all 28 cases: evals/case-checks.json
- 28-case scoring sheet: evals/scoring-sheet.md
- Evaluation runner (repository root, not installed with the skill): tools/run_evals.py
- v10.20 Java / handbook / XML conformance audit: tests/b4a/API-CONFORMANCE-AUDIT-v10.20.md
- v10.19 Java / handbook / XML conformance audit (historical): tests/b4a/API-CONFORMANCE-AUDIT-v10.19.md
- Static Designer preview mapping patch (v10.19): tests/b4a/patches/Spec-fromProps-preview-fix-v10.19.patch
- B4A smoke-test project: tests/b4a/ChartSmokeTests.b4a
- B4A smoke-test execution matrix: tests/b4a/TEST-PLAN.md
- Independent energy dashboard challenge: tests/b4a/INDEPENDENT-ENERGY-DASHBOARD.md
- Independent energy dashboard B4A project: tests/b4a/IndependentEnergyDashboard.b4a
- Prompt-generated charts contact sheet (2-page PDF): tests/b4a/PROMPT-CHARTS-CONTACT-SHEET.pdf
- Blind evaluation batch 01 prompt pack: tests/b4a/BLIND-EVAL-BATCH-01.md
- Blind evaluation batch 01 results: tests/b4a/BLIND-EVAL-BATCH-01-RESULTS.md
- Blind evaluation batch 02 prompt pack: tests/b4a/BLIND-EVAL-BATCH-02.md
- Blind evaluation batch 02 results: tests/b4a/BLIND-EVAL-BATCH-02-RESULTS.md
- Blind evaluation batch 03 prompt pack: tests/b4a/BLIND-EVAL-BATCH-03.md
- Blind evaluation batch 03 results: tests/b4a/BLIND-EVAL-BATCH-03-RESULTS.md
- Written prompt index: tests/b4a/PROMPT-INDEX.md
- Design-prompt chart process: tests/b4a/design-prompts/README.md
- Design-prompt chart results: tests/b4a/DESIGN-PROMPT-CHARTS-RESULTS.md

## Response format when generating code

For independent chart creation, identify the chart specification and data assumptions, explain the B4A object/data architecture, and say where each block belongs (Globals, Activity_Create, event sub, timer or reusable routine). List the wrapper members verified and their evidence. Examples are optional and, if consulted, state whether they were used only as API evidence. Include relevant dependencies. Distinguish source inspection, API verification, compilation, rendering and runtime validation; never claim a higher validation level than actually performed.
