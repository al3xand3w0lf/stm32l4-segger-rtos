# STM32L496 HalloSegger

STM32L496VGTx project with FreeRTOS v10.0.1 and SEGGER SystemView integration for real-time system analysis.

## Overview

This project demonstrates:
- FreeRTOS real-time operating system
- SEGGER SystemView for task scheduling visualization
- SEGGER RTT for high-speed debug output
- STM32L496VGTx (ARM Cortex-M4F) microcontroller

Project was created using STM32CubeMX.

## Hardware

- **MCU**: STM32L496VGTx
- **Memory**: 1024KB Flash, 320KB RAM
- **Debug**: SEGGER J-Link recommended for SystemView

## SEGGER Tools

- **SystemView**: Real-time system analysis and visualization
- **RTT**: Printf-style debug output without timing impact

Links:
- [SEGGER SystemView](https://www.segger.com/products/development-tools/systemview/)
- [SEGGER RTT](https://www.segger.com/products/debug-probes/j-link/technology/about-real-time-transfer/)

## STM32 Resources

- [STM32L4 Series](https://www.st.com/en/microcontrollers-microprocessors/stm32l4-series.html)
- [STM32CubeMX](https://www.st.com/en/development-tools/stm32cubemx.html)

## ⚠️ Important CubeMX Warning

**When regenerating code with STM32CubeMX, the following will be overwritten:**
- FreeRTOS configuration in `Middlewares/Third_Party/FreeRTOS/`
- SEGGER patch files in `SEGGER/Patch/`
- Custom FreeRTOS integration code

**Always backup these directories before CubeMX regeneration!**

## Sources

This project is based on the following tutorials:
- [SEGGER SystemView Tutorial](https://www.youtube.com/watch?v=Rf-NKOoPYUc&t=887s)
- [FreeRTOS Playlist](https://www.youtube.com/watch?v=QEAvmTgdWMs&list=PLxGj5QMILu9EVDmijtGZqt0mXOkrtq92k)

## License

MIT License