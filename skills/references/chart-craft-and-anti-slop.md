# Chart craft, B4XDaisyUIKit embedding & anti-slop review

Scope: SithasoMPACharts v10.20 (native Android B4A). Use this guide to turn API-correct charts into deliberate, polished mobile visualizations, embed charts cleanly inside `B4XDaisyCard` / `B4XDaisyPageScroll`, catch v10.20 default traps before building, and run bounded visual triage.

---

## 1. Review & critique modes

Pick one mode before inspecting or editing chart screens:

| Mode | When to use | May edit code? |
|---|---|---|
| **audit** | User asks what looks wrong or wants a visual/craft review | **No** (report only) |
| **polish** | User asks to refine, tighten, or elevate an existing chart screen | **Yes**, strictly within existing scope |
| **review** | Pre-release visual gate on newly built charts/dashboards | **Yes**, through the fix loop |
| **distill** | Chart screen works but feels heavy, cluttered, or redundant | **Yes**, subtractive removal only |

Hard triage rules:
1. **At most three material findings:** rank strictly by impact on analytical reading and mobile ergonomics; drop or footnote minor nits.
2. **Evidence, then minimal fix:** cite the observed defect (rendered screenshot region, clipped label, floating legend gap, axis scale distortion) and the smallest wrapper property or layout fix.
3. **Audit does not rewrite; polish does not redesign:** preserve the chart family, data contract, and screen structure unless an analytical defect forces a change.

---

## 2. Chart Creative Brief (customer-facing & dashboard work)

For a new dashboard or polished customer-facing chart, record this brief before writing B4A code:

```text
Viewer Question & Takeaway:
Three Visual Routes (pick 1): Distinct art directions, not just color swaps (e.g., Editorial Light / Nightfall Telemetry / High-Contrast Dark), each with mood, surface treatment, and signature chart detail.
Hero Moment: The primary chart or focal highlight that answers the core question in the first viewport.
Palette Roles: Map primary series, comparison series, neutral grid/muted chrome, and alert/target hue.
Phone Layout & Touch Plan: Safe insets, portrait height budget, scroll ownership, and tap/marker feedback.
Explicit Exclusions: Clutter to omit (3D, dense vertical grids, redundant XTitle, crowded point values).
```

---

## 3. Modern mobile chart craft (beyond bare defaults)

Follow the omit-default-values rule and **never treat any single theme (including `ApplyNightfallTheme`) as a fixed first default**. Choose the color system that matches the Creative Brief route: either pass a custom `Chart.Palette` + explicit surface/grid tokens to match your host UI theme, or apply one of the optional presets (`ApplyNightfallTheme`, `ApplyNightfallDarkTheme`, `ApplyPastelTheme`, `ApplyLibertyTheme`, `ApplyCyberpunkTheme`, or `ApplyMaterialTheme`) first and override only what differs.

### Line / area trend craft (custom app palette)

```basic
Chart.BeginUpdate
Chart.Palette = Array As Int(0xFF0F766E, 0xFFEA580C)
Chart.DrawAxisLine = False
Chart.DrawXGrid = False
Chart.GridColor = 0xFFE2E8F0
Chart.XAxisPosition = Chart.XAXIS_BOTTOM
Chart.DrawValues = False
Chart.LineWidth = 3
Chart.LineMode = Chart.MODE_HORIZONTAL_BEZIER
Chart.FillGradient = True
Chart.PillMarkerEnabled = True
Chart.AvoidFirstLastClipping = True
Chart.LegendEnabled = Chart.LEGEND_HIDE

Dim DS As Int = Chart.AddDataSet("Revenue", 0)
Chart.SetDataSetFillVisible(DS, True)
Chart.AddLabels(Array As String("Jan", "Feb", "Mar", "Apr", "May", "Jun"))
Chart.AddValues(DS, Array As Double(42, 49, 46, 58, 63, 74))
Chart.EndUpdate
```

Use `MODE_HORIZONTAL_BEZIER` or `MODE_CUBIC_BEZIER` only when smoothing a continuous trend does not fabricate peaks or hide abrupt step changes; keep `MODE_LINEAR` (default) for precise readings.

### Column / bar craft with focal highlight (optional preset example)

```basic
Chart.BeginUpdate
Chart.ApplyPastelTheme
Chart.ChartType = Chart.CHART_COLUMN
Chart.XAxisPosition = Chart.XAXIS_BOTTOM
Chart.BarCornerStyle = Chart.BAR_CORNER_TIP
Chart.BorderRadius = 8
Chart.FitBars = True
Chart.DrawValues = False
Chart.PillMarkerEnabled = True

Dim DS As Int = Chart.AddDataSet("Orders", 0)
Chart.AddLabels(Array As String("Mon", "Tue", "Wed", "Thu", "Fri", "Sat"))
Chart.AddValues(DS, Array As Double(18, 24, 21, 36, 29, 32))
Chart.SetDataSetColors(DS, Array As Int(0xFFCBD5E1, 0xFFCBD5E1, 0xFFCBD5E1, 0xFF405980, 0xFFCBD5E1, 0xFFCBD5E1))
Chart.EndUpdate
```

