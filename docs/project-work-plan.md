# Project Work Plan — Tethering Drone

> Status: Working plan, updated 2026-12-18. This is a relative 16-week sequence, not an approved calendar commitment. Dates and durations must be aligned with the team's actual semester, access to equipment, and supervisor approval.

## 1. Current Project Baseline

- Platform: S550 Hexacopter, six motors.
- Main power concept: 48 V DC supplied from the ground through a tether.
- Airborne conversion: 48 V to approximately 15.8–16.0 V; converter rating and model remain to be selected and load-tested.
- Flight control: Pixhawk 2.4.8 with ArduPilot planned.
- Flight-controller power module: PM02 V3.2; sensor calibration and power compatibility require verification.
- Backup power concept: 4S 2,300 mAh LiPo with an Ideal-Diode OR-ing arrangement; circuit behavior and failover are unverified.
- Communication payload: the UAV hovers and carries an airborne network node; multiple ground nodes exchange messages and digital files/images. No radio module, protocol, topology, or routing method has been selected.
- Status labels: Selected means chosen as the current baseline, not necessarily tested; Under Evaluation and To Be Verified must remain explicit until evidence is available.

## 2. Work Completed / Recorded

1. Repository initialized and project history retained.
2. Earlier four-arm Quadcopter CAD and design notes were added during the initial concept stage.
3. A revised four-arm-joint CAD model was pushed in November 2026 (commit `b2fadaf`). This is historical and must not be mistaken for the current S550 airframe.
4. The project baseline was redirected to an S550 tethered Hexacopter in December 2026.
5. README was revised to document the six-motor platform, 48 V tether-power concept, onboard conversion, backup-power concept, Pixhawk/ArduPilot, measurement plan, safety controls, and staged verification.
6. The wireless inter-node communication concept was documented in `docs/wireless-inter-node-communication.md` and linked from README. It remains a planning-level concept, not an implemented or tested system.
7. Legacy four-motor design notes and the earlier workflow have been moved into `archive/legacy-design/` to preserve their history while separating them from active design documentation.

## 3. Active Workstreams and Remaining Tasks

### A. Requirements and system definition
- [ ] Confirm project requirements and operating scenario with the supervisor.
- [ ] Confirm target hover duration, altitude, tether length, environmental limits, and test location.
- [ ] Confirm payload use cases, number of ground nodes, expected message/file sizes, and success criteria.
- [ ] Define subsystem interfaces: mechanical mounting, power input, data/control separation, and payload mass allowance.

### B. Airframe and propulsion
- [ ] Inspect and identify the actual S550 frame, motor, ESC, and propeller models.
- [ ] Verify motor/propeller compatibility and obtain thrust/current data for the exact 6-motor setup.
- [ ] Measure component masses and establish the as-built AUW.
- [ ] Check propeller clearance using actual motor-shaft center coordinates and all six propeller disks.
- [ ] Inspect tether attachment, strain relief, center of gravity, landing gear, and structural load paths.
- [ ] Produce or update current S550 CAD/assembly and drawing; do not reuse the old four-arm model as current geometry.

### C. Electrical power and tether
- [ ] Confirm load power/current from battery-only hover measurements.
- [ ] Select a 48 V to 15.8–16.0 V DC-DC converter using continuous power, current, thermal, efficiency, and mass requirements.
- [ ] Calculate tether conductor size and voltage drop for the actual cable length and current.
- [ ] Select fuse/breaker, E-stop, connectors, insulation, and grounding/protection approach.
- [ ] Design and review the backup battery / Ideal-Diode OR-ing circuit, including reverse-current behavior and transient response.
- [ ] Bench-test PSU, tether, DC-DC, protection, and backup source under controlled loads before flight integration.

### D. Flight control and telemetry
- [ ] Assemble and configure Pixhawk 2.4.8 with ArduPilot.
- [ ] Verify PM02 V3.2 power output, voltage/current sensing, calibration, failsafes, and telemetry.
- [ ] Perform propeller-off checks, sensor calibration, motor direction checks, and preflight checklist.
- [ ] Complete battery-only hover and log current, voltage, vibration, attitude, altitude, and throttle.

