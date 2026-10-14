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

The attach tool copies the engine into a local ignored `engine/` directory. It refuses to overwrite an existing engine; back it up and remove it manually if needed. It does not access the network or push code.

Native benchmarking requires a supported RVV-capable Linux target, compatible toolchain, a verified SSH host key, user-managed credentials and explicit experiment launch. Consult [`README.md`](https://github.com/MA-Gustave/vla-methodlab/blob/main/README.md) and [`orchestrator/.env.example`](https://github.com/MA-Gustave/vla-methodlab/blob/main/orchestrator/.env.example) for setup. No credentials are provided.
