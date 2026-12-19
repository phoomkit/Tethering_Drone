# Tethered UAV — S550 Hexacopter

โครงการพัฒนาอากาศยานไร้คนขับแบบมีสายโยง (Tethered UAV) บนแพลตฟอร์ม **S550 Hexacopter** โดยรับพลังงานหลักจากสถานีภาคพื้นดินผ่านสาย Tether และมีแบตเตอรี่บนอากาศยานเป็นแหล่งพลังงานสำรอง เป้าหมายคือพัฒนาแพลตฟอร์มที่สามารถลอยตัวต่อเนื่อง พร้อมรองรับระบบสื่อสารไร้สายระหว่างโหนดภาคพื้นดินผ่านโหนดสื่อสารที่ติดตั้งบนอากาศยาน

> **Project status:** S550 Hexacopter (6 motors), 920 kV motor configuration, and Pixhawk 2.4.8 are the current working baseline. Battery-only flight validation is prioritized before finalizing and integrating the 48 V tether-power hardware. Values identified as estimates or design targets remain subject to measurement and verification.

## 1. Project Overview

The project consists of six connected work areas:

1. **Airframe and Propulsion** — S550 frame, six motors, ESCs, and propellers.
2. **Tether Power Delivery** — transmission of electrical power from a ground station through a tether, with 48 V DC as the current design concept.
3. **Onboard Power Management** — voltage conversion, distribution, and backup-source integration.
4. **Flight Control and Telemetry** — Pixhawk 2.4.8, ArduPilot, ground control, and flight logging.
5. **Wireless Inter-Node Communication** — an airborne network node carried by the hovering UAV and ground nodes deployed at different locations.
6. **Measurement and Testing** — mass and power budgeting, electrical measurements, thermal monitoring, vibration analysis, and controlled flight tests.

The project proposal defines the main objectives as studying a tethered UAV capable of receiving power from the ground and hovering at a test height of 5–10 m, establishing communication between the UAV and ground, and studying a communication circuit/system for other nodes. The proposed scope also includes battery-only flight tests, flight-controller tuning, vibration and landing-behaviour analysis, tethered tests at 3–5 m, and a stepped endurance-test plan of 10, 30, and up to 60 minutes. The final test envelope must be approved and reconciled with site and safety constraints.

## 2. System Architecture

| Subsystem | Current concept and role |
| :--- | :--- |
| **Ground Power and Control Station** | 48 V DC ground supply concept, emergency shutdown/protection, computer running Mission Planner or QGroundControl, and a separate telemetry link |
| **Tether and Protection** | Power conductors, connectors, strain relief, over-current protection, and mechanical load transfer |
| **Onboard Power Conversion** | DC-DC conversion from 48 V to an approximately 15.8–16.0 V propulsion bus; converter model and rating remain to be validated |
| **Backup Power and OR-ing** | 4S LiPo backup concept and an Ideal-Diode OR-ing arrangement; circuit topology and failover behaviour are not yet verified |
| **Flight Control** | Pixhawk 2.4.8 with ArduPilot planned for stabilization, sensor processing, and DataFlash logging |
| **Airframe and Propulsion** | S550 Hexacopter, six 920 kV motors, and 9–10 inch propellers under evaluation |
| **Communication Payload** | One airborne communication node on the UAV, communicating with multiple ground nodes; module, protocol, and topology remain open |

### 2.1 Tether Power Concept

The current concept is to transmit power from the ground at 48 V DC and convert it onboard to a lower-voltage bus for the propulsion system. A higher transmission voltage can reduce tether current for a given power level, but conductor selection must account for cable length, resistance, voltage drop, temperature rise, insulation, connector ratings, mechanical strength, and airborne cable mass.

Initial planning estimates are:

- Hover power: approximately 500–650 W.
- Low-voltage bus current: approximately 30–45 A.
- 48 V tether-side current: approximately 10–14 A, depending on converter efficiency and actual load.
- Candidate tether conductor size: 14–16 AWG.

