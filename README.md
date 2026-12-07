# Altium STM32 Hardware

Altium Designer project space for the hardware associated with the [STM32 Self-Test Console](https://github.com/Whilemyguitargentlyweeps13/STM32-Self-Test-Console).

The companion firmware currently targets the **NUCLEO-F401RE** development board with an **STM32F401RE** MCU. It exercises UART communication, GPIO, timers, ADC sampling with DMA, and watchdog/reset diagnostics. The host console communicates over **USART2** through the board's ST-LINK virtual COM port at **115200 baud, 8-N-1**.

## Repository contents

This repository is newly initialized. No Altium schematic, PCB, library, or manufacturing files have been added yet. When available, the design sources can be opened in Altium Designer from the project file (\`.PrjPcb\`).

## Firmware and hardware context

The companion firmware uses the NUCLEO-F401RE's onboard LED on **PA5** and user button on **PC13**. The current project context is documented in the [firmware repository README](https://github.com/Whilemyguitargentlyweeps13/STM32-Self-Test-Console#readme).

This repository will hold the Altium design assets as the hardware design develops.