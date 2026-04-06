# OpenFurnace Requirements Baseline
**Document:** `docs/requirements.md`  
**Version:** 0.2  
**Status:** Draft baseline  
**Date:** 2026-04-06

## 1. Purpose

This file captures:
1. the requirements that are already known,
2. the requirements that are still open or undecided,
3. the derived requirements that should be confirmed before design freeze.

This is a **requirements baseline**, not a final design specification.  
Anything not yet proven should stay marked as **TBD**, **Open**, or **Candidate**.

## 2. Scope

OpenFurnace is an open-source electrically heated thermal-processing project.

The near-term goal is **not** to build the custom furnace first.  
The near-term goal is to build and validate an **ESP32-based supervisory controller** for an **existing off-the-shelf PID-controlled oven**.

Only after the control path, user interface, and safety mechanisms are validated should the project proceed to a custom furnace body based on cast foamed cement / aircrete or another validated insulation system.

## 3. Status Legend

- **Agreed** — already decided for the current project baseline
- **Candidate** — strongly recommended requirement, but still needs explicit approval
- **Open** — requirement area exists, but the actual target/value is not decided yet
- **Out of Scope (for now)** — intentionally postponed

## 4. Stakeholders

### Primary stakeholders
- Project owner / builder
- Future contributors
- Operators of the oven / furnace
- People physically near the device during operation

### Secondary stakeholders
- Users building a copy from the repository
- Anyone integrating the ESP32 controller with their own kiln / oven / furnace
- Anyone maintaining or reviewing the electrical and safety design

## 5. Mission Statement

Create an open-source control platform for a high-temperature electrically heated oven / furnace, beginning with an existing oven and an external PID controller, then later extending that validated control platform to a custom-built furnace.

## 6. System Context

### Phase 1 system-of-interest
In Phase 1, the system-of-interest is the **ESP32 supervisory controller plus its interface to an existing oven and an off-the-shelf PID controller**.

### Phase 2 system-of-interest
In Phase 2, the system-of-interest expands to include the **custom furnace body, heating element integration, thermal insulation system, and full electrical/mechanical build**.

## 7. Agreed Requirements

## 7.1 Project-level Requirements

**OF-PROJ-001 — Open project**  
Status: **Agreed**  
The project shall be developed as an open-source project.

**OF-PROJ-002 — Two-stage development strategy**  
Status: **Agreed**  
The project shall first validate the control platform on an existing oven before attempting a custom furnace build.

**OF-PROJ-003 — Custom furnace deferred**  
Status: **Agreed**  
The custom furnace body and mechanical build shall start only after the controller and safety concept are sufficiently validated.

**OF-PROJ-004 — Reusable control platform**  
Status: **Agreed**  
The ESP32 controller firmware shall be designed as a reusable control platform rather than a one-off firmware tied only to a single oven.

## 7.2 Functional Requirements

**OF-FUNC-001 — External PID integration**  
Status: **Agreed**  
The system shall use an off-the-shelf PID temperature controller in the initial development phase.

**OF-FUNC-002 — Digital communications path**  
Status: **Agreed**  
The initial controller architecture shall include digital communication between the ESP32 and the PID controller via RS-232, RS-485, or a functionally similar interface.

**OF-FUNC-003 — ESP32 supervisory control**  
Status: **Agreed**  
The system shall include an ESP32-based controller that supervises the PID controller.

**OF-FUNC-004 — Existing oven test platform**  
Status: **Agreed**  
The first integrated prototype shall operate on an existing oven already available to the project owner.

**OF-FUNC-005 — Temperature sensing**  
Status: **Agreed**  
The thermal system shall use a temperature probe suitable for furnace/oven service, such as a K-type thermocouple or a technically appropriate equivalent.

**OF-FUNC-006 — Programmable thermal process support**  
Status: **Agreed**  
The control platform shall support programmable thermal profiles / heat curves.

## 7.3 User Interface Requirements

**OF-UI-001 — Local user interface**  
Status: **Agreed**  
The control system shall include a local user interface, including a screen or equivalent operator display.

**OF-UI-002 — Wi-Fi connectivity**  
Status: **Agreed**  
The control system shall support Wi-Fi connectivity.

**OF-UI-003 — Web interface**  
Status: **Agreed**  
The control system shall provide a web-based interface for monitoring and control.

## 7.4 Mechanical / Material Direction Requirements

**OF-MECH-001 — Cast body concept**  
Status: **Agreed**  
The current custom furnace concept uses a body and door cast into 3D-printed moulds.

**OF-MECH-002 — Foamed cement / aircrete concept**  
Status: **Agreed**  
The current material direction for the furnace body and door is foamed cement / aircrete.

**OF-MECH-003 — Recipe starting point**  
Status: **Agreed**  
The current starting recipe direction for the foamed cement uses cement, water, xanthan gum, and dish soap.