These are estimates, not measured operating values. They must be recalculated using the measured battery-only hover load and the actual tether specification.

### 2.2 Backup Power Concept

The current backup concept is a **4S 2,300 mAh LiPo** connected through an arrangement of **two 60 A Ideal-Diode modules**. The design objective is to maintain the required onboard supply if the tether source becomes unavailable.

The following remain unverified:

- Compatibility of the DC-DC output voltage and battery voltage across the full battery state-of-charge range.
- Reverse-current blocking and current sharing.
- Transient behaviour during source loss and restoration.
- Whether the Flight Controller and propulsion bus remain within their allowable voltage limits.
- Backup endurance under the actual aircraft load.

The proposed OR-ing arrangement must be reviewed electrically and validated on a protected bench setup before any flight integration. A seamless transition or microsecond response must not be claimed until measured.

## 3. Hardware Baseline

| Item | Current baseline / candidate | Status |
| :--- | :--- | :--- |
| Airframe | S550 Hexacopter, six arms | Selected platform |
| Motor | 920 kV × 6 | Working configuration; exact model and operating data to be confirmed |
| Propeller | 9–10 inch | Under evaluation |
| Flight Controller | Pixhawk 2.4.8 | Selected platform |
| Firmware | ArduPilot | Planned |
| FC Power Module | PM02 V3.2 (analog) | Verify output, sensing range, calibration, and compatibility |
| Main DC-DC | 48 V to approximately 15.8–16.0 V; target 60 A or higher | Model and continuous rating to be selected and tested |
| Backup OR-ing | Ideal-Diode modules, 60 A × 2 | Circuit and ratings to be verified |
| Backup Battery | 4S LiPo, 2,300 mAh | Current design target |
| Ground Supply | 48 V DC | Architecture concept; supply rating and protection to be selected |

No component rating in this table should be interpreted as a verified system capability unless supported by a datasheet review and/or test evidence.

## 4. Mass and Power Design Targets

The current planning targets are:

- Preliminary total maximum-thrust estimate: **6.0–7.2 kg** for the six-motor system; this requires confirmation using data for the exact motor, propeller, ESC, and battery/bus voltage.
- Target AUW: **3.0–3.5 kg**, including the airborne portion of the tether and all installed payloads.
- Design objective: **Thrust-to-Weight Ratio (T/W) ≥ 2:1**.

The estimated thrust range does not by itself prove that the T/W target is met at the upper end of the AUW range. The required thrust, actual all-up mass, and thrust margin must be calculated from measured or manufacturer-supported data for the final configuration.

See [Mass Budget](docs/mass-budget.md) for the component-level worksheet and assumptions.

## 5. Development and Verification

The revised work sequence prioritizes establishing a safe battery-only flight baseline before committing to the final tether power hardware.

| Stage | Main activity | Required evidence |
| :--- | :--- | :--- |
| **B — Battery-only Flight** | Assemble and inspect S550 propulsion and flight-control systems; calibrate and tune; perform battery-only flight tests | Verified configuration, stable controlled hover, current/voltage data, vibration and landing observations |
| **A — Power Design and Bench Test** | Use measured flight load to complete budgets, select the 48 V supply/DC-DC/cable/protection, and test backup OR-ing on the bench | Calculations, BOM, voltage-drop and thermal results, and documented bench failover evidence |
| **C — Low-height Tether Integration** | Integrate tether, strain relief, and onboard conversion; perform controlled low-height tests | Approved procedure, stable operation, voltage/current/temperature logs; failover remains bench-validated unless a separate flight-risk approval is granted |
| **D — Formal Hover Test** | Progressively evaluate tethered hover duration in a controlled area | Test records at 10, 30, and up to 60 minutes, only when preceding gates pass |
| **E — Repeatability** | Repeat tests under controlled changes in tether length or payload mass | Comparable datasets, identified limitations, and repeatability analysis |

