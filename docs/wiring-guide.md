# Wiring and Power Integration Guide

> **Status:** Preliminary system-level wiring concept. This is not a build-ready wiring diagram. Final connections, wire gauges, protection ratings, connector pinouts, and component compatibility must be confirmed from the selected hardware datasheets and reviewed before energizing the system.

## 1. System Power Path

The current power architecture under evaluation is:

```text
GROUND STATION
48 V DC Power Supply
  ├─ Input protection / current limit
  ├─ Emergency stop (E-Stop)
  └─ Tether power output
          │
          │  48 V DC tether (candidate: 14–16 AWG; not yet validated)
          ▼
AIRBORNE POWER SYSTEM
Tether input protection
          │
          ▼
48 V-to-15.8/16.0 V DC-DC converter
          │
          ├──────── Main source path ── Ideal-Diode / OR-ing stage ──┐
          │                                                         │
4S LiPo backup ── battery protection / isolation ── Ideal-Diode ────┤
                                                                    ▼
                                                         14.8–16 V DC bus
                                                                    │
                                             ┌──────────────────────┴──────────────┐
                                             ▼                                     ▼
                                     S550 propulsion PDB                 PM02 V3.2 / FC supply
                                             │                                     │
                                      Six ESCs and motors                   Pixhawk 2.4.8
```

This diagram expresses functional blocks only. The final circuit may differ after the converter, protection devices, battery interface, and power-distribution hardware are selected.


## 1.1 Detailed System Architecture Diagram

The following diagram records the current system-level concept, including the ground station, tether power path, onboard power distribution, flight controller, and telemetry link.

> **Engineering status:** This is a conceptual block diagram, not a verified wiring schematic. The Ideal-Diode arrangement, source-priority behaviour, PM02 V3.2 ratings, DC-DC continuous output capability, cable gauge, and all connector pinouts must be confirmed before hardware is connected. Values shown are current design targets or candidates unless supported by test evidence.

```text
================================================================================
                        [ GROUND STATION ]
================================================================================
   +---------------------------+             +-----------------------------+
   |   Switching PSU (48 V)    |             |  Ground Control Station     |
   |  (Current Limit / E-Stop) |             |  (Mission Planner / QGC)    |
   +-------------+-------------+             +--------------+--------------+
                 |                                          ^
                 | 48 V DC tether power                     | Wireless telemetry
                 | (14–16 AWG candidate, ~10–14 A estimate) | (433/915 MHz candidate)
                 | [Strain relief / load restraint]         |
=================+==========================================+===================
                 |                                          |
                 v                                          |
   +---------------------------+                            |
   | DC-DC Step-Down Converter |                            |
   |  48 V -> 15.8–16.0 V      |                            |
   |  (60 A+, ~800 W+ target)  |                            |
   +-------------+-------------+                            |
                 |                                          |
                 v                                          |
   +---------------------------+       +--------------------+------+
   |   Ideal Diode #1 (60 A)   |       | Ideal Diode #2 (60 A)     |
   |  (Reverse-current block)  |       | (Reverse-current block)   |
   +-------------+-------------+       +--------------------+------+
                 |                                          ^
                 +---------------------+--------------------+
                                       |
                        [ Main DC Bus: approximately 14.8–16.0 V ]
                        [ 4S 2,300 mAh LiPo backup source ]
                                       |
                 +---------------------+--------------------+
                 |                                          |
                 v                                          v
   +---------------------------+             +-----------------------------+
   | S550 Frame PDB            |             | Power Module (PM02 V3.2)     |
   | (+ bus capacitor,         |             | - Regulated FC supply       |
   |  preliminary 1,000–2,200  |             | - Voltage/current sensing   |
   |  uF candidate)            |             +--------------+--------------+
   +-------------+-------------+                            | 6-pin POWER
                 |                                          v
                 v                            +-----------------------------+
   +---------------------------+              | Pixhawk 2.4.8               |
   | ESC x 6 -> Motor x 6      |<--- PWM -----| - Flight Controller         |
   | (920 kV; 9–10 in props)   |              | - DataFlash Log (.bin)      |
   +---------------------------+              +--------------+--------------+
                                                            |
                                                            v
                                             +-----------------------------+
                                             | Telemetry Radio (433/915 MHz)|
                                             +-----------------------------+
================================================================================
                           [ AIRCRAFT ]
================================================================================
```

**Diagram notes**

- The 14–16 AWG tether conductor, 10–14 A tether current, 60 A+ DC-DC output, 800 W+ power, Ideal-Diode module ratings, capacitor value, and telemetry band are preliminary design values/candidates. Verify them against the final component datasheets and measured loads.
- The 4S LiPo is a backup source concept. The stated 15.2–15.6 V storage range is not a guaranteed source-priority setting. A fully charged 4S pack can exceed the DC-DC bus voltage; the final OR-ing topology must prevent unintended back-feed and must be bench-tested.
- Confirm the PM02 V3.2 output voltage, continuous current capability, sensing range, and Pixhawk connector pinout from its exact documentation. Do not assume that its rating defines the current capacity of the propulsion bus.
- Confirm that the PDB, ESCs, motors, capacitor, and DC-DC converter are compatible with the actual bus voltage and transient conditions.
- Keep the high-current tether power wiring physically and electrically distinct from the low-voltage telemetry and flight-controller signal wiring.
- Perform initial failover tests on a protected bench with a representative load. Do not use an intentional in-flight tether power cut as the first or routine test.


