# OpenFurnace Roadmap
**Document:** `docs/roadmap.md`  
**Version:** 0.1  
**Status:** Draft roadmap baseline  
**Date:** 2026-04-06

## 1. Purpose

This file defines the planned development roadmap for OpenFurnace.

It translates the current requirements baseline into a staged execution plan with:
- development phases,
- key deliverables,
- entry/exit criteria,
- major risks,
- and explicit gates that must be passed before the project moves to the next stage.

This is a roadmap, not a promise that every milestone will happen exactly on schedule.  
The project contains experimental material and safety-critical work, so progress should be gated by validation rather than optimism.

## 2. Roadmap Strategy

OpenFurnace will be developed in **two major stages**:

1. **Controller-first stage**  
   Build and validate the ESP32-based supervisory control platform on an existing oven with an off-the-shelf PID controller.

2. **Custom furnace stage**  
   Only after control, fault handling, and safety architecture are validated, develop and build the custom cast furnace body and integrate it into the full system.

This order is intentional.
The controller, interface, and safety path should be proven before the project adds the large unknowns of a custom thermal body, heater layout, and experimental cast insulation.

## 3. Status Legend

- **Planned** — phase exists in the roadmap but has not started
- **Active** — current work phase
- **Blocked** — phase cannot proceed because one or more dependencies are unresolved
- **Done** — phase complete and accepted
- **Deferred** — intentionally postponed

## 4. Current Roadmap Assessment

Current likely state:
- **Phase 0:** Active
- **All later phases:** Planned

This project is currently much more mature conceptually on the **controller side** than on the **furnace material side**.
That is acceptable, but the roadmap should reflect that reality.

## 5. Phase Overview

| Phase | Title | Goal |
|---|---|---|
| 0 | Requirements and Architecture Baseline | Lock down the minimum decisions needed to design the first prototype correctly |
| 1 | PID Controller Selection and Bench Evaluation | Select a viable off-the-shelf PID controller and verify integration feasibility |
| 2 | Existing Oven Integration Bench | Build a working test setup using the existing oven |
| 3 | ESP32 Core Supervisory Firmware | Create the reusable firmware base for supervision and automation |
| 4 | Local UI, Wi-Fi, and Web Interface | Add operator-facing control and monitoring |
| 5 | Safety Architecture and Fault Handling | Implement and validate safe behavior under fault conditions |
| 6 | Integrated Controller Validation | Prove the complete control platform on the existing oven |
| 7 | Foamed Cement / Aircrete Material Development | Validate whether the proposed material system is suitable |
| 8 | Custom Furnace Design | Design the mechanical, thermal, and electrical furnace system |
| 9 | Custom Furnace Build and Commissioning | Build, dry out, tune, and validate the complete OpenFurnace unit |
| 10 | Stabilization and Release Preparation | Document, harden, and prepare the project for external reuse |

## 6. Phase Details

## Phase 0 — Requirements and Architecture Baseline
**Status:** Active  
**Goal:** Convert the current concept into a stable engineering baseline before buying hardware or locking in implementation.

### Main tasks
- Confirm the primary use case:
  - metal smelting,
  - heat treatment,
  - curing,
  - ceramics,
  - or general-purpose thermal processing
- Decide the initial target temperature range
- Define the target chamber size for the future custom furnace
- Define the selection criteria for the external PID controller
- Decide whether the PID controller owns the primary control loop in version 1
- Define the minimum safety architecture for version 1
- Decide whether the custom furnace concept assumes:
  - aircrete as outer insulation only,
  - or aircrete as both structure and hot-face material

### Deliverables
- `docs/requirements.md`
- `docs/architecture.md`
- initial `docs/roadmap.md`
- initial safety concept notes

### Exit criteria
- Maximum target temperature is decided
- PID controller selection criteria are written down
- Version 1 control architecture is explicitly defined
- Minimum acceptable safety strategy is explicitly defined
- Major unresolved risks are documented

### Key risks
- selecting a PID controller before defining requirements
- locking in a materials concept before defining thermal targets
- allowing the firmware scope to grow without a clear version 1 boundary

---

