# SithasoMPACharts skill for coding agents

This folder contains a source-grounded agent skill for designing, creating, styling, modifying and auditing native Android charts in B4A with SithasoMPACharts.

## Core objective

The skill is designed to let an AI agent create working chart implementations from a developer's requirements—even when no matching demo exists. The demos are optional reference implementations and API evidence, not mandatory templates.

## Required companion skill

The upstream **B4X skill is a required companion** for B4X development, including B4A, B4i and B4J. It supplies general language, module, lifecycle and platform guidance; this skill supplies SithasoMPACharts-specific APIs and chart guidance. Install both in the same agent environment and load both in the session when using this chart library.

The companion supports multiple B4X targets, but SithasoMPACharts is currently a native Android B4A library. Do not infer B4i or B4J support from the companion skill; verify that the requested chart library supports the target platform.

Install the upstream B4X skill from [`Jerryk133/b4x-skill`](https://github.com/Jerryk133/b4x-skill), specifically its `skills/b4x` package. In Codex, it should be installed as `b4x` under the personal skills directory (normally `$CODEX_HOME/skills/b4x`). Keep both `b4x` and `sithasompacharts` installed. Use `b4x` for general B4X language, module, lifecycle and target-platform rules across B4A/B4i/B4J; use this skill for the SithasoMPACharts API and chart-specific rules. The chart library currently targets native Android B4A.

## Install

This repository keeps the working copy in `skills/`; the packaged copy is `dist/skills/`. Install the package folder in your coding agent's skills directory as `sithasompacharts/`. The entry point is `SKILL.md`, and the `references/`, `evals/`, `agents/` and `tests/` folders must sit beside it. Also install the required `b4x` companion skill described above. Start a new agent session after installing either skill if it is not detected.

## Guided development workflow

For substantial chart tasks, the skill follows six ordered stages:

1. **Environment and project setup** — inspect B4A/library versions, installed XML, dependencies and project structure.
2. **Requirements and rules** — understand the viewer's question, data semantics, units, series, scale, interactions and lifecycle.
3. **Chart design and analytical architecture** — choose chart family, axes, datasets, formatting and mobile layout.
4. **Implementation architecture** — plan B4A view ownership, data flow, initialization, callbacks, updates and cleanup.
5. **Wrapper API and syntax verification** — verify exact signatures and version support; never infer B4A APIs from MPAndroidChart Java APIs.
6. **Quality inspection and validation** — inspect code and, when available, compile, render and exercise runtime behavior.

See references/chart-construction-methodology.md for the full procedure and reusable specification/API-verification templates.

## Operating modes

- **Chart Architect:** translates a business question and data shape into an analytical chart specification.
- **B4A Chart Developer:** implements the specification from first principles using verified wrapper APIs. Existing demos are optional evidence, not a required starting point.
- **Chart Auditor:** checks API use, data integrity, analytical validity, mobile UX, lifecycle and performance.

For a substantial dashboard, the preferred flow is Architect → Developer → Auditor. Small changes do not need all three modes.

## What the skill teaches

- Creating charts independently from natural-language requirements.
- Choosing chart types based on analytical purpose and data shape.
- Using the 133 B4A demo modules (127 chart examples + 6 challenges) as optional reference material.
- Using the DataSet API (`AddDataSet` → `AddLabels` / `AddValues`, plus the typed entry methods) and its update lifecycle.
- Applying themes, axes, radial gauges, animation and touch interactions.
- Building dashboards and mapping API/JSON data into datasets.
- Checking version gates, dependencies and release packaging.
- Auditing misleading visualizations, lifecycle risks and mobile chart usability.

## Evaluation

Two separate behavioral suites are provided:

- evals/evals.json - 16 regression cases for chart choice, DataSet-only API use, chart reuse, analytical integrity and lifecycle safety.
- evals/independent-chart-creation.json — 12 independent creation prompts that prohibit using numbered demos as implementation templates.

Both are evaluation specifications, not evidence that a model passed. Their procedures and scoring rubrics are documented beside each suite. B4A compilation and device testing must be recorded separately.

## Practical independent-creation challenge

A runnable B4A challenge/reference implementation is included in tests/b4a/IndependentEnergyDashboard.b4a, with its prompt, acceptance criteria and manual test procedure in tests/b4a/INDEPENDENT-ENERGY-DASHBOARD.md. It creates a three-chart renewable-energy dashboard without using a numbered demo module as its implementation template. The project compiles with B4ABuilder 14.20 as a debug APK; the user reported it ran well on 2026-11-21 (device/OS details not recorded).

A second blind independent-creation project, tests/b4a/ClinicAppointmentDashboard.b4a, builds a three-chart clinic dashboard (daily appointments, department mix and no-show rate) from a fresh prompt. It compiles with B4ABuilder 14.20 and passed an Android 16/API 36 emulator check: all three charts rendered, scrolling worked, and LogCat was clean. The user also ran the seven-test `ChartSmokeTests` harness and reported a satisfactory pass, including the `ResetProperties` reuse check. The no-show chart uses `ValueAngle = -45` for its dense data labels and an unlabeled target line, because `AddLimitLine` pins its text to `RIGHT_TOP` and that text collided with the last value label. The canonical challenge prompt is in tests/b4a/CLINIC-APPOINTMENT-DASHBOARD.md; the design and build record are in tests/b4a/CLINIC-APPOINTMENT-DASHBOARD-IMPLEMENTATION.md.

## Evaluation runner

The repository-side runner validates both suites, prepares a clean-room workspace with only the skill and API evidence, and statically scans candidate code for the DataSet policy, chart-family/API requirements, unknown wrapper members and reuse handling.

```text
python tools/run_evals.py --validate
python tools/run_evals.py --clean-room scratch/eval-cleanroom --force
python tools/run_evals.py --score-all scratch/eval-cleanroom/submissions
```

The generated 28-case scoring sheet is `evals/scoring-sheet.md`; the protocol is `evals/RUNNER.md`. Static checks are necessary but not sufficient; manual expected behaviors and compile/runtime evidence are recorded separately.

## Blind batch and design prompts

- Blind evaluation batch 01 (dual-axis, realtime, radial KPI): `tests/b4a/BLIND-EVAL-BATCH-01.md`; results in `tests/b4a/BLIND-EVAL-BATCH-01-RESULTS.md`.
- Blind evaluation batch 02 (scatter, bubble, candlestick): `tests/b4a/BLIND-EVAL-BATCH-02.md`; results in `tests/b4a/BLIND-EVAL-BATCH-02-RESULTS.md`.
- Blind evaluation batch 03 (radar, pie integrity, dashboard): `tests/b4a/BLIND-EVAL-BATCH-03.md`; results in `tests/b4a/BLIND-EVAL-BATCH-03-RESULTS.md`.
- Blind evaluation batch 04 (basic line, grouped series, horizontal ranking): `tests/b4a/BLIND-EVAL-BATCH-04.md`; results in `tests/b4a/BLIND-EVAL-BATCH-04-RESULTS.md`.
- Current framework/skill gap analysis: `tests/b4a/SKILLS-GAP-ANALYSIS-2026-11-23.md` (Visual Designer tests excluded by user direction).
- Current Android runtime evidence: `tests/b4a/RUNTIME-VALIDATION-2026-11-23.md`.
- Design-prompt chart process (chart-bearing prompts adapted from a mobile-design example set): `tests/b4a/design-prompts/README.md`. This is a separate design-to-chart exercise, not part of the 28-case behavioral suite.
- First design result (finance donut): `tests/b4a/DESIGN-PROMPT-CHARTS-RESULTS.md`. It compiles and runs; the center-text and custom-legend pitfalls are documented.

## B4X module and syntax reference

`references/b4a-module-structure.md` covers the B4A rules that now gate chart code: both Activity globals blocks, views in `Sub Globals`, `Type` placement, `ScrollView.Initialize` height, initialized collections, reserved words and safe areas. It is adapted from `Jerryk133/b4x-skill` (MIT) and the compiler/runtime evidence from batch 02.

## Source/version scope

The handbook supplied with the repository targets SithasoMPACharts v10.20, B4A 12+ and MPAndroidChart 4.0.1. Always verify the installed library XML and Chart.GetVersion before using version-specific APIs.

The skill does not claim that its examples have been compiled as part of this documentation publication.
