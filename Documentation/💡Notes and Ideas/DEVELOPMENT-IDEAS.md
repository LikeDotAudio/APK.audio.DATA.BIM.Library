# Development ideas: the BIM library data

Directions that the files and the history show. Roadmap items live only in the APK.audio root `roadmap.htm`.

- **The part as the root type.** A part can hold its touch panel, its protocols and its roles (ROAD-3565). Instrument parts already carry `protocols.scpi` equal to their `.komand` tables.
- **Canonical connector ids.** Port connectors moved to one closed vocabulary (ROAD-3580). The words a source used are kept in `connector_as_declared`.
- **IFC as the exchange form.** Stored twins mean a diff shows the IFC change beside the JSON change (ROAD-3580, ROAD-3598).
- **Acoustics and kits.** Loudspeakers carry their definition as parts (ROAD-3582). An `assembly` list names what a unit comes with.
- **Stubs to declared.** `importers/enrich_from_pages.py` fills a stub from the maker's own page, never from a reseller.
- **Scale.** The server keeps the whole library in memory and rebuilds from disk. A change in the folder signature triggers the reload (ROAD-3562).
