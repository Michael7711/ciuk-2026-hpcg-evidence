# CIUK 2026 EPCC HPCG — final experimental record

**Benchmarking phase complete; final documentation review: 17 October 2026.** This record separates completed diagnostics, official-duration measurements, independently inspected evidence and results available only as team reports. It is not a claim of formal competition acceptance. No new benchmark or submission is proposed here.

## Project objectives and hardware

The HPCG work investigated maximum throughput, energy-efficiency estimates, MPI/OpenMP placement, reduced active-core counts and weak scaling on Cirrus. These are distinct questions: the highest GFLOP/s result need not maximise GFLOP/s/W, and a configuration performing well on one node need not be best at another size.

| Component | Experimental platform |
|---|---|
| Benchmark | HPCG 3.1 reference implementation |
| Compute node | Two AMD EPYC 9825 processors; 288 physical cores; SMT available, physical-core layouts used |
| Topology | Two sockets, eight NUMA domains and 24 twelve-core CCDs |
| Memory | Standard nodes advertised as 768 GB DDR5; Slurm `RealMemory=744768 MiB` |
| Memory rule used by the controller | At least one quarter of configured nominal **768 GiB**, or **206.158 GB/node** of reported data; an explicit conservative interpretation |
| Main build | CCE 19.0.0, Cray `CC`, Cray MPICH 8.1.32, `-O3 -ffast-math -fopenmp` |

