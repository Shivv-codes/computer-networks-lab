# Experiment 01 – Star Topology Using Cisco Packet Tracer

## Aim
To design and simulate a star topology using five computers connected to a central network switch and verify communication between two computers.

## Software Required
- Cisco Packet Tracer

## Network Configuration

The network consists of five PCs connected to a Cisco 2950-24 switch using Copper Straight-Through Ethernet cables.

| Device | IP Address | Subnet Mask |
|:---|:---|:---|
| PC0 | 192.168.1.1 | 255.255.255.0 |
| PC1 | 192.168.1.2 | 255.255.255.0 |
| PC2 | 192.168.1.3 | 255.255.255.0 |
| PC3 | 192.168.1.4 | 255.255.255.0 |
| PC4 | 192.168.1.5 | 255.255.255.0 |

## Procedure
1. Open Cisco Packet Tracer.
2. Add five PC devices and one Cisco 2950-24 switch to the workspace.
3. Connect each PC to a separate switch port using Copper Straight-Through cables.
4. Configure unique IP addresses for all five PCs within the same subnet.
5. Switch to Simulation Mode.
6. Use the Add Simple PDU tool to send an ICMP packet from PC0 to PC4.
7. Observe the packet transmission through the central switch and verify the result in the Event List.

## Result
The star topology was successfully designed and simulated. Communication from PC0 to PC4 was verified, and the ICMP packet transmission status was **Successful**.

## Conclusion
The experiment demonstrates how a central switch connects multiple computers in a star topology and enables communication between devices within the same local area network.
