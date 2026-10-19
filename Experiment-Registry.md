# Experiment Registry

The fixed v5 library contains **15 E00–E14 configurations** plus independent
`upstream_vls256` and historical sparse8 controls. Adaptive Dispatch v2 adds
**A0** (original E14), **A1** (small-size gate) and **A2** (512-byte prefix
classifier) as compile-time A/B settings. The progressive fused A3 engine is
**proposed, not implemented**.

[Pattern catalogue](https://github.com/MA-Gustave/vla-methodlab/blob/main/experiments/PATTERN_LIBRARY.md) ·
[Adaptive design](https://github.com/MA-Gustave/vla-methodlab/blob/main/docs/ADAPTIVE_DISPATCH_V2.md)

Native tests 81–87 can be manually selected using the **integrated Studio**
(`START_STUDIO.ps1` in the Lab repository), or run using the CLI. Test 87
is a 60-minute exploratory prequalification survey with 174 synthetic JSON
scenarios, not a measured result or a validated speedup.

[Exploratory protocol](https://github.com/MA-Gustave/vla-methodlab/blob/main/docs/EXPLORATORY_PREQUALIFICATION_60M.md).

## Newer native series (101–106)

This E00–E14 catalogue predates the later A2 16 KiB reference and Stage 2 investigations. Tests 101–104 measured dedicated RVV A2 versus official **5.0.4 fallback**, not the earlier RVV-VLS256 baseline. Test 105 is a cross-compiler investigation; Test 106 is a **release-candidate gate**, neither is a completed native result in the supplied record. The release goal is **freeze after validation**, not an autonomous tuner. See [campaign registry](Campaigns-101-to-106) and [Test 106](Test-106-Release-Validation).

## Release-phase disposition (18 October 2026)

This registry predates the final native release comparison. Tests **101–104** are completed RISC-V research evidence; **105** is a compiler/toolchain protocol with no verified native cross-over; **106** is the **completed native VectorPath A2 acceptance**; **107** is the **completed offline formal evidence gate**, not a new benchmark. See [current campaign registry](Campaigns-101-to-106), [Test 106](Test-106-Release-Validation), [Test 107](Test-107-Formal-Audit).
