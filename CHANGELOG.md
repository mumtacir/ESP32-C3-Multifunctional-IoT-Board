# ESP32C3_IoT_Board - schematic change log

## 2026-11-27 - BOM / datasheet field clean-up (fields only, no electrical change)

| Reference | Field | Old | New |
|---|---|---|---|
| J2 | Datasheet | https://www.we-online.com/components/products/datasheet/693072010801.pdf | https://www.molex.com/content/dam/molex/molex-dot-com/products/automated/en-us/3dcadmodelspdf/104/104031/1040310811.pdf |
| Q1 | Datasheet | https://www.onsemi.com/pdf/datasheet/pzt3904-d.pdf | https://www.onsemi.com/pdf/datasheet/mmbt3904lt1-d.pdf |
| Q2 | Datasheet | https://www.onsemi.com/pdf/datasheet/pzt3904-d.pdf | https://www.onsemi.com/pdf/datasheet/mmbt3904lt1-d.pdf |
| U7 | Datasheet | http://www.mouser.com/ds/2/268/22090a-52174.pdf | https://ww1.microchip.com/downloads/aemDocuments/documents/APID/ProductDocuments/DataSheets/MCP73871-Data-Sheet-DS20002090F.pdf |
| D1 | Manufacturer | generic (e.g. Diodes Inc.) | Micro Commercial Components (MCC) |
| D1 | MPN | B5819W | B5819W-TP |
| D1 | Datasheet | (empty) | https://mccsemi.com/pdf/Products/B5817W-B5819W(SOD-123).pdf |
| J3 | Manufacturer | generic | Würth Elektronik |
| J3 | MPN | 1x10 2.54mm pin header | 61301011121 |
| J3 | Datasheet | (empty) | https://www.we-online.com/components/products/datasheet/61301011121.pdf |
| J5 | Manufacturer | generic | Würth Elektronik |
| J5 | MPN | 1x4 2.54mm pin header | 61300411121 |
| J5 | Datasheet | (empty) | https://www.we-online.com/components/products/datasheet/61300411121.pdf |
| C2 | Datasheet | (empty) | https://content.kemet.com/datasheets/KEM_T2005_T491.pdf |
| C5 | Datasheet | (empty) | https://content.kemet.com/datasheets/KEM_T2005_T491.pdf |
| C12 | Datasheet | (empty) | https://content.kemet.com/datasheets/KEM_T2005_T491.pdf |
| D2 | Datasheet | (empty) | https://www.tme.eu/Document/c425f8d9d923820338ff70e5cbf9328a/LTST-C191KGKT.pdf |
| D3 | Datasheet | (empty) | https://uploadcdn.oneyac.com/attachments/files/brand_pdf/lite-on/8B/6F/LTST-C191KSKT.PDF |
| D4 | Datasheet | (empty) | https://www.tme.eu/Document/7b16763d1e933fd24f077141d9c11258/LTST-C191KRKT.pdf |
| D5 | Datasheet | (empty) | https://www.tme.eu/Document/1958fd95ad8de108e97b58b44b45572f/LTST-C191KFKT.pdf |
| D6 | Datasheet | (empty) | https://www.tme.eu/Document/c425f8d9d923820338ff70e5cbf9328a/LTST-C191KGKT.pdf |
| F1 | Datasheet | (empty) | https://www.bourns.com/docs/product-datasheets/mf-msmf.pdf |
| FB1 | Datasheet | (empty) | https://www.murata.com/en-us/products/productdetail?partno=BLM18AG601SN1%23 |
| MK1 | Datasheet | (empty) | https://www.sameskydevices.com/product/resource/cmc-4013-2-smt-tr.pdf |
| SW1 | Datasheet | (empty) | https://configured-product-images.s3.amazonaws.com/Datasheets/TL3342.pdf |
| SW2 | Datasheet | (empty) | https://configured-product-images.s3.amazonaws.com/Datasheets/TL3342.pdf |
| SW3 | Datasheet | (empty) | https://configured-product-images.s3.amazonaws.com/Datasheets/TL3342.pdf |
| J4 | Datasheet | (empty) | https://www.jst-mfg.com/product/pdf/eng/ePH.pdf |
| TP1 | Exclude from BOM (in_bom) | in_bom yes | in_bom no |
| TP2 | Exclude from BOM (in_bom) | in_bom yes | in_bom no |
| TP3 | Exclude from BOM (in_bom) | in_bom yes | in_bom no |
| TP4 | Exclude from BOM (in_bom) | in_bom yes | in_bom no |
| TP5 | Exclude from BOM (in_bom) | in_bom yes | in_bom no |
| TP6 | Exclude from BOM (in_bom) | in_bom yes | in_bom no |
| TP7 | Exclude from BOM (in_bom) | in_bom yes | in_bom no |
| TP8 | Exclude from BOM (in_bom) | in_bom yes | in_bom no |
| TP9 | Exclude from BOM (in_bom) | in_bom yes | in_bom no |
| TP10 | Exclude from BOM (in_bom) | in_bom yes | in_bom no |
| TP11 | Exclude from BOM (in_bom) | in_bom yes | in_bom no |
| TP12 | Exclude from BOM (in_bom) | in_bom yes | in_bom no |
| TP13 | Exclude from BOM (in_bom) | in_bom yes | in_bom no |
| TP14 | Exclude from BOM (in_bom) | in_bom yes | in_bom no |
| TP15 | Exclude from BOM (in_bom) | in_bom yes | in_bom no |
| JP1 | Exclude from BOM (in_bom) | in_bom yes | in_bom no |
| H1 | Exclude from BOM (in_bom) | in_bom yes | in_bom no |
| H2 | Exclude from BOM (in_bom) | in_bom yes | in_bom no |
| H3 | Exclude from BOM (in_bom) | in_bom yes | in_bom no |
| H4 | Exclude from BOM (in_bom) | in_bom yes | in_bom no |

