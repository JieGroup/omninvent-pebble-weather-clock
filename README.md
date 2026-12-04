<h1 align="center">Pebble Weather Clock</h1>

<p align="center">A palm-sized, pebble-shaped desk clock that shows the time and today's weather, and glows soft blue when rain is coming within the hour.</p>

<p align="center">
<img src="https://img.shields.io/badge/license-Apache--2.0-blue?style=flat-square" alt="license: Apache-2.0">
<img src="https://img.shields.io/badge/stage-design%20complete%2C%20not%20built%20yet-orange?style=flat-square" alt="stage: design complete, not built yet">
<img src="https://img.shields.io/badge/parts-4-555?style=flat-square" alt="parts: 4">
<img src="https://img.shields.io/badge/parts%20cost-CNY%20114-555?style=flat-square" alt="parts cost: CNY 114">
<img src="https://img.shields.io/badge/printed%20parts-3-555?style=flat-square" alt="printed parts: 3">
<img src="https://img.shields.io/badge/print%20time-5.1%20h-555?style=flat-square" alt="print time: 5.1 h">
<img src="https://img.shields.io/badge/collision%20check-passed-2ea44f?style=flat-square" alt="collision check: passed">
<img src="https://img.shields.io/badge/logic%20tests-8%20passed-2ea44f?style=flat-square" alt="logic tests: 8 passed">
<a href="https://omninvent.ai"><img src="https://img.shields.io/badge/designed%20with-Omninvent-000?style=flat-square" alt="Designed with Omninvent"></a>
</p>

<p align="center"><img src="05-structure/render_hero.png" width="100%" alt="Pebble Weather Clock"></p>

<table><tr><td align="center" width="33%"><img src="05-structure/turntable.gif" width="100%" alt="All the way round"><br><sub>All the way round</sub></td><td align="center" width="33%"><img src="05-structure/render_exploded.png" width="100%" alt="Exploded"><br><sub>Exploded</sub></td><td align="center" width="33%"><img src="05-structure/render_dark.png" width="100%" alt="In the dark"><br><sub>In the dark</sub></td></tr></table>

## Status

Design stage. It was checked on a computer (parts do not collide, the shell prints, the firmware logic passes its tests), but nothing has been built yet. Before you build, read [`07-deliver/unverified.md`](07-deliver/unverified.md): it lists everything that is not verified.

## Key numbers

| | |
|---|---|
| Top retail price | CNY 432 |
| Size limit (W × D × H) | 95 × 75 × 40 mm |
| Weight limit | 200 g |
| Power | USB-C, 5 V from any phone charger or computer port. Wall power only, no battery. Should draw under 2.5 W so a basic 5 V / 1 A charger is enough. |

**It must**

- Small color screen shows the time and today's weather (icon, temperature, high/low), readable from about 3 feet away.
- Soft blue glow turns on when rain is likely in the next 60 minutes, and turns off when the chance passes.
- Gets time and weather over home Wi-Fi by itself; set up once from a phone.
- Smooth pebble shape about the size of a palm, with no sharp edges and no visible screws on top.
- Powered by a USB-C cable only. No battery.

## How it was made, step by step

### 1 · Plan and parts

Every part is a ready-made board. The widest is the screen at 50 x 35 mm. The ring is 47 mm round and the controller (23.5 x 18 mm) stacks behind the screen. That needs about 50 x 47 mm of floor space; the pebble allows 95 x 75 x 40 mm, so there is room left for a curved shell. Part thicknesses are not known yet and get checked in the 3D step.

