> **Evidence snapshot — 18 October 2026.** MethodLab is a separate research and validation repository; the shipped engine is VectorPath-RVV. Historical campaigns remain reproducible evidence, not new claims about a live GitHub branch.

# Frozen release evidence — chain of custody and claims

## Separate the code and its proof

**Code distribution:** VectorPath-RVV **complete A2 stable source ZIP**, rebuilt `singleheader/`, `docs/release/FROZEN_SOURCE_MANIFEST.json`, `SHA256SUMS_RELEASE.txt`, licence/provenance notices. Not yet documented as a public tag in this archive.

**Independent native evidence:** Test 106 Cloud-V and EPCC original archives; 167,835 measurement rows, builds and binary hashes, public results, JSONTestSuite and separate synthetic probes. The evidence ZIP can be distributed as a **release asset** rather than checked into the slim engine Git repository.

**Read-only audit:** Test 107 historical report with `ENGINE PASS` and CI `SHIP HOLD` recorded at that time; attach a separately dated addendum for subsequent CI #78 success, **do not silently rewrite its conclusion as if those logs existed earlier**.

**Related CI:** run #78 in `MA-Gustave/Simdjson-rvv-vla`, x86/default-implementation fuzz/Valgrind scope. Do not equate its commit SHA with the VectorPath frozen source without independent manifest comparison.

## Measured claims table

| Claim | Trace / reference |
|---|---|
| +60.07% Cloud-V vs official fallback, 18 public JSON | Test 106 Cloud-V native data; document-equal confirmation geomean |
| +89.46% EPCC vs official fallback, 18 public JSON | Test 106 EPCC native data; same metric |
| Stable reproduces old A2 | Test 106 within-host matched candidate/control, identical ELF hashes |
| 340 JSONTestSuite cases per host without reported discrepancies | Test 106 per-host verdicts; implementation-defined `i_` handled separately |
| Tiny JSON regression | Test 106 95 valid 2–110-byte inputs; 0.6665× Cloud-V / 0.8497× EPCC |
| Optional dense escape improvements | Test 106 synthetic strata; explicitly **not** shipping by default |
| Fuzz/Valgrind CI pass | Separate related repo run #78; sampled x86/default replay, partial log examined |

## Release-evidence ZIP checksums from the frozen source manifest

| Evidence archive | SHA-256 |
|---|---|
| Cloud-V Test 106 original ZIP | `cb0808f0fdc95d2cda99039af78abe8b91349c1d74832254c21df52ac2258168` |
| EPCC Test 106 original ZIP | `d670d27d0811c97dae1427921ed19e397046d01c15de830fa447a95d9bd0b25a` |

These identify **source-archive evidence artifacts**, not Git commits, not the CI Valgrind artifacts, and not binary ELFs. Verify the actual archived file before rehosting or renaming it.

## Minimal final publication bundle

1. Complete **VectorPath source tree** (not just old patch), pinned manifest and licences.
2. **English Test 106 publication report** with all 18 document rows and comparator statement.
3. Original Cloud-V and EPCC Test 106 ZIPs, plus file-level/ZIP SHA-256.
4. Historical Test 107 offline audit and the **CI #78 post-audit addendum**.
5. Final maintainer **Git commit SHA and immutable tag** after reviewing/importing the exact frozen source. Avoid labeling a distribution ZIP as an already existing Git Release.
6. README limitations: no claim versus fastest upstream backend; tiny JSON slower; native RVV memory safety not Valgrind-certified; compiler cause of micro-regression unresolved.

## Security hygiene

Before public upload, search archives for SSH commands, private endpoint information, absolute home paths, private keys, tokens, passwords, Git credentials and personal metadata. Publish a sanitized view when needed, retain untouched private originals and a redaction manifest. Do not delete raw measurements for aesthetic cleanup.

See [evidence storage](Results-and-Archive-Layout), [publication security](Publication-Security), [Test 106](Test-106-Release-Validation), [Test 107](Test-107-Formal-Audit).
