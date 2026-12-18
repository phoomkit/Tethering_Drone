# Wireless Inter-Node Communication Network

> **Planning status:** Concept and system-level scope only. Communication hardware, protocol, topology, and implementation details have not been selected.

## 1. Concept Overview

The project is planned to extend the tethered UAV platform with a wireless communication function. During operation, the UAV is intended to hover in a stationary position and carry an airborne communication node. Multiple devices deployed at different ground locations will act as other nodes in the network.

The system-level objective is to support communication and data exchange between devices acting as network nodes, with the airborne node helping to support communication between ground nodes where appropriate.

This document records the current concept discussed during project planning. It does not claim that the communication network has been implemented or tested.

## 2. Intended System Elements

| Element | Intended role |
| --- | --- |
| Tethered UAV | Provides a hovering airborne platform for the communication node. |
| Airborne Node | Communication node carried by the UAV. |
| Ground Nodes | Devices deployed at different ground locations and participating as network nodes. |
| Wireless Communication Network | Enables data exchange between devices acting as nodes. |
| User Devices / Ground Interface | Potential endpoints for sending, receiving, or viewing exchanged data. The integration method remains to be defined. |

## 3. Intended Communication Functions

The planned system is intended to investigate:

- Communication between devices that operate as network nodes.
- Data forwarding between nodes where required by the eventual network design.
- Exchange of text messages and digital files, including images.
- Evaluation of communication performance under different node positions and operating conditions.

Video or other high-bandwidth data may be considered during later development, subject to the selected hardware, network design, and measured performance. It is not yet a confirmed system requirement.

## 4. Operating Concept

1. The UAV takes off and maintains a hover at the intended operating position.
2. The airborne communication node operates as part of the wireless network.
3. Ground devices participate in the network as individual nodes.
4. Devices exchange data through the network; the airborne node may support communication or forwarding between nodes.
5. The communication function is evaluated while the UAV is hovering.

The UAV's flight-control and telemetry functions remain distinct from the inter-node communication payload. The payload is intended for communication between network devices, not to replace the flight controller's control or telemetry link.

## 5. Evaluation Items

The following are candidate evaluation areas. Test methods and acceptance criteria will be defined during detailed design.

- Whether nodes can establish and maintain communication.
- Communication range under the selected test conditions.
- Successful delivery of messages and files.
- Data throughput and transmission delay.
- Packet or file delivery reliability.
- Connection continuity when node positions or link conditions change.
- The contribution of the airborne node to communication between ground nodes.

## 6. Current Design Boundaries

The project is intentionally described at system level at this stage. The following have not yet been selected or finalized:

- Communication module or hardware platform.
- Wireless standard or communication protocol.
- Network topology and routing method.
- Number and exact placement of ground nodes.
- User-device integration method.
- Final supported data rates and whether video transfer is feasible.

These decisions will be made during the detailed design phase and documented after evaluation of requirements and available hardware.

## 7. Current Status and Next Steps

**Current status:** Concept definition and scope planning.

Next steps:

1. Confirm the communication requirements and intended operating scenarios.
2. Identify candidate hardware and communication approaches.
3. Develop the network architecture without assuming a specific topology in advance.
4. Build a ground-node test setup and verify basic inter-node communication.
5. Integrate an airborne node with the tethered UAV.
6. Conduct controlled hover tests and evaluate communication performance.

## 8. Relationship to the Main UAV Project

This communication payload is an additional function of the tethered UAV platform documented in the repository's main README. The main UAV work covers the airframe, tethered power delivery, flight control, and flight testing. This document covers the planned wireless communication between network nodes.

The communication payload's mass and power requirements must be included in the UAV's mass and power budgets once its hardware has been selected.
