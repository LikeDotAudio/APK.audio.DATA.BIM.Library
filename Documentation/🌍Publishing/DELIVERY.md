# Delivery — library

## Delivered 2026-11-11 – 2026-11-12

From this repository's own commits (the commit message is the record):

- ROAD-3664: parts for the bench devices the library did not have (`a8cbc34`)
- parts: protocols.scpi of 9 instrument parts = their fixed .komand tables (`b14852b`)
- 33220A part: Get_Secure_State scpi CAL:SECure:STATe? (the unit rejects the long form; matches the table so generate_panels keeps it) (`67e8140`)
- keysight/_maker.json: Agilent's 00:30:D3 OUI (the bench E5810 gateway and its LAN instruments) (ROAD-3680) (`f9ef2e3`)
- keysight/4263a: protocols.scpi = the fixed 4263A.komand (4263B manual paths, load commands out, the owner's L/C/R rigs); LCR.json frames without the electronic-load block (`9e0389a`)
- keysight/6610xA: protocols.scpi = the current .komand tables, IFC twins rewritten (ROAD-3706) (`9cdf1a7`)
- keysight/54641d + portable-one-dual-domain: protocols.scpi = their .komand with the new selector options and individuals (54641D from the InfiniiVision 6000 guide; Porta_one Set_Dost_Stdo) (`6f83831`)
- trendnet/teg-240ws: the bench switch's part, from TRENDnet's own C1.0R datasheet (ROAD-3719) (`91b80ee`)
- 6 powered AV/comm parts: power.voltage_v from their own mains-inlet label (ROAD-3707) (`274ff92`)
- library: instrument parts updated; protocol screen + sound parts; keysight/to (`81441c9`)
- wiki: lanes, README and smoke result refreshed (wiki.py + smoke.py) (`d4553cd`)
- wiki: smoke result on the home page (`a5767e4`)
- 2 network parts: port Protocols from their own port signal text (ROAD-3736) (`5979ab3`)

## Releases
- **Released `2.0.0`, tag `v2.0.0`** (2026-11-05, ROAD-3452, the owner's V2) — no SDK pin; every manifest says 2.0.0; GitHub release `v2.0.0`.
