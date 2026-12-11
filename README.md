# Universal QA Engine — showcase

> This repository describes the project. Its source code is private.

A local-first QA engine that tests **any** project — a folder on your laptop or any GitHub URL — in **any language or
domain**, then hands you an evidence-backed plan: every problem with its location, why it matters, how to fix it and how
to verify the fix, grouped by the single fix that clears the most problems at once.

![Multi-project dashboard](screenshots/dashboard-projects.png)

## What it does

**26 analysis engines** across these areas:

- **Repository intelligence** — classifies web, API, CLI, library, mobile, desktop, robotics/ROS, firmware, ML, data,
  game, native, blockchain and more; finds the stack, routes, tests, entry points, databases, hardware and blockers.
- **Static analysis** — Ruff, ESLint (+security), Cppcheck, ShellCheck, SonarQube, and **Semgrep taint tracking** that
  follows user input source-to-sink across 30+ languages.
- **Secrets & supply chain** — 25 provider rules + Git history, OSV.dev dependency vulnerabilities, Trivy, licence inventory.
- **Build & tests in Docker sandboxes** — Python, Node, Go, Rust, CMake (+ ASan/UBSan), Maven, Gradle, .NET, Ruby, PHP,
  ROS 2, PlatformIO, headless desktop GUI — with **coverage, flaky-test detection and mutation testing**.
- **Database** — migrations on a disposable SQLite/Postgres, schema integrity, FK enforcement.
- **Runtime & API** — starts the app, health-checks it, sends boundary/malformed/injection/concurrent inputs,
  correlates server-log crashes to the code line; **stateful OpenAPI fuzzing** (Schemathesis).
- **Attacker mode** (your apps only) — a threat model, then missing-auth, **IDOR/BOLA across two test users**, JWT
  tampering, rate-limit and enumeration attacks, and nuclei templates.
- **Resilience & SRE** — graceful shutdown, restart recovery, **dependency fault injection** (pause the DB, require a
  prompt error not a hang/crash), health endpoint, secrets/PII in logs.
- **Rendered UI & UX** — real Chrome at desktop/tablet/phone with annotated screenshots; a **condition matrix** (dark
  mode, RTL, 200% zoom, slow network); **content stress**; Firefox/WebKit; axe-core accessibility; keyboard & forms;
  visual regression.
- **Design** — audits the type scale, palette and spacing, and writes design directions rooted in the project's subject.
- **ML / data / LLM** — data leakage, look-ahead, non-determinism, unpinned deps, **prompt-injection**, data sanity.
- **Expert lens** — compares the project with how a senior practitioner in its domain (trading, web, e-commerce, ML,
  robotics) would build it, and lists the controls they would not skip.
- **Clutter finder** — unused code, dependencies, orphan files, stale plans, duplicates, debug leftovers.

## Project kinds

Tell it what the project is and it adapts: **selfmade**, **clone** (compared against the original product — the "missing
vs the original" list), **fork** (vs upstream) or **external** (audit mode for anyone's GitHub repo). The kind and
reference are remembered per project.

## Outputs

`FEEDBACK.md` (prioritised plan + AI hand-off prompt) · `FIX_PLAN.md` (problems grouped by shared fix, with a chart) ·
`CLEANUP.md` · `DESIGN_IDEAS.md` · an offline dashboard · JUnit · SARIF · JSON. A **confidence ladder (0–4)** says when a
project can be trusted — level 4 needs three consecutive clean runs; every report lists what blocks the next level and
what could not be tested.

## Screenshots

| | |
|---|---|
| ![Attacker findings](screenshots/attacker-findings.png) | ![ML project](screenshots/dashboard-ml.png) |
| Attacker mode: weak JWT, missing auth, alg=none, IDOR, no rate limiting | A machine-learning project: data leakage, no seed, no baseline |
| ![Clone report](screenshots/clone-report.png) | ![Annotated defects](screenshots/annotated-desktop-defects.png) |
| A run report (gap profile, findings, trend) | Layout/accessibility defects boxed on the real render |
| ![Clone vs original](screenshots/clone-vs-original-side-by-side.png) | ![Heatmap](screenshots/clone-vs-original-heatmap.png) |
| Clone vs the original product, side by side | Pixel-difference heatmap |

## Safety

Project code runs only in Docker sandboxes with all capabilities dropped, no network during tests and only a disposable
copy mounted. Active attacks run only on a local app or one you explicitly own. Reference sites get passive,
robots-respecting, rate-limited page loads only. Secrets are redacted everywhere.

## Quality of the engine itself

- **63 automated tests**, plus an end-to-end benchmark that plants ~20 defect classes in a sample app and confirms all
  are detected, a vulnerable API fixture that proves the attacker checks (weak JWT, missing auth, IDOR, rate limiting),
  an ML fixture (leakage, prompt injection) and a fragile-UI fixture (breaks only at 200% zoom).
- An opt-in benchmark harness runs the engine against OWASP Juice Shop, DVWA and NodeGoat to measure real detection rate.
