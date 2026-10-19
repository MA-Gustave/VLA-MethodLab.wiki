> **Evidence snapshot — 18 October 2026.** MethodLab is a separate research and validation repository; the shipped engine is VectorPath-RVV. Historical campaigns remain reproducible evidence, not new claims about a live GitHub branch.

# Publication security and ethics for logs and releases

Release claims must be reproducible while preserving private environment information. **Do not upload** live `.env`, API tokens, SSH keys, passwords, session cookies, console transcripts containing credentials, personal home paths or unredacted job outputs from private infrastructure. Retain unchanged originals **privately** when needed for scientific integrity.

## Shareable versus sensitive material

| Item | Can publish | Check first |
|---|---|---|
| Test 106 per-document throughput ratios and method | Generally yes | Comparator name (`official 5.0.4 fallback`), corpus hashing, host/compiler scope |
| Frozen source and checksums | Yes after review | Licences, full diff, attribution, private paths and generated single-header |
| Raw measurement ZIPs | Conditional | Account/host names, scheduler IDs, absolute paths, hidden filenames, private documents |
| `valgrindresults` and CI logs | Conditional | Repository separation, x86/default scope, embedded paths/tokens, only subset inspected |
| SSH keys, `.env`, tokens, passwords | **Never** | Exclude entirely |

Do not present a sampled x86/default Valgrind log as **native RVV safety certification**, or a successful related-repo workflow as proof the unpublished VectorPath commit was tested. Publish negative small-JSON and dense-escape findings alongside gains. Do not imply official simdjson endorsement; carry original credits and applicable licences.

Where a Cloud-V resource acknowledgement is warranted, describe the hosting contribution without remote access endpoints or account data.

See [rights and provenance](Rights-and-Provenance), [CI detail](CI-74-to-78), [evidence custody](Final-Release-Evidence).