## Phase 1 — PID Controller Selection and Bench Evaluation
**Status:** Planned  
**Goal:** Select a cost-effective off-the-shelf PID controller that can be supervised by the ESP32.

### Main tasks
- Research candidate PID controllers with one of the following:
  - RS-232,
  - RS-485,
  - Modbus RTU,
  - or another documented serial protocol
- Compare candidates on:
  - protocol quality,
  - documentation quality,
  - supported sensor types,
  - alarm features,
  - output type,
  - supply requirements,
  - cost,
  - availability in the target region
- Identify the required interface hardware for the ESP32 side
- Perform a basic communication proof-of-concept
- Verify that key values can be read and written reliably

### Deliverables
- short controller comparison table
- selected PID controller for version 1
- protocol notes / register map / command notes
- bench communication test result

### Exit criteria
- one PID controller is selected for version 1
- its control and monitoring interface is understood well enough to implement firmware
- no blocking documentation gaps remain

### Key risks
- choosing a low-cost PID with poor documentation
- vendor protocol limitations that prevent profile automation
- hidden restrictions on setpoint control or alarm reporting

---

## Phase 2 — Existing Oven Integration Bench
**Status:** Planned  
**Goal:** Build a practical integration platform using the existing oven before attempting any custom furnace hardware.

### Main tasks
- connect the selected PID controller to the existing oven
- verify temperature sensing behavior
- verify heater actuation behavior through the existing hardware path
- connect the ESP32 to the PID communication interface
- build a bench harness suitable for repeated testing and debugging
- document wiring, interfaces, and assumptions

### Deliverables
- working bench setup
- wiring diagram for the test platform
- first communication-integrated test log
- known limitations list for the existing oven setup

### Exit criteria
- ESP32 can communicate reliably with the PID while the oven is operating
- the existing oven can be used as a repeatable test platform
- no obvious integration blockers remain

### Key risks
- electrical noise disrupting communications
- existing oven architecture hiding important control details
- insufficient observability of faults or heater state

---

## Phase 3 — ESP32 Core Supervisory Firmware
**Status:** Planned  
**Goal:** Create the reusable firmware foundation for monitoring, control, automation, and fault supervision.

### Main tasks
- define the firmware architecture
- implement PID communications layer
- implement state model for:
  - idle,
  - running,
  - hold,
  - complete,
  - fault,
  - startup,
  - shutdown
- implement control primitives:
  - read process value,
  - read status,
  - set target,
  - start/stop,
  - hold/resume,
  - alarm handling
- implement profile execution engine for programmable heat curves
- implement configuration storage
- implement structured event logging
- design for reuse rather than oven-specific hardcoding

### Deliverables
- firmware skeleton with reusable modules
- PID communications driver
- first profile runner
- fault/event logging foundation
- basic configuration storage

### Exit criteria
- firmware can supervise normal heating cycles on the bench setup
- code architecture is reusable and not tied to one ad hoc test script
- critical operating states and transitions are defined and testable

### Key risks
- mixing UI logic, control logic, and communication logic into an unmaintainable firmware blob
- making the ESP32 the de facto primary safety controller without intention
- underestimating persistence and recovery behavior after reset or brownout

---

## Phase 4 — Local UI, Wi-Fi, and Web Interface
**Status:** Planned  
**Goal:** Make the controller usable and observable by a human operator.

### Main tasks
- select the local display and input concept
- implement local status display
- implement network configuration flow
- implement web UI for:
  - live temperature monitoring,
  - heater/process state,
  - profile selection,
  - cycle start/stop,
  - fault display,
  - basic configuration
- define whether authentication is required in version 1
- ensure the system remains safe if Wi-Fi fails or the web UI is unavailable

### Deliverables
- local UI prototype
- web UI prototype
- profile selection and execution controls
- basic system settings pages

### Exit criteria
- operator can start, monitor, and stop a controlled cycle
- operator can see faults and current state locally or via web UI
- UI failure alone cannot create an unsafe heater state

### Key risks
- web/UI scope creep
- weak recovery behavior after connection loss
- unsafe coupling between UI and heater logic

---

