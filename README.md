# JustRH-Lean reproducibility

Independent attempts to reproduce the Lean build and run the Paper 1 audit for [JustRH-Lean](https://github.com/jimjamzola/JustRH-Lean), *An Arithmetic Criterion for the Riemann Hypothesis*. Each report records the pinned revisions, what ran, and what the result establishes.

## Run reports

- [Run 01A: Apple M3 Ultra](justrh-run-01a-m3-ultra-report.md) — 176 of 336 modules passed before a SoC watchdog reset. The trigger is unknown; the audit was not reached.

- [Run 01B: Apple M5 Max](justrh-run-01b-m5-max-report.md): All 336 modules compiled from a clean checkout; both invocations of the Paper 1 checker exited 0.
