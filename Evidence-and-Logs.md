> **Evidence snapshot — 18 October 2026.** MethodLab is a separate research and validation repository; the shipped engine is VectorPath-RVV. Historical campaigns remain reproducible evidence, not new claims about a live GitHub branch.

# Raw evidence, normalized results and logs

## Research history

The historical engine-library 3-hour and Stage-profile 8-hour runs under `results/runs/` are retained with their original event logs, observation CSVs, ranking and checksums. They used **different experimental populations/baselines** from the final A2 release study. Preserve them as research context, not extra votes in a Test 106 statistical aggregate.

For earlier analysis and specific archived files, see [campaign history](Campaigns-101-to-106) and [storage policy](Results-and-Archive-Layout).

## Current native release evidence

| Item | Content |
|---|---|
| Test 106 Cloud-V ZIP | 92,435 measurement rows, pinned source/corpus and build metadata, 340 JSONTestSuite cases |
| Test 106 EPCC ZIP | 75,400 measurement rows, independent LLVM-target native execution, conformance and checksums |
| Test 106 public final report / CSV | 18 original public document ratios with original A2 and official fallback baselines |
| Test 107 historical audit | Integrity/release thresholds **ENGINE PASS**; original CI **SHIP HOLD** at its creation |
| Related CI #78 UI and partial pasted log | GitHub success on separate repo; five complete clean sampled x86/default Valgrind summaries |
| Complete frozen VectorPath source | Five benchmark-linked C++ source SHA-256 matches and regenerated single-header, separate from MethodLab `engine/` |

Original native ZIP files should be stored **unchanged**, with SHA-256, separate from the code release if bulky. Avoid mixing `.zip` file digests, compiled ELF hashes, code Git commit IDs and source file hashes: they name **different objects**.

## Safety and disclosure

Archives and terminal logs may disclose hostnames, account identifiers, local paths and remote sessions. Publish only sanitized copies with explicit redaction records, while keeping private originals for reproducibility. Never publish credentials, private keys or raw `.env` contents.

More: [release evidence chain](Final-Release-Evidence), [CI detail](CI-74-to-78), [publication security](Publication-Security).
