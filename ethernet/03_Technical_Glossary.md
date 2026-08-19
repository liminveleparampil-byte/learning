# Ethernet Technical Glossary

When working with Ethernet, especially in embedded systems, you will encounter a lot of acronyms. Here is what they all mean:

## Hardware Terms
- **MAC (Media Access Control)**: The digital logic block (usually inside the main CPU) that packages data into Ethernet frames and calculates checksums.
- **PHY (Physical Layer Transceiver)**: The external analog chip that translates the digital frames from the MAC into electrical signals on the copper wire.
- **MII / RMII / RGMII / SGMII**: The hardware buses connecting the MAC to the PHY. They carry the actual data. "R" usually means "Reduced" (fewer pins), "G" means "Gigabit", and "S" means "Serial".
- **MDIO (Management Data Input/Output)**: A 2-pin control bus used by the CPU to read and write configuration registers inside the PHY.
- **RJ45**: The physical plastic jack and plug standard used for Ethernet cables.
- **Switch**: A network device that connects multiple Ethernet cables. It acts like a smart traffic cop, learning which device is on which port, and only forwarding data to the port that needs it.
- **Hub**: An obsolete, older version of a switch. It is "dumb" and blindly broadcasts all incoming data to every single port, leading to many collisions.

## Protocol Terms
- **Frame**: The basic unit of data transmitted over Ethernet. It contains the destination MAC address, the source MAC address, the actual payload (like a piece of a webpage), and a checksum (FCS).
- **MAC Address**: A 48-bit unique hardware identifier assigned to every single Ethernet device when it is manufactured (e.g., `00:1A:2B:3C:4D:5E`). It is used to deliver frames on the local network.
- **Auto-negotiation**: A process where two connected Ethernet devices (like your PHY and the Router's PHY) talk to each other to decide the highest common speed (10M/100M/1000M) and duplex mode they both support.
- **Duplex (Half / Full)**: 
  - **Half Duplex**: Devices can send OR receive data, but not both at the same time (like a walkie-talkie). CSMA/CD is required to prevent collisions.
  - **Full Duplex**: Devices can send AND receive data simultaneously (like a telephone). Modern networks use this.
- **MTU (Maximum Transmission Unit)**: The maximum size of the payload inside a single Ethernet frame. The standard MTU is 1500 bytes. If you have a file larger than 1500 bytes, software must break it up into multiple frames.
- **Link Up / Link Down**: The physical status of the connection. If you unplug the cable, the PHY detects the loss of electrical voltage and signals a "Link Down" event.