**OF-MECH-004 — Material validation required**  
Status: **Agreed**  
The foamed cement / aircrete concept shall be experimentally validated before it is accepted as the final furnace body material.

## 8. Candidate Requirements Needing Explicit Approval

## 8.1 Safety and Fault Handling

**OF-SAFE-001 — Independent safe shutdown path**  
Status: **Candidate**  
The heater power path shall include an independent means to de-energize the heater that does not rely solely on the ESP32 firmware.

**OF-SAFE-002 — Safe failure on sensor fault**  
Status: **Candidate**  
The system shall enter a safe state if the temperature sensor fails, disconnects, or reports implausible data.

**OF-SAFE-003 — Safe failure on communications fault**  
Status: **Candidate**  
The system shall enter a safe or bounded state if communication between the ESP32 and the PID controller is lost.

**OF-SAFE-004 — Over-temperature protection**  
Status: **Candidate**  
The system shall include an over-temperature protection function independent of the normal temperature-control loop.

**OF-SAFE-005 — Power-up / power-loss behavior**  
Status: **Candidate**  
The system shall define safe behavior for power-up, brownout, and power restoration after an outage.

**OF-SAFE-006 — Emergency stop strategy**  
Status: **Candidate**  
The system shall define whether an emergency-stop or hard heater cutoff function is required.

## 8.2 Control Architecture

**OF-ARCH-001 — PID owns the primary control loop**  
Status: **Candidate**  
In the first release, the dedicated PID controller should remain the primary temperature-control loop, while the ESP32 handles supervision, automation, logging, profiles, and remote access.

**OF-ARCH-002 — No single point of failure in non-safety UI path**  
Status: **Candidate**  
Loss of the web interface or local UI shall not by itself create an unsafe heater state.

## 8.3 Electrical Requirements

**OF-ELEC-001 — Mains supply**  
Status: **Candidate**  
The first target build shall operate from 230 V AC mains.

**OF-ELEC-002 — Galvanic separation strategy**  
Status: **Candidate**  
The architecture shall define galvanic isolation and safe separation between mains-voltage circuitry and low-voltage control electronics.

**OF-ELEC-003 — Heater switching architecture**  
Status: **Candidate**  
The architecture shall define the heater switching method, including SSR, contactor, relay, or a combined approach.

**OF-ELEC-004 — Protective devices**  
Status: **Candidate**  
The design shall define fusing / overcurrent protection, earthing, and enclosure grounding strategy appropriate to the final build.

## 8.4 Verification

**OF-VER-001 — Bench validation before custom furnace**  
Status: **Candidate**  
All basic control, UI, communications, and fault handling functions should be validated on the existing oven before the custom furnace is built.

**OF-VER-002 — Material coupon testing**  
Status: **Candidate**  
The foamed cement / aircrete material should be evaluated using small test pieces before any full furnace casting is attempted.

## 9. Open Requirements That Must Be Decided

## 9.1 Product Purpose and Performance

**OF-OPEN-001 — Intended use cases**  
Status: **Open**  
Decide the primary intended use:
- metal smelting,
- heat treatment,
- curing,
- ceramics / kiln-like use,
- or a general-purpose thermal process platform.

**OF-OPEN-002 — Maximum operating temperature**  
Status: **Open**  
Define the required maximum chamber temperature.

**OF-OPEN-003 — Continuous operating temperature**  
Status: **Open**  
Define the expected continuous operating temperature and typical dwell durations.

**OF-OPEN-004 — Chamber size**  
Status: **Open**  
Define the target internal chamber dimensions and useful working volume.

**OF-OPEN-005 — Heat-up time target**  
Status: **Open**  
Define acceptable ramp times to typical target temperatures.

## 9.2 Control and Communications

**OF-OPEN-006 — PID model selection criteria**  
Status: **Open**  
Define the exact selection criteria for the off-the-shelf PID controller:
- supported protocol,
- command set,
- documentation quality,
- safety behavior,
- output type,
- sensor support,
- cost target,
- regional availability.

**OF-OPEN-007 — Communications standard**  
Status: **Open**  
Choose the preferred interface:
- RS-232,
- RS-485,
- Modbus RTU,
- vendor-specific serial protocol,
- or another supported method.

**OF-OPEN-008 — Supervisory functions**  
Status: **Open**  
Define the minimum feature set the ESP32 must support in version 1:
- setpoint control,
- profile upload,
- profile execution,
- start/stop,
- hold/resume,
- alarm handling,
- data logging,
- export of logs,
- firmware updates.

## 9.3 User Interface

**OF-OPEN-009 — Screen type**  
Status: **Open**  
Choose whether the local screen is mandatory in version 1, and if so, define:
- display technology,
- size,
- local input method,
- and whether the unit must remain usable without Wi-Fi.

