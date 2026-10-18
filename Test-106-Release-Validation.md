# Test 106 — VectorPath A2 release acceptance

**Prepared on 18 October 2026; not yet approved.** This is a short final A/B to validate that the separately shipped VectorPath-RVV A2 RC retains the old experimental A2 performance. It is **not** a rerun of a Test 103 synthetic-only optimization.

## Version isolation and build variants

The older `engine/` under VLA-MethodLab is source-hash pinned for Tests 101–105:

| Original file | Historical SHA-256 |
|---|---|
| `engine/src/simdjson.cpp` | `fdaea284a48b30ab3e912e1cd3580e920fe186a229faabba97d9b24eed095e16` |
| `engine/src/rvv/engines/engine_plan.h` | `7ebd7d2f4606c9ed9db77bcced50371e669698e5278f1afc4e5369fc5b4e7f4e` |

**Do not overwrite that engine.** The Test 106 patch contains a pinned RC overlay at `release_candidates/vectorpath_a2_rc_20261018/vectorpath_rc_sources.zip`. The worker validates hashes, constructs a separate source copy per run, then independently compiles:

| Binary | Role |
|---|---|
| `OFFICIAL_504` | simdjson 5.0.4 official **fallback**, external comparison only |
| `A2_ORIGINAL` | historical A2, 16 KiB, packed off — **same-machine control** |
| `VP_STABLE` | new VectorPath A2 defaults, original stable Stage 2 |
| `VP_SIMPLE` | new RC with SIMPLE_RUN enabled |
| `VP_NL4` | new RC with SIMPLE_RUN + NL4 enabled |

Cloud-V uses native GCC; EPCC uses existing LLVM16 cross compilation + Slurm on RISC-V. No compiler/hardware pooling is permitted for the headline acceptance gate.

## Data and qualification

- **18 pinned original public simdjson-data JSON** — primary performance gate, each document weighed equally.
- **340 pinned JSONTestSuite cases** — correctness and acceptance/rejection; `i_` inputs are implementation-dependent, not normative, and only mutually accepted `y_` documents enter an independent tiny-JSON performance stratum.
- **206 exact-size synthetic escape probes** checked in preflight. For timed work, 24 explore + 24 independently seeded confirm probes covering newline, mixed and Unicode escapes; never pooled into public performance means.
- Candidate and original outputs checked for DOM agreement, JSONTestSuite conformance and hashed input identity **before benchmarking**. DOM, Stage 1 and Stage 2 measured separately; random paired order, anchor drift recorded.

## Predeclared release gate (confirmation only, on BOTH machines)

- `VP_STABLE / A2_ORIGINAL` public-document geometric mean **≥ 0.995×**.
- No original public document with ratio below **0.980×** without explicit investigation/rejection.
- Zero normative JSONTestSuite failures and zero cross-variant correctness mismatches.
- Review tiny-file regression and synthetic escape families separately.
- Optional SIMPLE_RUN/NL4 are **not promoted** on synthetic speedups alone; require real-world escaped-heavy holdouts and no public regression on both machines.

Result fields include `public_gate106.json`, `conformance106.csv/json`, raw `results106.csv`, `summary106.json` and `REPORT_106.md`; preserve remote/local verified archives and `builds106.json`.

## Operator workflow

1. Apply the **Test 106 MethodLab DROP ROOT to MethodLab only**, without replacing `engine/`; install the VectorPath A2 RC separately in VectorPath's own root.
2. Connect the independent Studio Cloud-V and EPCC windows. In **JSON Corpus**, prepare and SHA-verify Performance and Conformance fixtures.
3. In each **Tests → 106**, click Refresh, Run **once**. Await remote detached PID on Cloud-V or actual Slurm job ID on EPCC.
4. Native measurement budget is **2 h per machine** (one hour exploration and one hour confirmation). Compilation, queueing and copying add time.
5. When complete, Refresh → Download. Keep both `test106_results.zip` packages; compare each 18-file result and correctness gate before declaring the RC shippable.

**No Test 106 remote result is supplied with these wiki sources.** Do not replace `ready to run` with `validated` until both native archives are analyzed.

See [Benchmark Methodology](Benchmark-Methodology) and the separate [VectorPath RC](https://github.com/MA-Gustave/vectorpath-rvv/wiki/Release-Candidate-A2-2026-10-18).
