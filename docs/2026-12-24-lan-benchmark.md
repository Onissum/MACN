# Does a third phone help two PCs and two phones?

**24 December 2026 · Physical devices on one LAN · Adaptive mode**

Adding the third phone reduced distributed completion time in all four paired comparisons. The median reduction was **15.34%**. The fifth device completed **270 million of 2 billion samples (13.5%)** across the four five-device jobs.

## Paired timings

Each row compares adjacent distributed jobs. Times include dispatch, network transfer and result collection. Calibration is excluded. The same five devices stayed connected. Only the four selected devices worked in the control condition.

| Pair | Order | Four (s) | Five (s) | Time saved | Fifth device's samples | Fifth device's tasks |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| 1 | 4 → 5 | 1.899466 | 1.711078 | 9.918% | 70,000,000 | 14 |
| 2 | 5 → 4 | 2.090468 | 2.005319 | 4.073% | 65,000,000 | 13 |
| 3 | 5 → 4 | 2.429822 | 1.925391 | 20.760% | 70,000,000 | 14 |
| 4 | 4 → 5 | 2.227711 | 1.730459 | 22.321% | 65,000,000 | 13 |

The fifth phone completed zero tasks in every four-device job and 54 tasks across the five-device jobs.

For each pair, compute `100 × (T4 − T5) / T4`. The median of these four percentages was **15.3389866409%**. The median of the four absolute savings was **342.82055 ms**. Separately, the median times were 2,159.0897 ms with four devices and 1,827.92495 ms with five. Subtracting these two medians gives a different statistic. The session summary used higher precision than the rounded rows above.

## Protocol and correctness

- [Tested source at f230c3a](https://github.com/Onissum/MACN/tree/f230c3afce665569a90ee1c362db6b81d76e3dfd/alpha) on `macn-alpha.5.1-verifier-pool`. The commit identifies the build because report and package version labels differ.
- Node.js 22.24.0 coordinated browser workers over Socket.IO/WebSocket. Each browser used one Web Worker. The session recorded 75 passing local tests and zero failures.
- Each job ran deterministic `monte-carlo-v1` with 500,000,000 samples and seed 42. Each suite ran the reference PC browser alone first, then the distributed group.
- After one excluded five-device warm-up, the eight measured suites ran in order **4–5–5–4–5–4–4–5**. An external controller selected workers via `start-suite` and `nodeIds` without registering as a compute worker. The scheduler retained its history.
- All 16 measured jobs returned **392,697,127 hits**, giving **π ≈ 3.141577016**, with 100/100 tasks per job. The session recorded zero reassignments, duplicates or rejected results. Actual participants matched the selected groups.
- For replication, refresh IDs after reconnects and check `run.job.nodeIds`, accepted contributions and reassignments. Adaptive jobs can admit new workers mid-run. The `cohortChanged` flag alone cannot establish participation. Retain zero-contribution outcomes and report interrupted trials separately.

## Preliminary runs and recovery

Each series below comprised three baseline/distributed pairs at the same seed and sample count. Speedup is relative to one browser worker on the reference PC.

| Series | Median speedup | Observations |
| --- | ---: | --- |
| Two PCs and one phone | 2.666752× | Three contributors in every run |
| Two PCs and two phones, first series | 2.307936× | Four, four, then three contributors. One task recovered |
| Four devices after reconnection | 2.746459× | All four contributed, no reassignments |
| Four devices, repeat 1 | 3.096890× | All four contributed, no reassignments |
| Four devices, repeat 2 | 3.030249× | All four contributed, no reassignments |

In the interrupted run, a phone missed its lease for 901,912 samples. After about 3.065 s the coordinator reassigned the task to a PC, which finished it in about 21.29 ms. The result matched the baseline. A disconnection was observed, although the final connection flag could not establish when it occurred. This incident is separate from the paired timing comparison.

## Interpretation and data availability

The single-worker baseline fluctuated, so even a peak speedup of 4.17× cannot isolate the effect of adding a phone. The paired comparison measures that effect more directly. Its four pairs came from one session with counterbalanced, nonrandom order. Hardware models and browser versions were not recorded. Longer runs and independent sessions would help assess repeatability.

The experiment covers this workload on one LAN. It does not measure full multicore PC performance, GPU computing, Batch mode, ComputeRTC/WebRTC, AI, rendering or Internet-scale operation.

Source: the operator's session summary. This report preserves the supplied paired timings and aggregate results. The local raw JSON logs and external controller are not included.
