# Universal QA Engine — showcase

> This repository describes the project. Its source code is private.

A local-first QA engine that tests **any** project: a folder on your laptop or any GitHub repository. It covers web,
API, CLI, Python, Node, Go, Rust, C/C++, Java/Kotlin, .NET, ROS 2 robotics, PlatformIO firmware, ML and desktop GUI
projects. The output is an evidence-backed fix plan: every problem with its location, why it matters, how to fix it and
how to verify the fix, grouped by the one fix that removes the most problems at once.

![Multi-project dashboard](screenshots/dashboard-projects.png)

## What makes it different

- **Project kinds.** `selfmade`, `clone`, `fork` and `external`. A *clone* (your rebuild of an existing product) is always
  compared with the original. The report lists the features, navigation and look the original has and yours lacks.
- **Solution groups.** Problems are clustered by their shared fix ("validate input at every boundary", "upgrade
  vulnerable dependencies", "fix responsive layout"). `FIX_PLAN.md` shows the distribution and how many groups remove 60% of all problems.
- **It looks at the real product.** It renders the app in Chrome at desktop, tablet and phone sizes. It finds overflow,
  overlapping controls, clipped text, broken images, contrast and accessibility failures, keyboard traps and silent forms.
  Defects are marked with numbered boxes on screenshots.
- **It attacks the running app.** API calls with boundary, malformed, injection and concurrent inputs. CLI calls with
  boundary values. Server-log crash correlation down to the code line.
- **It tests the tests.** Coverage, flaky-test detection and **mutation testing**: small bugs are injected and every one
  the tests miss is reported.
- **Confidence ladder.** Five levels with explicit conditions. "Trusted" needs three consecutive clean runs. Untested
  areas are always listed; nothing blocked is ever reported as passed.
- **Safe by design.** Project code only runs in Docker sandboxes with all capabilities dropped, no network during tests,
  and only a disposable copy of the project mounted. Secrets are redacted everywhere.

## Engines it orchestrates

SonarQube Community Build · Grafana k6 · TestZeus Hercules v2 · Playwright + Chrome · axe-core · Ruff · ESLint
(+security, react-hooks) · Cppcheck · ASan/UBSan · OSV.dev · Trivy · pytest-cov · its own mutation, fuzz, API, CLI,
database and visual-audit engines.

## Screenshots

| | |
|---|---|
| ![All problems](screenshots/dashboard-all-problems.png) | ![Run report](screenshots/run-report.png) |
| Every problem from every engine, filterable by solution group and severity | Per-run dashboard: gap profile, trend, findings |
| ![Annotated defects](screenshots/annotated-desktop-defects.png) | ![Phone](screenshots/annotated-mobile-defects.png) |
| Layout and accessibility defects boxed on the real render | The same page on a phone |
| ![Clone vs original](screenshots/clone-vs-original-side-by-side.png) | ![Heatmap](screenshots/clone-vs-original-heatmap.png) |
| Clone vs original, side by side | Pixel-difference heatmap |

## Architecture

```
repo path / GitHub URL ──► acquire (sanitised disposable copy, code-first budget)
                       ──► repository intelligence (stack, routes, tests, entry points, DB, hardware, blockers)
                       ──► test plan (applicable / blocked-with-reason per check)
                       ──► adapters in Docker sandboxes ──► static · dependencies · build & tests · coverage · mutation
                                                          ──► runtime · API · CLI · visual · load · AI journeys · parity
                       ──► triage (dedupe, severity in context) ──► solution groups ──► confidence ladder
                       ──► FEEDBACK.md · FIX_PLAN.md · report.html · dashboard · JUnit · SARIF · JSON
```

## Test results (engine self-tests)

- **56 automated tests pass**, covering analyser, sandbox safety, redaction, parsers, triage, history, clusters and ladder.
  Also an end-to-end benchmark.
- **Acceptance benchmark:** a seeded web app with 20 deliberately planted defect classes across code, API, database, UI,
  CLI and dependencies. **All 20 are detected** on every run.

| Fixture | Planted problems | Engine result |
|---|---|---|
| Web app (Python) | SQL injection, exposed `.env`, API crashes, broken migration, non-unique emails, mobile overflow, overlapping buttons, JS exception, failing test, CLI crash, vulnerable dependency… | all detected; 87 findings in 17 solution groups |
| C++ / CMake | off-by-one read, buffer overflow | ASan/UBSan + Cppcheck catch both (the normal test run passes) |
| Python library with weak tests | tests pass but miss boundaries | mutation score 25%, low coverage, every surviving mutant located |
| Node / Express API | crash on missing user, crash on bad body, `eval` of input, failing test | all detected |
| Go CLI | failing test | detected |
| ROS 2, ML, firmware, Android | robotics/ML/embedded/mobile classification, hardware blockers, debuggable manifest, hard-coded Wi-Fi password | all detected |