The [Cirrus hardware documentation](https://docs.cirrus.ac.uk/user-guide/hardware/) describes the node architecture. Its advertised GB capacity and the controller's GiB configuration are not silently treated as identical units. All seven independently inspected official-duration reports exceed the controller's more conservative memory threshold.

### Attribution and evidence status

**Michael Cheung** conducted the initial pipeline/layout/compiler experiments, adaptive diagnostic campaign and 144×1 official-duration sequence. **Rory Horder** conducted the later reduced-core campaign. Other teammate measurements are attributed separately. The shared submission manifest identifies these archive owners; verifying Rory's reports does not make those experiments Michael's work.

The automation derives from [Rory's existing CIUK team framework](https://github.com/roryhory/ciuk-2026-epcc) and was extended with AI assistance for code, Slurm scripting, debugging, investigation and documentation. It is not claimed as an independently implemented framework or solely authored from scratch. AI use was also disclosed in the historical self-reflection in the earlier learning reflection; exact authorship of individual code sections is not inferred here. HPCG itself is the [upstream benchmark](https://github.com/hpcg-benchmark/hpcg).

The October evidence review examined **27 HPCG summaries** in the local Cirrus backup and **nine** in Rory's shared archive, plus configurations, result tables, counter snapshots and scripts. A read-only `sacct` query reconciled **38 identified allocations and 164 allocation/step records**. Successful process exit and numerical validity are distinguished: an allocation can finish successfully while an individual benchmark step fails. Evidence locations and residual gaps are listed at the end.

## Experimental methodology

- Local grid dimensions are **per MPI rank**. Equations per node are `ranks_per_node × nx × ny × nz`; total equations multiply by node count. Active-core counts below refer to the configured rank/thread layout, not a measurement that all other system activity ceased.
- Layout comparisons adjusted local grids to keep total volume approximately comparable. Actual equation counts, memory and durations are retained; approximate matching is not an identical-workload experiment.
- Short runs diagnosed build, validation, placement and selection behavior. They do not qualify as final-duration results, and tiny/cache-resident problems are not comparable to representative memory workloads.
- The [HPCG FAQ](https://hpcg-benchmark.org/faq/) requires at least **1800 seconds reported in the output**, and a sufficiently large problem occupying at least one quarter of main memory. A requested duration or `kind=final` alone does not prove eligibility.
- For independently inspected long runs, the review checked `VALID`, four passed V&V tests, ranks/threads/grid, reported runtime, memory and successful benchmark-step completion. The author's controller additionally recorded its own eligibility decision. These checks do not certify organiser acceptance.
- Builds remain separately identified. Repeated measurements are reported as means and sample standard deviations where available; isolated maxima and small differences are not treated as statistically significant.
- Power and GFLOP/s/W retain their original measurement intervals. Whole-job, Slurm-step and per-node process-counter measurements are analysed separately in [Energy-efficiency analysis](#energy-efficiency-analysis).

### Chronological progression

| Date | Stage | Outcome |
|---|---|---|
| 14 October | Build, two-rank smoke test and automated pipeline | Working reference executable and parsed VALID output |
| 14–15 October | MPI/OpenMP and larger-memory comparisons | Representative one-node workloads established |
| 15 October, early morning | Chaining and isolated compiler canaries | Successor submission and alternative builds validated |
| 15 October, 02:30–03:10 BST | Nine adaptive diagnostics | Measured compiler/layout selection, limited repeats and a reservation-limit stop |
| 15 October, 18:42–20:23 BST | Fixed 144×1 1 → 2 → 4-node sequence | Three VALID official-duration reports and completed accounting archive |
| 16 October | Rory's reduced-core diagnostics and long runs | 24/48/72-rank sweep, same-node comparison, then 48/72-rank one- and two-node measurements |

## Initial setup and baseline

### Experiments 1–2: build, smoke test and pipeline — 14 October

Two GCC-specific vectorisation flags were removed because the active CCE compiler did not support them. The working reference used `-O3 -ffast-math -fopenmp`.

| Stage / job | Nodes | MPI × threads | Local grid | Requested time (s) | Reported HPCG time (s) | GFLOP/s | Data memory (GB) |
|---|---:|---|---|---:|---:|---:|---:|
| Initial smoke / 558111 | 1 | 2×1 | 16×16×16 | 60 | 58.7928 | 8.11988 | 0.00589974 |
| Automated pipeline / 558365 | 1 | 288×1 | 16×16×16 | 60 | 57.5469 | 546.025 | 0.848232 |

Both original reports are VALID with four passed checks, and both allocations are COMPLETED. The smoke test contained 8192 equations (global 32×16×16) and elapsed 63 allocation seconds. The pipeline used an exclusive node, elapsed 75 s and recorded **61830 J whole-job energy**. Its larger rating reflects a different, very small workload; it is not evidence of representative HPCG throughput or a controlled strong-scaling speedup.

### Experiment 3: MPI/OpenMP comparison — 14–15 October

Each case configured 288 active physical cores and requested 60 benchmark seconds. All original summaries are VALID; all allocations completed. Local dimensions were adjusted to approximately match problem volume.

| MPI ranks × threads | Local grid | Job | Reported time (s) | GFLOP/s | Data memory (GB) |
|---|---|---:|---:|---:|---:|
| 288×1 | 64×64×64 | 558489 | 61.8993 | 135.996 | 54.0342 |
| 144×2 | 80×80×80 | 558502 | 80.4712 | 136.042 | 52.7525 |
| 72×4 | 96×104×104 | 558503 | 62.4934 | 132.809 | 53.4782 |
| 48×6 | 112×112×128 | 558506 | 65.0987 | 131.060 | 55.1241 |
| 24×12 | 144×144×152 | 558512 | 65.6377 | 105.580 | 54.0961 |

Pure MPI and two-thread MPI were close in these samples; larger thread counts were slower. The earlier four-thread binding/utilisation check reported disjoint assignments and **274.9 cores** during its sampled interval; that historical sample is not a whole-run utilisation or bandwidth measurement. Workloads differed slightly and no repeated controlled sweep established a significant ranking.

### Experiment 4: representative larger problems — 15 October

The original larger baseline and two additional archived hybrid runs all requested 120 seconds, used one exclusive node and passed numerical validation. These additional archived results are retained alongside the previously documented baseline.

| Layout | Local grid | Job | Reported time (s) | GFLOP/s | Data memory (GB) |
|---|---|---:|---:|---:|---:|
| 288×1 | 104×104×104 | 558521 | 134.952 | 134.124 | 231.733 |
| 144×2 | 128×128×136 | 558527 | 134.059 | 133.562 | 229.477 |
| 72×4 | 160×168×168 | 558532 | 138.711 | 130.404 | 232.501 |

The baseline contained **323960832 equations**, elapsed **262 allocation seconds**, and recorded **273150 J whole-job energy**. It established a representative workload but was below 1800 reported seconds. All three original directories are in `autotune_runs/`; raw reports, `config.json`, provenance and historical energy values remain unchanged.

## Automated benchmark controller

### Experiment 5: chaining canary — 15 October

The initial **41 automated tests passed on Cirrus**, as recorded at the time. Jobs **558642 → 558643** tested one experiment per allocation, numerical validation, result recording, successor submission and stopping at two trials. Both used one exclusive node, CCE reference, 288×1, local 16³ and 10 requested seconds: **1179648 equations** and approximately **0.848223 GB** of data.

| Job | Reported benchmark time (s) | GFLOP/s | Whole-job elapsed (s) | Whole-job energy (J) | Validation |
|---|---:|---:|---:|---:|---|
| 558642 | 9.56027 | 540.266 | 30 | 15562 | VALID; four V&V checks PASSED |
| 558643 | 9.61757 | 545.903 | 29 | 15544 | VALID; four V&V checks PASSED |

Both allocations completed; the first log records submission of 558643 and the second `stopped: max_trials`. The ledger retained **19.2 reserved core-hours under a 20-hour cap**. These tiny runs tested mechanics, not final performance.

### Experiment 6: compiler build canaries — 15 October

Each recipe built an isolated executable and ran 144×2, local 16³, on one node for 10 requested seconds (**589824 equations**). Every allocation completed and every report passed all four checks.

| Compiler/build | Job | Flags | Benchmark time (s) | GFLOP/s | Data memory (GB) | Validation |
|---|---|---|---:|---:|---:|---|
| GCC 14.2.1 / `gnu14-fast` | 558644 | `-O3 -ffast-math -fopenmp` | 9.72941 | 338.679 | 0.424116 | VALID; four V&V checks PASSED |
| AOCC 5 / `aocc5-fast` | 558647 | `-O3 -ffast-math -fopenmp` | 9.79473 | 305.642 | 0.424115 | VALID; four V&V checks PASSED |
| CCE 19 / `cce19-strict` | 558649 | `-O3 -fopenmp` | 10.2012 | 278.527 | 0.424115 | VALID; four V&V checks PASSED |

| Job | Whole-job elapsed (s) | Slurm whole-job energy (J) | Campaign directory |
|---|---:|---:|---|
| 558644 | 26 | 15015 | `campaign-gnu-01` |
| 558647 | 48 | 21286 | `campaign-aocc-01` |
| 558649 | 28 | 15501 | `campaign-cce-strict-01` |

AOCC 5 uses a clang 17.0.6 front end. CCE “strict” means the recipe omitted `-ffast-math`, not that every floating-point optimisation was disabled. Builds used Cray `CC` and MPICH 8.1.32. Each one-trial campaign stopped at `max_trials`, retaining **57.6 reserved core-hours under a 60-hour cap**, including possible compile time. These small problems do not establish the best compiler for representative HPCG.

### Controller design and demonstrated behaviour

The dedicated controller reused the team's configuration, job rendering and result parsing. It screened matching compiler anchors, used observed performance and repeats to choose nearby layouts, kept build identities separate, and used a conservative ledger to admit work. It did **not** run the generic framework's GP model as the HPCG selection method. No advanced ML claim is made.

The initial adaptive cap was **500 core-hours**. Full exclusive-node reservations included builds, setup, runtime, controller margin and Slurm rounding. Intent was persisted under a lock before submission; ambiguous submissions remained charged rather than retried. Invalid output and unexpected failures stopped progression. The fixed final sequence used a separate **1500-hour cap**, required the full costs of all remaining scales to fit before admission and did not repeat smaller node counts instead of covering larger ones.

The expanded **58-test suite passed on Cirrus according to the team's record**; retained local test output supports a 58-test local pass, but a retained expanded-suite Cirrus console log was not located. Successful real chains demonstrate normal operation; deliberate live crash, deadline and lock-contention paths were not all exercised. No tests or benchmarks were rerun as part of this documentation finalisation. The [controller record](autotuning-controller.md) preserves implementation and provenance details without an active launch procedure.

## Optimisation experiments: adaptive diagnostics — 15 October

### Experiment 7: campaign design

The completed campaign ran **02:30:45–03:10:28 BST** in `campaign-overnight-20261015-01`. It used one exclusive node, 120 requested seconds, a performance objective, **323960832 equations/node** with **2.5% volume tolerance**, four builds, threads 1/2/4/6/12 and CPU fill fractions 1, 0.5 and 0.25. There were 36 candidates, at most 12 trials and at most two repeats per candidate; repeat opportunities occurred every four trials with a provisional 2% close band. Intel remained disabled.

### All nine diagnostic measurements

All allocations completed. Every report is VALID with four passed checks; none meets official duration.

| Trial / job | Build | MPI ranks × threads | Local grid | GFLOP/s | Reported benchmark time (s) | Data memory (GB) |
|---|---|---|---|---:|---:|---:|
| 1 / 558650 | CCE reference | 288×1 | 104×104×104 | 134.942 | 134.134 | 231.733 |
| 2 / 558651 | CCE strict | 288×1 | 104×104×104 | 132.918 | 136.184 | 231.733 |
| 3 / 558653 | GCC 14 | 288×1 | 104×104×104 | 134.293 | 134.776 | 231.733 |
| 4 / 558654 | AOCC 5 | 288×1 | 104×104×104 | 133.793 | 135.289 | 231.733 |
| 5 / 558656 | CCE reference, repeat | 288×1 | 104×104×104 | 134.894 | 134.185 | 231.733 |
| 6 / 558657 | CCE reference | 144×1 | 128×128×136 | **135.342** | 132.209 | 229.477 |
| 7 / 558658 | CCE reference | 144×2 | 128×128×136 | 134.188 | 133.449 | 229.477 |
| 8 / 558659 | CCE reference | 72×1 | 152×168×176 | 131.806 | 136.346 | 231.395 |
| 9 / 558660 | GCC 14, repeat | 288×1 | 104×104×104 | 133.809 | 135.266 | 231.733 |

### Compiler comparison under matching conditions

The 288×1 anchors all used 104³ local grids and **323960832 equations**. CCE reference, GCC 14.2.1 and AOCC 5 used `-O3 -ffast-math -fopenmp`; CCE 19.0.0 strict used `-O3 -fopenmp`. Each executable retained its own identity.

| Build | Anchor jobs | Measurements | Mean GFLOP/s | Sample standard deviation (GFLOP/s) |
|---|---|---:|---:|---:|
| CCE reference | 558650, 558656 | 2 | **134.918** | 0.034 |
| GCC 14 | 558653, 558660 | 2 | 134.051 | 0.342 |
| AOCC 5 | 558654 | 1 | 133.793 | Not estimated from one run |
| CCE strict | 558651 | 1 | 132.918 | Not estimated from one run |

The first four anchors screened the builds. After CCE reference's repeat produced **134.918 GFLOP/s**, the controller explored 144×1. Its **135.342** observation became the pivot for 144×2 and 72×1; GNU was also repeated to assess variation. These recorded decisions show performance-guided selection, not proof of an optimal configuration or a general compiler ranking.

The best individual diagnostic, **558657**, exceeded the repeated 288×1 mean by **0.424 GFLOP/s**, or **0.31%**. It had only one measurement and **320864256 equations**, approximately **0.96% fewer** than the baseline. The 72×1 case had **323592192 equations**, about **0.11% below** target. No matched repeated experiment established a significant speedup, and selecting the maximum of several observations can favour noise.

The campaign retained **489.6 reserved core-hours**: five reference reservations at 48 hours and four recipe-build reservations at 62.4. The limits included 420 s setup overhead, 60 s controller margin and 180 s compile timeout for recipes, yielding 600/780-second allocations. Only **10.4 hours** remained below the cap, less than the minimum next 48-hour reservation; job 558660 recorded `candidate/repeat or remaining budget limit`. It stopped at the reservation limit, not its 12-trial or 10:00 BST deadline. Actual allocation use was **190.16 core-hours**, from **2377 seconds × 288 CPUs / 3600**. Reservations were not refunded to extend the campaign.

## Final HPCG performance results

### Experiment 8: Michael's official-duration 144×1 sequence — 15 October

The unattended campaign **565006 → 566113 → 569661** ran **18:42:28–20:23:07 BST**. It used CCE reference, **144 MPI ranks × 1 thread per node**, fixed **128×128×136** local grids and **1860 requested seconds**. There were **320864256 equations/node**, giving total workloads **320864256, 641728512 and 1283457024**. Binding allocated a two-core share to each rank while configuring one OpenMP thread.

| Nodes | Job | Total MPI ranks | GFLOP/s | Reported HPCG time (s) | Total data memory (GB) | Weak-scaling efficiency | Validation |
|---:|---:|---:|---:|---:|---:|---:|---|
| 1 | 565006 | 144 | 135.094 | 1898.57 | 229.477 | 100% | VALID; four checks PASSED; controller eligible |
| 2 | 566113 | 288 | 269.818 | 1857.91 | 458.954 | 99.86% | VALID; four checks PASSED; controller eligible |
| 4 | 569661 | 576 | 533.317 | 1879.79 | 917.907 | 98.69% | VALID; four checks PASSED; controller eligible |

Original reports, configurations, per-run result/build records and accounting were inspected. All three had `usable=true`, `official_eligible=true`, matching topology and grid, four numerical passes, at least 1800 reported seconds, and approximately **229.477 GB/node** of data. The four-node total's rounding gives 229.47675 GB/node. **Controller eligibility is not formal competition acceptance.**

The first worker submitted 566113 and the second submitted 569661. The last stopped at **`max_trials`** with **1478.4 reserved core-hours**. It covered every declared scale exactly once without a persistent SSH connection. The deployed code was `controller-official-20261015-v1/`, with `work/official-144-20261015-v1.toml`, `kind=final`, `repeats=1`, `max_trials=3`, 7200 s pending timeout and a finish deadline of **16 October, 18:00 UTC / 19:00 BST**.

### Experiment 9: Rory's reduced-core campaign — 16 October

These are **Rory's experiments**, not additional runs performed by Michael. Earlier documentation knew them only through team messages. The **17 October read-only review independently inspected nine raw reports** in the shared `RAW_ARCHIVE/teammate/hpcg-campaign`, their original configs/counters/CSVs, scripts and Slurm accounting. The initial claims are retained below where primary evidence remains absent.

#### Approximately matched-volume diagnostic sweep and same-node pair

All five completed cases below requested 60 seconds, used one thread per MPI rank, were VALID with four passed checks and had COMPLETED benchmark steps. Counter-derived power encloses the **benchmark process**, not just the internally timed region.

| Layout | Local grid | Equations/node | Allocation / benchmark step | HPCG time (s) | GFLOP/s | Data memory (GB) | Process-average W | Estimated GFLOP/s/W |
|---|---|---:|---|---:|---:|---:|---:|---:|
| 24×1 | 232³ | 299692032 | 570976.1 | 105.711 | 103.645 | 214.270 | 718.960 | 0.144160 |
| 48×1 | 184³ | 299016192 | 570930.1 | 84.8906 | 129.840 | 213.809 | 801.734 | 0.161949 |
| 72×1 | 160³ | 294912000 | 570955.1 | 82.7545 | 131.880 | 210.889 | 835.645 | 0.157818 |
| 48×1, same-node pair | 184³ | 299016192 | 571125.1 | 84.8706 | 129.866 | 213.809 | 794.841 | 0.163386 |
| 72×1, same-node pair | 160³ | 294912000 | 571125.3 | 82.8739 | 131.687 | 210.889 | 843.548 | 0.156111 |

The first 48-rank result used **node-2**, while 24 and 72 used **node-1**. The pair in **571125** ran 48 then 72 sequentially on **node-1**. This controlled physical-node identity, but not order effects, repeatability, or the **1.39% equation-count difference** between 48×184³ and 72×160³. The one-node 48-rank process-efficiency estimate was higher in these short samples. These workloads were approximately **6.6–8.1% smaller** than the author's 144×1 final workload, so a cross-campaign efficiency comparison is not an identical-volume test.

Unsuccessful attempts remain part of the history: **570898 FAILED** before producing a qualifying benchmark; **570901 COMPLETED** as an allocation but had no archived HPCG final summary; **570902 COMPLETED** as an allocation while its benchmark step **`.1` was CANCELLED**, with `no_result_found` and inconsistent/missing end-counter data; **571116 was CANCELLED**. They are not VALID performance results. The successful 48-rank retry was **570930**. These were Rory's separate campaign operations, not automatic retries by Michael's failure-stopping controller.

#### Official-duration reduced-core results

| Layout per node | Nodes | Job / benchmark step | Local grid | GFLOP/s | Reported HPCG time (s) | Total data memory (GB) | Verification |
|---|---:|---|---|---:|---:|---:|---|
| 48×1 | 1 | 571282.1 | 184³ | 129.282 | 1833.09 | 213.809 | VALID; four passes; completed step |
| 72×1 | 1 | 571729.1 | 160³ | 132.179 | 1816.47 | 210.889 | VALID; four passes; completed step |
| 48×1 | 2 | 571864.2 | 184³ | 259.357 | 1828.31 | 427.617 | VALID; four passes; completed step |
| 72×1 | 2 | 571864.3 | 160³ | 263.227 | 1825.86 | 421.778 | VALID; four passes; completed step |

All requested 1800 seconds, reported at least 1800 seconds, and exceeded **206.158 GB/node** of reported data. Their final allocations were COMPLETED with exit status `0:0`. This independently supports duration, memory, configuration and numerical-validity criteria; it is not a replay of Michael's controller eligibility decision or organiser acceptance.

The two-node cases used the **same allocation 571864**, sequentially on anonymised nodes **node-3 and node-4**. They are separate measurements, not a duplicated job ID. Slurm steps `.0` and `.1` were node-check/telemetry operations; the two benchmarks were **`.2` and `.3`**. The telemetry step's cancellation at teardown does not invalidate the completed benchmark steps. Do not apply the author's campaign-specific assumption “benchmark = .0” to this paired allocation.

The archived scripts launch `/path/to/shared/abszero-campaign/bin/xhpcg` with `OMP_NUM_THREADS=1`, `OMP_PROC_BIND=close`, `OMP_PLACES=cores` and explicit rank/core binding. Archived modules include CCE 19.0.0 and MPICH 8.1.32; Rory's note records the reference flags and hash. On 17 October both this executable and Michael's reference binary hashed to **`1ecfef30466d29e1a5f830d4f9bb7a0f431b1d3d77b14c953ee3a460899321de`**. Rory's older CSV schema has no per-run binary hash, so current binary identity plus archived notes/scripts do not provide the same contemporaneous hash chain as Michael's manifests.

#### Retained team reports and historical discrepancies

At **14:16 BST**, the discussion quoted earlier 60-second values from `cotenthusiast`'s documentation. No primary reports were located for these exact triples, so they remain **reported**, not substituted with the later verified sweep:

| Quoted layout | Reported GFLOP/s | Reported W | Reported estimated GFLOP/s/W |
|---|---:|---:|---:|
| 72×1 | 132.3 | 841 | 0.1573 |
| 48×1 | 129.2 | 804 | 0.1607 |
| 24×1 | 102.0 | 701 | 0.1456 |

A separate teammate's **96×1 one-node** result remains report-only: **133.69 GFLOP/s, 915 W, 0.1461 GFLOP/s/W** in the 16:36 discussion. Rory's archived note adds **133.689 GFLOP/s, local 144³, 1827 reported seconds and VALID**, but no matching primary report, job ID, raw counters or memory measurement was located. Those additional details are not independently verified and the point is excluded from the primary-evidence final table and scaling curves.

The early 14:38 message rounded the verified diagnostic sweep to **103.65/719/0.1442**, **129.84/802/0.1620** and **131.88/836/0.1578** (GFLOP/s, W, estimated GFLOP/s/W). The later 16:36 message rounded the 48-rank long result to **129.28/853/0.15154**. These reported values are preserved as historical approximations; the raw-derived table above uses the original precision. The message's claimed **7.33%** power increase is not reproduced by **802 → 853 W**, which is **6.36%**; the reference underlying that claimed percentage is unknown. Comparing the two rounded reported long points gave about **3.30% less throughput, 6.78% less power and 3.72% higher efficiency** for 48 versus 96; absent the 96-rank primary evidence, that is only a reported comparison.

The contemporaneous discussion proposed promoting 48 ranks to a long run and then filling the 72-rank point. Both had completed by phase end, as verified above. Michael did **not** run a three-node campaign, and no reduced-rank three-/four-node primary result was located. These are final evidence boundaries, not pending experiments.

## Energy-efficiency analysis

### Measurement intervals and code review

| Scope | Numerator and denominator | Interpretation |
|---|---|---|
| Whole allocation | Allocation `ConsumedEnergyRaw / ElapsedRaw` | Includes setup, controller work and sometimes compilation; never sum steps into it |
| Slurm benchmark step | The identified benchmark step's joules / its wall seconds | Includes process setup and validation; `.0` only in Michael's dedicated jobs |
| Per-node process counters | Sum of each node's end-minus-start joules / mean per-node end-minus-start time | Counter wrapper encloses the entire HPCG process, not its internal timed loop |
| HPCG internal interval | `Benchmark Time Summary::Total` and the GFLOP/s rating | Not the energy measurement boundary for any verified campaign here |

For a selected energy scope, `average_power_W = energy_J / window_s`, then `estimated_GFLOP/s/W = HPCG_GFLOP/s / average_power_W`. Do not divide process/step energy by the shorter HPCG internal runtime and call that measured power. Do not add allocation, `.batch`, `.extern`, telemetry and benchmark-step energies: their intervals overlap. Multi-node joules already sum across nodes and must not be multiplied by node count again.

Code inspected: [`autotune/accounting.py`](../../autotune/accounting.py), `autotune/results.py`, `autotune/jobs.py`, `autotune/campaign.py`, the archived team parser and per-run `bench_wrapper.sh`. The current `step_estimate()` returns a separate estimate with `benchmark_window_energy_verified=false`. `make_row()` retains whole-job efficiency for HPL but excludes that source for HPCG. The counter wrapper snapshots `/sys/cray/pm_counters/energy` before and after the process on local rank zero per node. Some legacy comments/notes call that “benchmark-window”; its actual implemented scope is the **benchmark process**. No code or historical field was changed to correct the terminology.

### Preserved legacy whole-job estimates

The early archived `hpcg_autotune.csv` contains `energy_source=sacct`, historical `energy_status=ok` and populated efficiency fields. Those fields used **whole-job** joules and allocation elapsed seconds; they are not timed-benchmark efficiencies. The original rows are unchanged. Rounded reproductions retain their original methodology:

| Job | Whole-job J | Allocation time (s) | Average W | Historical estimated GFLOP/s/W |
|---|---:|---:|---:|---:|
| 558365 | 61830 | 75 | 824.400 | 0.662330 |
| 558489 | 99167 | 105 | 944.448 | 0.143995 |
| 558502 | 112561 | 113 | 996.115 | 0.136573 |
| 558503 | 94959 | 96 | 989.156 | 0.134265 |
| 558506 | 98234 | 100 | 982.340 | 0.133416 |
| 558512 | 103842 | 105 | 988.971 | 0.106757 |
| 558521 | 273150 | 262 | 1042.557 | 0.128649 |
| 558527 | 269356 | 254 | 1060.457 | 0.125948 |
| 558532 | 272525 | 263 | 1036.217 | 0.125846 |

These numbers are retained for traceability, not ranked alongside the later Slurm-step or process-counter estimates. In particular, the tiny pipeline's high 0.662330 estimate is not representative large-memory HPCG efficiency.

### Overnight Slurm-step estimates

Source: [`overnight-20261015-sacct-energy.psv`](../../analysis/hpcg/overnight-20261015-sacct-energy.psv), SHA-256 **`c4cc65eb50e0dcf0ff19049c4c182df856be71822e4a68bebd1be915bbe89466`**. All 36 records match the nine diagnostics. Benchmark steps `.0` are completed `bench_wrapper.sh` records.

| Job | Build / MPI ranks × threads | GFLOP/s | Whole-job energy (J) | `.0` energy (J) | `.0` elapsed (s) | Step-average power (W) | Estimated GFLOP/s/W |
|---|---|---:|---:|---:|---:|---:|---:|
| 558650 | CCE reference / 288×1 | 134.942 | 273140 | 270439 | 257 | 1052.292 | 0.1282 |
| 558651 | CCE strict / 288×1 | 132.918 | 274050 | 269594 | 261 | 1032.927 | 0.1287 |
| 558653 | GCC 14 / 288×1 | 134.293 | 269130 | 266029 | 256 | 1039.176 | 0.1292 |
| 558654 | AOCC 5 / 288×1 | 133.793 | 269963 | 266458 | 258 | 1032.783 | 0.1295 |
| 558656 | CCE reference, repeat / 288×1 | 134.894 | 271615 | 268882 | 256 | 1050.320 | 0.1284 |
| 558657 | CCE reference / 144×1 | 135.342 | 231331 | 228809 | 247 | 926.352 | 0.1461 |
| 558658 | CCE reference / 144×2 | 134.188 | 264250 | 261950 | 249 | 1052.008 | 0.1276 |
| 558659 | CCE reference / 72×1 | 131.806 | 216374 | 214062 | 255 | 839.459 | 0.1570 |
| 558660 | GCC 14, repeat / 288×1 | 133.809 | 267498 | 264883 | 258 | 1026.678 | 0.1303 |

These steps lasted **247–261 s**, versus **132.209–136.346 s** reported HPCG time. For 558657, `228809 / 247 = 926.352 W`, then `135.342 / 926.352 = 0.146102` estimated GFLOP/s/W. Allocation-only energy sums to **2337351 J**, without adding steps.

The throughput leader was 144×1 at **135.342 GFLOP/s**; the highest step-efficiency estimate was 72×1 at **0.1570**. Relative to 144×1, 72×1 was **2.61% slower**, with **9.38% less average step power** and a **7.47% higher estimate**. Relative to individual 288×1 job 558650, it was **2.32% slower**, with **20.23% less power** and a **22.44% higher estimate**. These are single reduced-rank observations, not established energy savings at a matched timed interval or a confirmed optimum.

### Official-duration 144×1 Slurm-step estimates

Final archive: `campaign-official-144-20261015-01/accounting/20261015T195613.739074Z-c77bbeb3.psv`, with a receipt captured **15 October, 19:56:13 UTC / 20:56:13 BST**. Allocation and benchmark steps are COMPLETED, exit `0:0`, with correct node counts/lists.

| Nodes / job | Whole-job energy (J) | `.0` step energy (J) | `.0` duration (s) | Step-average power (W) | Estimated GFLOP/s/W |
|---|---:|---:|---:|---:|---:|
| 1 / 565006 | 2013794 | 2011120 | 2013 | 999.066 | 0.135220 |
| 2 / 566113 | 3826830 | 3821762 | 1988 | 1922.415 | 0.140354 |
| 4 / 569661 | 8120129 | 8108790 | 2012 | 4030.214 | 0.132330 |

These are total-node Slurm-step estimates. Original `result.json` values remain **`gflops_per_w=null`**, with benchmark energy scope unavailable. The archival estimate remains separate, with **`benchmark_window_energy_verified=false`**. `.batch` covers only the first node of the multi-node allocations, while each benchmark step covers all participating nodes.

### Official-duration reduced-core process-counter estimates

The following figures reproduce the raw per-node counter differences. The denominator is the mean per-node process window used by the archived parser, not allocation duration, Slurm step seconds or HPCG's internal time. Independent reconstruction using integer microsecond differences agrees with the stored values to displayed precision.

| Layout / nodes | Benchmark step | Sum counter energy (J) | Mean process window (s) | Average W | Estimated GFLOP/s/W | Original CSV status |
|---|---|---:|---:|---:|---:|---|
| 48×1 / 1 | 571282.1 | 1657921 | 1943.398 | 853.104 | 0.151543 | `ok`; efficiency populated |
| 72×1 / 1 | 571729.1 | 1680548 | 1923.200 | 873.829 | 0.151264 | `ok`; efficiency populated |
| 48×1 / 2 | 571864.2 | 3444595 | 1944.649 | 1771.320 | 0.146420 | `unverified_multinode`; power/efficiency blank |
| 72×1 / 2 | 571864.3 | 3591820 | 1939.501 | 1851.930 | 0.142137 | `unverified_multinode`; power/efficiency blank |

The displayed two-node estimates are an **external arithmetic reconstruction**, not backfilled CSV fields or a change to the parser's multi-node verification flag. On both nodes the start/end files exist, advance monotonically and cover comparable process intervals. Slurm records **3444756 J** for `.2` and **3592325 J** for `.3`: counter sums differ by approximately **0.0047%** and **0.0141%**. This is a useful accounting-consistency check, not independent sensor calibration or proof of timed-region alignment: Slurm's recorded `pm_counters` plugin can use the same underlying source. The `.1` telemetry step spans both experiments and must not be added to either benchmark step. Whole-allocation energy was **1660577 J** for 571282, **1683838 J** for 571729 and **7048292 J** for 571864. The last total includes both benchmarks and telemetry; it is not the energy of either configuration individually.

At one node, the 48/72 efficiency estimates differ by about **0.18%**, with **2.24% more throughput** from 72 ranks. At two nodes, 48 ranks had **1.47% less throughput**, **4.35% less process-average power** and a **3.01% higher estimate** relative to 72. The paired allocation controlled node identity, but the order was fixed, workloads differ by 1.39%, and there is one official measurement per layout/scale. Neither a significant advantage nor a sharp optimum is established.

The short 48-rank case's 0.161949 estimate, same-node short case's 0.163386 and long case's 0.151543 illustrate why diagnostic power cannot be substituted for long-run power. Different nodes, order and intervals prevent attributing the change solely to duration. Cross-campaign rankings against 144 ranks are also confounded by **smaller workloads** and the **different Slurm-step versus process-counter methodology**.

## Multi-node weak scaling

Throughput scaling is `P_N/P_1`; weak-scaling efficiency is `P_N/(N×P_1)×100`. Each layout uses its **own** one-node reference and fixed per-node grid. Curves with different layouts or volumes are not merged.

| Owner / layout | Nodes | GFLOP/s | Speedup over its own one-node result | Weak-scaling efficiency |
|---|---:|---:|---:|---:|
| Michael / 144×1, local 128×128×136 | 1 | 135.094 | 1.000× | 100% |
| Michael / 144×1 | 2 | 269.818 | 1.997× | 99.86% |
| Michael / 144×1 | 4 | 533.317 | 3.948× (approximately 3.95×) | 98.69% |
| Rory / 48×1, local 184³ | 1 | 129.282 | 1.000× | 100% |
| Rory / 48×1 | 2 | 259.357 | 2.006× | 100.31% |
| Rory / 72×1, local 160³ | 1 | 132.179 | 1.000× | 100% |
| Rory / 72×1 | 2 | 263.227 | 1.991× | 99.57% |

All are observed weak scaling, not fixed-total-work strong scaling. Slightly above 100% for 48 ranks does not mean exceeding hardware peak: it is relative to a measured one-node baseline and could reflect noise or unmeasured system effects. No repeated curve establishes a cause. The process-efficiency estimate retains about **96.62%** of its one-node value for 48 ranks and **93.97%** for 72; that is a separate metric from throughput scaling.

## Resource accounting and historical decisions

| Nodes / job | Allocation elapsed (s) | Allocated CPUs | Actual core-hours | Ledger reservation (core-hours) |
|---|---:|---:|---:|---:|
| 1 / 565006 | 2021 | 288 | 161.68 | 211.2 |
| 2 / 566113 | 1996 | 576 | 319.36 | 422.4 |
| 4 / 569661 | 2020 | 1152 | 646.40 | 844.8 |
| Total | | | **1127.44** | **1478.4** |

The official sequence used **1127.44 actual core-hours** but retained **1478.4** of a **1500-hour reservation cap**. Actual cost uses allocation `ElapsedRaw×AllocCPUS/3600`; reservations used the full **2640-second** limits including setup and controller margins. All allocated cores count even in an under-filled layout. The **350.96-hour difference** was not refunded to admit more trials. The overnight campaign separately used **190.16 actual / 489.6 reserved core-hours** under its original 500-hour cap.

Historical shared-account messages explained the pause and subsequent team tests: on 15 October the team reported **5000 hours total, 4294.48 used and 705.52 estimated left**; around 22:25 BST it reported **4504.60 used / 495.40 left**. On 16 October at 09:54 BST the team announced **2000 additional hours**, implying a nominal **7000** if added to the same allowance. Rory's archived final note reports **6964.36 used / 35.64 left**, approximately **99.49% utilisation**, at phase end. These remain dated team accounting statements, not independently verified SAFE balances or current spending allowances. The author's official settings' **3721.9** advisory estimate and **2221.9** pre-launch headroom prediction were earlier planning values, not later measured balances. Campaign caps did not automatically increase after the top-up.

Rory's three official allocations used **156.40, 154.64 and 623.36 core-hours**, respectively (**934.40** across those allocations only). The two-node allocation 571864 is counted once despite containing two benchmarks; these figures exclude his diagnostics and are not total team usage.

The benchmarking phase has ended. This historical resource record is retained to explain experiment selection and the 15 October pause; there is no outstanding optimisation campaign or proposal to spend its apparent headroom.

## Limitations and lessons learned

1. **Throughput and efficiency are separate objectives.** The author's adaptive controller selected on GFLOP/s, screened down to 72 configured active cores, and did not optimise a verified energy objective. Rory's later 24/48/72 sweep answered a different question. More automation did not by itself establish better benchmark performance.
2. **Repeat evidence is limited.** Only CCE-reference and GNU anchor pairs support sample standard deviations. The apparent 0.31% diagnostic improvement and 0.18% final low-core efficiency difference have no adequate statistical confirmation. The same-node pair reduces one confounder but is not a repeated randomised study.
3. **Volume and measurement scope matter.** Short tiny-grid ratings, the 54 GB layouts, the 229–232 GB author's workloads and Rory's 211–214 GB workloads are not interchangeable. Slurm-step and process-counter efficiencies are both estimates across wider intervals than HPCG's timed region.
4. **A bottleneck was not proven.** Retaining much throughput at reduced rank count is consistent with shared-memory bandwidth or locality limits. No achieved-bandwidth measurement or sufficient hardware-counter study established saturation or a causal mechanism. Affinity, node variation, frequency and communication are also possible influences.
5. **Provenance has limits.** The author's manifest hashes are retained; Rory's older CSV lacks per-run executable hashes. The 96-rank point and the earlier quoted diagnostic triples lack primary reports. The 274.9-core utilisation sample and Cirrus 58-test claim were recorded previously but not independently reproduced in this final review.
6. **Normal-path success is not exhaustive safety proof.** Numerical checks, real chains, reservation stops and accounting capture were demonstrated. Live crash recovery, all pending/deadline cases, deliberate admission races and organiser acceptance were not all demonstrated.

## Final conclusions

A working CCE reference pipeline progressed from smoke tests through representative compiler/layout experiments and an adaptive diagnostic campaign to a completed **1/2/4-node** official-duration sequence. The strongest independently verified official-duration total-throughput result in the reviewed evidence is **533.317 GFLOP/s on four nodes**, with **98.69% weak-scaling efficiency** relative to its matched one-node reference.

Rory's completed reduced-core experiments independently support an observed performance/power trade-off: 48 and 72 active ranks preserved much one-node throughput and scaled close to ideally to two nodes. Their long-run process-efficiency estimates were nearly tied at one node; 48 ranks had the higher observed two-node estimate. This supports discussing a low-core efficiency region, not declaring a statistically proven optimum or proven memory-bandwidth saturation.

The final record preserves historical whole-job estimates, later Slurm-step estimates and per-node process-counter estimates as distinct methodologies. **None establishes energy restricted to HPCG's internal timed benchmark window.** Numerical validity, duration/memory eligibility and formal competition acceptance remain different claims.

## Reproducibility and evidence locations

Define these labels to interpret the archive references below. Archive locations are shown with placeholders. Node labels are anonymised.

| Label | Location |
|---|---|
| `M` — Michael's original campaign root | `/path/to/shared/hpcg/runs/example-user` |
| `L` — inspected local read-only backup | the private evidence backup |
| `R` — Rory's inspected shared archive | `/path/to/shared/team-archive/RAW_ARCHIVE/teammate/hpcg-campaign` |
| Rory's campaign path in the archived CSV | `/path/to/teammate/hpcg-campaign` |
| Shared submission package | `/path/to/shared/team-archive/FINAL_SUBMISSION` |

| Evidence | Reference |
|---|---|
| Initial smoke | `M/test01/`; original `HPCG-Benchmark_3.1_2026-10-14_21-16-08.txt` |
| Initial layouts and memory sweeps | `M/autotune_runs/`, `hpcg_autotune.csv`, `hpcg_sweep.sh/.log`, `hpcg_memory_sweep.sh/.log` |
| Chaining and isolated builds | `M/campaign-chain-01`, `campaign-gnu-01`, `campaign-aocc-01`, `campaign-cce-strict-01` |
| Adaptive diagnostics | `M/campaign-overnight-20261015-01/state.json`, run folders, logs and build manifests; settings in `M/controller-review/work/overnight-20261015.toml` |
| Official 144-rank sequence | `M/campaign-official-144-20261015-01/`; code/settings in `M/controller-official-20261015-v1/` |
| Final 144-rank accounting | Official campaign `accounting/20261015T195613.739074Z-c77bbeb3.psv` and matching JSON; original `gflops_per_w` fields remain null |
| Team results and counter snapshots | `R/results/*.csv` and corresponding `runs_*` folders, `energy_start/end_<host>.txt`, `hpcg.dat`, `job.sh`, `bench_wrapper.sh`, `job_info.txt`, `libs.txt` |
| Same-node and two-node pairing | `R/run_hpcg_same_node_pair.sh`, `R/run_hpcg_n2_48v72_pair.sh`, job logs 571125 and 571864 |
| Team provenance/context | `R/docs/HPCG_LOW_CORE_OPTIMISATION_example-teammate_2026-10-16.md`; distinguish its historical “next experiment” section from its later completed results |
| Parser used by the team archive | `RAW_ARCHIVE/teammate/ciuk-2026-epcc/autotune/results.py` and `jobs.py` in the same shared submission root |
| Portable overnight analysis | [`overnight_energy.py`](../../analysis/hpcg/overnight_energy.py), [raw PSV](../../analysis/hpcg/overnight-20261015-sacct-energy.psv), [derived CSV](../../analysis/hpcg/overnight-20261015-energy-estimates.csv), [notebook](../../analysis/hpcg/overnight-energy.ipynb) |

The analysis script reads the `All nine diagnostic measurements` table and joins job IDs to the PSV. From the repository, `PYTHONDONTWRITEBYTECODE=1 python3 analysis/hpcg/overnight_energy.py` reproduces its calculations to stdout without starting a job or overwriting data. It requires Python 3.11+; optional output creation refuses an existing filename. The legacy team CSV `job_id` labels may append an epoch suffix (for example `571864-1792176712`); those are evaluation labels, not separate Slurm allocations. The verified allocation and benchmark-step identifiers above resolve them. The archived Slurm scripts and settings document the completed phase.

### Official 144-rank report identifiers

Under `M/campaign-official-144-20261015-01/runs/`:

| Job | Run directory | Original HPCG report |
|---|---|---|
| 565006 | `hpcg-final-n1-144x1-f55e825c-r1` | `HPCG-Benchmark_3.1_2026-10-15_19-16-05.txt` |
| 566113 | `hpcg-final-n2-144x1-9e7be705-r1` | `HPCG-Benchmark_3.1_2026-10-15_19-49-22.txt` |
| 569661 | `hpcg-final-n4-144x1-29be9860-r1` | `HPCG-Benchmark_3.1_2026-10-15_20-23-03.txt` |

Recorded source hash: **`dd94e9371a3f1b21972f60a84d8a787137b6771ef5df60fac08c9a50404596ca`**; source commit **`114602d458d1034faa52b71e4c15aba9b3a17698`**, with the retained local setup-template edit. Official controller hash: **`425868d29ffc917631e1d8fa82f1974186baf057b4d0a338d378bf7f567c48f1`**; settings hash: **`6d817843b250d83cd66c9a430b62ad4701e22d2b608a9f257f6e2bcf44789047`**. Some archived paths resolve through the cluster filesystem mount.

### Reduced-core primary report identifiers

Under `R/`:

| Allocation / step | Run directory | HPCG summary filename |
|---|---|---|
| 571282.1 | `runs_hv_48x1_d184_final/hpcg-final-n1-48x1-2fcb9aae` | `HPCG-Benchmark_3.1_2026-10-16_16-24-19.txt` |
| 571729.1 | `runs_hv_72x1_d160_final/hpcg-final-n1-72x1-faccd49d` | `HPCG-Benchmark_3.1_2026-10-16_19-02-17.txt` |
| 571864.2 | `runs_hv_48x1_d184_n2_pair/hpcg-final-n2-48x1-3c9f5145` | `HPCG-Benchmark_3.1_2026-10-16_20-24-16.txt` |
| 571864.3 | `runs_hv_72x1_d160_n2_pair/hpcg-final-n2-72x1-6b6a1d6b` | `HPCG-Benchmark_3.1_2026-10-16_20-56-37.txt` |

### Submission evidence review

| Requirement or claim | Final evidence assessment |
|---|---|
| Numerically valid official-duration HPCG | Seven inspected reports show VALID, four passed checks and >=1800 reported seconds; all benchmark steps completed |
| Representative memory footprint | All seven exceed the recorded conservative quarter-memory threshold; small diagnostics remain separate |
| Scaling to four nodes | Verified matched 1/2/4-node 144-rank curve; separate matched 1/2-node low-core curves; no three-node report is claimed |
| Energy and efficiency | Original joules/timestamps available for the verified curves; scope-labelled estimates, not timed-region measurements |
| Reproducibility | Original scripts, inputs, reports, settings, counters and accounting locations identified; historical per-run team binary hashing has the limitation above |
| Presentation and exact EPCC deliverable format | Not certified by this record; the detailed 2026 EPCC handout/rubric and presentation package were not available in the reviewed evidence |
| Formal competition acceptance | Not verified; a controller flag or archived folder named FINAL_SUBMISSION is not an acceptance receipt |
| Shared package curation | The inspected `FINAL_SUBMISSION/MANIFEST.md` still contains `TBD` evidence/destination fields; the summary still has placeholder baseline/HPL sections, so package completion is not certified |

The [official CIUK 2026 schedule](https://www.sc.stfc.ac.uk/ciuk-2026/) places the EPCC phase on **12–16 October**, consistent with a closed benchmarking record on 17 October. The generic HPCG checks above are verified; no older-year EPCC brief is substituted for the unavailable detailed 2026 requirements.
