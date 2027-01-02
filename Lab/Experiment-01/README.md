# EXPERIMENT 01 – IMPLEMENTATION OF NETWORK TOPOLOGIES USING CISCO PACKET TRACER

## 1. BUS TOPOLOGY

**Aim:** To create and simulate a Bus Topology using Cisco Packet Tracer and verify communication between computers.

**Definition:** Bus Topology is a network arrangement in which all devices share a common communication backbone. Data transmitted by one device travels through the shared medium.

**Devices Required:** 4 PCs, 1 Hub and Copper Straight-Through cables.

**Procedure:** Open Cisco Packet Tracer and place four PCs and one hub in the workspace. Connect all four PCs to the hub using Copper Straight-Through cables. Assign unique IP addresses to all PCs with the subnet mask 255.255.255.0. Switch to Simulation mode, send a Simple PDU from one PC to another and observe the packet transmission.

**IP Address Configuration:**

| PC | IP Address | Subnet Mask |
|---|---|---|
| PC0 | 192.168.1.1 | 255.255.255.0 |
| PC1 | 192.168.1.2 | 255.255.255.0 |
| PC2 | 192.168.1.3 | 255.255.255.0 |
| PC3 | 192.168.1.4 | 255.255.255.0 |

**Advantages:** Easy to set up, requires less cabling and is economical for small networks.

**Disadvantages:** Failure of the backbone affects the entire network, performance decreases with increased traffic and troubleshooting can be difficult.

**Result:** Thus, a hub-based shared Ethernet network representing Bus Topology was created using Cisco Packet Tracer, and communication between computers was tested.

*Note: The hub-based implementation has a physical star layout and represents shared-medium communication; it is not a true physical bus.*

---

## 2. STAR TOPOLOGY

**Aim:** To create and simulate a Star Topology using Cisco Packet Tracer and verify communication between computers.

**Definition:** Star Topology is a network arrangement in which all devices are connected to a central networking device, such as a switch or hub. All communication passes through the central device.

**Devices Required:** 4 PCs, 1 Cisco 2960 Switch and Copper Straight-Through cables.

**Procedure:** Open Cisco Packet Tracer and place four PCs and one switch in the workspace. Connect each PC individually to the central switch using Copper Straight-Through cables. Assign unique IP addresses to all PCs with the subnet mask 255.255.255.0. Switch to Simulation mode, send a Simple PDU between two PCs and observe the packet transmission through the central switch.

**IP Address Configuration:**

| PC | IP Address | Subnet Mask |
|---|---|---|
| PC0 | 192.168.1.1 | 255.255.255.0 |
| PC1 | 192.168.1.2 | 255.255.255.0 |
| PC2 | 192.168.1.3 | 255.255.255.0 |
| PC3 | 192.168.1.4 | 255.255.255.0 |

**Advantages:** Easy to install and manage, simple troubleshooting, and failure of one cable does not affect other devices.

**Disadvantages:** Failure of the central switch affects the entire network, requires more cables and depends on the central device.

**Result:** Thus, Star Topology was successfully created using Cisco Packet Tracer, and communication between the connected computers was verified.

---

## 3. MESH TOPOLOGY

**Aim:** To create and simulate a Full Mesh Topology using Cisco Packet Tracer and verify communication between computers.

**Definition:** Mesh Topology is a network arrangement in which devices are interconnected through multiple direct communication links. In a Full Mesh Topology, every device is directly connected to every other device.

**Devices Required:** 4 PCs, 4 Cisco 2960 Switches, Copper Straight-Through cables and Copper Cross-Over cables.

**Procedure:** Open Cisco Packet Tracer and place four PCs and four switches in the workspace. Connect each PC to an individual switch using Copper Straight-Through cables. Connect every switch to all the other switches using Copper Cross-Over cables, making a total of six inter-switch connections. Assign unique IP addresses to all PCs with the subnet mask 255.255.255.0. Switch to Simulation mode, send a Simple PDU between two PCs and observe the packet transmission.

**IP Address Configuration:**

| PC | IP Address | Subnet Mask |
|---|---|---|
| PC0 | 192.168.1.1 | 255.255.255.0 |
| PC1 | 192.168.1.2 | 255.255.255.0 |
| PC2 | 192.168.1.3 | 255.255.255.0 |
| PC3 | 192.168.1.4 | 255.255.255.0 |

**Advantages:** High reliability, multiple communication paths, better fault tolerance and continued connectivity when an individual link fails.

**Disadvantages:** Requires more cables and ports, expensive to implement and complex to install and maintain.

**Result:** Thus, a Full Mesh Topology was successfully created using Cisco Packet Tracer, and communication between the connected computers was tested.