## 2. Ground Station

The ground-side system is expected to include:

- 48 V DC power supply with adequate continuous and transient power capability.
- Input/output protection and current limiting appropriate to the selected supply.
- Emergency shutdown that safely interrupts tether power.
- Tether connector and strain management.
- Independent measurement of ground-side voltage and current.
- Ground Control Station computer and flight telemetry equipment. The telemetry link is separate from the high-current tether power path.

The PSU output rating must be selected from measured aircraft power, conversion losses, cable losses, and suitable engineering margin. Do not select the PSU based only on the preliminary 500–650 W estimate.

## 3. Tether Cable

The proposal's current power concept uses 48 V DC transmission. A 14–16 AWG conductor range is a candidate only; it is not a final cable specification.

Before selection, calculate and document:

- One-way cable length and complete current-loop length.
- Conductor material, resistance per unit length, and temperature rating.
- Continuous and peak tether current.
- Voltage drop at expected and worst-case load.
- Cable loss: `P_loss = I²R`.
- Cable mass per metre and the airborne suspended cable mass.
- Connector ratings, insulation, bend radius, abrasion protection, and strain relief.
- Mechanical loads caused by cable weight, wind, and aircraft movement.

The tether must have a dedicated mechanical strain-relief path. Electrical connectors must not carry the primary tether tension.

## 4. Onboard DC-DC Conversion

The current target is conversion from 48 V DC to approximately 15.8–16.0 V DC. A 60 A or higher output target has been discussed, but the final continuous-current and power ratings must be derived from measured hover load and validated thermal performance.

Selection checks:

- Input operating range, including supply variation and transients.
- Output adjustment range and regulation under dynamic load.
- Continuous and peak current ratings at the expected cooling conditions.
- Efficiency and heat dissipation.
- Mass, dimensions, mounting, and vibration tolerance.
- Input/output isolation and protection features.
- Behaviour during start-up, shutdown, and source interruption.

A converter's advertised peak rating must not be treated as its continuous airborne rating without checking the datasheet and thermal conditions.

## 5. Backup Battery and OR-ing

The current concept uses a 4S 2,300 mAh LiPo backup battery and two candidate 60 A Ideal-Diode modules. The exact topology and module suitability have not been established.

Before connection, review:

1. Battery voltage over its full state-of-charge range, including maximum charged voltage and minimum permitted operating voltage.
2. DC-DC output tolerance and dynamic response.
3. OR-ing forward drop, current rating, thermal dissipation, reverse-current blocking, and fault behaviour.
4. Whether either source can unintentionally charge or back-feed the other.
5. Fuse/protection placement and battery isolation.
6. Bus transient behaviour when the tether source is removed or restored.
7. Whether the propulsion bus and Pixhawk supply remain within their permitted voltage limits.

Do not assume that a nominal 15.2–15.6 V battery storage voltage guarantees the desired source priority. A fully charged 4S LiPo can reach a higher voltage than the proposed converter bus. Source priority and charging/isolation behaviour must be established by circuit design and bench measurement.

**Failover verification:** begin with a protected bench setup and representative electronic load. Record bus voltage, current, transient minimum/maximum, and Flight Controller power-rail behaviour. Do not use an intentional in-flight tether power cut as the first or routine failover test.

## 6. Power Distribution and Flight Controller

The 14.8–16 V propulsion bus is intended to feed the S550 power-distribution path and six ESCs, subject to each ESC's allowable input-voltage range.

The Pixhawk 2.4.8 is expected to receive regulated power and voltage/current telemetry through the PM02 V3.2 analog power module. Verify the actual PM02 output voltage/current capability, connector pinout, sensing range, calibration, and compatibility with the Pixhawk hardware revision before connection. Do not infer the current rating of the entire propulsion bus from the PM02 rating.

Any bus capacitor (a preliminary 1,000–2,200 µF value has been discussed) must be selected based on bus voltage, ripple-current rating, ESR, transient analysis, polarity, and physical installation. The preliminary value is not a confirmed component selection.

## 7. Pre-Energization Review Checklist

- [ ] Confirm exact PSU, DC-DC, battery, OR-ing, PDB, ESC, PM02, and Pixhawk models.
- [ ] Check every device's voltage and current limits against the proposed bus.
- [ ] Confirm polarity and connector pinout from manufacturer documentation.
- [ ] Calculate cable resistance, voltage drop, loss, and temperature rise.
- [ ] Confirm fuse/breaker and E-Stop ratings and placement.
- [ ] Confirm strain relief and mechanical load path.
- [ ] Check battery protection, isolation, and charging arrangements.
- [ ] Review OR-ing topology and reverse-current paths.
- [ ] Verify DC-DC output adjustment and transient behaviour on a bench.
- [ ] Conduct staged bench tests with current limiting and a representative load.
- [ ] Record measured voltage, current, temperatures, and abnormal behaviour.
- [ ] Obtain supervisor/safety review before tethered flight integration.

## 8. Required Test Evidence

For each bench or field test, record the hardware configuration, instrument model, calibration status, input/output voltage, current, cable length, load, ambient temperature, component temperatures, and test duration. Preserve raw measurements and identify any deviation from the intended setup.