The proposal describes a 3–5 m tethered test and a 5–10 m test-height objective. These values are retained as proposal-level targets; the approved test height and sequence must be set by the supervisor and site-specific risk assessment.

See [Project Work Plan](docs/project-work-plan.md) for stage details and verification gates.

## 6. Measurement and Data Logging

| Parameter | Planned measurement / record |
| :--- | :--- |
| Voltage | Ground supply and onboard bus voltage; Power Module/DataFlash where supported |
| Current | Onboard current sensing and independent measurement on the 48 V side |
| Voltage drop | Source-to-load comparison under a documented load |
| Temperature | Motors, ESCs, DC-DC converter, connectors, and OR-ing modules |
| Vibration | ArduPilot VIBE data on X, Y, and Z axes |
| Flight state | Attitude, altitude, throttle output, and flight mode |
| Communication | Node connectivity, message/file delivery, throughput, latency, and interruptions |
| Events | Power anomalies, warnings, source transitions, and test aborts |

Preserve original ArduPilot DataFlash `.bin` logs and export selected parameters to `.csv` for analysis. Each test record should include date, configuration, AUW, tether length, weather, battery state, measurement equipment, and relevant firmware/parameter versions.

## 7. Safety and Risk Controls

1. Rate conductors, connectors, fuses/breakers, and switching equipment for the actual voltage and current.
2. Provide ground-side emergency shutdown and appropriate over-current protection.
3. Design strain relief so tether tension is transferred to the airframe structure rather than electrical connectors.
4. Inspect the frame, arms, motor mounts, propellers, and fasteners before every powered test.
5. Monitor temperatures during bench and flight tests.
6. Review battery charging, storage, protection, and source-isolation requirements.
7. Test power-source failover on a protected bench with a representative load before considering flight integration.
8. Do not perform an in-flight tether power-cut test as a routine verification step. Any flight test involving intentional source interruption requires a separate engineering risk assessment and explicit supervisor/site approval.

See [Wiring and Power Integration Guide](docs/wiring-guide.md) for the proposed power path and pre-integration checks.

## 8. Wireless Inter-Node Communication Payload

The UAV is intended to take off and hover at a designated position while carrying one airborne communication node. Multiple ground devices at different locations act as other nodes. The network is intended to support communication and data exchange between nodes, including text messages and digital files such as images. The airborne node may assist with communication or data forwarding where the eventual network design supports it.

An aerial camera or image-capture mission is not part of this payload concept. Video is not a confirmed requirement and may only be considered later if hardware and measured network performance permit it. The payload's wireless communication function is separate from the UAV flight-control and telemetry links.

No communication module, wireless standard, protocol, topology, or routing method has been selected.

See [Wireless Inter-Node Communication Plan](docs/wireless-inter-node-communication.md) for the system-level concept and evaluation scope.

## 9. Repository Documents

- [Project Work Plan and Verification Gates](docs/project-work-plan.md)
- [Wiring and Power Integration Guide](docs/wiring-guide.md)
- [Mass Budget](docs/mass-budget.md)
- [Wireless Inter-Node Communication Plan](docs/wireless-inter-node-communication.md)
- [References](docs/references.md)
- [Legacy Quadcopter Design Archive](archive/legacy-design/README.md)

## 10. Open Engineering Items

- Confirm exact motor, ESC, propeller, and battery specifications.
- Measure component masses and battery-only hover current.
- Verify the six-motor thrust estimate and T/W margin.
- Complete the 48 V tether cable voltage-drop, thermal, and mass calculations.
- Select and test the DC-DC converter and ground supply.
- Review the backup battery / Ideal-Diode circuit and validate bench failover.
- Confirm tether length, strain relief, test height, and approved test envelope.
- Define communication requirements before selecting hardware or network architecture.
- Record test evidence and update all design targets when measured values become available.

## License

No license has been selected. Do not assume permission to reuse or redistribute repository contents until a license is explicitly chosen.
