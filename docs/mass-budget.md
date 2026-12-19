# Mass Budget — S550 Tethered UAV

> **Status:** Working budget template, updated 2026-12-19. No component-level measured masses have been supplied in the current project record. Blank fields are intentional and must be filled using a scale or verified manufacturer data. Do not treat estimates as measured values.

## 1. Design Targets

| Parameter | Current planning value | Status / note |
| --- | ---: | --- |
| Airframe | S550 Hexacopter | Selected platform |
| Motor count | 6 | Working configuration |
| Motor rating | 920 kV | Exact motor model to be confirmed |
| Propeller | 9–10 in | Under evaluation |
| Preliminary total maximum-thrust estimate | 6.0–7.2 kgf | Unverified estimate; confirm exact motor/propeller/ESC/voltage combination |
| Target AUW | 3.0–3.5 kg | Planning target, including airborne tether mass |
| Target thrust-to-weight ratio | ≥ 2:1 | Must be checked against measured/verified thrust and actual AUW |
| Backup battery | 4S LiPo, 2,300 mAh | Candidate design configuration |

**Important consistency check:** a 6.0 kgf total thrust estimate gives a 2:1 ratio only at an AUW of 3.0 kg. At 3.5 kg AUW, at least 7.0 kgf total thrust is required for 2:1. Therefore, the lower part of the preliminary thrust estimate does not satisfy the target across the full AUW range.

## 2. Airframe and Propulsion Mass

| Component | Quantity | Unit mass (g) | Subtotal (g) | Source / status |
| --- | ---: | ---: | ---: | --- |
| S550 frame and landing gear | 1 |  |  | To be weighed |
| Motors, 920 kV | 6 |  |  | Exact model / weigh |
| ESCs | 6 |  |  | Exact model / weigh |
| Propellers, 9–10 in | 6 |  |  | Exact model / weigh |
| Power distribution board / wiring | 1 set |  |  | To be weighed |
| Fasteners and mounting hardware | 1 set |  |  | To be weighed |
| **Subtotal A** |  |  |  |  |

## 3. Flight Control and Avionics

| Component | Quantity | Unit mass (g) | Subtotal (g) | Source / status |
| --- | ---: | ---: | ---: | --- |
| Pixhawk 2.4.8 | 1 |  |  | To be weighed |
| PM02 V3.2 | 1 |  |  | To be weighed |
| GPS / compass | 1 |  |  | Confirm installed configuration |
| Telemetry radio and antenna | 1 set |  |  | Confirm model |
| Receiver / other avionics | 1 set |  |  | If installed |
| Wiring and connectors | 1 set |  |  | To be weighed |
| **Subtotal B** |  |  |  |  |

## 4. Tether Power and Backup System

| Component | Quantity | Unit mass (g) | Subtotal (g) | Source / status |
| --- | ---: | ---: | ---: | --- |
| Onboard 48 V-to-15.8/16.0 V DC-DC | 1 |  |  | Model not selected |
| Ideal-Diode OR-ing modules | 2 |  |  | Candidate only |
| 4S 2,300 mAh LiPo backup battery | 1 |  |  | To be weighed |
| Capacitor / filtering components | 1 set |  |  | Not finalized |
| Airborne power wiring and connectors | 1 set |  |  | To be weighed |
| Airborne tether segment | As installed |  |  | Include suspended length only |
| **Subtotal C** |  |  |  |  |

## 5. Communication Payload

| Component | Quantity | Unit mass (g) | Subtotal (g) | Source / status |
| --- | ---: | ---: | ---: | --- |
| Airborne communication node | TBD |  |  | Hardware not selected |
| Antenna(s) and mounting | TBD |  |  | Hardware not selected |
| Payload enclosure / wiring | TBD |  |  | To be defined |
| **Subtotal D** |  |  |  |  |

## 6. AUW Calculation

```text
AUW = Subtotal A + Subtotal B + Subtotal C + Subtotal D
      + any additional installed items not listed above
```

| Summary | Mass (g) |
| --- | ---: |
| Subtotal A — Airframe and propulsion |  |
| Subtotal B — Flight control and avionics |  |
| Subtotal C — Tether power and backup |  |
| Subtotal D — Communication payload |  |
| Additional items / contingency (identify separately) |  |
| **Total AUW (g)** |  |
| **Total AUW (kg)** |  |

The airborne tether mass must be calculated from the length of cable actually suspended during flight. Do not include the full ground-side cable length if it remains supported on the ground; do not omit the suspended segment.

## 7. Thrust-to-Weight Check

```text
T/W = Total measured maximum thrust (kgf) / AUW (kg)

Required total thrust for T/W >= 2:
T_required (kgf) = 2 x AUW (kg)
```

| Test / calculation item | Value |
| --- | ---: |
| Measured or datasheet-supported thrust per motor (kgf) |  |
| Total thrust for six motors (kgf) |  |
| Measured AUW (kg) |  |
| Calculated T/W |  |
| Meets ≥ 2:1 target? |  |

Use thrust data for the exact motor, propeller, ESC, and voltage/current condition. If using manufacturer data, record the source and test conditions. A static thrust figure is not automatically equal to available in-flight thrust under all conditions.

## 8. Measurement and Revision Record

For each weighing session, record:

- Date and scale identification / resolution.
- Component name, exact model, quantity, and unit.
- Whether the value is measured, taken from a datasheet, or estimated.
- Whether cables, connectors, mounts, and fasteners are included.
- Configuration revision and person recording the measurement.

| Revision | Date | Change | Evidence |
| --- | --- | --- | --- |
| 0.1 | 2026-12-19 | Initial S550 budget template and planning targets | Project update draft; component masses pending |