### Circular / radial compact legend craft (dark preset example)

When a `CHART_RADIAL` or `CHART_PIE` uses `LEGEND_BOTTOM` without slice pop-out tapping, eliminate the oversized orphan gap above the legend (~8–16dip target):

```basic
Chart.BeginUpdate
Chart.ApplyNightfallDarkTheme
Chart.ChartType = Chart.CHART_RADIAL
Chart.LegendEnabled = Chart.LEGEND_SHOW
Chart.LegendDrawInside = True
Chart.SelectionShift = 0
Chart.MinOffset = 0
Chart.ExtraTopOffset = 0
Chart.ExtraBottomOffset = 6
Chart.RingGradient = True
Chart.CenterText = "78%"
Chart.CenterSubtext = "Goal"

Dim MoveDS As Int = Chart.AddDataSet("Move", 0)
Chart.AddValues(MoveDS, Array As Double(82))
Dim FocusDS As Int = Chart.AddDataSet("Focus", 0)
Chart.AddValues(FocusDS, Array As Double(74))
Chart.AddLabels(Array As String("Move", "Focus"))
Chart.EndUpdate
```

If using a custom palette or a non-Nightfall theme, omit `ExtraTopOffset = 0` (already `0` by default) and omit `LegendEnabled = LEGEND_SHOW` unless overriding a theme that hid it.

---

## 4. B4XDaisyCard & B4XDaisyPageScroll integration

When hosting `SithasoMPACharts` inside a `B4XDaisyUIKit` dashboard (`B4XDaisyCard` stacked inside `B4XDaisyPageScroll`), match the chart colors to your DaisyUI theme tokens (`Palette`, `GridColor`, `LegendTextColor`) and prevent duplicate headers, clipped cards, and vertical scroll hijacking:

```basic
' Inside B4XPage / Activity layout builder (pnlHost = pageScroll.Panel):
Dim card As B4XDaisyCard
card.Initialize(Me, "card")
card.AddToParent(pnlHost, 16dip, y, pageScroll.UsableWidth, 0)
card.Title = "Weekly Activity"
card.Shadow = "sm"
card.HideActions
card.HideImage

Dim chartHost As B4XView = card.getBodyContainer
Dim Chart As SithasoMPACharts
Chart.Initialize("Chart")
chartHost.AddView(Chart, 0, 0, chartHost.Width, 230dip)

Chart.BeginUpdate
Chart.Palette = Array As Int(0xFF0D9488)
Chart.DrawAxisLine = False
Chart.DrawXGrid = False
Chart.GridColor = 0xFFE5E7EB
Chart.Subtitle = "Last 6 weeks (sessions)"
Chart.ShowSubtitle = True
Chart.HeaderPaddingHorizontal = 0
Chart.XAxisPosition = Chart.XAXIS_BOTTOM
Chart.DrawValues = False
Chart.BarCornerStyle = Chart.BAR_CORNER_TIP
Chart.BorderRadius = 8
Chart.FitBars = True
Chart.LegendEnabled = Chart.LEGEND_HIDE
Chart.AllowZoom = False
Chart.DragEnabled = False
Chart.DisableScroll

Dim DS As Int = Chart.AddDataSet("Sessions", 0)
Chart.AddLabels(Array As String("W1", "W2", "W3", "W4", "W5", "W6"))
Chart.AddValues(DS, Array As Double(14, 19, 17, 25, 22, 28))
Chart.EndUpdate

card.Base_Resize(card.GetActualWidth, card.GetActualHeight)
y = y + card.GetActualHeight + 12dip
' Call pageScroll.AutoFit after adding all dashboard cards.
```

Checklist for card-embedded charts:
- **No double title:** keep `ShowTitle` at its default (`False`) when `card.Title` already names the chart; use `Subtitle` + `ShowSubtitle = True` with `HeaderPaddingHorizontal = 0` so the subtitle aligns with the card body.
- **Dark-card tick contrast:** `SithasoMPACharts` derives X/Y axis tick label contrast from `Chart.BackgroundColor` (or a dark theme preset), not from the parent `B4XDaisyCard` color. On dark cards (`base-200` / dark surfaces), set `Chart.BackgroundColor` to the card surface color (and set `card.BackgroundColor` to match) rather than leaving `Chart.BackgroundColor` transparent, so tick labels stay light and readable.
- **No scroll trap:** call `Chart.DisableScroll` (and ensure `AllowZoom = False`, `DragEnabled = False` on non-Nightfall themes) so vertical finger drags scroll `B4XDaisyPageScroll`.
- **Exact card resize:** call `card.Base_Resize(card.GetActualWidth, card.GetActualHeight)` after adding the chart into `card.getBodyContainer`, accumulate `y = y + card.GetActualHeight + gap`, and finish with `pageScroll.AutoFit`.