### E. Wireless inter-node communication payload
- [ ] Confirm requirements before selecting a radio/module or network design.
- [ ] Survey candidate communication approaches against range, throughput, delay, power, mass, and regulatory constraints.
- [ ] Build a ground-only multi-node test setup first.
- [ ] Verify message and file/image exchange, delivery reliability, throughput, and delay.
- [ ] Measure payload power and mass; add both to UAV power and mass budgets.
- [ ] Integrate one airborne node on the tethered UAV and repeat controlled communication tests during hover.
- [ ] Treat video as optional future evaluation, not a committed requirement.

### F. Testing, data, and reporting
- [ ] Create test procedures, risk assessment, acceptance criteria, and abort conditions for each stage.
- [ ] Establish a consistent test log: date, configuration, AUW, tether length, weather, battery state, voltage/current, temperatures, vibration, flight state, and anomalies.
- [ ] Preserve ArduPilot DataFlash `.bin` logs and export selected data to CSV for analysis.
- [ ] Compare battery-only and tether-powered operation.
- [ ] Repeat tests to evaluate variation and reliability.
- [ ] Prepare final technical report, diagrams, CAD/drawings, test evidence, and project presentation.

## 4. Verification Gates

| Gate | Required evidence before proceeding |
| --- | --- |
| G0 — Requirements freeze | Supervisor-approved requirements, operating scenario, subsystem interfaces, and test envelope |
| G1 — Airframe/propulsion ready | Actual six-motor configuration identified; mass, clearance, motor/ESC/prop compatibility checked |
| G2 — Battery-only flight ready | FC setup, failsafes, preflight checks, stable battery-only hover, and baseline logs |
| G3 — Power bench ready | DC-DC, tether cable, protection, thermal behavior, and backup OR-ing pass bench tests |
| G4 — Low-height tether test | Strain relief, emergency shutdown, controlled test area, and low-height tether test procedure approved |
| G5 — Extended hover ready | Short tethered tests pass; voltage drop, temperature, failover, and flight logs reviewed |
| G6 — Communication payload ready | Ground-node tests pass; payload mass/power/interfaces documented; airborne node tested under controlled hover |
| G7 — Final validation | Repeatability dataset, analysis, limitations, and final documentation completed |

## 5. Proposed 16-Week Timeline

| Period | Focus | Planned outputs |
| --- | --- | --- |
| Weeks 1–2 | Requirements and baseline | Requirements list, test envelope, interface definition, hardware inventory |
| Weeks 3–4 | Airframe and propulsion | S550 configuration record, component mass sheet, clearance check, updated CAD/drawings |
| Weeks 5–6 | Battery-only readiness | Pixhawk/ArduPilot setup, PM02 verification, preflight checklist, baseline battery-only hover logs |
| Weeks 7–8 | Power system design and bench test | DC-DC selection, tether cable calculation, protection/OR-ing design, bench-test report |
| Weeks 9–10 | Low-height tether integration | Strain relief and tether integration, low-height hover evidence, temperature/voltage-drop logs |
| Weeks 11–12 | Extended hover and failover | 10/30/60-minute test progression only when each prior gate passes; failover bench validation before any approved flight test |
| Weeks 13–14 | Communication network | Ground-node proof-of-concept, file/message transfer measurements, airborne-node integration and hover evaluation |
| Weeks 15–16 | Repeatability and closeout | Repeat tests, analysis, final report, CAD/drawings, repository cleanup, presentation |

## 6. Earlier Timeline Reference

An earlier four-month outline was discussed as:
- Month 1: architecture, specifications, mass/power budgets.
- Month 2: flight-controller integration, battery-only hover/vibration tests, DC-DC and backup bench tests.
- Month 3: tether integration, voltage-drop/temperature/failover tests, low-altitude tethered hover.
- Month 4: continuous hover, analysis, final report and presentation.

The previously mentioned calendar window (December 2568–March 2569) is outdated relative to this revision and is not treated as a current deadline. The 16-week schedule above preserves the same staged progression but adds the wireless communication payload as a separate workstream.

## 7. Immediate Next Actions

1. Confirm the actual S550 hardware inventory and exact motor/ESC/propeller models.
2. Measure all component masses and create the first current mass-budget sheet.
3. Prepare a battery-only test checklist and verify the Pixhawk/ArduPilot configuration.
4. Define the hover and tether test envelope with the supervisor.
5. Write down communication use cases and measurable requirements before comparing modules or protocols.
6. Inspect the legacy root-level CAD file `Quadcopter_Layout_2D.SLDPRT` and the existing `hardware/cad/` STEP/preview files. Their current relevance has not yet been verified; do not treat them as S550 CAD until inspected.
