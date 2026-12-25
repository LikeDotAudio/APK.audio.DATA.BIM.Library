# Principles: the BIM library data

Each rule points at the code, in the server repository, that keeps it.

1. **One model, one file.** A device type is declared once, at `<maker>/<model>.bim.json` (`bim/store.py`).
2. **The path is the id.** No index can disagree with the disk (`bim/part.py:108`).
3. **Unknown is absent.** Nobody writes `null` or `0` for a fact nobody knows (`bim/part.py:131`).
4. **Every part is also an IFC type.** JSON and IFC are written together or not at all (`bim/twin.py:78`).
5. **Derived data stays derived.** Stage, rack height from units, BTU and SVG are computed (`bim/part.py:292`). The `.ifc` twin is the one stored exception, by owner decision 1.
6. **Seeded is not declared.** A field filled by an unverified corpus is marked, and the app says so (`bim/part.py:278`).
7. **A part is price-free.** Cost is project data (`bim/part.py:211`).
8. **Allowlist in, audit out.** Nothing private reaches this public repository (`importers/import_all.py:595`).
9. **A human edit wins.** A part with `edited` in `sources` is never overwritten by an import (`importers/import_all.py:59`).