**OF-OPEN-010 — Web UI scope**  
Status: **Open**  
Define the minimum viable web interface:
- monitor only,
- full control,
- editing of profiles,
- calibration pages,
- alarm history,
- multi-user access,
- authentication requirements.

## 9.4 Safety

**OF-OPEN-011 — Acceptable fault response**  
Status: **Open**  
Define required system behavior for:
- thermocouple open-circuit,
- PID alarm,
- PID communications timeout,
- ESP32 watchdog reset,
- SSR failed closed,
- mains interruption,
- reboot during active heating.

**OF-OPEN-012 — Independent cutoff implementation**  
Status: **Open**  
Decide how the independent heater cutoff is implemented:
- contactor,
- thermal fuse,
- second controller,
- limit thermostat,
- or another method.

**OF-OPEN-013 — Safety compliance target**  
Status: **Open**  
Decide whether the project is purely experimental / hobbyist or whether it intends to align with any specific safety or compliance framework.

## 9.5 Thermal System and Heater Design

**OF-OPEN-014 — Heater element material**  
Status: **Open**  
Choose the heater element material and grade.

**OF-OPEN-015 — Heater power target**  
Status: **Open**  
Define the target heater power and expected current draw.

**OF-OPEN-016 — Heater geometry**  
Status: **Open**  
Define coil layout, routing, support method, serviceability, and replacement strategy.

**OF-OPEN-017 — Sensor placement**  
Status: **Open**  
Define thermocouple placement, number of sensors, and whether a second sensor is needed for independent protection.

## 9.6 Furnace Materials and Construction

**OF-OPEN-018 — Aircrete thermal suitability**  
Status: **Open**  
Determine whether the selected foamed cement / aircrete can survive the required operating temperatures and thermal cycling.

**OF-OPEN-019 — Hot-face strategy**  
Status: **Open**  
Decide whether the aircrete is the hot-face material or whether a refractory hot-face liner is required inside it.

**OF-OPEN-020 — Mechanical durability**  
Status: **Open**  
Define acceptable cracking, shrinkage, abrasion resistance, and door sealing performance.

**OF-OPEN-021 — Cure and dry-out process**  
Status: **Open**  
Define the curing and first-fire / dry-out process for the cast parts.

## 9.7 Software Engineering

**OF-OPEN-022 — Firmware stack**  
Status: **Open**  
Choose the firmware environment and build system.

**OF-OPEN-023 — Configuration storage**  
Status: **Open**  
Define how profiles, settings, and calibration data are stored and backed up.

**OF-OPEN-024 — Logging strategy**  
Status: **Open**  
Define what operating data and fault events must be logged.

**OF-OPEN-025 — Update strategy**  
Status: **Open**  
Decide how firmware and web UI updates are performed and recovered if interrupted.

## 10. Constraints

**OF-CON-001 — Existing oven available for early testing**  
Status: **Agreed**  
An existing oven is available and shall be used as the first system integration platform.

**OF-CON-002 — ESP32 platform direction**  
Status: **Agreed**  
The project direction currently assumes ESP32 as the control platform.

**OF-CON-003 — Off-the-shelf PID approach**  
Status: **Agreed**  
The current baseline assumes the first release uses an external commercial PID controller rather than a fully custom power-control loop.

## 11. Assumptions

These are current working assumptions and may later become requirements or be removed.

- The project is intended for 230 V regions.
- The first version prioritizes a safe and usable controller platform over a fully optimized furnace design.
- The initial furnace material concept is experimental and not yet proven.
- The project may eventually support multiple thermal processes, not only one narrow use case.

## 12. Out of Scope for Version 1

- Full custom heater power electronics replacing the off-the-shelf PID loop
- Certification-ready commercial product packaging
- Final optimization of chamber geometry for a specific industrial process
- Multi-zone temperature control
- Cloud dependency as a required operating mode

## 13. Immediate Decisions Needed Next

These decisions unblock the rest of the requirements work:

1. Define the primary use case and target maximum temperature.
2. Define chamber size targets for the future custom furnace.
3. Define the selection criteria for the external PID controller.
4. Decide whether the ESP32 is supervisory-only in version 1.
5. Decide the minimum acceptable safety architecture.
6. Decide whether the custom furnace needs a refractory hot-face liner in addition to aircrete.

## 14. Recommended Next Baseline Review

The next review should convert the following from **Open** to either **Agreed** or **Rejected**:
- target temperature,
- chamber size,
- PID communications standard,
- independent safety cutoff strategy,
- heater power target,
- hot-face material strategy.

## 15. Review Notes (self-review)

This document was reviewed once after drafting and improved in the following ways:
- separated agreed requirements from candidate requirements,
- separated requirements from assumptions,
- added explicit open decisions,
- added safety, electrical, and verification gaps that were previously missing,
- avoided locking in technical details that are still undecided.