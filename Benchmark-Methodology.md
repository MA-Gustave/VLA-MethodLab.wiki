# Benchmark Methodology

Native GCC `-O3` on Linux riscv64 hardware with RVV VLEN256; direct source
compilation for each fixed engine profile and a separately built official
simdjson v5.0.3 VLS256 baseline. Timings are wall-clock medians of three
repetitions; geometric means are computed on measurements paired by input,
phase, iteration count and trial.

Stage 1 and Stage 2 are separately invoked internal implementation methods;
these timings do not sum to public DOM parse time. The 8h data has 169 valid /
24 invalid JSON probe cases per configuration, not exhaustive JSON semantics.

[Complete methodology](https://github.com/MA-Gustave/vla-methodlab/blob/main/docs/METHODOLOGY.md)
