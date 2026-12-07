# ⚡ SithasoMPACharts-Skills

> **Supercharge Claude Code, Antigravity, OpenCode, Codex & AI Coding Agents to build 100% native B4A (Android) charts with SithasoMPACharts.**

[![B4X Forum Thread](https://img.shields.io/badge/B4X_Forum-Thread_#172242-007ACC?style=flat&logo=android)](https://www.b4x.com/android/forum/threads/sithasompacharts-a-mpandroidchart-4-wrap.172242/)
[![AI Coding Skills](https://img.shields.io/badge/AI_Skills-Write_Up_#172692-purple.svg)](https://www.b4x.com/android/forum/threads/how-i-built-and-tested-ai-coding-skills-for-sithasompacharts.172692/)
[![Library Version](https://img.shields.io/badge/SithasoMPACharts-v10.20-blue.svg)](https://github.com/Mashiane/SithasoMPACharts)
[![Chart Types](https://img.shields.io/badge/Chart_Types-11_Types-brightgreen.svg)](https://github.com/Mashiane/SithasoMPACharts)
[![Demo Pack](https://img.shields.io/badge/Demo_Pack-133_Examples-orange.svg)](https://github.com/Mashiane/SithasoMPACharts/tree/main/demo)

---

## 📖 Overview

**`SithasoMPACharts-Skills`** is the source-grounded AI coding-agent skill package for **[SithasoMPACharts](https://github.com/Mashiane/SithasoMPACharts)** (`v10.20`), the native Android MPAndroidChart `4.0.1` wrapper for **B4A** (Basic4android). It guides agents through chart selection, DataSet API construction, styling, interactivity, dashboard layout, API verification against the installed library XML, compilation, and Android runtime inspection.

The skill enables an AI agent to design and build working B4A charts from natural-language requirements—even when no matching demo exists. The 133 demo modules (127 chart examples plus 6 chapter challenges) in the parent repository serve as optional reference evidence, not mandatory templates.

---

## 🧭 Failure Modes and Guardrails

| Dimension                      | Generic LLM (Without Skill) ❌                                                                      | With `SithasoMPACharts-Skills` ✅                                                                                                                                             |
| :----------------------------- | :-------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Data API**             | Invents JSON payloads or removed `SetData` / `SetSeries` / `SetOption` calls.                 | Uses the **DataSet API** exclusively (`BeginUpdate` → `AddDataSet` → `AddLabels` / `AddValues` / typed entries → `EndUpdate`).                               |
| **Chart Reuse**          | Re-initializes views, adds duplicate charts, or leaks stale series/limit lines.                     | Calls `Chart.ResetProperties` before reusing a chart instance across types or configurations.                                                                                 |
| **API Accuracy**         | Guesses MPAndroidChart Java method names that do not exist in B4A.                                  | Verifies every property, constant, method, and event against `references/complete-api-dictionary.md` and the installed `SithasoMPACharts.xml`.                              |
| **B4A Structure & JARs** | Omits `#AdditionalJar` directives, puts views in `Process_Globals`, or uses VB.NET/Java syntax. | Enforces B4A module rules (`Sub Process_Globals` + `Sub Globals`), `#AdditionalJar: mpChartLib` / `kotlin-stdlib-2.0.21`, and runnable project output.                  |
| **Visual & Mobile UX**   | Overlaps system bars, clips titles/subtitles, or renders unreadable dense ticks and tiny bubbles.   | Measures safe insets, falls back to a B4A `Label` header when needed, checks `NormalizeBubbleSize` / `ForceLabels`, and verifies screenshots + `AndroidRuntime` LogCat. |

---

## 🎭 Guided Workflow & Operating Modes

For substantial chart and dashboard tasks, the skill follows six ordered stages (`references/chart-construction-methodology.md`):

1. **Environment and project setup** — inspect B4A/library versions, installed XML, `#AdditionalJar` dependencies, and project structure.
2. **Requirements and rules** — capture the analytical question, units, series, scale, interactions, and lifecycle constraints.
3. **Chart design and analytical architecture** — choose chart family, axes, datasets, formatting, and mobile layout.
4. **Implementation architecture** — plan B4A view ownership, data flow, initialization, callbacks, updates, and cleanup.
5. **Wrapper API and syntax verification** — verify exact B4A signatures and version gates; never infer from raw MPAndroidChart Java.
6. **Quality inspection and validation** — review code and, when available, compile, launch on device/emulator, inspect LogCat, and review screenshots.

### Operating Modes (`references/modes/`)

| Mode                          | File                                        | Role                                                                                      |
| :---------------------------- | :------------------------------------------ | :---------------------------------------------------------------------------------------- |
| **Chart Architect**     | `references/modes/chart-architect.md`     | Translates a business question and data shape into an analytical chart specification.     |
| **B4A Chart Developer** | `references/modes/b4a-chart-developer.md` | Implements the specification from first principles using verified wrapper APIs.           |
| **Chart Auditor**       | `references/modes/chart-auditor.md`       | Audits API conformance, data integrity, mobile layout, lifecycle safety, and performance. |

---

## 💻 System & Toolchain Requirements

* **Target Platform:** Native Android APKs built with **B4A 12+** (`SithasoMPACharts` targets B4A/Android only; do not infer B4i or B4J support).
* **Prerequisite Companion Skill (Required):**
  * **[`Jerryk133/b4x-skill`](https://github.com/Jerryk133/b4x-skill)** (`b4x`) — provides foundational B4X language semantics, module/view lifecycle, Resumable Subs (`Sleep` / `Wait For`), and platform rules. Keep both `b4x` and `sithasompacharts` installed in the same agent environment.
* **Required B4A Setup (`v10.20`):**
  * `SithasoMPACharts.jar`, `SithasoMPACharts.xml`, `mpChartLib.jar`, and `kotlin-stdlib-2.0.21.jar` in your B4A Additional Libraries folder.
  * `#AdditionalJar: mpChartLib` and `#AdditionalJar: kotlin-stdlib-2.0.21` in `Main`.
* **Optional Verification Tooling:** Android SDK (`adb`), `B4ABuilder.exe`, and Python 3 (for running the evaluation harness in the parent source repository).

---

## 🚀 Quick Start & Installation

Install the prerequisite **`b4x`** companion skill and **`SithasoMPACharts-Skills`**. Start a new agent session after installing if the skill is not detected immediately.

### 1. Install via Claude Code Plugin Marketplace (Recommended)

```bash
# Step 1: Install prerequisite core B4X language & framework skill
/plugin marketplace add Jerryk133/b4x-skill
/plugin install b4x@b4x-marketplace

# Step 2: Register the SithasoMPACharts Skills marketplace source
/plugin marketplace add Mashiane/SithasoMPACharts-Skills

# Step 3: Install the SithasoMPACharts skills suite
/plugin install sithasompacharts-skills@sithasompacharts-skills
```

---

### 2. Install via `skills` CLI (Claude Code, Antigravity, Codex, OpenCode, Cursor, etc.)

```bash
# Install prerequisite B4X companion skill
npx skills add Jerryk133/b4x-skill --skill b4x -g

# Install SithasoMPACharts skill globally
npx skills add Mashiane/SithasoMPACharts-Skills --skill sithasompacharts -g
```

---

### 3. Manual Installation (Project-Level or Global)

#### Option A: Plugin Directory (Claude Code / Antigravity)

```bash
# Current workspace / project (Claude Code):
git clone https://github.com/Mashiane/SithasoMPACharts-Skills.git .claude/plugins/sithasompacharts-skills

# Global for Claude Code:
git clone https://github.com/Mashiane/SithasoMPACharts-Skills.git ~/.claude/plugins/sithasompacharts-skills

# Global for Antigravity / Gemini:
git clone https://github.com/Mashiane/SithasoMPACharts-Skills.git ~/.gemini/config/plugins/sithasompacharts-skills
```

#### Option B: Direct Skill Folder Copy (`skills/`)

Copy the `skills/` folder from this repository as `sithasompacharts/` into your agent's skills directory:

| AI Agent                       | Project-Level Path                     | Global User Path                                                                 |
| :----------------------------- | :------------------------------------- | :------------------------------------------------------------------------------- |
| **Claude Code**          | `.claude/skills/sithasompacharts/`   | `~/.claude/skills/sithasompacharts/`                                           |
| **Antigravity / Gemini** | `.agents/skills/sithasompacharts/`   | `~/.agents/skills/sithasompacharts/`                                           |
| **OpenAI Codex**         | `.agents/skills/sithasompacharts/`   | `$CODEX_HOME/skills/sithasompacharts/` (`~/.codex/skills/sithasompacharts/`) |
| **OpenCode**             | `.opencode/skills/sithasompacharts/` | `~/.config/opencode/skills/sithasompacharts/`                                  |

---

## ⚡ Practical Walkthrough: From Prompt to Native B4A Chart

### 1. Developer Prompt

> *"Create a B4A line chart tracking Jan–Jun monthly electricity usage in kWh with bottom X labels, clean styling, and no overlapping point labels."*

### 2. Reference-Grounded B4A Implementation (`sithasompacharts`)

The agent verifies `SithasoMPACharts` `v10.20` defaults (`ChartType` defaults to `CHART_LINE`; `XAxisPosition` defaults to `XAXIS_TOP`; `DrawValues` defaults to `True`), declares the required `#AdditionalJar` directives in `Main`, and builds the chart using the DataSet API:

```basic
' In Main.b4a Project Attributes:
'   #AdditionalJar: mpChartLib
'   #AdditionalJar: kotlin-stdlib-2.0.21

Chart.BeginUpdate
Chart.XAxisPosition = Chart.XAXIS_BOTTOM
Chart.DrawValues = False
Chart.YTitle = "kWh"
Chart.LineWidth = 3
Chart.DrawXGrid = False
Chart.AxisMinimum = 0
Chart.AxisMaximum = 600
Chart.AvoidFirstLastClipping = True

Dim HomeUse As Int = Chart.AddDataSet("Home use", Colors.RGB(35, 103, 116))
Chart.AddLabels(Array As String("Jan", "Feb", "Mar", "Apr", "May", "Jun"))
Chart.AddValues(HomeUse, Array As Double(426, 398, 411, 452, 481, 459))
Chart.EndUpdate
```

---

## 📂 Repository Directory Structure

```text
sithasompacharts-skills/
├── .claude-plugin/
│   ├── marketplace.json                      # Claude Code marketplace manifest
│   └── plugin.json                           # Claude Code plugin manifest
├── plugin.json                               # Plugin metadata
├── README.md                                 # Installation & skill overview
└── skills/
    ├── SKILL.md                              # Master entry point & DataSet-only rules
    ├── agents/
    │   └── openai.yaml                       # Codex / OpenAI agent metadata
    └── references/
        ├── axes-and-formatting.md            # X/Y axes, limit lines, prefixes & labels
        ├── b4a-module-structure.md           # B4A Globals, Types, Views & safe-area rules
        ├── chart-construction-methodology.md # 6-stage workflow & verification templates
        ├── chart-craft-and-anti-slop.md      # Creative brief, DaisyUIKit embedding, default traps & 0–4 gate
        ├── chart-selection.md                # Choosing among the 11 chart types
        ├── charting-skills-research.md       # Design principles & visual integrity notes
        ├── complete-api-dictionary.md        # Full 250 designer props, 684 methods, 131 constants
        ├── dataset-api-cookbook.md           # DataSet recipes across all chart families
        ├── example-index.md                  # Index of the 133 demo & challenge modules
        ├── handbook-api-catalog.md           # Concise API catalog aligned with the book
        ├── interactions.md                   # Zoom, pan, markers, animations & touch events
        ├── production-workflows.md           # Dashboards, API mapping, ProGuard & export
        ├── professional-chart-review.md      # Pre-ship & visual QA review checklist
        ├── radial-and-gauges.md              # Pie, donut, polar area, radar & radial rings
        ├── themes.md                         # All 7 built-in themes & override ordering
        ├── troubleshooting.md                # Common build, layout & runtime fixes
        ├── verified-api-patterns.md          # Verified wrapper patterns & version gates
        └── modes/
            ├── chart-architect.md            # Analytical specification mode
            ├── b4a-chart-developer.md        # First-principles B4A implementation mode
            └── chart-auditor.md              # Conformance & visual audit mode
```

---

## 🧪 Evaluation & Verification (Parent Authoring Repo)

In the [parent authoring repository](https://github.com/Mashiane/SithasoMPACharts), two behavioral suites and static gates validate skill guidance against `SithasoMPACharts` `v10.20`:

* **`evals/evals.json`** — `16` regression cases covering chart choice, DataSet-only API usage, `ResetProperties` reuse, analytical integrity, and lifecycle safety.
* **`evals/independent-chart-creation.json`** — `12` independent creation prompts prohibiting numbered demos as templates (all `12` runnable B4A test projects verified against `v10.20` on `emulator-5554` with `0` `AndroidRuntime` LogCat errors).

```bash
python tools/run_evals.py --validate
python tools/check_skill_api.py
python tools/check_redundant_defaults.py
```

---

## 🔗 Related Content

* **[SithasoMPACharts-Skills (This Repository)](https://github.com/Mashiane/SithasoMPACharts-Skills)** — Dedicated AI coding-agent skill repository
* **[SithasoMPACharts (Parent Repository)](https://github.com/Mashiane/SithasoMPACharts)** — Demo app (`133` examples), developer guide (`PDF`/`EPUB`/`DOCX`), and 12 skill test projects
* **[B4X Forum Thread: SithasoMPACharts](https://www.b4x.com/android/forum/threads/sithasompacharts-a-mpandroidchart-4-wrap.172242/)**
* **[B4X Forum Write-Up: How I Built and Tested AI Coding Skills for SithasoMPACharts](https://www.b4x.com/android/forum/threads/how-i-built-and-tested-ai-coding-skills-for-sithasompacharts.172692/)**
* **[Jerryk133/b4x-skill (Required Prerequisite)](https://github.com/Jerryk133/b4x-skill)** — Foundational B4X skill for AI coding agents
* **[Mashiane/Sithaso-B4XDaisy-UIKit---Native-Android-Components-inspired-by-DaisyUI](https://github.com/Mashiane/Sithaso-B4XDaisy-UIKit---Native-Android-Components-inspired-by-DaisyUI)** — Native Android B4A UI component library inspired by DaisyUI
* **[Mashiane/B4XDaisyUIKit-Skills](https://github.com/Mashiane/B4XDaisyUIKit-Skills)** — Companion B4A native UI skill suite

---

## 📄 Credits & License

* **Author:** Anele Mbanga (Mashy) / [Mashiane](https://github.com/Mashiane)
* **MPAndroidChart (`4.0.1`):** Developed by Philipp Jahoda and contributors ([Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0)).
