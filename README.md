# Test jig controller

An open-hardware controller board for production test jigs, built around the RP2040. It powers a device under test (DUT), measures its current and supply rails, drives and reads its pins at the DUT's own logic level, and gives the operator a start button and pass/fail lights.

It is meant for people who sell small batches of their own boards and for professionals doing production test.

**Status: revision 1, not yet built.** The board is fully routed and passes KiCad's design-rule check with no errors and no open connections.

![Top view of the board](docs/board-top.png)

## What is on the board

| Function | Detail |
|---|---|
| Microcontroller | RP2040, 4 MB flash, USB-C |
| DUT power | One switched output, 2.5-5.5 V, current limit 400-500 mA, current and voltage measured by an INA219 |
| Voltage checks | 8 analog inputs, 12-bit (MCP3208, 3.0 V reference): four 0-6 V, four 0-14.7 V |
| Digital I/O | 8 pins, each level-shifted (1.65-5.5 V) with its own direction control |
| Switching | 2 DPDT signal relays with all contacts on a header |
| Pass-through | SWD and serial headers wired straight to the DUT connector |
| Operator | Start button, lid-closed input, pass and fail LEDs |
| Board | 86 x 80 mm, 4 layers (signals outside, ground and 3.3 V planes inside), all parts on one side, chosen for JLCPCB assembly |

The full pin map, connector pinout and the reasons behind each part choice are in [design.md](design.md).

## Files

| File | What it is |
|---|---|
| `test-jig-v1.kicad_pro`, `.kicad_sch`, `.kicad_pcb` | KiCad 10 project |
| `test-jig-v1.pdf` | Schematic as a PDF |
| `bom-jlcpcb.csv` | Bill of materials with LCSC part numbers |
| `design.md` | Block diagram, pin map, design decisions, limits |
| `fabrication/test-jig-v1-gerbers.zip` | Gerber and drill files, ready to upload to a board maker |
| `fabrication/gerbers/` | The same files unzipped, plus drill maps |
| `fabrication/positions.csv` | Part positions for assembly (JLCPCB column names) |
| `fabrication/bom-jlcpcb.csv` | Copy of the bill of materials for the assembly order |

## Board layers

| Layer | Picture |
|---|---|
| Top copper (signals) | ![Top copper](docs/layer-f-cu.svg) |
| Inner 1 (ground plane) | ![Inner layer 1](docs/layer-in1-cu.svg) |
| Inner 2 (3.3 V plane) | ![Inner layer 2](docs/layer-in2-cu.svg) |
| Bottom copper (signals) | ![Bottom copper](docs/layer-b-cu.svg) |
| Bottom view | ![Bottom view](docs/board-bottom.png) |

## Ordering boards

Upload `fabrication/test-jig-v1-gerbers.zip` and choose 4 layers, 1.6 mm. For assembly, add `fabrication/bom-jlcpcb.csv` and `fabrication/positions.csv`; all parts are on the top side. Check each part's rotation in the maker's preview before you confirm.

## Contributing

Bug reports, build reports and changes are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for how to report a problem or change the design.

## Licence

Hardware design files: [CERN Open Hardware Licence Version 2 - Permissive](LICENSE) (CERN-OHL-P-2.0).
