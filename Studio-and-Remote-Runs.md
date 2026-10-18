# Studio — Cloud-V / EPCC operations and result retrieval

The Windows Studio operates two independent machine profiles. **Cloud-V uses native GCC**; **EPCC builds with LLVM16 on the login node and submits work through Slurm**. Remote jobs continue after Studio disconnects only once their process or scheduler launch has been confirmed.

## Running a controlled experiment

1. Keep `engine/` pinned for older Tests 101–105. Use Test 106's separate overlay for the new VectorPath RC.
2. In **JSON Corpus**, confirm both pinned **Performance** (18 original JSONs) and **Conformance** (JSONTestSuite) inputs; the launcher synchronizes and SHA-validates remote copies.
3. Select the intended test number in **Tests**, then **Refresh → Run** once. Wait for Cloud-V detached PID or EPCC Slurm job ID before disconnecting.
4. Watch **phase / rows / last update / completed status**, not just elapsed time. Build, queue and measured runtime differ; a folder age of 8 hours alone is not proof of 8 hours of measurement.
5. When remote `statusNNN.json` says `completed` and the result ZIP exists, Studio should show **Completed / ZIP ready**; use **Download** and retain the archive. Failure packets may be downloadable even without a success verdict.

## If Studio says Preparing while server says Completed

The Test 103 incident was an **UI campaign-registration/refresh problem**, not a failure of the benchmark: Cloud-V's native run had `completed` and 118,560 rows while Studio still showed Preparing. Local patches for Tests 103/104 subsequently fixed campaign IDs, result-panel routing and exception isolation. Confirm the installed Lab includes the latest patch; **do not rerun a completed native campaign merely to fix its UI state**.

For Test 106 specifically, use `test106-cloudv-runs/` or `test106-epcc-runs/`, inspect `status106.json`, build logs, `public_gate106.json` and `test106_results.zip`; never merge machine folders. If a run fails preflight or native correctness, preserve its diagnostic archive and do not claim performance qualification.

## Publish responsibly

Results archives, logs and local workstation caches can contain personal paths, addresses, hostnames and SSH trace information. Follow [Publication Security](Publication-Security) and publish sanitized metrics, source SHA-256, compiler identities, manifests and negative cases rather than raw credential-bearing consoles.
