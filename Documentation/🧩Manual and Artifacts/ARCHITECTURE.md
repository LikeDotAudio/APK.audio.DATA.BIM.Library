# Architecture: the BIM library data

```
<maker>/_maker.json
<maker>/<model>.bim.json   ──┐  apk.bim.part/1
<maker>/<model>.ifc        ──┘  IFC4X3_ADD2 twin
```

| Actor | Action |
|---|---|
| `bim.store.Library` | reads every file at start, indexes it, reloads when the files change |
| `bim.twin` | writes and removes each JSON and IFC pair |
| `importers/import_all.py` | folds sources into parts, with allowlist and audit |
| `tools/ifc/write_twins.py` | rewrites or checks every twin |
| `tests/test_ifc_oracle.py` | holds the committed twins to the writer |
| `DATABASE.server.BIM` compose | bind-mounts this folder read-write at `/srv/bim/library` |

This repository is a git submodule of the server, at `SRC/library`. A save from the site is therefore a git diff here.
