# APK.audio BIM Library — one part per device model

**Documentation:** [Manual](Documentation/%F0%9F%A7%A9Manual%20and%20Artifacts/MANUAL.md) · [Contracts](Documentation/%F0%9F%A4%9DStandards%20and%20Protocols/CONTRACTS.md) · [Character](Documentation/%F0%9F%8F%9BPhilosophy/CHARACTER.md) · [Ideas](Documentation/%F0%9F%92%A1Notes%20and%20Ideas/DEVELOPMENT-IDEAS.md)

The data repository behind [DATABASE.server.BIM](../../README.md): every device type APK.audio knows,
one file per model, served by that container at `/api/bim/`.

```
<maker>/_maker.json          the maker: name, aka, icon, sector, portal links
<maker>/<model>.bim.json     one part, schema apk.bim.part/1 (see ../bim/part.py)
<maker>/<model>.ifc          its IFC4X3_ADD2 twin: exactly ../bim/ifc.py build(<the JSON>), never hand-edited
```

The path is the id: `qsc/core-110f` lives at `qsc/core-110f.bim.json`. Dimensions are millimetres,
weight kilograms, power watts; a field nobody knows is absent, never 0.

**Every part is stored twice** (owner decision 1, 2026-11-06): the JSON and its `.ifc` twin. A save
through the server writes both or neither (`../bim/twin.py`); after an import, a hand edit or a change
to `../bim/ifc.py`, run `python3 ../tools/ifc/write_twins.py` (idempotent) and commit the twins with
the JSON — `--check` (in `../tests/test_ifc_oracle.py`) fails on any twin that is missing, stale or
orphaned. The front-panel SVG and the OcaBin view are still built on request and never stored here.

**How parts get here.** `../importers/import_all.py` folds every device list the tree used to keep
(OS/BIM parts, the Device editor, BlockBuddy, PanelBuddy's patch-panel vendors, the microphone brands,
the Symbols seed corpus) into this folder; saves from the Device editor and the BIM Store land here
through the server (`sources` then includes `edited`, and a re-import never overwrites them).

**What is never here.** No prices, no internal or vendor ids, no project, customer or location data,
no link to an internal host. The importer reads its sources through an allowlist and its audit fails
the run if anything of that kind gets through.

MIT Licence. Free, for everyone, for ever.

<!-- wiki:smoke -->
**Smoke test** — ✅ PASS 1/1 since 2026-11-12 00:23 EST — [results](Documentation/%F0%9F%A7%A9Manual%20and%20Artifacts/SMOKE.md)
<!-- /wiki:smoke -->
