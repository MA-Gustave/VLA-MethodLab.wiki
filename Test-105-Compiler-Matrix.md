> **Evidence snapshot — 18 October 2026.** MethodLab is a separate research and validation repository; the shipped engine is VectorPath-RVV. Historical campaigns remain reproducible evidence, not new claims about a live GitHub branch.

# Test 105 — proposed GCC × LLVM diagnostic (not native-confirmed)

The Test 103/104 Stage 2 optimizations gained about **+0.3%** on EPCC public documents while losing about **0.3–0.7%** on Cloud-V. The hosts have related X60 core families, but differ in **compiler, affinity, OS and runtime conditions**. A small sign change does not prove hardware or compiler causation.

Test 105 was designed as a two-machine two-compiler test:

| Hardware | GCC | LLVM/Clang |
|---|---|---|
| Cloud-V RVV | historical normal toolchain | desired cross-over |
| EPCC RVV | desired cross-over | historical normal toolchain |

Within each cell the intended candidates are official fallback, A2 original, `SIMPLE_RUN` and `NL4`. The experiment should first **verify compatible RVV toolchain availability** and only compare complete matrices; missing compiler ≠ benchmark result.

**Evidence status as of the supplied archive:** a test package and local syntax/smoke validations were prepared, but **no completed, reproducible native 2×2 result was provided**. It would be methodologically wrong to say that LLVM conclusively explains the Cloud-V/EPCC difference.

The project has chosen to **stop incremental tuning for publication**. The uncompleted matrix belongs to the future-research backlog, not a blocker for the accepted **Test 106 stable A2** release. See [performance interpretations](Performance-Results), [campaign registry](Campaigns-101-to-106).
