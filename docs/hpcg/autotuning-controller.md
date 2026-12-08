# HPCG controller — completed campaign record

**Evidence reviewed on 17 October 2026. The implementation details describe the historical cluster controller. The EPCC benchmarking phase is complete.** This document records the implementation and demonstrated behaviour of the HPCG controller; the [final experiment record](experiment_log.md) is the authoritative measurement history. It contains no active campaign, remaining-budget estimate or launch/recovery procedure.

## Framework and attribution

The dedicated HPCG controller reused the existing team framework for configuration, candidate layouts, inputs, Slurm rendering, result parsing and provenance. That framework is derived from [Rory's CIUK project](https://github.com/roryhory/ciuk-2026-epcc). Its extensions and documentation were developed with AI assistance; no claim of sole authorship or independent implementation from scratch is made.

Michael's campaigns used `python3 -m autotune.campaign`. Rory's later reduced-core experiments used the archived legacy `autotune` loop and separate paired-job scripts. They are distinct execution paths, even though they share framework concepts. The legacy repository contains a GP surrogate, but the dedicated HPCG campaign used measured anchor racing and local layout exploration rather than a pooled GP model. HPL's commands, parsing and result reporting remained separate.

## Hardware and software recorded during the campaign

Cirrus standard nodes provided **288 physical cores**, two EPYC 9825 sockets, eight NUMA domains, 24 twelve-core CCDs and **744768 MiB of schedulable memory**. The nominal memory parameter used by the controller was **824633720832 bytes (768 GiB)**; the official eligibility threshold was one quarter of this, **206.158 GB/node**. The published [hardware guide](https://docs.cirrus.ac.uk/user-guide/hardware/) advertises standard memory as 768 GB; unit conventions are distinguished in the experiment record.

The controller required Python 3.11+ for `tomllib`. The recorded Cirrus Python module was `python/3.11.7`; login-shell module initialisation was needed. Standard-QoS final runs were distinct from the short-QoS diagnostic canaries. The physical socket topology was not inferred from Slurm's virtual 8×36 socket display.

| Build | Recorded compiler/environment | Flags and outcome |
|---|---|---|
| `cce19-reference` | CCE 19.0.0, `PrgEnv-cray/8.6.0`, MPICH 8.1.32 | `-O3 -ffast-math -fopenmp`; representative diagnostics and final scaling |
| `cce19-strict` | CCE 19.0.0 | `-O3 -fopenmp`; compiled and VALID in 558649; representative anchor 558651 |
| `gnu14-fast` | GCC 14.2.1, `gcc-native/14.2`, Cray `CC` | `-O3 -ffast-math -fopenmp`; compiled and VALID in 558644; anchors 558653/558660 |
| `aocc5-fast` | AOCC 5.0.0, clang 17.0.6, Cray `CC` | `-O3 -ffast-math -fopenmp`; compiled and VALID in 558647; anchor 558654 |
| Intel alternative | oneAPI 2025.0.4 wrapper availability recorded | Disabled; no benchmark-validity or performance result claimed |

The build recipe used the existing `configure MPI_GCC_OMP` architecture template out of tree, with explicit Cray-wrapper compiler/link overrides. The template name does not imply a GCC-only build. Two incompatible GCC vectorisation flags had been removed from the CCE template. No external BLAS dependency was identified for this reference HPCG build.

## Two selection modes

### Adaptive diagnostics

The completed nine-trial campaign used one node, 120 requested benchmark seconds, a target of **323960832 equations/node**, **2.5% volume tolerance**, four enabled builds, thread counts 1/2/4/6/12 and CPU fills 1/0.5/0.25. Local grid dimensions were adjusted in multiples of eight. Memory estimates used 900 bytes/equation × 1.25 headroom and an 80% schedulable-memory ceiling.

1. Screen each build at a common 288×1, 104³ anchor, comparing only matching layout, volume policy, duration and kind.
2. Compare observed anchor means within each node-count stratum. Repeat eligible close contenders at the configured interval; the provisional band used a 2% floor and observed repeat variation. It was not a formal confidence interval.
3. Explore nearby unseen MPI/OpenMP layouts of the observed leading build, using its best measured layout as the pivot. Log the reason for each selection and preserve build identity.
4. Stop when the next full reservation cannot fit, candidates/repeats are exhausted, or a critical failure/deadline blocks progression. Failed candidates are not automatically retried.

The observed sequence was four anchors, a CCE-reference repeat, CCE 144×1, 144×2 and 72×1, then a GNU repeat. The controller genuinely used earlier measurements, but its search was small and local. A compiler losing at 288×1 could still win elsewhere. It did not exhaust all layouts or prove a global optimum.

A synthetic regression reached measured selection within **489.6 reserved core-hours** under the default rules. That synthetic fixture is not an additional measured campaign; its reservation total coincidentally matches the actual overnight total. The initial adaptive cap remained limited to **500 core-hours**.

### Fixed official-duration weak scaling

The `sequence` mode declared exactly one build/layout and **1 → 2 → 4 nodes**, with `max_trials=3`, `repeats=1`, weak scaling and final-duration validation. It checked that the complete sequence and all remaining scales fit the cap, rather than repeatedly spending the allowance on cheaper node counts. A failed, abandoned, invalid or out-of-order scale blocked progression.

The completed configuration was CCE reference, **144 MPI ranks × 1 thread/node**, local **128×128×136**, **320864256 equations/node**, and **1860 requested seconds**. Each allocation reserved **2640 s**, comprising 1860 benchmark + 600 setup + 180 controller/accounting. Total MPI ranks were 144/288/576. The cap was **1500 core-hours**, with reservations **211.2 + 422.4 + 844.8 = 1478.4**. Pending timeout was 7200 s and finish deadline **16 October 2026, 18:00 UTC**. These are frozen historical settings, not an available allocation.

## Provenance and state safeguards

`init` froze the experimental settings, actual source/templates and controller hash. Only the explicit submission gate was allowed to differ after initialisation. One canonical shared state directory was one campaign. Each trial had an isolated run directory with input, configuration, raw report, script and provenance; existing directories were not silently reused.

Build manifests retained modules, flags, source and executable hashes. Recipe builds used private campaign directories, with bounded compile time. A binary could not change within a recorded build identity. The actual source, including the modified setup template, was hashed rather than relying solely on its Git commit.

| Executable identity | Recorded SHA-256 |
|---|---|
| CCE reference, both author's final and diagnostic campaigns | `1ecfef30466d29e1a5f830d4f9bb7a0f431b1d3d77b14c953ee3a460899321de` |
| CCE strict canary and anchor | `d08f57752a8411b12bb2c6983fe9fa048f97c27f6093f1c46ce5d7b8eef0def1` |
| GNU canary and anchors | `76165761a925422350a77bc025b7208a40eaf2c15c3aa0fd8bd44e66ddc4232f` |
| AOCC canary 558647 | `4b862db62944e018a6f6a808f549ab5e1b9a77e057abfcf95f97231182167a52` |
| AOCC representative anchor 558654 | `8ebd17dbe976f016ac163fcbfafd3b038fa8cfa9d637acdd5b0df1f97c461029` |

The different AOCC canary/anchor hashes are preserved; the tiny build test is not pooled with the representative anchor as one response-model sample. Reference source was `/path/to/shared/hpcg`, commit `114602d458d1034faa52b71e4c15aba9b3a17698` with the retained setup edit. Recorded source hash was `dd94e9371a3f1b21972f60a84d8a787137b6771ef5df60fac08c9a50404596ca`. The official controller/settings hashes and exact run paths are in the experiment record.

Admission held a non-blocking advisory lock across reconciliation, budget checking, atomic intent persistence and submission. Intent was persisted **before** `sbatch`. Pending, running, completed, failed, cancelled and ambiguous submissions retained their full reservations; idle allocated cores still cost 288/node. Reconciliation conservatively included matching scheduler exposure and blocked unknown/unbounded submissions. Concurrent calls against the same ledger could not both reserve its remaining allowance.

Scheduler queries were scoped to the submitting user/account, **not the team's live SAFE balance**. Pending `sacct` records with zero/blank allocated resources were reconciled against `squeue` requested nodes/time, or bounded request data. Missing accounting, an ambiguous submission response or unknown exposure blocked progress rather than prompting a blind retry. Successful workers submitted successors before exiting; no login-node daemon or SSH session had to remain alive.

Invalid/incomplete HPCG output and unexpected worker failures created `STOP` before successor admission. Runtime bounds, finish deadlines, pending limits, no automatic requeue and explicit failure acknowledgement were safeguards. Failed fixed-sequence scales were not skipped or retried. These behaviors are implementation properties with regression coverage; not every deliberate live failure scenario was tested.

## Completed validation and resource use

| Stage | Jobs | Demonstrated behavior |
|---|---|---|
| Chaining canary | 558642 → 558643 | VALID tiny runs, successor submission, `max_trials` stop; 19.2 reserved / 20 cap |
| GNU / AOCC / strict CCE | 558644 / 558647 / 558649 | Isolated compilation and numerical validation; each 57.6 reserved / 60 cap |
| Adaptive diagnostics | 558650, 558651, 558653, 558654, 558656, 558657, 558658, 558659, 558660 | Nine VALID results, measured selection and repeats, no-fit reservation stop |
| Final sequence | 565006 → 566113 → 569661 | VALID official-duration 1/2/4-node reports, fixed coverage, `max_trials` stop |

The initial **41-test Cirrus pass** and expanded **58-test Cirrus pass** were recorded by the team; the expanded local pass has retained output from the earlier implementation review. This finalisation did not rerun tests, and a retained expanded-suite Cirrus console log was not located. Automated coverage includes concurrency, pending-resource reconciliation, budgets, deadlines, failure stops, energy joins, sequence order and HPL compatibility.

Actual allocation use was **190.16 core-hours** for the overnight campaign and **1127.44** for the final sequence; durable reservations were **489.6** and **1478.4**. Allocation cost uses `ElapsedRaw×AllocCPUS/3600`; ledger reservations use full allocation limits, including margins. The final sequence's 350.96-hour reservation/actual gap was not refunded to start more experiments. Historical team account estimates and top-ups are recorded only as context in the final log, not as a current budget.

## Result validation and energy scopes

A usable result required successful benchmark execution, one fresh summary, finite positive GFLOP/s, four passed numerical tests, matching ranks/threads/local dimensions, plausible time and safe reported memory. Final eligibility also required **at least 1800 reported seconds** and the memory minimum. All three author's final records passed. The [HPCG FAQ](https://hpcg-benchmark.org/faq/) supplies the generic duration/size requirements; a controller decision does not establish formal competition acceptance.

The dedicated controller optimised **performance only**. Efficiency/alternating objectives were rejected because timed-window energy had not been verified. HPL retained its existing whole-job efficiency calculation with an explicit scope label. No original result fields or HPL reporting behavior were changed during documentation finalisation.

| Code path | Actual energy interval and field treatment |
|---|---|
| `results.parse_sacct()` | Whole-job energy; current HPCG handling excludes it from benchmark efficiency; HPL retains its labelled historical workflow |
| `jobs.ENERGY_WRAPPER` / `read_pm_counters()` | Start/end readings around the full benchmark process on each node; time window includes setup/validation |
| `results.make_row()` | GFLOP/s divided by joules/window seconds when the source status permits; a populated legacy field does not prove internal timed-window measurement |
| `accounting.step_estimate()` | Completed identified wrapper-step joules/elapsed, then GFLOP/s divided by power; separate estimate with `benchmark_window_energy_verified=false` |

The dedicated author's jobs had one benchmark step `.0`. Worker captures archived all allocation/step rows and separate receipts; later collection recovered final completed totals after the last worker exited. The final file is `campaign-official-144-20261015-01/accounting/20261015T195613.739074Z-c77bbeb3.psv`. The original benchmark `gflops_per_w` remained null; archival estimates were not substituted into that field.

Rory's legacy paired jobs are different: the final two-node benchmarks were **571864.2 and 571864.3**, with separate node-check/telemetry steps. Per-node process-counter totals reconstruct the reported estimates, and agree closely with the corresponding Slurm step joules. The archived two-node CSV rows remain **`energy_status=unverified_multinode` with blank power/efficiency fields**; arithmetic cross-checks in the final log do not change that flag. Older one-node counter CSVs already had populated fields, and an even earlier author's CSV had whole-job efficiency values. All remain unchanged and separately labelled.

No sum of overlapping allocation, batch, extern, telemetry and benchmark-step energies is valid. No verified campaign here isolates energy to HPCG's internal timed loop. Accessible process counters on Rory's nodes are now evidenced; exact timed-region instrumentation, sensor calibration and synchronised all-node boundaries remain unsupported. Earlier claims that no usable counter was available describe the initial controller deployment, not the final team evidence.

## Evidence, limitations and attribution of later runs

Author's campaign root: `/path/to/shared/hpcg/runs/example-user`. Original dedicated code lives in `controller-review/` and `controller-official-20261015-v1/`; corresponding ledgers/builds/reports remain in the campaign directories. A local backup is the private evidence backup.

Rory's verified evidence is in `/path/to/shared/team-archive/RAW_ARCHIVE/teammate/hpcg-campaign`. The four independently inspected reduced-core long reports are Rory's work, not results produced by the author's autonomous sequence. Their input/scripts/modules and current executable hash support reference-build identity, but the older CSV lacks per-run binary hashes. The reported 96-rank point still lacks primary artefacts in the reviewed evidence.

The controller demonstrated bounded normal operation and reproducible decisions; it did not prove an optimal compiler/layout, statistical significance, memory-bandwidth saturation or correct handling of every site failure. The final log includes the separate throughput/scaling/efficiency results, primary report paths, historical resource accounting and submission-evidence assessment. Live crash recovery and deliberate contention tests, detailed EPCC 2026 package compliance, presentation completeness and formal acceptance were not certified. No further benchmark execution is part of this completed record.
