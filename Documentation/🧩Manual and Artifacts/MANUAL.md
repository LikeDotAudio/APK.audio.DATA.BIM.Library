# Manual: the BIM library data

This manual is in Simplified Technical English (ASD-STE100).

## Purpose

This repository is the data of the APK.audio BIM library. It holds one part for each device model. Each part is one JSON file and one IFC file.

The repository has no program of its own. The server [DATABASE.server.BIM](../../README.md) reads the files and shows them.

## Before you start

- Get a checkout of this repository.
- To look at the parts in a browser, run the BIM server.
- To write or check the IFC files, use the tools of the BIM server. They are in `../tools/`.

## Find a part

1. Find the folder of the maker.
2. Open the file `<model>.bim.json` in that folder.

For example, the part `qsc/core-110f` is the file `qsc/core-110f.bim.json`.

## See the parts in the browser

1. Start the BIM server (see the [server manual](../../Documentation/%F0%9F%A7%A9Manual%20and%20Artifacts/MANUAL.md)).
2. Open `http://<host>:8160/library` in a browser.
3. Click a lens in the top bar.

The Table lens shows one row for each part.

![Table lens with a search for core](../%F0%9F%93%B8Shots/table.png)

*The BIM library app, Table lens, reading this data.*

The Data quality lens shows which fields are declared, seeded or missing.

![Data quality lens](../%F0%9F%93%B8Shots/data-quality.png)

*The BIM library app, Data quality lens. The app shows declared and seeded parts by default, not stubs.*

## Change a part

CAUTION: Do not edit an `.ifc` file by hand. The test suite finds a twin that does not agree with its JSON file.

The best method is to save the part through the server. The server writes the JSON file and the IFC file together.

To edit a file by hand, do these steps.

1. Edit the `.bim.json` file.
2. From the folder `SRC` of the server, run `python3 tools/ifc/write_twins.py`.
3. Run `python3 tools/ifc/write_twins.py --check`.
4. Commit the JSON file and the IFC file together.

## Do not add these data

WARNING: This repository is public. Do not add prices, internal identifiers, vendor identifiers, project data, customer data or location data.

The server refuses to save a part that has a price key.

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| A test says a twin is stale | The JSON file changed and the IFC file did not | Run `write_twins.py`, then commit both files |
| A test says a twin is orphaned | An IFC file has no JSON file | Delete the IFC file or add the JSON file |
| The server lists a part as invalid | The part breaks a rule in `bim/part.py` | Open `/api/bim/health` and read the `invalid` list |
| A part does not show in the app | Its stage is `stub` | Search with `stage=stub`, or add data to the part |
| A save gets error 409 | The body `id` does not agree with the path | Use the same `id` as the path |

## Limits

- A stub part has a maker, a model and a description only.
- A seeded part has data that nobody has verified.
- A field that nobody knows is absent. It is never zero.
