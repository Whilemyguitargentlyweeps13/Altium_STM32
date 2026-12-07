# Altium STM32

Altium Designer project for STM32 hardware.

## Project files

- `Altium_STM32.PrjPcb` — Altium PCB project.
- `Altium_STM32.PrjPcbStructure` — project sheet structure.
- `Altium_STM32_schematic.SchDoc` — schematic.
- `altium_STM32.PcbDoc` — PCB layout.
- `CAMtastic1.Cam` — CAMtastic document referenced by the project.

## Related firmware

The companion [STM32 Self-Test Console](https://github.com/Whilemyguitargentlyweeps13/STM32-Self-Test-Console) currently targets the NUCLEO-F401RE (STM32F401RE). Its firmware exercises UART, GPIO, timers, ADC with DMA, and watchdog/reset diagnostics.

## External library references

The project file references `Schematic-Lib-PhilsLab.SchLib` and `Footprint-Lib-PhilsLab.PcbLib`. These libraries were not present in the supplied archive, so they are not included here. If Altium reports unresolved library references, install the libraries and relink them in the project.

## Manufacturing outputs

The supplied archive also contained BOM, pick-and-place, and Gerber outputs dated 2025-10-05. The PCB document is dated 2026-11-01, so those older outputs were left out to avoid treating them as current. Regenerate manufacturing outputs from the current PCB before fabrication.