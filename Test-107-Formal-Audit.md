> **Evidence snapshot — 18 October 2026.** MethodLab is a separate research and validation repository; the shipped engine is VectorPath-RVV. Historical campaigns remain reproducible evidence, not new claims about a live GitHub branch.

# Test 107 — formal local audit (not a benchmark)

## Purpose and data flow

Test 106 generated the native measurements. Test 107 **reads the previously archived Test 106 results** and optionally the packaged VectorPath source to verify integrity and publishable claims. It launches **no remote benchmark, SSH job, Slurm job or RISC-V compilation**.

**Required local inputs:** original Test 106 Cloud-V ZIP + original Test 106 EPCC ZIP. **Optional:** full frozen VectorPath source ZIP, to compare five C++ file hashes with release manifests. Keep the ZIP files compressed when selecting them. They may be stored in MethodLab's classified `logs-reports/raw-native/` area or other immutable evidence storage; use their actual file paths.

Do not confuse MethodLab's `release_candidates/vectorpath_a2_rc_20261018/vectorpath_rc_sources.zip` **small overlay** with the **full frozen VectorPath source ZIP**; both have different roles and must be preserved.

## Archived analysis outcome

| Check | Cloud-V | EPCC |
|---|---:|---:|
| Test 106 rows read | 92,435 | 75,400 |
| Stable / official fallback | 1.6007× | 1.8946× |
| Stable / old A2 | +0.001% | −0.041% |
| Worst public document / A2 | 0.9976× | 0.9970× |
| JSONTestSuite cases | 340 PASS | 340 PASS |
| Release engine evidence gate | **PASS** | **PASS** |

The frozen source package's **five benchmark-linked C++ files** were also checked against the native manifests. Historical Test 107 report status: `ENGINE PASS / SHIP HOLD`. **SHIP HOLD reflected the unresolved #74 CI incident at that point**; after that report was generated, runs #75–78 succeeded in a different repository. This is a **dated addendum**, not a change to the original Test 107 output.

## Why not rerun the UI audit for hours?

A local Windows Tkinter Studio invocation was observed stuck as “Not responding” for about **one hour**. That is an interface abnormality; offline archive verification should not require hours. Do not classify it as an RVV engine failure or spend a new night rerunning Test 106. Preserve the already produced formal audit and primary raw Test 106 data. If debugging Studio, work separately on the local UI thread and file I/O.

## Scope / release decision

Test 107 confirms **integrity, stated thresholds and selected source identities** against the supplied evidence; it cannot certify untested memory safety, authenticate the future public Git tag or reproduce native timing by itself. For CI #78 see [CI evidence](CI-74-to-78). For remaining maintainer steps see [final release evidence](Final-Release-Evidence).

More: [Test 106](Test-106-Release-Validation), [archive layout](Results-and-Archive-Layout), [security](Publication-Security).
