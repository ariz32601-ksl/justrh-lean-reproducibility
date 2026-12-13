# JustRH-Lean Paper 1: Clean M5 Max run (Run 01B)

**Result:** On December 13, 2026, the pinned JustRH-Lean runner compiled all **336 expected project modules** at the pinned math revision, starting with zero project `.olean` files. The runner’s Paper 1 audit and a separate invocation of the same checker both exited **0**.

## Setup

MacBook Pro with Apple M5 Max, 18 logical CPUs and 128 GiB RAM; macOS 26.7.3 (25G342), arm64. Lean was `4.37.0-rc2` (compiler commit `97c12b4b3a30da846df0acb6ea9bedffa21428ea`), with Lake `5.0.0-src+97c12b4`, Elan `4.5.0`, and Python `3.11.9`.

- [Math checkout](https://github.com/jimjamzola/JustRH-Lean/tree/a2961ca27047a5af607afc42a85296b28f3496ce): `a2961ca27047a5af607afc42a85296b28f3496ce`.
- Actual Mathlib checkout: `0c200c9b54fe785fbaeea52be8f47c60245788bc`.
- [Unmodified runner](https://github.com/jimjamzola/JustRH-Lean/blob/288e5cf1ae313f04122e1276fb7ada73cf6c1939/scripts/verify_laptop.py): extracted separately from `288e5cf1ae313f04122e1276fb7ada73cf6c1939` because it is absent from the pinned math checkout. SHA-256: `0c4495a94fd99559f90577aba584413174fab53401f1ad061c59cc67e753c1cb`.
- The runner used `--workers 2` and a run-local `--logs` directory. It printed all four options from `lakefile.toml`. No `LEAN_*` environment overrides were recorded.

## What ran

| Stage | Wall time | Saved evidence |
| --- | ---: | --- |
| `scripts/prepare_upstream.py` | 15.53 s | Hash verification passed for 293 adapted upstream modules and the smooth-weight extract. Command and log writer: `0 0`. |
| `lake exe cache get` | 41.11 s | Downloaded and decompressed all 9,165 requested prebuilt Mathlib archives. Command and log writer: `0 0`. |
| Pinned runner: compilation and internal audit | 731.71 s | All 336 expected module names passed. Runner, timestamp formatter and log writer: `0 0 0`. |
| Separate `lake env lean CheckPaper1.lean` | 2.20 s | Checker and log writer: `0 0`. |

The M5 cache step exercised network delivery for all 9,165 requested archives. By contrast, [Nadiminti’s M1 cache step](https://github.com/jimjamzola/JustRH-Lean/blob/288e5cf1ae313f04122e1276fb7ada73cf6c1939/reproducibility/NADIMINTI_REPORT_2026-12-10.md#4-dependency-preparation-measured) reported “No files to download” and reused local archives. The M5 log does not establish that its machine-wide cache was initially empty. The successful pre-build scan found no project `.olean` files and left an empty `pre_build_project_oleans.txt`. The runner independently counted 336 pending modules (`PASS [1/336]` on the first pass). The 336 distinct named passes matched the expected inventory exactly (`module_completion_diff.txt` was empty), with one log per module. Git status was clean both before and after, and the checker and runner SHA-256 hashes were unchanged. The checker’s SHA-256 was `964ddf017f51aedb686153339ec272eaa63029c61ac1ca2dd7255254270dee1c`.

## Resource observations

The host-wide monitor recorded 355 samples about five seconds apart. The highest sampled aggregate Lean RSS was **7,193.83 MiB (7.03 GiB)** across two processes; the largest single-process sample was **3,727.39 MiB (3.64 GiB)**. Summed RSS can count shared pages twice, and sampling can miss brief peaks. Peak sampled aggregate Lean CPU was 577.2%, about 5.77 logical CPU equivalents: the two-worker setting limits concurrent compiler processes, not their internal threads. Host swap use was zero at every sample. No temperatures were recorded.

Separately, macOS [`/usr/bin/time -l`](https://github.com/apple-oss-distributions/shell_cmds/blob/main/time/time.c#L237-L271) reported a maximum resident set size of **3,961,372,672 bytes (3.69 GiB)** and zero swaps for the timed runner command. This is OS resource accounting for that invocation, not a concurrent two-process total or a measurement tied to a particular Lean PID.

At 176 passes, this run had taken **5 min 20 s**; the [interrupted M3 Ultra run (01A)](https://github.com/ariz32601-ksl/justrh-lean-reproducibility/blob/main/justrh-run-01a-m3-ultra-report.md) reached the same count in **23 min 21 s**. That is about 4.4 times as long on the M3 Ultra to reach the same count. The completed module sets differ at that checkpoint: `MSqOrth` was the M5’s 176th pass. The M3 Ultra started that module but recorded no pass for it; its 176th pass was `MSqDiagB`. These timings do not establish a hardware performance ratio, show that the M3 Ultra was degraded, or explain the earlier reset.

## Scope

[Charan Nadiminti previously reproduced the clean build on an M1](https://github.com/jimjamzola/JustRH-Lean/blob/288e5cf1ae313f04122e1276fb7ada73cf6c1939/reproducibility/NADIMINTI_REPORT_2026-12-10.md) by passing the four project options explicitly. Run 01B completed the build and audit with the unmodified published runner at `288e5cf`, which reads those options directly from `lakefile.toml`. The audit ran [the pinned `CheckPaper1.lean` checks](https://github.com/jimjamzola/JustRH-Lean/blob/a2961ca27047a5af607afc42a85296b28f3496ce/CheckPaper1.lean). The checker tests two theorem signatures and the expected axiom dependencies of 15 declarations covering all 13 numbered results. The Riemann Hypothesis implication still assumes Hypothesis 6.1 (`JustRH.OneShiftArithmetic`). The run does not establish that hypothesis, verify prose-to-Lean correspondence, or establish a minimum RAM requirement. The standalone audit reruns the same checker; it does not constitute a separate mathematical review.

## AI disclosure

AI assistants helped plan the run, develop the checklist and telemetry scripts, interpret and cross-check the logs, and draft and revise this report. I ran the pinned verifier on my own hardware, reviewed the saved logs and the recorded hash and module checks, and decided what to report. This run did not independently assess the proofs or their correspondence to the Lean statements.
