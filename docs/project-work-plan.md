# Project Work Plan — Tethering Drone

> Status: Working plan updated 2026-12-19. This document incorporates the current TEAM-PROJECT 3 proposal draft and the revised engineering sequence. Durations are planning estimates, not approved calendar commitments.

## 1. Project Objectives and Proposal Scope

The project proposal defines three broad objectives:

1. Study the design of a tethered UAV that receives electrical power from a ground station and can maintain a stable hover at a proposed test height of 5–10 m.
2. Study a platform that allows the UAV to communicate with ground-based devices.
3. Study the design of a communication system/circuit for communication with other nodes.

The proposal scope includes:

- **Hardware design and testing:** Mass Budget and Power Budget; propulsion selection; high-voltage tether power design; onboard electrical-performance testing and field voltage measurement; inter-node communication design.
- **Initial flight stability:** battery-only flight without the tether; flight-controller tuning; vibration analysis; and landing-behaviour observation.
- **Controlled endurance testing:** tethered flight at a proposed height of 3–5 m, with stepped test durations of 10, 30, and up to 60 minutes, while recording flight and electrical parameters.

The proposal contains both a 3–5 m tethered test scope and a 5–10 m hover-height objective. These are retained as proposal statements, not treated as one settled test envelope. The supervisor and test-site risk assessment must determine the actual permitted height and sequence.

## 2. Current Engineering Baseline

- Airframe: S550 Hexacopter, six motors.
- Propulsion: six 920 kV motors; exact motor model, ESC, propeller, and verified thrust/current data remain to be confirmed.
- Propellers: 9–10 inch candidate range.
- Flight control: Pixhawk 2.4.8 with ArduPilot planned.
- Flight-controller power module: PM02 V3.2; output, sensing range, calibration, and compatibility require verification.
- Tether power: 48 V DC ground-side transmission concept.
- Onboard conversion: target bus approximately 15.8–16.0 V; DC-DC model and continuous rating remain to be selected and load-tested.
- Backup: 4S 2,300 mAh LiPo and two 60 A Ideal-Diode modules as a candidate OR-ing arrangement; topology and behaviour remain unverified.
- Communication: hovering UAV carries an airborne node; multiple ground nodes exchange messages and digital files/images. Module, protocol, topology, and routing remain unselected.

**Status terminology**
- **Selected:** chosen as the current working baseline; not necessarily tested.
- **Under Evaluation:** candidate under consideration.
- **To Be Verified:** requires datasheet confirmation, calculation, inspection, or test evidence.
- **Measured:** supported by a recorded measurement with configuration and test conditions.

## 3. Workstreams and Required Tasks

### A. Requirements and System Definition
- [ ] Confirm project requirements and operating scenarios with the supervisor.
- [ ] Resolve the test-height relationship between the proposal's 3–5 m tethered test and 5–10 m hover objective.
- [ ] Confirm tether length, expected operating duration, environmental limits, and test location.
- [ ] Define communication use cases, number and placement of ground nodes, data types, and acceptance criteria.
- [ ] Define mechanical, power, and data interfaces between subsystems.

### B. Airframe and Propulsion
- [ ] Inspect and identify the actual S550 frame, motor, ESC, propeller, and battery models.
- [ ] Verify motor/propeller compatibility and obtain thrust/current data for the exact six-motor configuration.
- [ ] Measure component masses and establish the as-built AUW.
- [ ] Check six-propeller clearance using actual motor-centre coordinates and propeller dimensions.
- [ ] Inspect tether attachment, strain relief, centre of gravity, landing gear, and structural load paths.
- [ ] Produce or update current S550 CAD/assembly and drawings; do not represent legacy four-arm geometry as the current S550.

### C. Electrical Power and Tether
- [ ] Obtain hover current and power from battery-only flight tests.
- [ ] Select a 48 V to approximately 15.8–16.0 V DC-DC converter based on continuous power, current, efficiency, thermal performance, and mass.
- [ ] Calculate tether conductor size and voltage drop using actual cable length, current, and conductor data.
- [ ] Select fuse/breaker, E-stop, connectors, insulation, and protection/grounding approach.
- [ ] Review the backup battery / Ideal-Diode OR-ing circuit, including reverse-current behaviour, voltage compatibility, and transient response.
- [ ] Bench-test the PSU, tether, DC-DC, protection, and backup source using controlled loads before flight integration.

### D. Flight Control and Telemetry
- [ ] Assemble and configure Pixhawk 2.4.8 with ArduPilot.
- [ ] Verify PM02 V3.2 power output, voltage/current sensing, calibration, failsafes, and telemetry.
- [ ] Perform propeller-off checks, sensor calibration, motor-direction checks, and preflight inspection.
- [ ] Complete battery-only flight tests and log current, voltage, vibration, attitude, altitude, and throttle.
- [ ] Review landing behaviour and vibration data before adding tether hardware.

### E. Wireless Inter-Node Communication
- [ ] Confirm communication requirements before selecting a radio/module or network design.
- [ ] Compare candidate approaches against range, throughput, delay, power, mass, and regulatory constraints.
- [ ] Build a ground-only multi-node test setup first.
- [ ] Verify message and file/image exchange, delivery reliability, throughput, and delay.
- [ ] Measure payload mass and power; include both in UAV budgets.
- [ ] Integrate one airborne node and evaluate communication during approved controlled hover tests.
- [ ] Treat video as optional future evaluation, not a confirmed requirement.

