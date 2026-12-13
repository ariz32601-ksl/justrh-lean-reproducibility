# JustRH-Lean Paper 1: Interrupted M3 Ultra run (Run 01A)

**Result:** The build log records 176 distinct module passes out of 336 pending. The Mac restarted, and macOS logged a SoC watchdog reset. The trigger is unknown. The Paper 1 audit was not reached.

## Setup

On December 12, 2026, I used a fresh Git clone at math commit `a2961ca27047a5af607afc42a85296b28f3496ce` on an Apple M3 Ultra Mac Studio (32 logical CPUs, 256 GiB RAM), running macOS 26.3 (25D125) and Lean 4.37.0-rc2. The Mathlib pin was `0c200c9b54fe785fbaeea52be8f47c60245788bc`, as recorded in the manifest and Lake checkout log. The unmodified `scripts/verify_laptop.py` runner was extracted separately from `288e5cf1ae313f04122e1276fb7ada73cf6c1939` because it is not present at the pinned math commit. Its SHA-256 was `0c4495a94fd99559f90577aba584413174fab53401f1ad061c59cc67e753c1cb`. I used `--workers 2` and run-local module logs. The pre-run environment record showed no `LEAN_*` overrides. The runner printed all four project Lean options.

Source preparation verified 293 adapted upstream modules and the smooth-weight extract (18.75 s, exit 0). The dependency/cache command downloaded and decompressed all 9,165 requested prebuilt Mathlib archives (100.58 s for the full command, exit 0; no misses reported). This demonstrates network delivery for the requested set, not that the machine-wide cache was initially empty. [Nadiminti’s M1 run](https://github.com/jimjamzola/JustRH-Lean/blob/288e5cf1ae313f04122e1276fb7ada73cf6c1939/reproducibility/NADIMINTI_REPORT_2026-12-10.md) reused local archives.

## What the logs show

The runner reported 336 pending modules at launch. At 23:02:51 UTC, 23 min 21 s after launch, the saved build log reached **176 distinct module passes**. Within `JustRHLean.Upstream.Formalism.GL3MeanSquares.GenusMeanAsymptotics.JacobiCharacterSums`, `MSqOrth` and `MSqPairs` had started but had no recorded completion. Neither module has a recorded failure. No final verifier exit status or Paper 1 audit result was recorded.

The next boot was at 23:03:20 UTC. The macOS diagnostic report recorded an unexpected SoC watchdog reset and had no usable stack snapshot. The last monitor sample was at 23:02:50 UTC, about 30 seconds before boot. It recorded zero swap and **4,717 MiB (4.61 GiB)** of aggregate Lean RSS across two processes (**3,403 MiB** for the larger process). These were host-wide Lean readings from one sample, not peaks.

Aggregate Lean CPU in the final eight samples ranged from 186.0% to 482.7%; the last sample was **200.1%**, about two core equivalents on this 32-logical-CPU host. The samples show neither sustained memory exhaustion nor all-core CPU use by Lean. They do not measure thread count or contention and do not cover the final gap before boot.

[Lean issue #13767](https://github.com/leanprover/lean4/issues/13767) reports the same watchdog message on another M3 Ultra with a different project and toolchain. The matching message does not establish a shared trigger. This run does not establish a clean reproduction, an audit outcome, or a hardware performance comparison.

## AI disclosure

AI disclosure. AI assistants helped plan the run, develop the checklist and telemetry scripts, interpret and cross-check the logs, and draft and revise this report. I ran the pinned verifier on my own hardware, reviewed the saved logs and macOS diagnostics, and decided what to report. The build did not reach the Paper 1 audit. This run did not independently assess the proofs or their correspondence to the Lean statements.
