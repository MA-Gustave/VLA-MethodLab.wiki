> **Evidence snapshot — 18 October 2026.** MethodLab is a separate research and validation repository; the shipped engine is VectorPath-RVV. Historical campaigns remain reproducible evidence, not new claims about a live GitHub branch.

# Performance results — measured gains and limitations

## Final frozen release candidate (Test 106)

| Comparison | Cloud-V native GCC | EPCC LLVM 16 |
|---|---:|---:|
| `VP_STABLE` / official simdjson **5.0.4 fallback**, 18 public JSON | **1.6007× (+60.07%)** | **1.8946× (+89.46%)** |
| Stable / original A2 on the same host | **1.00001× (+0.001%)** | **0.99959× (−0.041%)** |
| Stable Stage 1 / official fallback | 2.0376× | 2.5035× |
| Stable Stage 2 / official fallback | 1.2727× | 1.4687× |
| 95 tiny valid JSONTestSuite documents / official fallback | **0.6665× (−33.35%)** | **0.8497× (−15.03%)** |

**The 18 public JSONs are the primary confirmation population** and weighted equally in the geometric mean. The 95 tiny files range 2–110 bytes (median 8); treat them as a separate, unfavorable size stratum. Stage 1 / Stage 2 are distinct timed operations, not additive throughput components. Official fallback is not the fastest official x86 or an official RVV backend.

## Experimental Stage 2: why we are not shipping it by default

| Incremental DOM throughput vs A2 on 18 public JSONs | Cloud-V | EPCC |
|---|---:|---:|
| `VP_SIMPLE` | **−0.354%** | **+0.309%** |
| `VP_NL4` | **−0.628%** | **+0.382%** |

`VP_NL4` fails the Cloud-V release gate, with 0.9797× on `twitterescaped.json`. Dense synthetic escape workloads gain a lot (e.g. SIMPLE_RUN mixed **+34.34% Cloud-V / +39.19% EPCC**) but do not represent normal public workload distribution. Stable A2, original Stage 2, remains the chosen configuration.

## Historical campaigns (not identical denominators/procedures)

| Test | Cloud-V vs external baseline | EPCC vs external baseline | Caveat |
|---|---:|---:|---|
| 89 | +64.1% | — | official 5.0.3 **VLS256**, exploratory corpus |
| 101 | +62.90% | +88.74% | official 5.0.4 fallback, different DOM benchmark procedure |
| 102 | +60.74% | +89.24% | diagnostic stage timings |
| 104 | +59.45% | +89.44% | independent correctness corpus |
| **106** | **+60.07%** | **+89.46%** | frozen candidate, same-host A2 non-regression gate |

Historical percentages are not additive and cannot be used to prove an optimization regression without identical code, tools and conditions. Within Test 106, stable/old-A2 outputs had identical binary SHA-256 on each host.

Read [18 per-document table](Test-106-Per-Document), [method](Benchmark-Methodology), [Test 106 gate](Test-106-Release-Validation), [historical registry](Campaigns-101-to-106).