---

## 5. Pre-flight Chart Default Traps (v10.20)

| Property / API | v10.20 trap | Required fix |
|---|---|---|
| `XAxisPosition` | Defaults to `XAXIS_TOP` (`1`) | Set `XAXIS_BOTTOM` for standard cartesian charts |
| `DrawValues` | Defaults to `True` | Set `False` on >= 13 points or dense trends; use `PillMarkerEnabled = True` |
| `DrawXGrid` / `DrawYGrid` | Both default to `True` | Use `ApplyNightfallTheme` or set `DrawXGrid = False` to strip vertical clutter |
| `ApplyNightfallTheme` / `ApplyNightfallDarkTheme` | Sets `LegendEnabled = LEGEND_HIDE`, `AllowZoom = False`, `DragEnabled = False` | Re-enable `LegendEnabled = LEGEND_AUTO` / `LEGEND_SHOW` or zoom/drag **after** applying the theme |
| `Apply*Theme` + `Palette` | Applying a theme overwrites `Palette` | Always call `Theme` / `Apply*Theme` first, then `Palette` |
| `XTitle` with bottom legend | `XTitle` renders below `LEGEND_BOTTOM` | Omit redundant `XTitle` on phones or move legend if `XTitle` is essential |
| `PieChart` / `CHART_RADIAL` `LEGEND_BOTTOM` | `SelectionShift = 9`, default `MinOffset`, and `+12dip` reserve leave >= 24dip floating gap | Set `SelectionShift = 0`, `MinOffset = 0`, `LegendDrawInside = True`, compact `ExtraBottomOffset` |
| `CHART_RADAR` bounds | `AxisMaximum = 100` can auto-extend to `140`–`150` | Pair `AxisMinimum`/`AxisMaximum` with `LabelCount = 5` (or `6`) and `ForceLabels = True` |
| `SetCustomLegend` | Appends to existing dataset legend entries | Hide dataset legend or account for combined entries |
| Dark card + transparent `BackgroundColor` | Axis tick labels stay dark and unreadable on dark `B4XDaisyCard` surfaces | Set `Chart.BackgroundColor` to the dark card color (or use `ApplyNightfallDarkTheme` / `ApplyCyberpunkTheme`) |
| Default-matching lines | Emitting properties equal to fresh/reset defaults fails `check_redundant_defaults.py` | Omit any assignment that already equals the fresh or `ResetProperties` default |

---

## 6. Visual Quality Gate (0–4 Scoring Rubric)

Score rendered device/emulator screenshots across six dimensions (0–4 each) before sign-off:

| Dimension | 0–1 (Fail) | 2 (Weak) | 3 (Solid) | 4 (Exceptional) |
|---|---|---|---|---|
| **1. Analytical Clarity & Hierarchy** | Unclear question, truncated/misleading scale | Competing elements; weak takeaway | Clear question, honest scale, scannable flow | Instant insight; clear headline -> trend -> detail |
| **2. Palette Roles & Theme Craft** | Default uncoordinated colors; poor contrast | Theme applied mechanically without roles | Consistent series colors, high contrast | Cohesive visual voice; focal highlight guides the eye |
| **3. Chrome Restraint & Proximity** | Dense gridlines, double titles, >= 24dip orphan gap | Mild clutter or slightly loose legend spacing | Restrained grid; ~8–16dip ring-to-legend gap | Clean editorial surface; zero wasted ink |
| **4. Mobile Legibility & Touch** | Clipped/overlapping labels; chart steals parent scroll | Cramped ticks or hard-to-tap points | Readable labels, `PillMarkerEnabled` / `DisableScroll` set | Effortless portrait reading and responsive tap feedback |
| **5. Container & Safe-Area Fit** | Title under status/ActionBar; nav bar clips legend | Uneven card padding or tight bottom margin | Clean insets, properly sized `B4XDaisyCard` + `AutoFit` | Balanced rhythm across every card and viewport |
| **6. Polish & Distinctiveness** | Looks like a raw unstyled debug plot | Minor styling tweaks only | Polished bars/curves/rings fitting the screen | Memorable hero chart with crisp typographic/visual craft |

**Release threshold:** no dimension below **3**, average **>= 3.5**, and zero hard blockers (no clipped text, no hidden legend when needed, no overlapping bars/titles, no scroll lock inside `ScrollView`/`B4XDaisyPageScroll`, and zero `AndroidRuntime` LogCat errors).
