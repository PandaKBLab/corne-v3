# PandaKB Corne V3

A 42-key split keyboard based on [foostan’s Corne](https://github.com/foostan/crkbd). This repository covers the PandaKB MX V2 and Choc V2 PCBs. V2 identifies the PandaKB PCB revision.

## Hardware downloads

| Switch variant | Left PCB | Right PCB |
| --- | --- | --- |
| MX | [Corne-V3-MX-V2-left STEP](hardware/mx/corne-v3-mx-v2-left-pcb.step) | [Corne-V3-MX-V2-right STEP](hardware/mx/corne-v3-mx-v2-right-pcb.step) |
| Choc | [CorneV3-CHOC-V2-left STEP](hardware/choc/corne-v3-choc-v2-left-pcb.step) | [CorneV3-CHOC-V2-right STEP](hardware/choc/corne-v3-choc-v2-right-pcb.step) |

The STEP files contain bare-board mechanical geometry and drill holes. Exported geometry excludes signal traces, silkscreen and component models.

### Switch plates

MX V2 and Choc V2 share the original Corne V3 3×6 switch plate layout. The 1:1 DXFs are in millimetres and preserve the original 14 × 14 mm switch openings and five mounting holes per half. The right plate is the mirror of the left.

| Left plate | Right plate |
| --- | --- |
| [Download left DXF](hardware/plates/corne-v3-plate-left.dxf) | [Download right DXF](hardware/plates/corne-v3-plate-right.dxf) |

[Original switch plate by foostan](https://github.com/foostan/crkbd/blob/corne-cherry-v3.0.1/plates/pcb/top/corne-top-plate.kicad_pcb)

## Shared schematic and nice!view

[Download the shared schematic PDF](hardware/corne-v3-v2-shared-schematic.pdf). Page 1 is the shared reference circuit. Page 2 documents the five-pin nice!view header on both PCB variants and both halves.

The V2 PCBs add a five-pin through-hole footprint at `U4` for nice!view. Its chip-select pad shares the TRRS data net on each half. Check that shared connection when selecting a display and split firmware configuration. [nice!view pinout](https://nicekeyboards.com/docs/nice-view/pinout-schematic/)

## Firmware

| Setup | Firmware | Availability |
| --- | --- | --- |
| Wired split | QMK / Vial | PandaKB V2 build pending verification |
| Wireless split | ZMK | PandaKB V2 build pending verification |

Firmware and flashing instructions for verified controller and PCB combinations will be listed on the [Releases page](https://github.com/PandaKBLab/corne-v3/releases).

## Cases

See the [case directory](cases/) for variant-specific references.

## Credits

Original Corne design by foostan. The reference schematic is reproduced with a PandaKB V2 display-header supplement. [Upstream design and license notices](hardware/UPSTREAM-NOTICE.txt)
