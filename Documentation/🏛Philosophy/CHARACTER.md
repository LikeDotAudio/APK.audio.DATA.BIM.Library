# Character: the BIM library data

This repository is a catalogue that admits what it does not know. About three parts in five are stubs. They stay, with their maker and model, and wait.

## What it cares about

- **Honesty about data.** `part.py` says it: "unknown" and "zero" are different answers and the store must not blur them.
- **Privacy.** The importer copies named fields only from the Symbols seeds. Its words: "THE SYMBOLS SEEDS ARE READ THROUGH AN ALLOWLIST, never a denylist" (`importers/import_all.py`, module docstring).
- **Interchange.** Each part has an IFC twin beside it, so another BIM tool needs no APK.audio code.

## Voice

The data is plain. The commit messages are not shy about their sources:

- "keysight/4263a: protocols.scpi = the fixed 4263A.komand (4263B manual paths, load commands out, the owner's L/C/R rigs)"
- "trendnet/teg-240ws: the bench switch's part, from TRENDnet's own C1.0R datasheet (ROAD-3719)"
- "IFC twins: 139 symbols past the BMP are written as \X4\ (they were dropped to IFCLABEL(''))"

## Odd choices, and why

- **Two files per part.** The IFC file is derived, but it is stored, because the owner decided so on 2026-11-06.
- **Emoji as data.** A maker has an `icon`, and a part can have a `symbol`. The last bullet of the voice section shows the scar.
- **Screws are square drive.** `bim/part.py:231` refuses a screw part that names another drive.
- **A shotgun-shell microphone** is in the first folder, `12-gauge-microphones`. The catalogue takes a device as it is.
