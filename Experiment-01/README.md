# Experiment 01 – Implementation of Network Topologies Using Cisco Packet Tracer

## Aim
To design and simulate different network topologies using Cisco Packet Tracer and understand communication between computers in a network.

## Software Required
- Cisco Packet Tracer

---

# 1. Star Topology

### Description
Star topology is a network arrangement in which all computers are connected to a central networking device, usually a switch. All communication between devices passes through the central switch.

### Devices Used
- 5 PCs
- 1 Cisco 2950-24 Switch
- Copper Straight-Through cables

### IP Address Configuration

| Device | IP Address | Subnet Mask |
|---|---|---|
| PC0 | 192.168.1.1 | 255.255.255.0 |
| PC1 | 192.168.1.2 | 255.255.255.0 |
| PC2 | 192.168.1.3 | 255.255.255.0 |
| PC3 | 192.168.1.4 | 255.255.255.0 |
| PC4 | 192.168.1.5 | 255.255.255.0 |

### Procedure
1. Place five PCs and one Cisco 2950-24 switch in the workspace.
2. Connect each PC to the central switch using Copper Straight-Through cables.
3. Assign unique IP addresses to all PCs.
4. Switch to Simulation Mode.
5. Use Add Simple PDU to send an ICMP packet from PC0 to PC4.
6. Observe packet transmission and verify the result.

### Result
The star topology was successfully created, and communication between PC0 and PC4 was verified through successful ICMP packet transmission.

---
# MESH TOPOLOGY

**Aim:** To create and simulate a Mesh Topology using Cisco Packet Tracer and verify communication between computers.

**Definition:** Mesh topology is a network arrangement in which each device is connected to multiple other devices. In a full mesh topology, every device has a direct connection to every other device.

**Devices Required:** 4 PCs, 4 Cisco 2960 switches, Copper Crossover cables and Copper Straight-Through cables.

**Procedure:** Open Cisco Packet Tracer and place four PCs and four switches in the workspace. Connect each PC to one switch using Copper Straight-Through cables. Connect every switch to all the other switches using Copper Crossover cables. Assign unique IP addresses to all PCs and configure the subnet mask as 255.255.255.0. Open the Command Prompt on PC0 and use the ping command to test connectivity between the computers.

**IP Address Configuration:**

| PC | IP Address | Subnet Mask |
|---|---|---|
| PC0 | 192.168.1.1 | 255.255.255.0 |
| PC1 | 192.168.1.2 | 255.255.255.0 |
| PC2 | 192.168.1.3 | 255.255.255.0 |
| PC3 | 192.168.1.4 | 255.255.255.0 |

**Advantages:** High reliability, multiple communication paths, better fault tolerance and continuous communication even if one link fails.

**Disadvantages:** Requires more cables, expensive to implement, complex installation and maintenance.

**Result:** Thus, a Full Mesh Topology was created successfully using Cisco Packet Tracer, and connectivity between the computers was verified using the ping command.



# 3. Bus Topology

### Description
Bus topology is a network arrangement in which all computers are connected to a single central communication cable called the backbone. Data transmitted by one device travels along the shared cable.

### Devices Used
- PCs (as required)
- Hub or suitable shared-medium network device
- Ethernet cables

### IP Address Configuration

The PCs should be assigned unique IP addresses within the same subnet.

| Device | IP Address | Subnet Mask |
|---|---|---|
| PC0 | 192.168.3.1 | 255.255.255.0 |
| PC1 | 192.168.3.2 | 255.255.255.0 |
| PC2 | 192.168.3.3 | 255.255.255.0 |

### Procedure
1. Open Cisco Packet Tracer.
2. Place the required PCs and a suitable shared-medium networking device.
3. Connect the PCs to represent a shared communication backbone.
4. Assign unique IP addresses to all PCs within the same subnet.
5. Switch to Simulation Mode.
6. Use Add Simple PDU to send an ICMP packet from one PC to another.
7. Observe packet transmission and verify the communication result.

### Result
The bus topology was designed and simulated to demonstrate communication between computers through a shared communication medium.

---

## Overall Conclusion
Star, ring and bus topologies were studied and implemented using Cisco Packet Tracer. The network configurations and communication between computers were explored using Simulation Mode and ICMP packet transmission.
