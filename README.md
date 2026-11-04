# APK.audio BIM Library — one part per device model

The data repository behind [DATABASE.server.BIM](../../README.md): every device type APK.audio knows,
one file per model, served by that container at `/api/bim/`.

```
<maker>/_maker.json          the maker: name, aka, icon, sector, portal links
<maker>/<model>.bim.json     one part, schema apk.bim.part/1 (see ../bim/part.py)
```

The path is the id: `qsc/core-110f` lives at `qsc/core-110f.bim.json`. Dimensions are millimetres,
weight kilograms, power watts; a field nobody knows is absent, never 0. IFC4, the front-panel SVG
and the OcaBin view are built on request by the server and never stored here.

**How parts get here.** `../importers/import_all.py` folds every device list the tree used to keep
(OS/BIM parts, the Device editor, BlockBuddy, PanelBuddy's patch-panel vendors, the microphone brands,
the Symbols seed corpus) into this folder; saves from the Device editor and the BIM Store land here
through the server (`sources` then includes `edited`, and a re-import never overwrites them).

**What is never here.** No prices, no internal or vendor ids, no project, customer or location data,
no link to an internal host. The importer reads its sources through an allowlist and its audit fails
the run if anything of that kind gets through.

MIT Licence. Free, for everyone, for ever.
