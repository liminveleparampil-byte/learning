# Ethernet

This folder contains my notes, resources, and learnings about Ethernet, ranging from high-level networking concepts to low-level Embedded Linux hardware bring-up.

## Study Curriculum Flow

I recommend reading through these notes in the following order to build your understanding from the ground up:

### Part 1: High-Level Networking Theory
1. **[01_History_and_Basics.md](./01_History_and_Basics.md)**: Why Ethernet was invented and the core concept of CSMA/CD.
2. **[02_OSI_Model_and_Why_IP.md](./02_OSI_Model_and_Why_IP.md)**: Why MAC addresses aren't enough, what IP addresses do, and IPv4 vs. IPv6.
3. **[03_Protocols_TCP_UDP_ICMP.md](./03_Protocols_TCP_UDP_ICMP.md)**: The transport layer: how ping works (ICMP), and the difference between TCP and UDP.

### Part 2: Embedded Hardware & Linux Implementation
4. **[04_Hardware_Architecture_MAC_PHY.md](./04_Hardware_Architecture_MAC_PHY.md)**: The physical hardware split (MAC vs. PHY) and the physical buses connecting them (RGMII, MDIO).
5. **[05_Device_Tree_Configuration.md](./05_Device_Tree_Configuration.md)**: How to describe the MAC, MDIO, and PHY in a Linux `.dts` file.
6. **[06_Ethernet_Bringup.md](./06_Ethernet_Bringup.md)**: The kernel boot sequence, driver binding, and reading `dmesg` logs.
7. **[07_Testing_and_Ping.md](./07_Testing_and_Ping.md)**: Verifying the physical link with `ethtool`, bringing up the interface, and tracing a ping request.

### Reference
8. **[08_Technical_Glossary.md](./08_Technical_Glossary.md)**: A living dictionary of common networking acronyms (MAC, PHY, MTU, Switch, etc.).
