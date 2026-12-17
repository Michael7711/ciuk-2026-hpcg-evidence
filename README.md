# CIUK 2026 — HPCG

A benchmark report with reproducible overnight energy calculations from the **October 2026 EPCC Cluster Challenge** on Cirrus. The work progressed from HPCG 3.1 setup and smoke tests through compiler/MPI/OpenMP diagnostics, an autonomous performance-guided campaign, official-duration weak scaling, and later team experiments on reduced active-core counts.

## Competition context

This benchmarking was part of the online rounds. Team Absolute Zero, representing Queen's University Belfast, went on to finish fourth of eight finalist teams at the CIUK 2026 finals in Manchester on 3–4 December 2026, and placed joint first in the Alces MIST Challenge there with 94 out of 100. These are team results; the benchmark claims below are separate.

## Official-duration performance

Michael's CCE 19 reference campaign used **144 MPI ranks × 1 OpenMP thread per node**, local **128×128×136** grids and **320864256 equations/node**:

| Nodes | Slurm job | GFLOP/s | Reported runtime (s) | Weak-scaling efficiency |
|---:|---:|---:|---:|---:|
| 1 | 565006 | 135.094 | 1898.57 | 100% |
| 2 | 566113 | 269.818 | 1857.91 | 99.86% |
| 4 | 569661 | 533.317 | 1879.79 | 98.69% |

All three reports passed the numerical checks and met the controller’s duration and memory rules. Four nodes achieved **3.95×** the one-node throughput. Formal competition acceptance remains unverified.

Rory's later archived **48×1 and 72×1** official-duration measurements were also independently inspected. At one/two nodes, 48×1 produced **129.282 / 259.357 GFLOP/s** and 72×1 **132.179 / 263.227**. All four reports are VALID and exceed 1800 reported seconds with representative memory use. Both two-node benchmarks ran sequentially in allocation **571864**, as steps **`.2` and `.3`**. Rory ran both reduced-core sequences.

## Findings and limits

- A two-job chaining canary and separate GCC 14, AOCC 5 and CCE strict build canaries validated the workflow. The controller completed **nine VALID adaptive diagnostics**, used observed performance to choose subsequent experiments, and stopped when another reservation would not fit. It later completed the fixed 1 → 2 → 4-node sequence unattended.
- The original 288×1 larger diagnostic reached **134.124 GFLOP/s**. The adaptive campaign's best individual 144×1 diagnostic reached **135.342**, versus a repeated 288×1 mean of **134.918**. Its apparent **0.31% improvement is unconfirmed**: the candidate was measured once with about 0.96% fewer equations.
- Throughput and energy efficiency are different objectives. Rory's long-run process-counter estimates were **0.151543 / 0.146420 GFLOP/s/W** for 48 ranks at one/two nodes, and **0.151264 / 0.142137** for 72 ranks. The single-node difference is about 0.18%; the two-node 48-rank estimate is about 3.01% higher. Sparse repeats, workload differences and fixed run order prevent claiming a significant or global optimum.
- The 144×1 campaign used **Slurm wrapper-step average-power estimates**; Rory's reduced-core campaign used **per-node counters around the benchmark process**. Neither measures only HPCG's internal timed interval. Historical whole-job values remain separately labelled; no original efficiency field was overwritten.
- The experiments did not directly demonstrate memory-bandwidth saturation. Observed rank-count dependence supports a hypothesis, not a measured causal explanation.

The author's overnight and official campaigns used **190.16 and 1127.44 actual core-hours**, versus **489.6 and 1478.4 conservative reservation hours**, respectively. These are historical campaign costs, not live team balances or allowances for additional work. The benchmarking phase is closed.

## Documentation and reproducibility

- [Final experiment record](docs/hpcg/experiment_log.md): chronology, original results, energy methods, separate scaling curves, limitations, evidence paths and submission-evidence review.
- [Controller record](docs/hpcg/autotuning-controller.md): inherited framework, selection logic, safeguards, build identities and demonstrated behavior.
- [Overnight analysis script](analysis/hpcg/overnight_energy.py), [raw Slurm data](analysis/hpcg/overnight-20261015-sacct-energy.psv) and [derived estimates](analysis/hpcg/overnight-20261015-energy-estimates.csv).

The shared final-submission archive contains the later team evidence. Its manifest still had unresolved evidence/destination placeholders when reviewed on **17 October 2026**; the detailed EPCC 2026 rubric, presentation completeness and formal acceptance were not certified by this documentation review. The 96-rank teammate point remains report-only. These limitations are explicit in the final record.

## Attribution

Michael's initial/controller/scaling experiments are distinguished from Rory's later reduced-core measurements and other teammate reports. The automation builds on [Rory's CIUK team framework](https://github.com/roryhory/ciuk-2026-epcc), with **AI-assisted coding, scripting, investigation and documentation**; it is not claimed as solely or independently authored from scratch. The [upstream HPCG benchmark](https://github.com/hpcg-benchmark/hpcg) retains its original authorship. The experiment record identifies the archived reports and scripts. The overnight accounting extract and derived estimates are included here.

## Reproduce the overnight energy estimates

Run these commands from the repository root with Python 3.11 or newer.

```sh
python3 -m unittest discover -s tests
python3 analysis/hpcg/overnight_energy.py
```

The tests use local fixtures. The analysis prints the nine overnight estimates from the experiment log and the checked-in Slurm accounting data.

The campaign controller and its cluster settings are described in the [controller record](docs/hpcg/autotuning-controller.md). This evidence repository contains the offline calculations and their inputs. The HPCG benchmark is available from its [upstream source](https://github.com/hpcg-benchmark/hpcg).

## Licence

Michael Cheung's original contributions are available under the [MIT licence](LICENSE). The upstream HPCG benchmark and inherited CIUK team framework retain their own authorship and terms.
