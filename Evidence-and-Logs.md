# Evidence and Logs

- [3h normalized events](https://github.com/MA-Gustave/vla-methodlab/blob/main/results/runs/2026-10-10-engine-library-3h/events.jsonl)
- [3h ranking](https://github.com/MA-Gustave/vla-methodlab/blob/main/results/runs/2026-10-10-engine-library-3h/ranking.csv)
- [8h observations](https://github.com/MA-Gustave/vla-methodlab/blob/main/results/runs/2026-10-11-stage-profile-8h/observations.csv)
- [8h normalized derived event log](https://github.com/MA-Gustave/vla-methodlab/blob/main/results/runs/2026-10-11-stage-profile-8h/events.jsonl)
- [8h SHA256 manifest](https://github.com/MA-Gustave/vla-methodlab/blob/main/results/runs/2026-10-11-stage-profile-8h/SHA256SUMS.txt)

The 8h event log is reconstructed from structured measurements/metadata,
not an original terminal transcript. Do not publish original `.env` files or
SSH session logs containing user/private paths.

## More recent experiment evidence (Tests 101–106)

The earlier 3h/8h links above remain historical **VLS256-reference** evidence. Tests 101–104 use official **5.0.4 fallback** on original public data, with separate synthetic strata. Preserve the raw machine-specific `testNNN_results.zip`, `buildsNNN.json`, `inputsNNN.json`, `resultsNNN.csv`, `summaryNNN.json` and per-test reports. For Test 104 also retain `conformance104.*` and both corpus manifests.

**The release evidence that still must be collected** is the two independent Test 106 archives, including `public_gate106.json`, so the new VectorPath stable RC can be compared to the historical A2 source. Do not describe an unrun Test 106 as a passed release test. See [Campaigns](Campaigns-101-to-106) and [Test 106 validation](Test-106-Release-Validation).
