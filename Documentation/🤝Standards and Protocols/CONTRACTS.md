# Contracts: the BIM library data

The code that keeps these contracts lives in the parent repository, [DATABASE.server.BIM](../../README.md). Line numbers point into its `SRC/` folder.

## Files

| Path | Content | Kept by |
|---|---|---|
| `<maker>/_maker.json` | maker record: `id`, `name`, `aka`, `icon`, `sector`, portal links | `bim/store.py` |
| `<maker>/<model>.bim.json` | one part, schema `apk.bim.part/1` | `bim/part.py:70`, `bim/store.py:413` (save), `:432` (delete) |
| `<maker>/<model>.ifc` | ISO 16739-1 `IFC4X3_ADD2` twin of the JSON file | `bim/twin.py:78` (write), `:132` (check), `:146` (remove) |

The path is the id. Both segments use only `a-z`, `0-9` and dashes (`bim/part.py:99`, `:154`).

`.gitattributes` keeps both file kinds as LF text. It marks `*.ifc` as generated.

## The part, `apk.bim.part/1`

Top-level keys are a closed, ordered set (`bim/part.py:87`):

`schema id manufacturer maker model part_number name description category class symbol stage physical power ifc ports slots assembly media ext roles protocols panel aka model_aka sources seeded note updated_at`

| Vocabulary | Values | Kept at |
|---|---|---|
| `stage` | `declared`, `seeded`, `stub` | `bim/part.py:75`, derived by `stage_of` at `:278` |
| port `side` | `input`, `output`, `connection`, `supply` | `bim/part.py:73` |
| port `domain` | audio, video, midi, signal, network, control, clock, power, rf, usb, mechanical | `bim/part.py:74` |
| `category` | Audio, Microphones, Video, Network, Control, Power, Infrastructure, Test & Measurement, Computing, Accessories, Concepts, Other | `bim/part.py:79` |
| level unit | `dBu`, `dBV`, `dBm` (never converted) | `bim/part.py:72` |
| `roles` | `inputs`, `metering`, `monitoring`, `source` | `bim/part.py:146` |
| assembly `role` / `place` | mount, fastener, accessory, supply / factory, site | `bim/part.py:151` |

Units: millimetres, kilograms, watts. An unknown field is absent (`bim/part.py:131`).

Rules that block a save (`bim/part.py:335`):

- no price key and no `IfcMonetaryMeasure` anywhere (`:159`, `:211`);
- a screw part is square drive only (`:156`, `:231`);
- the body `id` agrees with the path.

## Bytes and revisions

- `dumps` writes the canonical JSON form (`bim/part.py:430`).
- `rev` is derived from the sha-256 of the canonical part (`bim/part.py:458`).
- Every answer can carry `ref` `{part, url, rev, ...}` (`bim/part.py:454`, `:468`).
- The IFC GlobalId of a type comes from the part id (`bim/part.py:472`), so it is stable.

## Import contract

- Source precedence, highest first: edited, os-bim, device-editor, blockbuddy, symbols, patch-panels, microphones, symbols-stub, library (`importers/import_all.py:59`).
- The Symbols seeds are read through an allowlist (`importers/import_all.py:444`).
- `audit()` fails the run on a forbidden key or value (`importers/import_all.py:571`, `:575`, `:595`).

## External standards

- ISO 16739-1:2024 (IFC), schema `IFC4X3_ADD2`, view `ReferenceView` (the header of every `.ifc`).
- Licence: MIT. Product pictures and pages are links to their publishers; the files are not copied here.

## Audit coverage

Line-by-line audit, 2026-12-24.

Files read: `README.md` (first 30 lines), `.gitattributes`, one `_maker.json`, one `<model>.bim.json` and the head of its `.ifc` twin. The code line numbers on this page were checked against the parent `SRC/`.

First-party files not read: the other data files (about 38 700 `.bim.json`, `.ifc` and `_maker.json` files) are bulk data; only the samples above were read. The repository holds no code.
