<!--
SPDX-FileCopyrightText: Copyright STMicroelectronics
SPDX-License-Identifier: Apache-2.0
-->

# STM32 on Zephyr

A starting point for STM32 developers adopting Zephyr RTOS, plus a map of
STM32-related Zephyr resources published by the
[STM32 Hotspot GitHub organization](https://github.com/stm32-hotspot).

This page is a guide, not a separate Zephyr distribution. The upstream Zephyr
repository contains the RTOS, STM32 SoC and board support, drivers, and samples.
STM32 Hotspot repositories provide additional examples, integrations, and
components. Zephyr's `west` tool manages the source repositories and modules
needed by a workspace.

## Get started

1. Follow the [Zephyr Getting Started Guide](https://docs.zephyrproject.org/latest/develop/getting_started/index.html)
   to install the host tools and Zephyr SDK, create a workspace, and fetch
   Zephyr's modules.
2. Find your board in [Supported Boards and Shields](https://docs.zephyrproject.org/latest/boards/index.html)
   or the [STM32 board index](https://docs.zephyrproject.org/latest/boards/st/index.html).
   Open the board's documentation for its build target, supported features, and
   flashing/debugging instructions.
3. Build and run a Zephyr sample on that board by following the getting-started
   guide. The `blinky` sample is a small first application where the board
   exposes a usable LED.
4. Create an application outside the Zephyr source tree and use the
   [application development guide](https://docs.zephyrproject.org/latest/develop/application/index.html)
   to configure and build it.

For an STM32-specific overview of Zephyr support and ST's contributions, see
[Zephyr RTOS on STM32 MCUs](https://www.st.com/content/st_com/en/ecosystems/stm32-mcus-in-the-open-source-software-ecosystem/zephyr.html).

## STM32 developers: map the concepts

Zephyr supports STM32 through common Zephyr APIs and upstream board, SoC, and
driver code. Depending on the peripheral, STM32-specific drivers may use
STM32Cube HAL or LL underneath; applications normally use Zephyr APIs.

| STM32Cube concept | Zephyr equivalent |
| --- | --- |
| CubeIDE project and build settings | A Zephyr application built with `west` and CMake. The board target selects the board and SoC. |
| `.ioc` peripheral and pin setup | Devicetree describes hardware. The board and SoC files provide defaults; an application overlay can describe application-specific hardware changes. |
| GPIO alternate-function pin setup | Pin control (`pinctrl`) groups associate peripheral signals with STM32 pins and configure supported electrical properties. The available options depend on the STM32 family. |
| Clock tree and peripheral clocks | STM32 clock sources, PLLs, bus prescalers, and peripheral clock connections are described through SoC/board Devicetree and the STM32 RCC clock-control implementation. Details differ by STM32 family. |
| Middleware and feature selection | Kconfig options, commonly set by an application's `prj.conf`, enable Zephyr features. Devicetree describes hardware; Kconfig configures software. |
| Cube examples | Zephyr samples demonstrate APIs and features. Board-specific sample support and wiring requirements are documented with the sample and board. |

Start with the board's existing configuration before changing pins or clocks.
Use the matching STM32-family binding and board documentation: pin mux options,
clock sources, and RCC properties are not interchangeable across STM32 series.

For a custom STM32 board, follow the upstream
[Board Porting Guide](https://docs.zephyrproject.org/latest/hardware/porting/board_porting.html)
and keep board support in the appropriate Zephyr board repository or module.

### Useful Zephyr references

- [Application development](https://docs.zephyrproject.org/latest/develop/application/index.html)
- [Devicetree guide](https://docs.zephyrproject.org/latest/build/dts/index.html)
- [STM32 pin controller binding](https://docs.zephyrproject.org/latest/build/dts/api/bindings/pinctrl/st%2Cstm32-pinctrl.html)
- [STM32 RCC binding](https://docs.zephyrproject.org/latest/build/dts/api/bindings/clock/st%2Cstm32-rcc.html)
- [Pin control](https://docs.zephyrproject.org/latest/hardware/pinctrl/index.html)
- [Clock control](https://docs.zephyrproject.org/latest/hardware/peripherals/clock_control.html)
- [Kconfig configuration](https://docs.zephyrproject.org/latest/build/kconfig/index.html)
- [Zephyr samples](https://docs.zephyrproject.org/latest/samples/index.html)
- [Zephyr device drivers](https://docs.zephyrproject.org/latest/hardware/peripherals/index.html)

## STM32 Hotspot Zephyr resources

The following public repositories in
[STM32 Hotspot](https://github.com/stm32-hotspot) are Zephyr-related. Check each
repository's README for its supported boards, dependencies, revisions, and
support policy. Their scope and support level vary; listing a repository here
does not imply a Zephyr Project or product-support commitment.

Inventory checked 2026-12-04 against the public organization repository list
and the linked project READMEs.

| Repository | What it provides | Support and compatibility notes |
| --- | --- | --- |
| [zephyr-stm32-mw-isp](https://github.com/stm32-hotspot/zephyr-stm32-mw-isp) | ISP middleware and glue for the Zephyr STM32 DCMIPP driver. | README describes the middleware submodule requirement and compatibility starting with Zephyr v4.2.0; check the repo for its current support policy. |
| [STM32WBA-Zephyr-custom-binaries](https://github.com/stm32-hotspot/STM32WBA-Zephyr-custom-binaries) | Prebuilt 802.15.4 link-layer libraries for STM32WBA with Zephyr. | README marks these binaries as-is, says related issues and pull requests are unsupported, and says not to use these libraries in CubeFW. |
| [zephyr-stm32n6-ai-people-detection](https://github.com/stm32-hotspot/zephyr-stm32n6-ai-people-detection) | A Zephyr computer-vision and NPU inference demonstration for the STM32N6570-DK. | Demo application; check the README for current requirements and support policy. |
| [zephyr-stm32-oemxrot](https://github.com/stm32-hotspot/zephyr-stm32-oemxrot) | Integration of STM32 OEMiROT/OEMuROT secure-boot stages with Zephyr applications. | Check the README for current requirements and support policy. |

This list reflects the public organization repositories identified for this
guide; the [organization repository list](https://github.com/orgs/stm32-hotspot/repositories)
is the live source of truth.

## Upstream STM32 and Zephyr projects

- [Zephyr Project source](https://github.com/zephyrproject-rtos/zephyr) — RTOS,
  STM32 boards and SoC descriptions, drivers, and samples.
- [Zephyr STM32 HAL module](https://github.com/zephyrproject-rtos/hal_stm32) —
  STM32Cube HAL components consumed by Zephyr where applicable.
- [Zephyr ST HAL module](https://github.com/zephyrproject-rtos/hal_st) —
  separate ST-provided libraries, including sensor libraries; it is not the
  STM32Cube HAL module.
- [Zephyr documentation](https://docs.zephyrproject.org/latest/) — build,
  configuration, API, and hardware guides.
- [STM32 Hotspot repositories](https://github.com/stm32-hotspot?tab=repositories) —
  additional ST examples and components.