Pending: J1 MPN/Datasheet - waiting for the buying decision (TYPE-C-31-M-12 or JSD0900).
ERC after change: 0 errors, 1 warnings.

## 2026-11-28 - PCB created, placed and routed (schematic unchanged)

- Board `ESP32C3_IoT_Board.kicad_pcb`: 90 x 65 mm, 2 layers, 120 footprints, built from the schematic netlist.
- Project rules: net class patterns added to Power: VSYS, +BATT, +3.3VA, Net-(F1-Pad1), Net-(J4-Pin_1).
- Project rules: minimum through-hole 0.3 -> 0.2 mm (ESP32-C3-WROOM-02 library footprint has 12 thermal vias of 0.2 mm; fab minimum 0.15 mm).
- Routing: all nets routed; GND zones on F.Cu and B.Cu; 355 vias in total (signal, ground-pad, thermal and stitching).
- Footprint instances edited on the board only: silkscreen segments at the board edge removed on U1 and J1; C14.2 and C11.2 pour connection set to solid.
- Reference labels resized to 0.8 mm and repositioned; H1-H4 labels hidden. Schematic fields copied to footprints.
- KiCad DRC (with schematic parity): 0 unconnected, 0 errors, 2 warnings (lib_footprint_mismatch U1, J1 - intentional), parity 0.

## Production review (PCB only, schematic untouched)

Board: `ESP32C3_IoT_Board.kicad_pcb`. Earlier working versions are not included in this repository.

- **MK1 microphone land corrected (confirmed defect).** Same Sky CMC-4013-2-SMT-TR drawing: Term.1 (+, output) is the centre pad, Term.2 (-, case) is the ring. The project footprint `ESP32C3_IoT_Board-parts:CUI_CMC-4013-2-SMT_Pin1GND` had them the other way round (centre = GND, ring = output). Now pad 1 (GND) = ring, pad 2 (output) = centre, drawn to the datasheet land (centre 0.8 mm, ring 1.8/2.8 mm) with a 64 degree opening so the output leaves on the top layer. Library file and board instance both updated; old library file is not included in this repository.
- Copper around MK1: GND via in the old centre pad removed; output track now (127.5,141.0) - (126.5,142.0) - (126.5,143.5); ring joined solid to the top pour plus a 0.5 mm track to a new GND via at (124.0,143.5).
- Silkscreen added: battery polarity `+` / `-` and `BAT 3.7V` at J4, pin names at J5 (GND, 3V3, SCL, SDA) and J3 (5V ... CS), `C`/`E` at Q3, RESET / BOOT / USER, CHG / DONE, board name and revision. J3 reference label moved to (109.4,160.3).
- Design rules unchanged. KiCad DRC with schematic parity: 0 unconnected, 0 errors, 2 warnings (U1 and J1 differ from library: silk trimmed at the board edge, intentional), parity 0.
- Not changed, waiting for a decision: F1 value (MF-MSMF050-2 -> MF-MSMF075-2) and the J1 connector choice.

