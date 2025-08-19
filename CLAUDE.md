# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Important Development Guidelines

**CRITICAL**: Do not start coding, editing, or modifying any files until explicitly commanded by the user. Always ask for permission before making changes to the codebase.

## Project Overview

This is an STM32L496VGTx microcontroller project featuring:

- FreeRTOS v10.0.1 real-time operating system
- SEGGER SystemView for real-time system analysis and debugging
- SEGGER RTT (Real-Time Transfer) for debugging output
- ARM Cortex-M4F target with FPU support
- STM32 HAL (Hardware Abstraction Layer) drivers

## Target Hardware

- **MCU**: STM32L496VGTx (LQFP100 package)
- **Memory**: 1024KB Flash, 320KB RAM
- **Core**: ARM Cortex-M4F with FPU
- **LEDs**: RGB LED on PA6 (Red), PA7 (Green), PB0 (Blue)

## Build Commands

The project uses GNU Tools for STM32 (arm-none-eabi-gcc) with a makefile-based build system:

```bash
# Build the project
cd Debug
make all

# Clean build artifacts
make clean

# View memory usage after build
arm-none-eabi-size STM32L496_HalloSegger.elf

# Generate disassembly listing
make STM32L496_HalloSegger.list
```

## Project Architecture

### Directory Structure

- **Src/**: Application source files

  - `main.c`: Main application entry point with SEGGER initialization
  - `freertos.c`: FreeRTOS task definitions and RTOS configuration
  - `stm32l4xx_hal_msp.c`: HAL MSP (MCU Support Package) initialization
  - `stm32l4xx_it.c`: Interrupt handlers
  - `system_stm32l4xx.c`: System clock and initialization

- **Inc/**: Application header files

  - `main.h`: Main application header
  - `FreeRTOSConfig.h`: FreeRTOS kernel configuration
  - `stm32l4xx_hal_conf.h`: HAL library configuration

- **Drivers/**: STM32 HAL drivers and CMSIS core

  - `STM32L4xx_HAL_Driver/`: Official STM32L4 HAL library
  - `CMSIS/`: ARM CMSIS interface for Cortex-M

- **Middlewares/**: Third-party middleware

  - `Third_Party/FreeRTOS/`: FreeRTOS kernel source code

- **SEGGER/**: SEGGER debugging and analysis tools

  - `SEGGER/`: Core SystemView and RTT implementation
  - `Config/`: SEGGER configuration files
  - `OS/`: FreeRTOS integration for SystemView

- **Debug/**: Build output directory with object files and executable

### Linker Scripts

- `STM32L496VGTX_FLASH.ld`: Flash memory linker script (production)
- `STM32L496VGTX_RAM.ld`: RAM linker script (debugging)

### Configuration Files

- `STM32L496_HalloSegger.ioc`: STM32CubeMX configuration file for pin assignments and peripheral setup
- `STM32L496_HalloSegger Debug.launch`: Eclipse/STM32CubeIDE debug configuration

## Key Technical Details

### SEGGER Integration

The project is configured for advanced debugging and analysis:

- **SystemView**: Real-time system analysis and visualization
- **RTT**: High-speed debugging output without affecting real-time behavior
- **FreeRTOS Integration**: SystemView hooks into FreeRTOS for task scheduling analysis

### Memory Configuration

- Flash: 1024KB starting at 0x08000000
- SRAM1: 256KB starting at 0x20000000
- SRAM2: 64KB starting at 0x10000000
- Stack and heap sizes configured in linker scripts

### Peripheral Configuration

- System clock configuration handled in `SystemClock_Config()`
- GPIO configured for RGB LED control
- FreeRTOS configured with CMSIS-RTOS v1 wrapper
- TIM1 used as FreeRTOS timebase instead of SysTick

## Development Workflow

1. **Code Generation**: Use STM32CubeMX to modify `.ioc` file for peripheral configuration
2. **Build**: Run `make all` in Debug directory
3. **Debug**: Use SEGGER J-Link with SystemView for real-time analysis
4. **Flash**: Program via SWD interface using STM32CubeIDE or command-line tools

## Important Notes

- This project uses FreeRTOS v10.0.1 with heap_4 memory management
- SEGGER SystemView requires J-Link debugger for full functionality
- User code sections are preserved between CubeMX regenerations (marked with USER CODE comments)
- The project is configured for Cortex-M4F with hard float ABI
