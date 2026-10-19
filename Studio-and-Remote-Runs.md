> **Evidence snapshot — 18 October 2026.** MethodLab is a separate research and validation repository; the shipped engine is VectorPath-RVV. Historical campaigns remain reproducible evidence, not new claims about a live GitHub branch.

# Studio: Cloud-V, EPCC and local release audit

## Three execution types

| Kind | Example | Remote requirements | Runtime meaning |
|---|---|---|---|
| Cloud-V native | Test 106 on `bpf3-16G-2` | SSH, GCC compile, detached native job | Full benchmark elapsed time, status files, measured rows |
| EPCC scheduler | Test 106 on `rvc02` | SSH, LLVM cross-build, Slurm | Queue+build+native Slurm run; verify job ID |
| **Local evidence audit** | **Test 107** | **None** | Reads two existing result ZIPs; **no benchmarking** |

## For remote historical reruns only

- Verify the 18 pinned Performance JSON and JSONTestSuite Conformance corpus SHA-256; confirm target backend and toolchain.
- Select the correct test. Press **Run once**, wait for an actual detached PID or Slurm job ID, then trust **remote status and ZIP presence** over an old UI label.
- The historic Test 103 “Preparing” despite a completed server job was a Studio registration/status bug, not evidence of a failed native campaign. Never launch a duplicate benchmark because Refresh seems stale.
- Capture complete status/build/results even for a preflight error; do not publish performance if correctness failed.

## Test 107 local workflow and known issue

Inputs are Test 106 Cloud-V + EPCC result ZIP files, **optionally** full VectorPath source ZIP; select them *without extracting*. MethodLab's nested `vectorpath_rc_sources.zip` is a small **Test 106 build overlay**, not the complete optional Test 107 source package. An observed Tkinter GUI invocation stopped responding for approximately **one hour**; this is abnormal for an offline audit. The previous audited report is sufficient as research evidence; investigate GUI threading separately rather than rerun Test 106.

## Operating the cleaned directory

Keep `engine/` historic SHA-pinned; put source candidate in `release_candidates/` and native archives in the results/evidence area. Preserve old `results/runs/` relative paths where diagnostic tools depend on them. Clean root does **not** mean deleting source history.

For publishing, sanitize host identities, paths, job logs, SSH commands and credentials. See [archive policy](Results-and-Archive-Layout) and [publication security](Publication-Security).
