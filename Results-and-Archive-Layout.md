> **Evidence snapshot — 18 October 2026.** MethodLab is a separate research and validation repository; the shipped engine is VectorPath-RVV. Historical campaigns remain reproducible evidence, not new claims about a live GitHub branch.

# Results, logs-reports and delivery archive layout

The cleaned MethodLab repository distinguishes **active code**, **historical experiment results** and **large native evidence bundles**. The folder layout in an extracted local distribution may differ from the current GitHub `main` tree; do not assert these files are live on GitHub without checking that commit.

```text
VLA-MethodLab/
  studio/                        Windows Cloud-V / EPCC UI and Test 107 integration
  engine/                        historical pinned implementation; DO NOT overwrite
  tools/                         benchmark and evidence verification scripts
  release_candidates/
    vectorpath_a2_rc_20261018/
      vectorpath_rc_sources.zip  build overlay consumed by Test 106
  results/
    runs/                        historical data, retain paths for legacy tools
    releases/                    published reports / normalized final evidence
  logs-reports/
    raw-native/                  original completed run ZIPs, classified by test
    reports/                     report copies by machine/study
  docs/                          research history, manifests, release guidance
```

**Important:** the **complete frozen VectorPath source ZIP** optionally selected by Test 107 should be stored **beside**, not unzipped *into*, `release_candidates/`. The small nested `vectorpath_rc_sources.zip` overlay is needed for Test 106 replay and is **not interchangeable** with the full source ZIP.

## Retention policy

- **Keep original native Test 106 ZIPs byte-identical**. Test 107 uses them as evidence inputs.
- **Keep historical 101–105 archive data** even if the current release does not use every experiment; historical figures (+64.1% Test 89 or +62.90% Test 101) need their original comparator metadata.
- **Keep Test 107 audit records**, including its historical CI hold; add newer CI evidence as separate material.
- **Do not rename/delete `results/runs/` paths blindly**: older diagnostic scripts may refer to their original locations.
- **`logs-reports` first-pass classification** means moving/categorizing existing original ZIPs/reports without rewriting data; a later **second pass** may standardize filenames, metadata and reports, but should preserve original byte-identical assets and hashes.
- Root folder housekeeping does not entitle deleting `studio/`, `engine/`, `orchestrator/`, `experiments/`, or test registry/manifest code.

## Verify before publishing

For each raw ZIP, record name, machine, test number, completion state, source/corpus hashes if supplied and archive SHA-256. Keep the mapping to the public, conformance and synthetic subsets. Maintain a small release manifest showing **which SHA of which archive** supports each headline figure. Never recompute a primary result from only report text if the underlying raw CSV remains available.

See [full evidence register](Final-Release-Evidence), [publication security](Publication-Security), [reproducibility](Reproducibility).
