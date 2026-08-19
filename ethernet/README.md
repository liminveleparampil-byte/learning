# Ethernet

This folder contains my notes, resources, and learnings about Ethernet, ranging from high-level networking concepts to low-level Embedded Linux hardware bring-up.

## Study Curriculum Flow

I recommend reading through these notes in the following order to build your understanding from the ground up:

### Part 1: High-Level Networking Theory
1. **[01_History_and_Basics.md](./01_History_and_Basics.md)**: Why Ethernet was invented and the core concept of CSMA/CD.
2. **[02_How_Ethernet_Works_MAC_and_Frames.md](./02_How_Ethernet_Works_MAC_and_Frames.md)**: How devices physically connect, MAC addresses, Ethernet Frames, and Switches.
3. **[03_OSI_Model_and_Why_IP.md](./03_OSI_Model_and_Why_IP.md)**: Why MAC addresses aren't enough for the internet, what IP addresses do, and IPv4 vs. IPv6.
4. **[04_Protocols_TCP_UDP_ICMP.md](./04_Protocols_TCP_UDP_ICMP.md)**: The transport layer: how ping works (ICMP), and the difference between TCP and UDP.

### Part 2: Embedded Hardware & Linux Implementation
5. **[05_Hardware_Architecture_MAC_PHY.md](./05_Hardware_Architecture_MAC_PHY.md)**: The physical hardware split (MAC vs. PHY) and the physical buses connecting them (RGMII, MDIO).
6. **[06_Device_Tree_Configuration.md](./06_Device_Tree_Configuration.md)**: How to describe the MAC, MDIO, and PHY in a Linux `.dts` file.
7. **[07_Ethernet_Bringup.md](./07_Ethernet_Bringup.md)**: The kernel boot sequence, driver binding, and reading `dmesg` logs.
8. **[08_Testing_and_Ping.md](./08_Testing_and_Ping.md)**: Verifying the physical link with `ethtool`, bringing up the interface, and tracing a ping request.

### Reference
9. **[09_Technical_Glossary.md](./09_Technical_Glossary.md)**: A living dictionary of common networking acronyms (MAC, PHY, MTU, Switch, etc.).
10. **[10_How_Addresses_Are_Managed.md](./10_How_Addresses_Are_Managed.md)**: How 32-bit IPs work, who distributes global IP addresses (IANA), and how MAC addresses are kept globally unique (IEEE).
