> **Evidence snapshot — 18 October 2026.** MethodLab is a separate research and validation repository; the shipped engine is VectorPath-RVV. Historical campaigns remain reproducible evidence, not new claims about a live GitHub branch.

# Test 106 — completed native VectorPath release qualification

**Status:** **COMPLETED on Cloud-V and EPCC** on 18 October 2026; **ENGINE PASS** for stable profile. This supersedes the older prepared-only protocol in previous wiki snapshots. Native measurements are archived; this is not a request to launch another two-hour run.

## Why Test 106 was run

Ensure that a separately distributable VectorPath source snapshot using **A2 level 2 / 16 KiB / packed off / original Stage 2** reproduces MethodLab's established A2 performance, independent of the official fallback comparator.

**Two baselines, two claims:** `VP_STABLE/A2_ORIGINAL` is the **internal consolidation gate**. `VP_STABLE/OFFICIAL_504` is the **external reported throughput** against official simdjson 5.0.4 **fallback**. The shipped fork remains **simdjson 5.0.3-derived**.

## Five binaries per target

| Build | Meaning |
|---|---|
| `OFFICIAL_504` | Official 5.0.4 fallback performance comparator |
| `A2_ORIGINAL` | Pinned historical A2/16 KiB/packed off control |
| `VP_STABLE` | Frozen VectorPath A2, original stable Stage 2, chosen for delivery |
| `VP_SIMPLE` | `SIMPLE_RUN` optional research branch |
| `VP_NL4` | `SIMPLE_RUN` + NL4 optional research branch |

MethodLab `engine/` was preserved unchanged; the separate release-candidate overlay was staged in `release_candidates/vectorpath_a2_rc_20261018/vectorpath_rc_sources.zip`, then applied into isolated run/build source copies. **This small overlay is not the complete VectorPath source-distribution ZIP** checked optionally by Test 107.

Historical fingerprints (before candidate modifications): `engine/src/simdjson.cpp` `fdaea284a48b30ab3e912e1cd3580e920fe186a229faabba97d9b24eed095e16`; `engine/src/rvv/engines/engine_plan.h` `7ebd7d2f4606c9ed9db77bcced50371e669698e5278f1afc4e5369fc5b4e7f4e`. These **are not the patched release candidate source hashes**.

## Recorded native runs and gates

| Property | Cloud-V | EPCC |
|---|---:|---:|
| Native target | `bpf3-16G-2`, GCC | `rvc02`, Clang 16 |
| All Test 106 measurement rows | 92,435 | 75,400 |
| Completed rounds | 136 | 111 |
| `VP_STABLE/OFFICIAL_504` on 18 public JSONs | **1.6007× (+60.07%)** | **1.8946× (+89.46%)** |
| `VP_STABLE/A2_ORIGINAL` geomean | **1.00001× (+0.001%)** | **0.99959× (−0.041%)** |
| Worst public document vs A2 | 0.9976× | 0.9970× |
| JSONTestSuite conformance cases | 340, 0 reported mismatch | 340, 0 reported mismatch |
| Stable-vs-A2 binary SHA equality on same host | Yes | Yes |
| **Release gate** | **PASS** | **PASS** |

**Acceptance rule, fixed before confirmation:** geometric mean stable/A2 across 18 public files **≥0.995×**, and investigate any per-file ratio **below 0.980×**. All pass for `VP_STABLE`. `VP_NL4` fails on Cloud-V (0.9797× on `twitterescaped.json`), and is **not a release default**. `VP_SIMPLE` passes formal thresholds but remains opt-in because there is no compelling uniform public benefit.

## Correctness and non-representative performance populations

- **18 original pinned public JSONs:** performance headline, **confirmation only**, equal document weighting.
- **340 JSONTestSuite cases on each host:** conformance; invalid `n_` and ambiguous `i_` are **not** part of the throughput headline.
- **95 very small valid `y_` fixtures:** measured separately, median **8 bytes**; `VP_STABLE/OFFICIAL_504` **0.6665× Cloud-V** and **0.8497× EPCC**. Real limitation, not a correctness mismatch.
- **Synthetic newline/mixed/Unicode escapes:** research diagnostics; giant gains on dense escapes for optional decoders, **not** an argument for global promotion.

## Source identity and reporting

The five relevant patched C++ source files in the frozen **full VectorPath distribution** are SHA-identical to the Test 106 manifests. Within each host `VP_STABLE` and `A2_ORIGINAL` had identical ELF SHA-256. Keep source and binary identity claims scoped accordingly; do not assume the independent CI #78 SHA represents this exact source.

**Next:** [all 18 per-file data](Test-106-Per-Document), [final Test 107 evidence audit](Test-107-Formal-Audit), [methodology](Benchmark-Methodology) and [source custody](Final-Release-Evidence).
