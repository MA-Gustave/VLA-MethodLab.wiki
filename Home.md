> **Evidence snapshot — 18 October 2026.** MethodLab is a separate research and validation repository; the shipped engine is VectorPath-RVV. Historical campaigns remain reproducible evidence, not new claims about a live GitHub branch.

# VLA-MethodLab — native RVV research and release evidence

**Two projects, different responsibilities:** [VLA-MethodLab](https://github.com/MA-Gustave/VLA-MethodLab) is the benchmark, orchestration, validation and evidence system. [VectorPath-RVV](https://github.com/MA-Gustave/VectorPath-RVV) is the separately distributed C++ engine. MethodLab's historical `engine/` is **not** automatically replaced by VectorPath updates.

## Final outcome — Test 106

| Confirmation, 18 pinned public JSON | Cloud-V GCC | EPCC LLVM 16 |
|---|---:|---:|
| `VP_STABLE` / official simdjson **5.0.4 fallback** | **1.6007× (+60.07%)** | **1.8946× (+89.46%)** |
| `VP_STABLE` / same-machine historical A2 | +0.001% | −0.041% |
| 340-case JSONTestSuite verdict comparisons | 340/340 PASS | 340/340 PASS |

Completed Test 106 yielded **92,435 Cloud-V rows and 75,400 EPCC rows**, with binary-identical `VP_STABLE` / `A2_ORIGINAL` on each host. **Test 107 audited this existing evidence offline**; it did not generate new native data. The newer successful related-repository CI #78 does **not** retroactively change the historic Test 107 “SHIP HOLD” report.

## Documentation map

- [Campaign registry, Tests 101–107](Campaigns-101-to-106) and [baseline methodology](Benchmark-Methodology).
- [Test 106 native validation](Test-106-Release-Validation), [18-file detail](Test-106-Per-Document), and [performance results/limits](Performance-Results).
- [Test 107 offline audit](Test-107-Formal-Audit), including its abnormal GUI hang and evidence workflow.
- [Test 105 compiler matrix](Test-105-Compiler-Matrix) — planned, **not proven completed**.
- [GitHub CI #74–78 scope](CI-74-to-78), [final evidence map](Final-Release-Evidence), and [archive storage](Results-and-Archive-Layout).
- [Studio/remote operations](Studio-and-Remote-Runs), [reproducibility](Reproducibility), [security](Publication-Security), [rights](Rights-and-Provenance).

**Do not generalize results:** a 1.6007× public-document ratio is not an advantage over official optimized RVV/x86 backends or every JSON size. The stable backend is slower on the 95 very small valid JSONTestSuite documents. The historical Test 89 +64.1% Cloud-V used a different baseline/corpus.
