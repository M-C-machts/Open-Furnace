# OpenFurnace

OpenFurnace is an open-source DIY electric furnace project for smelting, heat treatment, curing, and other controlled high-temperature processes.

The goal is to build a compact, digitally controlled oven with a cast insulating body, electric resistance heating, closed-loop temperature control, and a Wi-Fi interface for programmable heating profiles.
Or to use the controller to enhance any electric oven with temperature curve control. 

## Overview

The current concept is based on these main ideas:

- **Body and door** cast from **foamed cement**
- **3D-printed moulds** used to shape the cast parts
- **230 V heater wire** for electric heating
- **High-temperature probe** such as **K-type thermocouple** for temperature measurement
- **PID-based temperature control** with cost efficient of the shelf PID controller
- **ESP32 controller** for automation of heat curves and higher-level control
- **Web interface over Wi-Fi**
- Support for **heat curves / ramp-and-soak programs** similar to professional furnaces and kilns



## Insulation Concept

The furnace body is planned to be made from a lightweight foamed cement inspired by NightHawkInLight's video: 

**Perfect Aircrete, Kitchen Ingredients**
https://www.youtube.com/watch?v=z4_GxPHwqkA

Planned mix:

- Cement
- Water
- Xanthan gum
- Dish soap

According to the referenced video, that foamed cement reportedly achieved an **R-value of 5**. That is an inspiration point for this project, not yet a verified design value for OpenFurnace. Real thermal performance, mechanical strength, crack resistance, and maximum service temperature still need to be tested.

## Planned Features

- Electrically heated furnace chamber
- Cast insulated body and insulated door
- Programmable temperature profiles
- Live temperature monitoring
- Wi-Fi web dashboard
- Manual mode and automatic profile mode
- Logging of temperature over time
- Expandable control system for future sensors and safety features
- Screen to display temperature curves, heating profiles etc.

## Planned System Architecture

### Thermal / Mechanical

- Cast foamed-cement furnace body
- Cast foamed-cement door
- Internal structure to support and route heater wire
- Chamber sized for small-scale DIY smelting / heat-treatment experiments
- Replaceable thermocouple if possible

### Electrical

- 230 V heater circuit
- Power switching stage for heater control
- Dedicated temperature controller / PID controller
- Main fuse
- Over-temperature protection
- Emergency shutdown strategy
- Proper grounding and enclosure for all mains-voltage parts

### Control

- PID controller handles the main temperature loop
- ESP32 supervises the system and provides automation
- Communication between ESP32 and PID controller via **RS-232, RS-485, or similar interface**
- Local operation should still be possible without Wi-Fi
- Multi-step programs with stages such as:
  - ramp up
  - hold
  - controlled cooldown
  - multi-stage heat treatment curves

### Software / User Interface

- Web UI for local network access
- Current temperature display
- Setpoint control
- Program editor for heating curves
- Start / stop / pause control
- Logging and possibly export of recorded temperature data
- Presets for common use cases

## Project Goals

- Build a practical DIY electric furnace with open documentation
- Use processes and materials that are accessible to hobby builders
- Create a system that can run both simple manual heating and more advanced temperature programs

## Current Status

This project is currently in the **concept and planning phase**.

The major open questions are:

- Is foamed cement suitable as the main furnace body material at the intended temperatures?
- What chamber size is realistic for the available heater power?
- Which heater wire and internal support structure are most reliable?
- Which communication interface is best between PID controller and ESP32?
- What independent hardware safety systems are required beyond software control?

## Safety

This project involves:

- **mains voltage (230 V)**
- **high temperatures**
- **electrical heating elements**
- potential **fire risk**
- possible **material failure at temperature**

For that reason, safety is a primary design requirement.

Planned safety principles:

- no exposed live mains wiring
- grounded metal enclosure for electrical sections
- hardware cutoff independent from the ESP32
- over-temperature protection
- conservative heater power design
- careful testing in stages
- no assumption that prototype materials are safe until validated

This repository is for documentation and development. Anyone attempting to build a real unit must evaluate all electrical, thermal, and fire-safety risks themselves.

## Initial Development Plan

## Roadmap Summary

OpenFurnace will be developed in two major stages:

1. Build and validate the ESP32-based control and safety platform using an existing oven and an off-the-shelf PID controller.
2. After the controller and safety system are proven, develop and build the custom foamed-cement furnace body and integrate the full system.



## License


- **GPL-3.0** for firmware and software
- **CERN-OHL-S-2.0** for hardware-related design files

## Notes

This is a DIY experimental project. Some core assumptions — especially around the cast foamed-cement body — still need real-world testing before they should be treated as proven.
