# Performance results — baseline, gains, regressions

Figures below are **reported historical measurements**, **not** a final release certificate for the new VectorPath RC. Document the native machine, compiler, input corpus and actual implementation of each comparator.

## Historical VLS256 baseline, different experiment

| Study | E14 DOM / official v5.0.3 RVV-VLS256 | Evidence |
|---|---:|---|
| 3h exploratory study | 1.473× | [3h observations](https://github.com/MA-Gustave/vla-methodlab/blob/main/results/runs/2026-10-10-engine-library-3h/observations.csv) |
| 8h stage study | 1.502× DOM, 1.601× Stage 1, 1.298× Stage 2 | [8h report](https://github.com/MA-Gustave/vla-methodlab/blob/main/docs/results/2026-10-11-stage-profile-8h.md) |

These are **not** against the later official v5.0.4 fallback baseline. The 8h E14 Stage 1 was only 0.417× the official reference on escaped-heavy documents; do not infer universal wins.

## Recent original public JSON: A2 / official 5.0.4 fallback

| Run | EPCC DOM | Cloud-V DOM | Scope |
|---|---:|---:|---|
| Test 101 | 1.887× (+88.74%) | 1.629× (+62.90%) | 18 original pinned public JSONs |
| Test 102 | 1.892× (+89.2%) | 1.607× (+60.7%) | 18 originals; Stage 1/2 attribution separately |
| Test 104 | **1.8944× (+89.44%)** | **1.5945× (+59.45%)** | 18 originals; independent conformance corpus |

**These reflect RVV A2 versus official fallback**, not old-to-new VectorPath RC gain. Differences between campaigns include measurement noise. Stage 1 and Stage 2 throughputs are not additive.

## Test 104 Stage 2 variants relative to unchanged A2

| On 18 original public JSONs | EPCC DOM | Cloud-V DOM |
|---|---:|---:|
| SIMPLE_RUN / original A2 | 1.0032× (+0.32%) | 0.9970× (−0.30%) |
| NL4 / original A2 | 1.0030× (+0.30%) | 0.9932× (−0.68%) |

SIMPLE_RUN/NL4 show **large gains** on homemade dense-escape stress inputs, but the public-file result is neutral/mixed; they remain optional and default-disabled in VectorPath's RC.

## Standardized JSONTestSuite micro-documents

Test 104 checked 340 cases per machine, reporting zero conformance-label or cross-variant disagreements. The 95 valid `y_` files are 2–110 bytes, median 8 bytes. Original A2 DOM / official fallback was **0.8501× EPCC** and **0.6591× Cloud-V** on these very small files. Do not pool these with the 18 larger public documents or assert a universal >1× result.

## Release verdict pending

Test 105 (GCC-vs-LLVM) was designed; its final native conclusions are **not available in the supplied evidence**. Test 106 (new VectorPath stable RC vs old A2) has been packaged but **native results are pending**. Refer to [Test 106](Test-106-Release-Validation) before labelling RC stable or shipping a final performance result.
