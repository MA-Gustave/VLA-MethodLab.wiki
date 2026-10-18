# Getting started — MethodLab plus VectorPath

Place the two code repositories in neighboring folders:

```text
workspace/
  vla-methodlab/
  vectorpath-rvv/
```

In MethodLab:

```bash
python tools/attach_vectorpath.py --source ../vectorpath-rvv
python tools/verify_release.py
python tools/check_publication.py
```

**For a brand-new standalone workspace only:** the attach tool copies the engine into a local ignored `engine/` directory. **Do not run it on the pinned historical MethodLab engine used by Tests 101–105.** It refuses to overwrite an existing engine; back it up and remove it manually if needed. It does not access the network or push code.

Native benchmarking requires a supported RVV-capable Linux target, compatible toolchain, a verified SSH host key, user-managed credentials and explicit experiment launch. Consult [`README.md`](https://github.com/MA-Gustave/vla-methodlab/blob/main/README.md) and [`orchestrator/.env.example`](https://github.com/MA-Gustave/vla-methodlab/blob/main/orchestrator/.env.example) for setup. No credentials are provided.

## Current VectorPath A2 candidate and Test 106

Keep the separately installed **VectorPath-RVV A2 RC** under its own root. Apply the **Test 106 MethodLab DROP ROOT** to VLA-MethodLab without overwriting `engine/`: the new test reconstructs the release candidate in an isolated copy. Prepare 18 Performance JSON files and the JSONTestSuite Conformance corpus under the Studio corpus service, then run Test 106 once on each server. See [Test 106 validation](Test-106-Release-Validation) and [Studio operations](Studio-and-Remote-Runs).
