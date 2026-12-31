# LMB Wire Adapter

[![OSHWA certified, US002897](https://img.shields.io/badge/OSHWA%20certified-US002897-16855B)](https://certification.oshwa.org/us002897.html)
[![Licence, CERN-OHL-W v2](https://img.shields.io/badge/licence-CERN--OHL--W%20v2-6F42C1)](LICENSE)
[![KiCad 10](https://img.shields.io/badge/KiCad-10-314CB0?logo=kicad&logoColor=white)](#files)
[![Support Erik on Ko-fi](https://img.shields.io/badge/Support-Ko--fi-FF5E5B?logo=kofi&logoColor=white)](https://ko-fi.com/erikbuild)

| Front | Back |
|---|---|
| ![Front of the adapter with two strain-relief holes and the +5VDC and GND wire pads on the left, MOSFET Q1 in the middle and connector J1 on the right](images/board.png) | ![Back of the adapter with the OSHWA certification mark US002897 above the LMB Wire Extension label and revision v2026.12.22](images/back.png) |

A small adapter for extending Light My Bricks wiring. Solder a longer 5 V supply wire to the `+5VDC` and `GND` pads, and plug the lights into J1 (JST SM02B-SURS-TF). The two larger holes are strain relief for the wires.

The notch in the middle of each long edge is for heatshrink. Slide a tube over the soldered wire joints, and it "bites" into the notches as it shrinks.

Q1 is reverse voltage protection: if the wires are soldered on backwards, the lights get no power. It only works when power enters at the wire pads and leaves through J1.

J1 is rated for 500 mA, which limits the whole board.

## Files

| Path | Contents |
|---|---|
| `LMBWireAdapter.kicad_pro` | The project. Open this in KiCad 10. |
| `LMBWireAdapter.pretty/` | Footprints for J1, the wire pads, the strain-relief holes and [OSHWA's silkscreen mark](https://github.com/oshwa/certification-mark/tree/master/eda/kicad) |
| `LMBWireAdapter.3dshapes/` | 3D model of J1, a simplified shape drawn for this project |
| `images/` | Board renders and the OSHWA certification mark |

## Ordering assembled boards from JLCPCB

| Part | LCSC number | Datasheet |
|---|---|---|
| J1, JST SM02B-SURS-TF | C566239 | [datasheet](https://www.jst-mfg.com/product/pdf/eng/eSUR.pdf) |
| Q1, AOS AO3401A | C15127 | [datasheet](http://www.aosmd.com/pdfs/datasheet/AO3401A.pdf) |

The board is 15.0 × 10.2 mm. JLCPCB's smallest single board for economic assembly is 10 × 10 mm, so do not make it shorter.

The numbers are in the `LCSC` field of each symbol, where the Fabrication Toolkit plugin finds them. Keep the plugin's automatic translation option on, or Q1 is exported rotated by 180°. The plugin has no rotation rule for J1's footprint, so check its direction in JLCPCB's placement preview.

## Updating the renders

```bash
/Applications/KiCad/KiCad.app/Contents/MacOS/kicad-cli pcb render --quality user --perspective --rotate "'-20,0,-12'" --width 1600 --height 1100 --output images/board.png LMBWireAdapter.kicad_pcb
/Applications/KiCad/KiCad.app/Contents/MacOS/kicad-cli pcb render --quality user --perspective --side bottom --rotate "'-20,0,78'" --zoom 0.75 --width 1060 --height 1100 --output images/back.png LMBWireAdapter.kicad_pcb
```

## Certification

<a href="https://certification.oshwa.org/us002897.html"><img align="right" width="180" src="images/oshwa-US002897.svg" alt="Certified open source hardware, US002897"></a>

The Open Source Hardware Association (OSHWA) certified revision 2026.12.22 as open source hardware on 28 December 2026. The [mark](https://certification.oshwa.org/mark-usage.html) on the back shows the adapter's certification ID, [US002897](https://certification.oshwa.org/us002897.html).

## Licence

Copyright Erik Reynolds 2025-2026.

This source describes Open Hardware and is licensed under the CERN-OHL-W v2. You may redistribute and modify this source and make products using it under the terms of the [CERN-OHL-W v2](LICENSE) (https://cern.ch/cern-ohl).

This source is distributed WITHOUT ANY EXPRESS OR IMPLIED WARRANTY, INCLUDING OF MERCHANTABILITY, SATISFACTORY QUALITY AND FITNESS FOR A PARTICULAR PURPOSE. Please see the CERN-OHL-W v2 for applicable conditions.

Source location: https://github.com/erikbuild/lmb-adapter-board

Third-party library parts are not covered and keep their own terms. The footprints for J1 and Q1 are from the [KiCad libraries](https://www.kicad.org/libraries/license/), which are CC BY-SA 4.0 with an exception for designs that use them. The J1 footprint in `LMBWireAdapter.pretty/` is an adapted copy, and its description lists the changes.

This project is not affiliated with Light My Bricks, the LEGO Group or JST.
