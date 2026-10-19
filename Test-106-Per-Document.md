> **Evidence snapshot — 18 October 2026.** MethodLab is a separate research and validation repository; the shipped engine is VectorPath-RVV. Historical campaigns remain reproducible evidence, not new claims about a live GitHub branch.

# Test 106 — confirmation data for all 18 public documents

**Column meanings:** stable vs official 5.0.4 **fallback** for the two native hosts, and stable vs unchanged A2 **on the same host**. Each document has equal influence on the main geometric mean. This table does not mix the 95 tiny valid JSONTestSuite files, invalid inputs or artificial escapes.

| Public JSON document | Bytes | Cloud-V stable / official | EPCC stable / official | Cloud-V stable / A2 | EPCC stable / A2 |
|---|---:|---:|---:|---:|---:|
| `apache_builds.json` | 127,275 | 1.719x | 2.210x | 0.9976x | 1.0005x |
| `canada.json` | 2,251,051 | 1.331x | 1.292x | 1.0001x | 0.9998x |
| `citm_catalog.json` | 1,727,204 | 1.528x | 1.758x | 1.0025x | 1.0011x |
| `github_events.json` | 65,132 | 2.076x | 2.658x | 1.0005x | 1.0009x |
| `google_maps_api_compact_response.json` | 11,812 | 1.252x | 1.615x | 1.0006x | 1.0003x |
| `google_maps_api_response.json` | 26,102 | 1.410x | 1.690x | 0.9992x | 0.9993x |
| `gsoc-2018.json` | 3,327,831 | 3.087x | 4.152x | 0.9978x | 0.9988x |
| `instruments.json` | 220,346 | 1.440x | 1.761x | 1.0013x | 1.0011x |
| `marine_ik.json` | 2,983,466 | 1.259x | 1.391x | 1.0023x | 1.0005x |
| `mesh.json` | 723,597 | 1.352x | 1.359x | 1.0018x | 0.9994x |
| `mesh.pretty.json` | 1,577,353 | 1.493x | 1.489x | 0.9994x | 0.9970x |
| `numbers.json` | 150,124 | 1.405x | 1.318x | 1.0000x | 0.9978x |
| `twitter.json` | 631,515 | 1.908x | 2.370x | 1.0011x | 1.0008x |
| `twitter_api_compact_response.json` | 10,075 | 1.767x | 2.283x | 1.0003x | 0.9991x |
| `twitter_api_response.json` | 15,253 | 1.829x | 2.263x | 0.9984x | 0.9996x |
| `twitter_timeline.json` | 42,233 | 1.572x | 1.974x | 1.0005x | 1.0006x |
| `twitterescaped.json` | 562,408 | 1.409x | 1.805x | 0.9983x | 0.9984x |
| `update-center.json` | 533,178 | 1.712x | 2.294x | 0.9985x | 0.9978x |

## Headline and bounds

| Statistic | Cloud-V | EPCC |
|---|---:|---:|
| `VP_STABLE/OFFICIAL_504` document-equal geomean | **1.6007×** | **1.8946×** |
| `VP_STABLE/A2_ORIGINAL` document-equal geomean | **1.00001×** | **0.99959×** |
| Worst stable-vs-A2 public document | 0.9976× (`apache_builds.json`) | 0.9970× (`mesh.pretty.json`) |
| Reported JSONTestSuite correctness | 340/340 | 340/340 |

The internal release gate is **not** a claim that stable is strictly faster on every document, only that it meets the predeclared tolerance and reproduces the old A2 code generation on each host. The 18 files are pinned and do not represent the distribution of all real-world JSON. See [Test 106](Test-106-Release-Validation), [methodology](Benchmark-Methodology), [performance scope](Performance-Results).
