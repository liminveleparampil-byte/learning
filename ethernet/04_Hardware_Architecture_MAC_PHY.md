# Hardware Architecture: MAC, PHY, and Interfaces

When you plug an Ethernet cable into a board, you aren't plugging it straight into the main CPU. The hardware architecture for Ethernet is divided into two distinct components: the **MAC** and the **PHY**.

## 1. The MAC (Media Access Control)
The MAC is the "brain" or the digital controller of the Ethernet interface. 
- **Location**: It is almost always built *inside* the main processor (the SoC / CPU).
- **Function**: It deals with data mathematically. It takes raw data from the operating system (like Linux) and packages it into **Ethernet Frames**. It calculates checksums (FCS/CRC) to ensure data integrity. 
- **Software**: The MAC has a dedicated device driver in Linux (e.g., `stmmac`, `fec`, `cpsw`).

## 2. The PHY (Physical Layer Transceiver)
The PHY is the "muscle" or the analog converter.
- **Location**: It is a separate, external chip sitting on the circuit board, right between the main processor and the physical RJ45 Ethernet jack.
- **Function**: It takes the digital 1s and 0s from the MAC and turns them into complex electrical analog signals that travel over the twisted copper wires. It also handles **Auto-negotiation** (talking to the router on the other end of the cable to agree on speed—like 100Mbps vs 1000Mbps—and duplex).
- **Software**: The PHY also has a small driver in Linux (e.g., `realtek`, `marvell`, `atheros`) primarily to read its status.

## 3. How do the MAC and PHY talk? (Physical Interfaces)
Since the MAC is inside the CPU and the PHY is outside on the board, they need a way to communicate. They use specific hardware buses.

### The Data Bus (MII Family)
To send the actual internet traffic (the frames) back and forth, they use a high-speed data bus. There are several generations depending on the speed requirement:
- **MII (Media Independent Interface)**: The original standard for 10/100 Mbps. Uses many pins (around 16).
- **RMII (Reduced MII)**: Similar to MII but cuts the pin count in half by running the clock twice as fast. Very common in cheap IoT boards.
- **GMII (Gigabit MII)**: Used for 1000 Mbps (Gigabit). Uses a massive 24 pins.
- **RGMII (Reduced Gigabit MII)**: The modern standard for Gigabit. It halves the pin count of GMII by transferring data on both the rising and falling edges of the clock signal (Double Data Rate). Most modern embedded Linux boards use RGMII.
- **SGMII (Serial Gigabit MII)**: Uses high-speed differential pairs instead of parallel pins. Very fast, uses very few pins.

### The Control Bus (MDIO)
While the MII/RGMII bus carries the *data*, the CPU needs a way to configure the PHY chip (e.g., "reset yourself," "what speed did you negotiate?", "turn on your LED").
This is done over the **MDIO (Management Data Input/Output)** bus. 
- It consists of just two pins: **MDC** (Clock) and **MDIO** (Data).
- The MAC acts as the Master, and the PHY acts as the Slave.
- Through MDIO, the Linux kernel can read standard registers inside the PHY chip.

## The Hardware-Software Split
Here is the flow of an outgoing web request:
1. **Software (Linux Networking Stack)**: Your app sends a request. The Linux kernel turns it into a TCP/IP packet.
2. **Software (MAC Driver)**: The kernel gives the packet to the MAC driver. The driver puts the packet into RAM and tells the hardware MAC where to find it using DMA (Direct Memory Access).
3. **Hardware (MAC)**: The MAC pulls the packet from RAM, wraps it in an Ethernet Frame, and sends the bits over the **RGMII** bus.
4. **Hardware (PHY)**: The PHY receives the bits via RGMII, converts them into analog electrical pulses, and shoots them down the RJ45 cable.