### F. Testing, Data, and Reporting
- [ ] Prepare test procedures, risk assessments, acceptance criteria, and abort conditions for each stage.
- [ ] Establish a consistent test log: date, configuration, AUW, tether length, weather, battery state, voltage/current, temperatures, vibration, flight state, communication results, and anomalies.
- [ ] Preserve ArduPilot DataFlash `.bin` logs and export selected data to CSV.
- [ ] Compare battery-only and tether-powered operation.
- [ ] Repeat tests to evaluate variation and reliability.
- [ ] Prepare the final report, diagrams, CAD/drawings, test evidence, and presentation.

## 4. Revised Development Sequence

The working sequence prioritizes battery-only flight before purchasing and integrating the complete 48 V tether-power system. This allows the team to obtain measured hover current and an updated aircraft mass before finalizing ground-power and DC-DC requirements.

| Stage | Main activities | Required outputs / exit conditions |
| --- | --- | --- |
| **B — Battery-only Flight** | Assemble S550 propulsion and flight-control hardware; inspect; calibrate; tune; perform battery-only hover tests | Verified hardware inventory, preflight checklist, stable controlled hover evidence, measured hover current/voltage, vibration and landing observations |
| **A — Power Design and Bench Test** | Update Mass/Power Budgets; calculate cable; select PSU/DC-DC/protection; design and bench-test backup OR-ing | Calculation package, component shortlist/BOM, measured voltage drop and temperatures, documented bench failover results |
| **C — Low-height Tether Integration** | Install tether, strain relief, and onboard conversion; conduct low-height tethered tests in a controlled area | Approved test procedure, stable low-height operation, voltage/current/temperature logs, reviewed mechanical and electrical behaviour |
| **D — Formal Hover and Endurance** | Progressively test tethered hover at approved height and duration | Evidence for 10-, 30-, and up-to-60-minute stages, with each stage conditional on prior review and approval |
| **E — Repeatability and Final Evaluation** | Repeat selected tests with controlled tether-length or payload-mass changes; analyse communication and power performance | Repeatability dataset, limitations, final analysis, technical report, and presentation |

### 4.1 Planning Durations

| Stage | Indicative duration |
| --- | --- |
| B — Battery-only Flight | 1–2 weeks |
| A — Power Design and Bench Test | 1–2 weeks |
| C — Low-height Tether Integration | 1 week |
| D — Formal Hover and Endurance | 1–2 weeks |
| E — Repeatability and Final Evaluation | 1 week |

These durations are estimates only. Equipment availability, weather, test-site access, procurement, and supervisor review may extend the schedule. Communication ground-node development can proceed in parallel where it does not depend on flight integration.

## 5. Verification Gates and Safety Conditions

| Gate | Required evidence before proceeding |
| --- | --- |
| G0 — Requirements and test envelope | Supervisor-reviewed requirements, operating scenario, interfaces, and permitted test envelope |
| G1 — Airframe/propulsion ready | Exact six-motor configuration identified; mass, clearance, motor/ESC/prop compatibility checked |
| G2 — Battery-only flight ready | FC setup, failsafes, preflight checks, stable battery-only hover, baseline logs |
| G3 — Power bench ready | DC-DC, cable, protection, thermal behaviour, and backup OR-ing bench-tested under controlled load |
| G4 — Tether integration ready | Strain relief, E-stop, protected test area, emergency procedure, and low-height test plan approved |
| G5 — Extended hover ready | Short tether tests reviewed; voltage drop, temperature, flight logs, and electrical behaviour acceptable |
| G6 — Communication payload ready | Ground-node tests passed; payload mass/power/interfaces documented; airborne node checked during approved controlled hover |
| G7 — Final validation | Repeatability dataset, analysis, limitations, and final documentation complete |

**Failover safety boundary:** source-loss/failover validation must first be performed on a protected bench with a representative load. An intentional tether power cut during flight is not a routine test step and must not be performed without a separate engineering risk assessment and explicit supervisor and test-site approval.

## 6. Data Logging and Test Records

Record, where applicable:

- Aircraft configuration, firmware and parameter versions.
- Component masses, AUW, payload mass, and tether length.
- Battery type, state of charge, and test condition.
- Ground input voltage/current and onboard bus voltage/current.
- Voltage drop, connector/cable temperature, DC-DC and OR-ing temperatures.
- Flight mode, altitude, attitude, throttle, VIBE X/Y/Z, and landing observations.
- Communication node locations, distance, data size, throughput, latency, delivery success, and interruptions.
- Abnormal events, abort conditions, and corrective actions.

Keep original DataFlash `.bin` files and corresponding exported datasets. Do not report a result without recording the configuration and conditions under which it was obtained.

## 7. Earlier Schedule Reference

The proposal draft contains a four-month calendar outline labelled December 2568 through March 2569, including early system study, hardware selection, 48 V power design, assembly, flight and communication tests, and final reporting. That calendar is retained as historical proposal context only and is not treated as the current schedule.

An earlier relative 16-week work plan is also superseded by the revised B → A → C → D → E sequence above. Its detailed week-by-week dates should not be used as current commitments unless the team re-approves them.

## 8. Immediate Next Actions

1. Confirm the exact S550 motor, ESC, propeller, and battery inventory.
2. Complete component weighing and establish the first as-built mass budget.
3. Prepare the battery-only preflight checklist and verify Pixhawk/ArduPilot configuration.
4. Conduct controlled battery-only tests and record hover current, vibration, and landing behaviour.
5. Use measured load data to size the tether-power system and select candidate equipment.
6. Confirm the proposal's final test height and operating envelope with the supervisor.
7. Start ground-only communication-node requirements and proof-of-concept work without prematurely selecting a module or protocol.
