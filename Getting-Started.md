> **Evidence snapshot — 18 October 2026.** MethodLab is a separate research and validation repository; the shipped engine is VectorPath-RVV. Historical campaigns remain reproducible evidence, not new claims about a live GitHub branch.

# Getting started — current clean MethodLab distribution

MethodLab and VectorPath are **different repositories**. MethodLab orchestrates controlled RVV benchmarks and preserves history; VectorPath is the source engine being distributed. Do not extract a full VectorPath ZIP **over MethodLab** or replace `engine/` to obtain an A2 release profile.

## Local setup and evidence

- Use the **complete cleaned MethodLab source distribution** in its own directory, with `studio/`, `tools/`, `orchestrator/`, `experiments/`, `engine/` and `results/` intact. Legacy `ZmartZnap`/snapshot tools are separate and were excluded from cleanup decisions.
- Configure Cloud-V/EPCC credentials locally; never publish them, `.env`, SSH keys or tokens.
- For historic runs, find their archived raw ZIPs under the classified `logs-reports/raw-native/` area or the release evidence bundle; **do not regenerate** finished Test 106 measurements solely for final documentation.
- The **Test 107 local audit** consumes both Test 106 ZIPs and optionally the **complete frozen VectorPath source ZIP**; see [Test 107](Test-107-Formal-Audit).

## Which tests do what?

| Test(s) | Action |
|---|---|
| 101–104 | Historical remote native exploratory/confirmation campaigns |
| 105 | Compiler-matrix experiment **prepared**, no native completion proved |
| 106 | Completed remote native **release acceptance** on Cloud-V + EPCC |
| 107 | **Local offline evidence audit**, no SSH/Slurm/compilation; historical audit already completed |

**Caution:** a local Studio Test 107 window froze for about an hour in one user attempt. Do not rerun it unattended or assume it is performing native work. The archived audit evidence is already available and should be preserved.

See [Studio runbook](Studio-and-Remote-Runs), [Test 106](Test-106-Release-Validation), [reproducibility](Reproducibility), [final release evidence](Final-Release-Evidence).