## F1 and J1 final part decisions

Schematic `ESP32C3_IoT_Board.kicad_sch` (published). Nets unchanged (netlist compared: 120 parts, 81 nets, identical connections). ERC: 0 errors, 1 warning (U5 SDO / power flag, as before).

| Reference | Field | Old | New |
|---|---|---|---|
| F1 | Value | PTC 0.5A | PTC 0.75A |
| F1 | MPN | MF-MSMF050-2 | MF-MSMF075-2 |
| F1 | Rating | 0.5A hold / 1.0A trip, 15V | 0.75A hold / 1.5A trip, 13.2V |
| F1 | Datasheet | https://www.bourns.com/docs/product-datasheets/mf-msmf.pdf | https://www.bourns.com/docs/product-datasheets/mfmsmf.pdf |
| F1 | Footprint | Fuse:Fuse_1812_4532Metric | ESP32C3_IoT_Board-parts:Fuse_Bourns_MF-MSMF_PTC_1812 |
| J1 | MPN | TYPE-C-31-M-12 (substitute for JSD0900 - confirm) | TYPE-C-31-M-12 |
| J1 | Manufacturer | Korean Hroparts | Korean Hroparts Elec (HRO) |
| J1 | Datasheet | https://www.usb.org/sites/default/files/documents/usb_type-c.zip | HRO drawing PDF (krhro.com product page 726) |
| J1 | Rating | USB 2.0 16P receptacle | USB 2.0 16P receptacle, 5A / 20V |
| sheet note | power block title | 500mA PTC | 750mA PTC |
| sheet note | design note 1 | JSD0900 could not be identified ... confirm | J1 = HRO TYPE-C-31-M-12 ... JSD0900 is not a known part number |

PCB changes, now in `ESP32C3_IoT_Board.kicad_pcb` (checked, final version):

- F1: new project footprint `Fuse_Bourns_MF-MSMF_PTC_1812`, drawn to the Bourns recommended pad layout, style 1 (pads 1.5 x 3.2 mm, 2.7 mm apart; the generic 1812 footprint had 1.125 x 3.4 mm pads 3.15 mm apart). Same position and rotation; the two 0.5 mm tracks follow the pad centres (0.04 mm).
- J1: the two edge-side shell slots enlarged from 0.6 x 1.2 mm (pad 1.0 x 1.6) to 0.6 x 1.4 mm (pad 1.0 x 1.8), as the current HRO drawing recommends for the 0.80 mm shell legs. All other J1 pads were compared with the drawing and left as they are.
- F1 and J1 fields on the board brought in line with the schematic.
- KiCad DRC with schematic parity on that board: 0 unconnected, 0 errors, 2 warnings (U1, J1 differ from library, intentional), parity 0. The earlier F1 footprint-filter parity warning is gone.

### Final synchronisation check (schematic + PCB in the project folder)

- `ESP32C3_IoT_Board.kicad_pcb` SHA-256 `8e2f76fcfcf1d0060da1d076f415675f549faa8c2c8dad6168e60cf763466db9`, `ESP32C3_IoT_Board.kicad_sch` SHA-256 `b19eaf64f5c96e40de47197af2b9bf8a79925e44df03c6c9075a8abb6a28cf8f`.
- KiCad 10.0.6 DRC with schematic parity (`ESP32C3_IoT_Board-final-drc.json`): 0 errors, 0 unconnected, 2 warnings (J1 and U1 differ from their library copies, intentional), schematic parity 0.
- ERC (`ESP32C3_IoT_Board-final-erc.json`): 0 errors, 1 warning (U5 SDO tied to ground through a net with a power flag).
- All 120 footprints: footprint name, value and every pad net equal to the schematic netlist.
- The same checks give the same result on a clean copy holding only the project file, schematic, board, `fp-lib-table` and `ESP32C3_IoT_Board-parts.pretty`.

