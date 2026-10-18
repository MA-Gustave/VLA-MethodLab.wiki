# Benchmark methodology — historical E14 and modern A2

**Do not combine the two baseline families.**

## Historical 3h/8h E14 studies (10–11 October 2026)

Historical MethodLab records compared E14 with official simdjson **v5.0.3 RVV-VLS256** using native GCC `-O3`, wall-clock medians and paired geometric ratios. The 8h observations used a limited fixed case set and do not prove full JSON semantics. Their 1.473×/1.502× DOM ratios are not directly comparable to the later A2 results.

## Tests 101–104 — A2 RVV versus official fallback

- External baseline: official **simdjson 5.0.4 fallback**, rather than matched RVV. The experiment uses dedicated **RVV A2**, threshold 16 KiB and packed controls disabled.
- Run A2 on **EPCC (LLVM16)** and **Cloud-V (native GCC)**, each with independent native CPU, environment and binary identity. No pooling of machine results.
- Keep **18 original pinned public simdjson-data** separate from synthetic density probes and 95 unusually tiny valid JSONTestSuite files. The latter are compliance-oriented micro-documents, not a representative large-file speed metric.
- Pair candidate and comparator within a round/document, average repeated log ratios within each document, then calculate a **document-equal geometric mean**. Repeated timing runs do not create new independent JSON inputs.
- Report native DOM, Stage 1 and Stage 2 as **separately timed operations**. Their GB/s values are not additive; subtracting Stage 1 from DOM is not a valid Stage 2 attribution.
- Preserve actual raw-backslash density, type (`\\n`, `\\uXXXX`, quote, slash), size and pre-512-byte placement. At extreme densities, homemade probes are **stress cases**, not population estimates of real inputs.

## Test 106 — release-specific same-backend A/B

The final comparison is **`VP_STABLE` versus `A2_ORIGINAL` on the same compiler, input and machine**. Official 5.0.4 fallback is contextual evidence only. The public gate requires a file-equal 18-document geometric ratio ≥0.995× and investigation of any <0.980× document, plus zero correctness disagreement. Separate confirmation from exploration and keep native evidence on **both machines**. Read [Test 106 validation](Test-106-Release-Validation).

[Historical methodology](https://github.com/MA-Gustave/vla-methodlab/blob/main/docs/METHODOLOGY.md) · [Experiments](Campaigns-101-to-106)
