# Performance Results

| Study | E14 DOM vs official `rvv_vls256` | Evidence |
|---|---:|---|
| 3h exploration (17 modes) | **1.473×** | [2,469 observations](https://github.com/MA-Gustave/vla-methodlab/blob/main/results/runs/2026-10-10-engine-library-3h/observations.csv) |
| 8h Stage1/Stage2/DOM (4 modes) | **1.502× DOM**, 1.601× Stage 1, 1.298× Stage 2 | [Report](https://github.com/MA-Gustave/vla-methodlab/blob/main/docs/results/2026-10-11-stage-profile-8h.md) |

Important regression: E14 Stage 1 is 0.417× the official reference on JSON
rich in escaped strings, even while DOM is above baseline for that family.
Do not apply global means indiscriminately to specific workloads.