| Part | Model | Qty | CNY |
|---|---|---|---|
| [Tiny Wi-Fi controller board with USB-C](https://www.waveshare.net/shop/ESP32-C3-Zero.htm) | Waveshare ESP32-C3-Zero (ESP32-C3FH4) | 1 | 19.19 |
| [1.54 inch color screen, 240 x 240](https://www.waveshare.net/shop/1.54inch-LCD-Module.htm) | Waveshare 1.54inch LCD Module (ST7789, IPS) | 1 | 49.49 |
| [Ring of 12 color LEDs](https://www.dfrobot.com.cn/goods-3470.html) | DFRobot WS2812-12 RGB LED Ring (DFR0888-12) | 1 | 35 |
| [Small parts (wires, screws, diffuser sheet)](https://so.szlcsc.com/global.html?k=M2%E8%9E%BA%E4%B8%9D) | About 15 short silicone wires, 4-6 M2 screws or heat-set inserts, a small piece of frosted diffuser film | 1 | 10 |

Full write-up: [`02-plan/plan.md`](02-plan/plan.md)

### 2 · Three form directions

<table><tr><td align="center" width="33%"><img src="03-form/concept_a_hero.png" width="100%" alt="River Stone"><br><b>River Stone</b><br><sub>92.0 × 72.0 × 34.0 mm</sub></td><td align="center" width="33%"><img src="03-form/concept_b_hero.png" width="100%" alt="Standing Stone"><br><b>Standing Stone</b><br><sub>88.0 × 36.0 × 66.0 mm</sub></td><td align="center" width="33%"><img src="03-form/concept_c_hero.png" width="100%" alt="Tilted Stone"><br><b>Tilted Stone</b> ✓<br><sub>92.0 × 71.4 × 35.2 mm</sub></td></tr></table>

The ticked one was chosen. 3D files are in [`03-form/`](03-form/).

### 3 · Wiring

<p align="center"><img src="04-wiring/wiring.svg" width="100%" alt="wiring"></p>

What each pin does and the power budget: [`04-wiring/wiring.md`](04-wiring/wiring.md)

### 4 · Structure and printed parts

Click a file to turn the 3D model around right here on GitHub.

| Printed part | Material | Print time |
|---|---|---|
| [`print_base.stl`](05-structure/print_base.stl) |  | 2.2 h |
| [`print_bracket.stl`](05-structure/print_bracket.stl) |  | 0.4 h |
| [`print_top.stl`](05-structure/print_top.stl) |  | 2.5 h |

Collision check: 6 parts, 11 pairs tested, 0 overlaps.

Assembly: [`assembly.step`](05-structure/assembly.step) · Assembly order: [`assembly_path.md`](05-structure/assembly_path.md)

### 5 · Firmware

A PlatformIO project in [`06-firmware/`](06-firmware/). For now it is a self-test: when the parts arrive it checks the screen, lights and radio one by one. 8 logic tests pass.

## Build one

1. [Shopping list](07-deliver/bom.csv)
2. [Assembly order](05-structure/assembly_path.md)
3. [Assembly guide](07-deliver/assembly.md)
4. [Flashing the firmware](06-firmware/flash.md)
5. [First power-on](07-deliver/bringup.md)
6. [What is not verified](07-deliver/unverified.md)

## What is in this repo

- [`01-need/`](01-need/) The need: what it must do and the numbers it is held to
- [`02-plan/`](02-plan/) Plan and parts
- [`03-form/`](03-form/) Form concepts (3D files)
- [`04-wiring/`](04-wiring/) Wiring diagram and pin table
- [`05-structure/`](05-structure/) Structure: assembly, printable parts, assembly order
- [`06-firmware/`](06-firmware/) Firmware (PlatformIO project)
- [`07-deliver/`](07-deliver/) Hand-off: shopping list, assembly, first power-on, what is not verified
- [`checks/`](checks/) Results of the checks run on a computer

## Contributing

Issues and pull requests are welcome. If you build one, please share real measurements, what went wrong, and photos. That helps the next person most.

## License

Apache License 2.0, see [LICENSE](LICENSE). Copyright 2026 Jie Ding. You may use, modify, redistribute and sell it, as long as you keep the license and the notices.

## Acknowledgements

This plan was designed with [Omninvent](https://omninvent.ai): describe a device in a sentence, and get a build-ready plan in seven steps, each one checked with real engineering tools.
