# PanoBoard

> [!WARNING]
> **PanoBoard V6 has not yet been tested on physical hardware.**
> The Arduino Nano R4 circuit was successfully tested on a modified PanoBoard V4. V6 uses the same circuit, but the V6 board itself still needs hardware testing.

PanoBoard controls the pan and tilt axes of a motorised gigapixel panorama head. An Arduino Nano communicates with the control computer over Bluetooth and uses rotary encoders for PID position control of the modified RC servos.

## [PanoBoard V6 project for KiCad 10](Panoboard6KiCAD/)

The original board was designed for the classic Arduino Nano (ATmega328P). The goal of V6 was to adapt that board to the Arduino Nano R4. The redesign was also an experiment in using Codex to assist with the engineering work in KiCad 10, from revising the schematic to adapting the PCB layout.

## Arduino Nano R4 upgrade

- **V4** originally used the classic Arduino Nano (ATmega328P). An existing V4 board was modified and successfully tested with the Nano R4.
- **V5** was skipped for the Nano R4 upgrade. The compact [V5 KiCad design](PanoBoard5KiCad/) remains available for reference.
- **V6** incorporates the circuit tested on the modified V4. Hardware validation of V6 is pending.

The [Nano R4 conversion notes](PanoBoard5KiCad/Nano-R4-Patch.md) use the V5 schematic and PCB layout for component references. Check the schematic for your board revision before using those references.

Current software: [PanoDuinoControl firmware](https://github.com/TomNaiser/PanoDuinoControl), [Android app and system documentation](https://github.com/TomNaiser/PanoramaSoftware), and [PanoramaControl for Windows](https://github.com/TomNaiser/PanoramaControl).

Warning! The circuits in this project were designed as a hobbyist project and may contain unintentional mistakes.  I don't take any responsibility for damages caused by using the above circuit design. Please use the provided information at your own risk!

