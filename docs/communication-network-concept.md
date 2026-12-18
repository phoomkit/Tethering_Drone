# Wireless Inter-Node Communication Network — Concept

## 1. Purpose

This document records the system-level concept discussed for the tethered UAV project. The goal is to investigate a wireless communication network in which multiple devices operate as network nodes and exchange data. A tethered UAV will hover at a designated position and carry one airborne communication node to support communication between nodes on the ground.

This is a planning document. It does not claim that the communication system has been implemented or tested.

## 2. Concept of Operation

- Multiple devices are distributed at different positions on the ground and operate as communication nodes.
- One communication node is installed on the UAV.
- The UAV is intended to take off and hover in a designated position while its onboard node participates in the wireless network.
- Ground nodes exchange data with other nodes in the network. The airborne node is intended to support communication and, where required by the eventual network design, relay data between nodes.
- The system is intended to handle data such as text messages, images, and video/files. The supported data types and performance limits will be confirmed through implementation and testing.

The UAV's role in this concept is communication support while hovering. An aerial camera or image-capture mission is not part of the current payload scope.

## 3. System-Level Elements

| Element | Intended role |
| :--- | :--- |
| Tethered UAV platform | Provides an airborne platform capable of hovering at a designated position |
| Airborne communication node | Participates in wireless communication between network nodes |
| Ground communication nodes | Devices located at different ground positions that send and receive data |
| Wireless communication network | Enables data exchange between devices acting as nodes |
| User / end devices | Provide or receive data such as text, images, and video/files |

## 4. Functional Scope

The planned communication functions are:

1. Establish wireless communication between devices operating as network nodes.
2. Send and receive data between nodes.
3. Support data forwarding between nodes when required by the selected network design.
4. Include an airborne node mounted on a hovering tethered UAV to support communication among ground nodes.
5. Evaluate communication performance under defined test conditions.

Potential evaluation measures include communication range, node connectivity, packet delivery or loss, latency, throughput, and connection continuity. Final test metrics and acceptance criteria remain to be defined.

## 5. Current Design Boundaries

The project is currently described at system level. The following implementation choices are intentionally open:

- Wireless module or hardware platform
- Communication standard and protocol
- Network topology and routing method
- Number and exact placement of ground nodes
- Detailed network configuration and addressing
- Supported image/video formats, file sizes, and transfer performance

These choices will be evaluated during the detailed design stage. No specific module, topology, protocol, or performance result is being claimed at this stage.

## 6. Relationship to UAV Flight Control and Tether Power

The communication payload is a subsystem carried by the UAV. It is separate from the flight-control and propulsion functions.

- The flight controller remains responsible for flight stabilization and hovering.
- The tether power subsystem supplies the UAV according to the project's power-system design.
- The communication node provides wireless data communication between network devices.
- The communication network is not intended to replace the UAV's flight-control link or flight telemetry system.

Electrical integration, payload mass, power consumption, electromagnetic compatibility, mounting, and operational safety must be reviewed before flight testing.

## 7. Planned Development and Verification

1. Define communication use cases and the required ground-node arrangement.
2. Compare feasible communication technologies without fixing a module prematurely.
3. Develop basic node-to-node data exchange.
4. Test data forwarding between nodes where supported by the selected design.
5. Evaluate text transfer first, followed by image and video/file transfer as feasible.
6. Integrate one airborne communication node with the tethered UAV.
7. Conduct controlled ground tests before testing with the UAV hovering.
8. Record test configuration, distance, node placement, data size, throughput, latency, packet loss, and connection interruptions.

All tests involving the UAV will follow the project's flight-test safety procedures.

## 8. Current Status

**Status: Concept / planning**

The system-level purpose and intended roles of airborne and ground nodes have been outlined. Hardware selection, network architecture, implementation, integration, and performance testing remain open tasks.
