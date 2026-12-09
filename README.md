<!--
SPDX-FileCopyrightText: Copyright STMicroelectronics
SPDX-License-Identifier: Apache-2.0
-->

# STM32 on Zephyr

A starting point for STM32 developers adopting Zephyr RTOS, plus a map of STM32-related Zephyr resources published by the
[STM32 Hotspot GitHub organization](https://github.com/stm32-hotspot).

The upstream Zephyr repository contains the RTOS, STM32 SoC and board support, drivers, and samples.

STM32 Hotspot Zephyr repositories provide additional examples, integrations, and components.

## Get started

1. Follow the [Zephyr Getting Started Guide](https://docs.zephyrproject.org/latest/develop/getting_started/index.html) to install the host tools and Zephyr SDK, create a workspace, and fetch  Zephyr's modules.
2. Find your board in [Supported Boards and Shields](https://docs.zephyrproject.org/latest/boards/index.html) or the [STM32 board index](https://docs.zephyrproject.org/latest/boards/st/index.html). Open the board's documentation for its build target, supported features, and flashing/debugging instructions.
3. Build and run a Zephyr samples on that board by following the getting-started guide. The `blinky` sample is a small first application where the board exposes a usable LED.
4. Explore hundreds of [Zephyr samples](https://docs.zephyrproject.org/latest/samples/index.html).
5. Create an application outside the Zephyr source tree and use the [application development guide](https://docs.zephyrproject.org/latest/develop/application/index.html) to configure and build it.

For an STM32-specific overview of Zephyr support and ST's contributions, see [Zephyr RTOS on STM32 MCUs](https://www.st.com/content/st_com/en/ecosystems/stm32-mcus-in-the-open-source-software-ecosystem/zephyr.html).

## STM32 developers: map the concepts

Zephyr supports STM32 through common Zephyr APIs and upstream board, SoC, and driver code. Depending on the peripheral, STM32-specific drivers may use STM32Cube HAL or LL underneath; applications normally use Zephyr APIs.

| STM32Cube concept | Zephyr equivalent |
| --- | --- |
| CubeIDE project and build settings | A Zephyr application built with `west` and CMake. The board target selects the board and SoC. |
| `.ioc` peripheral and pin setup | Devicetree describes hardware. The board and SoC files provide defaults; an application overlay can describe application-specific hardware changes. |
| GPIO alternate-function pin setup | Pin control (`pinctrl`) groups associate peripheral signals with STM32 pins and configure supported electrical properties. The available options depend on the STM32 family. |
| Clock tree and peripheral clocks | STM32 clock sources, PLLs, bus prescalers, and peripheral clock connections are described through SoC/board Devicetree and the STM32 RCC clock-control implementation. Details differ by STM32 family. |
| Middleware and feature selection | Kconfig options, commonly set by an application's `prj.conf`, enable Zephyr features. Devicetree describes hardware; Kconfig configures software. |
| Cube examples | Zephyr samples demonstrate APIs and features. Board-specific sample support and wiring requirements are documented with the sample and board. |

For a custom STM32 board, follow the upstream [Board Porting Guide](https://docs.zephyrproject.org/latest/hardware/porting/board_porting.html).

### Zephyr release support

Zephyr releases happen twice a year, in April and October. Releases are maintained for one year and receive functional and security fixes.<br>
LTS (Long-Term Support) releases happen every 2.5 years and are maintained for five years. They receive security fixes throughout, and functional fixes during the first two years.<br>
New features and hardware can only be added during the development cycle.

```mermaid
gantt
    title Zephyr release support
    dateFormat YYYY-MM-DD
    axisFormat %b %Y
    tickInterval 12month

    section Development cycle
    v4.6 development on main :active, dev46, 2026-11-01, 2027-03-21
    v4.6 feature freeze and stabilization : v46stabilization, 2027-03-22, 2027-04-18
    v4.6 release : milestone, r46, 2027-04-19, 0d

    section Normal releases
    v4.4 (ends Apr 2027) :active, v44, 2026-04-01, 2027-04-30
    v4.5 (ends Oct 2027) :active, v45, 2026-10-01, 2027-10-31

    section LTS releases
    v4.6 upcoming LTS (ends Apr 2032) : v46, 2027-04-19, 2030-01-01
    v3.7 LTS (since Jul 2024; ends Jul 2029) : v37, 2026-01-01, 2029-07-31
```

Branches: [main](https://github.com/zephyrproject-rtos/zephyr/tree/main) carries the current v4.6 development cycle.<br>
The supported release branches are [v4.5-branch](https://github.com/zephyrproject-rtos/zephyr/tree/v4.5-branch), [v4.4-branch](https://github.com/zephyrproject-rtos/zephyr/tree/v4.4-branch), and [v3.7-branch](https://github.com/zephyrproject-rtos/zephyr/tree/v3.7-branch).<br>
Zephyr creates release branches after each stable release, so `v4.6-branch` will be created after v4.6 is released.

#### STM32 Support

ST teams are committed to supporting the STM32 codebase in Zephyr.<br>
The STM32 community can get support through the usual Zephyr channels (Discord and GitHub issues).<br>
STM32 customers can get dedicated support through OLS, as usual.

### Useful references

- [STM32 Zephyr hardware coverage](https://erwango.github.io/zephyr_stm32_hw_support/)
- [Application development](https://docs.zephyrproject.org/latest/develop/application/index.html)
- [Devicetree guide](https://docs.zephyrproject.org/latest/build/dts/index.html)
- [Kconfig configuration](https://docs.zephyrproject.org/latest/build/kconfig/index.html)
- [Zephyr samples](https://docs.zephyrproject.org/latest/samples/index.html)
- [Zephyr device drivers](https://docs.zephyrproject.org/latest/hardware/peripherals/index.html)
- [Zephyr CRA Policy](https://docs.zephyrproject.org/latest/security/standards/cyber-resilience-act.html)

## STM32 Hotspot Zephyr resources

The following public repositories in [STM32 Hotspot](https://github.com/stm32-hotspot) are Zephyr-related. Check each repository's README for its supported boards, dependencies, revisions, and support policy.
Zephyr's `west` tool manages the source repositories and modules needed by a given project.

| Repository | What it provides | Support and compatibility notes |
| --- | --- | --- |
| [zephyr-stm32-mw-isp](https://github.com/stm32-hotspot/zephyr-stm32-mw-isp) | ISP middleware and glue for the Zephyr STM32 DCMIPP driver. | README describes the middleware submodule requirement and compatibility starting with Zephyr v4.2.0; check the repo for its current support policy. |
| [STM32WBA-Zephyr-custom-binaries](https://github.com/stm32-hotspot/STM32WBA-Zephyr-custom-binaries) | Prebuilt 802.15.4 link-layer libraries for STM32WBA with Zephyr. | README marks these binaries as-is, says related issues and pull requests are unsupported, and says not to use these libraries in CubeFW. |
| [zephyr-stm32n6-ai-people-detection](https://github.com/stm32-hotspot/zephyr-stm32n6-ai-people-detection) | A Zephyr computer-vision and NPU inference demonstration for the STM32N6570-DK. | Demo application; check the README for current requirements and support policy. |
| [zephyr-stm32-oemxrot](https://github.com/stm32-hotspot/zephyr-stm32-oemxrot) | Integration of STM32 OEMiROT/OEMuROT secure-boot stages with Zephyr applications. | Check the README for current requirements and support policy. |


## Upstream STM32 and Zephyr projects

- [Zephyr Project source](https://github.com/zephyrproject-rtos/zephyr) — RTOS,
  STM32 boards and SoC descriptions, drivers, and samples.
- [Zephyr STM32 HAL module](https://github.com/zephyrproject-rtos/hal_stm32) —
  STM32Cube HAL components consumed by Zephyr where applicable.
- [Zephyr ST HAL module](https://github.com/zephyrproject-rtos/hal_st) —
  separate ST-provided libraries, geared toward ST sensors support