## Phase 5 — Safety Architecture and Fault Handling
**Status:** Planned  
**Goal:** Implement and validate the minimum safety architecture required before the project advances toward a custom furnace.

### Main tasks
- define the independent heater cutoff concept
- define behavior for:
  - thermocouple failure,
  - implausible readings,
  - PID alarm,
  - lost communications,
  - ESP32 crash,
  - power interruption,
  - restart during active heating,
  - SSR failed closed,
  - over-temperature
- implement watchdog and bounded-failure behavior
- ensure the system fails to a safe or bounded state
- document which safety functions are implemented in hardware versus software
- validate fault behavior intentionally, not only during accidental failures

### Deliverables
- fault response matrix
- safety architecture document
- implemented safety logic
- first fault-injection test results

### Exit criteria
- safety concept is documented and implemented for version 1
- major credible faults have been tested intentionally
- heater cutoff path does not rely solely on normal application logic

### Key risks
- relying on the ESP32 alone for shutdown
- assuming the PID controller handles every dangerous condition automatically
- underestimating stuck-on heater failure modes

---

## Phase 6 — Integrated Controller Validation
**Status:** Planned  
**Goal:** Prove that the complete controller platform is good enough on the existing oven before moving to custom furnace work.

### Main tasks
- run repeated heating cycles with representative profiles
- verify logging and recovery behavior
- tune supervisory behavior and alarm handling
- verify profile execution accuracy
- test startup, stop, hold, resume, and abort sequences
- collect performance data and operational lessons

### Deliverables
- validation report for the existing oven platform
- known issues list
- controller version 1 readiness review

### Exit criteria
- controller platform is stable enough for repeated use
- major open faults in normal operation are resolved or bounded
- minimum safety architecture is proven sufficiently for project progression

### Key risks
- prematurely moving to custom furnace work because the controller “mostly works”
- accepting fragile behavior that will become dangerous when applied to a custom furnace

---

## Phase 7 — Foamed Cement / Aircrete Material Development
**Status:** Planned  
**Goal:** Determine whether the proposed cast insulation/body material is actually suitable for the thermal environment.

### Main tasks
- reproduce the baseline recipe reliably
- test mix repeatability and casting behavior
- create small coupons and representative geometry samples
- measure:
  - density,
  - cure quality,
  - cracking,
  - dimensional stability,
  - machinability,
  - thermal cycling behavior
- determine whether the material can serve as:
  - insulation only,
  - structural body only,
  - or hot-face material
- determine whether a refractory liner is required
- define dry-out and first-fire procedure

### Deliverables
- material test notes
- coupon test results
- decision on whether the aircrete approach remains viable
- preliminary casting process notes

### Exit criteria
- material suitability is accepted, rejected, or narrowed to a limited role
- hot-face strategy is decided
- dry-out strategy is defined well enough for larger castings

### Key risks
- assuming good insulation automatically means good furnace durability
- thermal cycling damage
- cracking or erosion near heater regions
- poor survivability at target temperature

---

## Phase 8 — Custom Furnace Design
**Status:** Planned  
**Goal:** Design the full OpenFurnace hardware around the validated controller and material decisions.

### Main tasks
- define chamber geometry and wall thickness
- design moulds for body and door
- define heater element material, resistance target, and power target
- define coil layout, support method, and serviceability
- define sensor count and placement
- define door seal strategy and cable entry points
- define mains wiring, grounding, protection devices, and enclosure segregation
- review thermal, electrical, and maintenance considerations together

### Deliverables
- furnace mechanical concept package
- heater design notes
- sensor placement design
- electrical power architecture for the custom build
- build-ready mould and parts list baseline

### Exit criteria
- critical design parameters are no longer hand-wavy
- heater and sensor layout are defined
- materials strategy is compatible with the thermal target
- mains and low-voltage separation strategy is documented

### Key risks
- locking in geometry before understanding heater loading
- poor serviceability of element or sensor replacement
- underdesigned power path for the target heater load

---

## Phase 9 — Custom Furnace Build and Commissioning
**Status:** Planned  
**Goal:** Build the first complete custom OpenFurnace unit and prove that it operates safely and usefully.

