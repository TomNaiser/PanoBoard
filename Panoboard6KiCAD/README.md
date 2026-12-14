# PanoBoard V6 for the Arduino Nano R4

The goal was to adapt the panorama head controller from the classic Arduino Nano (ATmega328P) to the Arduino Nano R4 while retaining the existing motor driver, Bluetooth module and encoder connections.

> [!WARNING]
> **PanoBoard V6 has not yet been tested on physical hardware.** The Nano R4 circuit was successfully tested on a modified V4 board. V5 was skipped for this upgrade. V6 implements the same circuit on a revised PCB that still needs to be assembled and tested.

## AI-assisted design in KiCad 10

The redesign explored how much of the engineering work could be carried out with AI assistance. Codex was used to help translate the changes tested on V4 into a KiCad 10 schematic and PCB layout. The work included adapting the Nano R4 socket footprint, revising the routing and copper zones, and checking the resulting design against the project rules.

## Opening the project

Open [Panoboard6KiCAD.kicad_pro](Panoboard6KiCAD.kicad_pro) in KiCad 10. Keep the folder structure intact. The library tables use `${KIPRJMOD}` to locate the [symbols](Panoboard6KiCAD.kicad_sym) and [footprints](Panoboard6KiCAD.pretty/) relative to the project.

- [Schematic](Panoboard6KiCAD.kicad_sch)
- [PCB layout](Panoboard6KiCAD.kicad_pcb)
- [Custom design rules](Panoboard6KiCAD.kicad_dru)

The Nano R4 footprint is for a socket-mounted module. The copper-free area under the Bluetooth module is intentional.

## Checks on the design files

KiCad 10.0.8 reported no errors or unconnected items in the initial V6 release. The following warnings remain for review before fabrication.

| Check | Findings |
| --- | --- |
| PCB design rules | 79 warnings about silkscreen clearance, overlap and text height |
| Schematic and PCB comparison | Three extra hole footprints on the PCB, `@HOLE0`, `@HOLE2` and `@HOLE3` |
| Electrical rules | Five symbol library mismatches involving `FE06W` and `PWR_FLAG`, plus three pin-type warnings involving J3 and power flags |
