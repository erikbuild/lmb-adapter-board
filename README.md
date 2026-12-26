# LMBWireAdapter

![3D render of the board: two strain-relief holes and the +5VDC and GND wire pads on the left, MOSFET Q1 in the middle, connector J1 on the right](images/board.png)

A small adapter for extending Light My Bricks wiring. Solder a longer 5 V supply wire to the `+5VDC` and `GND` pads, and plug the lights into J1 (JST SM02B-SURS-TF). The two larger holes are strain relief for the wires.

The notch in the middle of each long edge is for heatshrink. Slide a tube over the soldered wire joints, and it "bites" into the notches as it shrinks.

Q1 is reverse voltage protection: if the wires are soldered on backwards, the lights get no power. It only works when power enters at the wire pads and leaves through J1.

J1 is rated for 500 mA, which limits the whole board.

| Path | Contents |
|---|---|
| `LMBWireAdapter.kicad_pro` | The project. Open this in KiCad 10. |
| `LMBWireAdapter.pretty/` | Footprints for J1, the wire pads and the strain-relief holes |
| `LMBWireAdapter.3dshapes/` | 3D model of J1, a simplified shape drawn for this project |
| `images/` | The render above |

## Ordering assembled boards from JLCPCB

| Part | LCSC number | Datasheet |
|---|---|---|
| J1, JST SM02B-SURS-TF | C566239 | [datasheet](https://www.jst-mfg.com/product/pdf/eng/eSUR.pdf) |
| Q1, AOS AO3401A | C15127 | [datasheet](http://www.aosmd.com/pdfs/datasheet/AO3401A.pdf) |

The board is 15.0 × 10.2 mm. JLCPCB's smallest single board for economic assembly is 10 × 10 mm, so do not make it shorter.

The numbers are in the `LCSC` field of each symbol, where the Fabrication Toolkit plugin finds them. Keep the plugin's automatic translation option on, or Q1 is exported rotated by 180°. The plugin has no rotation rule for J1's footprint, so check its direction in JLCPCB's placement preview.

## Updating the render

```bash
/Applications/KiCad/KiCad.app/Contents/MacOS/kicad-cli pcb render --quality user --perspective --rotate "'-20,0,-12'" --width 1600 --height 1100 --output images/board.png LMBWireAdapter.kicad_pcb
```

## Licence

Copyright Erik Reynolds 2025-2026.

This source describes Open Hardware and is licensed under the CERN-OHL-W v2. You may redistribute and modify this source and make products using it under the terms of the [CERN-OHL-W v2](LICENSE) (https://cern.ch/cern-ohl).

This source is distributed WITHOUT ANY EXPRESS OR IMPLIED WARRANTY, INCLUDING OF MERCHANTABILITY, SATISFACTORY QUALITY AND FITNESS FOR A PARTICULAR PURPOSE. Please see the CERN-OHL-W v2 for applicable conditions.

Source location: https://github.com/erikbuild/lmb-adapter-board

Third-party library parts are not covered and keep their own terms. The footprints for J1 and Q1 are from the [KiCad libraries](https://www.kicad.org/libraries/license/), which are CC BY-SA 4.0 with an exception for designs that use them. The J1 footprint in `LMBWireAdapter.pretty/` is an adapted copy, and its description lists the changes.

This project is not affiliated with Light My Bricks, the LEGO Group or JST.