### Main tasks
- produce the moulds
- cast the body and door
- cure and dry out the cast parts
- install heater elements and sensors
- build the electrical integration
- integrate the ESP32 controller platform
- perform first firing using a conservative dry-out and ramp-up process
- tune, test, and document actual behavior

### Deliverables
- first working OpenFurnace prototype
- commissioning notes
- tuned baseline settings
- defects/issues list

### Exit criteria
- unit can complete representative thermal cycles
- no critical unresolved safety failures remain
- mechanical system survives early commissioning without unacceptable degradation

### Key risks
- cracking during cure or first fire
- element damage due to geometry or support problems
- false confidence carried over from the existing oven that does not hold on the custom build

---

## Phase 10 — Stabilization and Release Preparation
**Status:** Planned  
**Goal:** Make the project understandable and reusable by others.

### Main tasks
- clean up repository structure
- document architecture and operating model
- write build instructions and safety disclaimers
- publish BOM and sourcing notes
- define versioning and release notes practice
- identify known limitations and unsafe unsupported configurations
- prepare first public release baseline

### Deliverables
- updated README
- build guide
- BOM
- calibration and commissioning notes
- release tag for first reproducible baseline

### Exit criteria
- another technically capable person could understand the project from the repository
- the repo does not hide critical assumptions or safety caveats
- known limitations are documented honestly

### Key risks
- releasing an attractive but under-documented design
- contributors copying unsafe configurations because warnings are vague

## 7. Phase Gates

The following gates are mandatory.
A later phase should not be started seriously until the gate before it is passed.

### Gate A — Architecture Gate
Must be passed before Phase 1 is treated as complete.

Required:
- target use case defined
- temperature target defined
- PID selection criteria defined
- minimum safety concept defined

### Gate B — Controller Integration Gate
Must be passed before Phase 4 and Phase 5 are treated as mature.

Required:
- PID selected
- stable communications proven
- existing oven bench integration working

### Gate C — Safety Gate
Must be passed before Phase 7 or any serious custom furnace build effort.

Required:
- defined fault response matrix
- verified safe handling of major expected faults
- independent heater de-energization strategy decided and validated at least at bench level

### Gate D — Material Gate
Must be passed before Phase 8 is finalized.

Required:
- coupon testing completed
- aircrete role decided
- hot-face strategy decided
- dry-out strategy drafted

### Gate E — Release Gate
Must be passed before the project is presented as reproducible for others.

Required:
- build and safety documentation published
- known limitations documented
- at least one validated baseline configuration documented

## 8. Recommended Tracking Structure

Suggested GitHub issue groups:
- `requirements`
- `pid-controller-selection`
- `firmware-core`
- `web-ui`
- `safety`
- `bench-validation`
- `materials`
- `mechanical-design`
- `commissioning`
- `documentation`

Suggested labels:
- `phase-0` to `phase-10`
- `blocked`
- `safety-critical`
- `decision-needed`
- `verification`
- `documentation`
- `future`

## 9. Immediate Next Actions

These are the highest-value next actions right now:

1. Decide the primary intended thermal use case.
2. Decide the target maximum temperature for version 1 of the future custom furnace.
3. Write the PID controller selection criteria as a short checklist.
4. Decide whether version 1 keeps the external PID as the primary control loop.
5. Draft the minimum acceptable safety architecture for the bench setup.
6. Create `docs/architecture.md` to capture the phase-1 control architecture.

## 10. Self-Review Notes

This roadmap was reviewed once after drafting and improved in the following ways:
- aligned all major phases to the existing requirements baseline,
- made the roadmap phase-gated rather than purely sequential,
- separated controller validation from custom furnace work,
- added an explicit safety gate before custom furnace development,
- added material validation as its own phase rather than treating it as a side task,
- added exit criteria so that “done” means something measurable.

## 11. Final Assessment

The overall project direction is sound.
The strongest decision in the plan is to validate the controller platform on an existing oven before building the custom furnace.

The biggest unresolved technical risks are currently:
1. the final thermal target,
2. the safety architecture,
3. the heater/power design,
4. and the real suitability of the foamed cement / aircrete concept.

The roadmap intentionally keeps those risks visible instead of pretending they are already solved.
