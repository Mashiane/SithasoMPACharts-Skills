# B4A module structure and syntax

Scope: B4A chart modules. Adapted from the MIT-licensed
[Jerryk133/b4x-skill](https://github.com/Jerryk133/b4x-skill) and verified
against the B4A compiler behaviour observed in this repository.

This is the first reference to read before generating a B4A Activity module.

## Module kinds and globals blocks

| Module | Globals block | Notes |
|---|---|---|
| Code module (`Main`, custom code module) | `Sub Process_Globals` | One per process. `Public` values are reached as `Module.Name`. |
| Class module / B4XPages page | `Sub Class_Globals` | One per instance. `Process_Globals` is not valid here. |
| Legacy Activity (B4A) | **both** `Sub Process_Globals` and `Sub Globals` | This is the shape used by SithasoMPACharts examples. |
| Service | `Sub Process_Globals` | Legacy; not needed by B4XPages. |

B4A **requires both** blocks in an Activity module. A module with only
`Process_Globals` fails with “Sub globals is missing”; a module with only
`Globals` fails with “Sub process_globals is missing”.

```b4x
Sub Process_Globals
    ' Process-wide, non-view state only. Usually empty for a chart screen.
End Sub

Sub Globals
    ' Activity views and Activity-scoped state.
    Private Chart As SithasoMPACharts
    Private Root As Panel
    Private Values() As Double
End Sub
```

**Never put an Activity view or control in `Process_Globals`.** B4A rejects
that with “Cannot access activity object from sub Process_Globals”. A
`SithasoMPACharts`, `Panel`, `ScrollView`, `Label`, `Timer` or other view
belongs in `Sub Globals`.

Global constants need an access modifier. Declare them as `Private Const` or
`Public Const` inside a globals block; a bare `Const NAME As Type = value`
fails B4A 14.20 parsing as an undeclared `const`.

```b4x
Sub Process_Globals
    Private Const UNIT_LABEL As String = "kWh"
End Sub
```

B4XPages is the preferred shape for new general UI projects, but the
SithasoMPACharts wrapper is an Activity custom view. Use the legacy Activity
structure correctly unless the project is deliberately converted to B4XPages.

## Custom types

Declare `Type` **inside a globals block**, never at module level and never
inside an ordinary Sub:

```b4x
Sub Process_Globals
    Type DayCandle(SessionDate As String, PriceOpen As Double)
End Sub
```

A module-level `Type` fails with “Unknown type”. The type instance still needs
`.Initialize` before its fields are used.

## ScrollView initialization

In B4A, `ScrollView.Initialize` takes the **virtual height** (an Int or a
percentage expression), not an event name:

```b4x
ScrollView1.Initialize(100%y)     ' correct
ScrollView1.Initialize(0)         ' also seen in the dashboard examples
' ScrollView1.Initialize("ScrollView1")  ' WRONG: runtime NumberFormatException
```

The wrapper's B4A projects have used both `0` and `100%y`. Use the height the
scroll content needs and set `ScrollView.Panel.Height` explicitly.

## Collections and arrays

- `List` and `Map` are not initialized automatically.
- Do **not** assign an `Array(...)` literal to a variable declared `As List`.
  B4A may compile it, but the loop data can collapse; use `List.Initialize` +
  `List.Add`, or a typed array.
- A `List` of coordinate pairs is best built explicitly:
  ```b4x
  Dim points As List
  points.Initialize
  points.Add(Array As Double(4.2, 13.9))
  ```
  Alternatively use separate typed arrays (`Hours() As Double`,
  `Energy() As Double`) or a custom `Type`.
- Arrays are zero-based.
- For scatter and bubble charts, add entries in **ascending X order**. Unsorted
  X rendered only one point in the Batch 02 tests; sorting restored all points.
- Validate `Size`/`Length` and log it before adding chart entries when a
  chart unexpectedly shows one point.

## Project attributes vs the Manifest Editor

`#TargetSdkVersion` and `#MinSdkVersion` are **not** B4A project attributes. The
compiler rejects them with “Attribute not supported: targetsdkversion”. They
belong in the Manifest Editor:

```text
AddManifestText(<uses-sdk android:minSdkVersion="23" android:targetSdkVersion="35"/>)
```

## String substrings

B4A `SubString` takes a start index only. For a start/end range use
`SubString2(start, end)`:

```b4x
IsoDate.SubString2(5, 7)    ' "06" from "2025-06-02"
```

`IsoDate.SubString(5, 7)` is a compile error.

## Core B4X syntax

| Wrong (VB/Java habit) | Correct B4X |
|---|---|
| `Dim x = 5` | `Dim x As Int = 5` |
| `"a" + "b"` | `"a" & "b"` |
| `x != y` | `x <> y` |
| `x == y` | `x = y` |
| `i++`, `i += 1` | `i = i + 1` |
| `!flag` | `Not(flag)` |
| `ElseIf`, `EndIf` | `Else If`, `End If` |
| `Function F() ... End Function` | `Sub F ... End Sub` |
| `null` | `Null` |

Identifiers are case-insensitive. Never reuse a Sub, global, view and module
name. Avoid B4A reserved words and library type names as identifiers; `Step`
is a reserved word and `Dim Step As Int` fails with “Missing parameter”.

## Events

Event handlers must match the generated signature exactly:

```b4x
Sub Chart_ValueSelected (SeriesIndex As Int, EntryIndex As Int, Value As Float)
```

For `SithasoMPACharts` the verified event is
`ValueSelected (SeriesIndex As Int, EntryIndex As Int, Value As Float)`.

## Wrapper layout bounds (`Top`, `Left`, `Width`, `Height`)

`SithasoMPACharts.xml` does not re-export `ViewWrapper` layout geometry properties (`Top`, `Left`, `Width`, `Height`) on the `SithasoMPACharts` type. Accessing `Chart.Top` or `Chart.Height` directly fails B4A compilation with `Unknown member: top`. Keep layout coordinates in local `Int` variables (`ChartTop`, `ChartHeight`) or wrap the view in a `B4XView` when reading bounds back.

## Activity safe areas

For a portrait chart screen:

- Keep both globals blocks.
- Put the chart and helpers in `Sub Globals`.
- Add a top inset below the status bar/Activity title bar and a bottom inset
  above the navigation/gesture area.
- `#IncludeTitle: False` plus a custom header needs a top inset of about
  32 dip; 12 dip can still overlap the status bar.
- At `targetSdkVersion 36`, edge-to-edge is enforced; legacy Activities need
  a root panel sized from `IME.GetContentRect`. The current test projects use
  `targetSdkVersion 35`, so they are not edge-to-edge, but the inset practice
  is still the safe default.
- With `#IncludeTitle: True`, reserve space for both the status bar and Activity
  title bar before placing the first screen heading. A 24dip offset can still
  leave content behind those bars; measure the actual inset on the target.
- Do not automatically size a chart view to `100%y`; reserve the bottom system
  navigation/gesture inset and any app header, title or legend space. Confirm
  axis titles and legends are visible in the rendered screenshot.

## Complete chart-project dependencies

When returning complete B4A code or a runnable project, enable the installed
`sithasompacharts` library and include its documented JAR dependencies in the
Main module's Project Attributes. For the current v10.20 package, verify the
repository README and installed library, then add:

```b4x
#AdditionalJar: mpChartLib
#AdditionalJar: kotlin-stdlib-2.0.21
```

A B4A compile may succeed even when the runtime chart JARs are absent. Treat
compile, install, launch and visible render as separate checks.

## Compile checklist

- [ ] Activity module has both `Sub Process_Globals` and `Sub Globals`.
- [ ] Activity views/controls are in `Sub Globals`, not `Process_Globals`.
- [ ] Constants in globals blocks use `Private Const` or `Public Const`.
- [ ] Every `Type` is inside a globals block.
- [ ] `ScrollView.Initialize` receives a height, not a string.
- [ ] A `List` is initialized and filled with `.Add`; no `Array(...)` assigned
      to a `List`.
- [ ] No reserved word/type is used as an identifier.
- [ ] Strings use `&`; comparisons use `=`/`<>`; no `++`, `+=`, `==`, `!=`.
- [ ] Event signatures match the XML.
- [ ] Units and labels are explicit; no false compile/runtime claim.

## Attribution

Structural and syntax guidance adapted from `Jerryk133/b4x-skill` (MIT). The
`ScrollView.Initialize`, globals-block, `Type`-placement and collection
examples are also confirmed against the B4A 14.20 compiler and the runtime
failures recorded in `tests/b4a/BLIND-EVAL-BATCH-02-RESULTS.md`.
