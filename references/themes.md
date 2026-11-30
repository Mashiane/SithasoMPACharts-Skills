# Themes and visual systems

Scope: SithasoMPACharts v10.20. This reference covers the built-in themes, palette overrides and theme reuse. All data uses the DataSet API.

## How theming works

`Chart.Theme` is an `Int` property. The constants are:

| Constant | Value | Character |
|---|---:|---|
| `THEME_DEFAULT` | 0 | Baseline palette, transparent card |
| `THEME_NIGHTFALL` | 1 | Teal, coral, amber, violet, green on a light card |
| `THEME_NIGHTFALL_DARK` | 2 | Nightfall accents on a deep slate surface |
| `THEME_MATERIAL` | 3 | Google Material green, blue, yellow, red, purple |
| `THEME_PASTEL` | 4 | Soft blue, sage, peach, rose, berry |
| `THEME_CYBERPUNK` | 5 | Neon cyan, magenta, yellow on a dark surface |
| `THEME_LIBERTY` | 6 | Oceanic teal and mint tones |

`ApplyNightfallTheme`, `ApplyNightfallDarkTheme`, `ApplyMaterialTheme`, `ApplyPastelTheme`, `ApplyCyberpunkTheme` and `ApplyLibertyTheme` are convenience wrappers around `Chart.Theme = ...`.

Setting a theme writes several properties at once:

- `Palette`, `BackgroundColor`
- `DrawAxisLine`, `DrawXGrid`, `DrawYGrid`, `GridColor`, `BarShadowColor`
- `AllowZoom`, `DragEnabled`, `LegendEnabled`
- title, subtitle, axis-title and legend text colors
- the four `Extra*Offset` values

`THEME_NIGHTFALL` and `THEME_NIGHTFALL_DARK` also set `AllowZoom = False`, `DragEnabled = False` and `LegendEnabled = LEGEND_HIDE`. `THEME_MATERIAL`, `THEME_PASTEL`, `THEME_CYBERPUNK` and `THEME_LIBERTY` leave zoom/drag enabled and the legend on `LEGEND_AUTO`.

**Set the theme first, then apply overrides.** A theme overwrites the properties above.

```basic
Chart.BeginUpdate
Chart.ApplyNightfallTheme
Chart.AllowZoom = True
Chart.DragEnabled = True
Chart.LegendEnabled = Chart.LEGEND_AUTO
Chart.Title = "Monthly revenue"
Chart.ShowTitle = True
Dim DS As Int = Chart.AddDataSet("Revenue", 0)
Chart.AddLabels(Array As String("Jan", "Feb", "Mar", "Apr"))
Chart.AddValues(DS, Array As Double(12, 19, 15, 28))
Chart.EndUpdate
```

`ResetProperties` resets `Theme` to `THEME_DEFAULT` and restores every other property. Use it before applying a different theme to a reused chart; do not reinitialize the view.

## Palette and per-series colors

- `Palette` is a B4A `List` of colors. The Designer field is a pipe-separated String (for example `#2FB4B6|#F97066|#F5B041`); the runtime property accepts a List.
- `AddDataSet(Name, 0)` takes the next palette color. Pass an explicit color to override the palette for that series.
- `SetDataSetColor(DataSetIndex, Color)` overrides one series. `SetDataSetColors(DataSetIndex, Colors)` overrides individual points (used for highlighted bars/slices).

```basic
Chart.BeginUpdate
Chart.Theme = Chart.THEME_NIGHTFALL
Chart.Palette = Array As Int(0xFF2FB4B6, 0xFFF97066, 0xFFF5B041)
Dim DS As Int = Chart.AddDataSet("Revenue", 0xFF2FB4B6)
Chart.AddLabels(Array As String("Q1", "Q2", "Q3", "Q4"))
Chart.AddValues(DS, Array As Double(42, 55, 48, 66))
Chart.SetDataSetColors(DS, Array As Int(0xFF2FB4B6, 0xFF2FB4B6, 0xFFF97066, 0xFF2FB4B6))
Chart.EndUpdate
```

If you set `Palette` before `Theme`, the theme overwrites it.

## Theme gallery map

| Gallery | Examples | Theme |
|---|---|---|
| Nightfall | 055–063 | `THEME_NIGHTFALL` |
| Cyberpunk | 064–072 | `THEME_CYBERPUNK` |
| Material | 073–081 | `THEME_MATERIAL` |
| Pastel | 082–090 | `THEME_PASTEL` |
| Liberty | 091–099 | `THEME_LIBERTY` |
| Nightfall Dark | 100–108 | `THEME_NIGHTFALL_DARK` |

Each gallery contains the same nine scenarios: Revenue (line), Orders (column), Budget (horizontal bar), Sessions (pie/donut), Spend (stacked column), ACME Corp (candlestick), Team profile (radar), Growth (combo), Deal size (bubble).

Representative modules:

- `demo/B4A/frmExample055.bas` — Nightfall line with gradient fill and pill marker
- `demo/B4A/frmExample064.bas` — Cyberpunk line with badge and neon palette
- `demo/B4A/frmExample073.bas` — Material line
- `demo/B4A/frmExample082.bas` — Pastel line
- `demo/B4A/frmExample091.bas` — Liberty line
- `demo/B4A/frmExample100.bas` — Nightfall Dark line

The galleries demonstrate combinations. They do not prove that every property is valid for every chart family.

## Reusing a chart with a new theme

```basic
Chart.ResetProperties
Chart.BeginUpdate
Chart.Theme = Chart.THEME_CYBERPUNK
Chart.Title = "Orders"
Chart.ShowTitle = True
Dim DS As Int = Chart.AddDataSet("Orders", 0)
Chart.AddLabels(Array As String("Q1", "Q2", "Q3", "Q4"))
Chart.AddValues(DS, Array As Double(38, 52, 46, 70))
Chart.EndUpdate
```

`ResetProperties` clears the previous theme, palette, data and custom settings. `ClearValues` only clears data and would leave the previous theme active.

## Pitfalls

- **Theme after palette:** the theme overwrites `Palette`. Set `Theme` first.
- **Nightfall disables interaction:** re-enable `AllowZoom`, `DragEnabled` and `LegendEnabled` after applying Nightfall/Nightfall Dark.
- **Theme reset on Activity recreation:** apply the theme in the routine that rebuilds the chart, not once in a constructor.
- **ResetProperties resets the theme:** reapply the theme after a full reset.
- **Dark mode is not automatic:** choose `THEME_NIGHTFALL_DARK` or `THEME_CYBERPUNK` explicitly.
- **Contrast and color-only meaning:** a theme does not guarantee accessible contrast. Keep labels, values and non-color cues.

## Evidence

- Java `setTheme`, `getTheme` and the six `Apply*Theme` methods (v10.20).
- Theme constants and `NIGHTFALL_*` palette constants in `SithasoMPACharts.java`.
- Gallery modules 055–108.
- `references/complete-api-dictionary.md` for the property types and defaults.
