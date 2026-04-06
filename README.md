# OpenFurnace

OpenFurnace is an open-source project to build a practical controller platform for **electric ovens, kilns, and furnaces**, and later apply that platform to a **small-ish custom electric furnace**.

The project has **two main goals**:

1. **Create a good ESP32-based controller platform** for electric thermal equipment using an off-the-shelf PID controller, with a **screen**, and a **web interface** for monitoring, logging, and programmable heat curves.
2. **Create a compact custom furnace** with a body and door cast in one piece from **foamed cement / aircrete** using 3D-printed moulds.

The long-term furnace concept is intentionally simple: the cast aircrete body is intended to act as **both insulation and the high-temperature wall** at the same time. The motivation is straightforward: **fewer parts means lower build complexity**. That said, this material concept is still experimental and must be validated before it can be treated as proven.

## Project Focus

The **main focus of OpenFurnace is the controller platform**.

The controller should be useful not only for the future OpenFurnace build, but also for upgrading existing electric ovens or furnaces with features such as:

- programmable heat curves / ramp-and-soak profiles
- local screen-based operation
- Wi-Fi connectivity
- web-based monitoring and control
- temperature logging
- fault handling and safety supervision

The **custom furnace** is the second major goal, but it is deliberately planned **after** the control platform and safety architecture are validated on an existing oven.

## Development Strategy

OpenFurnace is being developed in **two stages**.

### Stage 1 — Controller First
The first stage is to build and validate the control system on an **existing oven**.

This stage focuses on:

- selecting a cost-effective off-the-shelf PID controller
- integrating it with an **ESP32**
- testing communication via **RS-232, RS-485, or a similar interface**
- implementing the firmware architecture
- adding the local display and web interface
- implementing logging, profiles, and safety mechanisms
- validating fault handling before custom high-temperature hardware is built

### Stage 2 — Custom Furnace Second
Only after the controller and minimum safety architecture are proven will the project move on to the custom furnace.

This stage focuses on:

- developing and testing the foamed cement / aircrete mix
- determining whether it can realistically serve as insulation, structure, and hot-face wall
- designing the heater layout, thermocouple placement, and cast body geometry
- building a compact custom furnace around the validated controller platform

## Current Concept

### Controller Concept

The current controller concept is based on:

- an **off-the-shelf PID controller** handling the primary control loop
- an **ESP32** acting as the supervisory controller
- a **local screen** for direct operation and status display
- a **web interface** for monitoring, control, and heat-curve execution
- support for **manual mode** and **programmable thermal profiles**

The intended architecture is that the PID controller remains responsible for the main closed-loop temperature regulation, while the ESP32 provides:

- higher-level automation
- profile execution
- data logging
- user interface
- remote access
- supervisory fault handling

### Furnace Concept

The current furnace concept is based on:

- **body and door cast in moulds** made from 3D-printed forms
- **foamed cement / aircrete** as the primary body material
- **230 V heating elements**
- a **high-temperature probe**, such as a K-type thermocouple or suitable equivalent
- a compact furnace chamber intended for small-scale DIY thermal processing

The aim is to reduce construction complexity by using a cast body that combines functions which are often split into multiple layers or parts.

## Aircrete / Foamed Cement Direction

The current starting point for the material concept is a foamed cement mix inspired by NightHawkInLight's video:

**Perfect Aircrete, Kitchen Ingredients**  
https://www.youtube.com/watch?v=z4_GxPHwqkA

Current recipe direction:

- cement
- water
- xanthan gum
- dish soap

According to the referenced video, that material reportedly achieved an **R-value of 5**. For OpenFurnace, that is only an inspiration point, **not a verified design value**.

The critical unanswered question is not just insulation performance. The real issue is whether the material can survive the intended furnace environment, including:

- curing and drying
- cracking and shrinkage
- thermal cycling
- heater proximity
- hot-face durability
- long-term structural stability at temperature

Until that is tested, the one-piece aircrete furnace remains a **project hypothesis**, not a proven solution.

## Planned Features

### Controller Platform

- off-the-shelf PID controller integration
- ESP32 supervisory control
- local screen-based user interface
- Wi-Fi connectivity
- web dashboard
- programmable heat curves / ramp-and-soak programs
- manual mode and automatic profile mode
- temperature logging
- reusable firmware architecture for future oven/furnace variants

### Custom Furnace

- cast one-piece body and door
- 3D-printed moulds
- electric resistance heating
- thermocouple-based temperature measurement
- compact chamber for small-scale experiments and thermal processes

## Project Status

This project is currently in the **planning and early architecture phase**.

The present baseline is:

- the controller platform comes first
- the existing oven is the first real test platform
- the custom furnace comes later
- the aircrete material concept must be validated before it is trusted

## Requirements and Roadmap

Detailed project planning lives in separate files:

- [`docs/requirements.md`](docs/requirements.md) — current requirements baseline, open requirements, and undecided items
- [`docs/roadmap.md`](docs/roadmap.md) — planned phases, phase gates, and progression criteria

In short, the roadmap is:

1. define the system architecture and select a PID controller
2. validate communications and control on an existing oven
3. build the reusable ESP32 firmware platform
4. implement local UI, and web control
5. implement and validate the safety architecture
6. prove the controller platform before moving on
7. develop and test the aircrete material
8. design and build the custom furnace
9. commission, tune, and document the result


## Safety

This project involves:

- **230 V mains voltage**
- **high temperatures**
- **electrical heating elements**
- potential **fire risk**
- possible **material failure at temperature**

Because of that, safety is a core design concern, not an afterthought.

Planned safety direction includes:

- no exposed live mains wiring
- defined grounding / earthing strategy
- clear separation between mains and low-voltage electronics
- independent heater shutdown path not relying only on the ESP32 application logic
- over-temperature protection
- defined behavior for sensor failure, communication loss, and restart after power interruption
- staged testing instead of jumping straight to a custom furnace build

This repository is for documentation and development. Anyone building a real system is responsible for evaluating all electrical, thermal, and fire-safety risks themselves.

## Licensing

This project uses split licensing:

- **GPL-3.0-or-later** for firmware and software
- **CERN-OHL-S-2.0** for hardware-related design files

## Notes

OpenFurnace is intentionally being approached in a conservative order:

- first make the controller useful
- then make it safe
- then prove it on an existing oven
- only then build the custom furnace

That order is deliberate. The controller platform is the part most likely to become broadly useful, while the one-piece aircrete furnace is the part with the highest technical risk.
