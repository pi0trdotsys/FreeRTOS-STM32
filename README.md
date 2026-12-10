# FreeRTOS STM32

**FreeRTOS on STM32F411 Discovery (STM32CubeIDE) · FreeRTOS na STM32F411 Discovery (STM32CubeIDE)**

Progress log and STM32CubeIDE projects from learning FreeRTOS on the STM32F411 Discovery board.

## Features

- Two STM32CubeIDE projects: `proj1/` and `proj_2/` (target MCU STM32F411VETx, FreeRTOS through the CMSIS-RTOS V2 wrapper)
- Each project ships its CubeMX configuration (`.ioc`), linker scripts and a copy of the FreeRTOS kernel sources
- Includes the STMicroelectronics Discovery kit user manual (`um1842-discovery-kit-with-stm32f411ve-mcu-stmicroelectronics.pdf`)

## Progress log

### 10.03
Task priorities, software "un-starving" of the LED (`osThreadSetPriority`) ✅

### 17.03
Configuring the ITM Data Console and the Data Trace Timeline Graph, an on-demand task (using flags) ✅

### 01.04
Tasks & Queues, producer + consumer, a simple counter, EventFlag, ADC, hysteresis ❯❯❯❯ Loading...⏳

## Tech stack

- STM32F411 Discovery board (STM32F411VETx)
- STM32CubeIDE / STM32CubeMX, STM32 HAL
- FreeRTOS with CMSIS-RTOS V2 (`cmsis_os2`)

## Getting started

1. Install STM32CubeIDE.
2. Import `proj1` or `proj_2` via File > Import > Existing Projects into Workspace.
3. Build the project and flash/debug it on the STM32F411 Discovery board (`proj1/proj1 Debug.launch` and `proj_2/proj_2 Debug.launch` are included).

## Project status

Stable / low activity.

## License

My own code is released under the [MIT License](LICENSE). Third-party code in `Drivers/` and `Middlewares/` (CMSIS, the STM32 HAL driver, the FreeRTOS kernel) keeps its own licenses, each shipped next to the sources, and the STM32CubeMX-generated files keep their STMicroelectronics headers. The Discovery kit user manual PDF is (c) STMicroelectronics and is not covered by the MIT License.
