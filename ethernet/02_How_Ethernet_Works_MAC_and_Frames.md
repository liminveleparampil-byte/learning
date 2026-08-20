# How Ethernet Actually Works: MAC Addresses and Frames

Before we can talk about IP addresses and the global Internet, we need to understand how Ethernet works on a *local* level. If you plug two computers together with a cable, how do they talk?

## 1. The MAC Address (The Hardware Identity)
Every Ethernet device (your laptop, your phone, a smart TV) has a **MAC Address** (Media Access Control address).
- It is a 48-bit number, usually written like this: `00:1A:2B:3C:4D:5E`.
- It is permanently burned into the hardware chip at the factory.
- **It is completely unique.** No two Ethernet devices in the entire world have the same MAC address.

### How do manufacturers avoid using the same MAC address?
If every network card needs a globally unique MAC address, how do companies like Apple, Intel, and Realtek guarantee they don't accidentally print the same MAC address on two different chips? This is managed by the **IEEE** (Institute of Electrical and Electronics Engineers). 

The IEEE splits the 48-bit MAC address perfectly in half:
- **The First Half (The OUI)**: The first 24 bits (`00:1A:2B`) are the Organizationally Unique Identifier. A manufacturer pays the IEEE to "buy" an OUI. Once Apple buys `00:1A:2B`, the IEEE publicly registers it, and no other company can use it.
- **The Second Half (The Device ID)**: The remaining 24 bits (`3C:4D:5E`) are controlled entirely by the manufacturer. Since the manufacturer knows they are the *only* ones allowed to use their OUI, all they have to do is make sure their own assembly line counts up sequentially. Because the first half is globally unique, and the second half is locally unique to the factory, the final 48-bit MAC address is guaranteed to be globally unique!

If Computer A wants to talk to Computer B on the same physical cable, it just shouts: *"Hey! I am 00:1A... and I have a message for 3C:4D..."*

## 2. The Ethernet Frame (The Envelope)
When you send a letter in the mail, you don't just hand the postman a raw sheet of paper. You put it in an envelope, write the destination address, and put your return address on the corner.

Ethernet does the exact same thing using a **Frame**.
Before the hardware sends any data (like a webpage or an email) down the copper wire, it wraps it in an Ethernet Frame. A basic frame looks like this:

| Preamble | Destination MAC | Source MAC | Payload (Data) | FCS (Checksum) |
| :--- | :--- | :--- | :--- | :--- |
| "Wake up! Data is coming!" | Where is this going? | Who sent this? | The actual file/webpage | "Did this get corrupted?" |

1. **Preamble**: A specific pattern of 1s and 0s that wakes up the receiving hardware.
2. **Destination MAC**: The 48-bit address of the receiver.
3. **Source MAC**: Your 48-bit address.
4. **Payload**: The actual data you are trying to send (max 1500 bytes, known as the MTU).
5. **FCS (Frame Check Sequence)**: A mathematical calculation of the data. The receiver does the same math. If the answers don't match, the receiver knows the cable corrupted the data, and it throws the frame in the trash.

## 3. The Switch (The Traffic Cop)
If you have 10 computers in a room, you don't wire them all directly to each other. You plug them all into a central box called an **Ethernet Switch**.

When you send an Ethernet Frame into a switch, the switch looks at the **Destination MAC Address**. 
The switch keeps a memory table (called an ARP table / MAC address table) of which MAC address is plugged into which physical port.
- It sees the frame is destined for `3C:4D...`.
- It looks at its table: *"Ah, 3C:4D... is plugged into Port 4."*
- It forwards the electrical signal **only** out of Port 4.

## 4. Security: Ethernet vs. Wi-Fi (Can a Hacker Intercept Wired Cameras?)

What if the 10–20 security cameras use **Ethernet cables** plugged into a switch instead of Wi-Fi?

### Why Ethernet is MUCH More Secure Than Wi-Fi
- **No Over-The-Air Sniffing**: Wi-Fi radio waves fly through the air for anyone's antenna to capture in Monitor Mode. Ethernet confines electrical signals inside copper cables inside the building. An attacker sitting outside in a car **cannot** sniff wired Ethernet traffic.
- **Switches Isolate Traffic**: An Ethernet switch looks at the Destination MAC address and forwards camera traffic **only to the Monitor Room's physical port**. Other ports on the switch do not receive that traffic.

### How an Attacker CAN Still Intercept Wired Ethernet Camera Feeds

If an attacker gets physical access inside the building or plugs a laptop into a wall jack:

1. **Physical Cable Tapping / Exposed Jacks**:
   If an outdoor camera has an exposed Ethernet cable, an attacker can unplug it, plug in a cheap hardware tap or laptop, and capture unencrypted RTSP video streams.

2. **ARP Spoofing / ARP Poisoning (Man-in-the-Middle Attack)**:
   If an attacker plugs into *any* Ethernet jack on the same local network, they can send fake ARP replies claiming: *"I am the Monitor Room's MAC address!"*
   - The switch gets tricked and routes the unencrypted video stream directly to the attacker's laptop.
   - The attacker views the live video and passes it along to the monitor room (Man-in-the-Middle).

### How Security Engineers Protect Wired Ethernet
- **802.1X Port Security**: Automatically disables switch ports if an unauthorized device is plugged in.
- **Dynamic ARP Inspection (DAI)**: Managed switches detect and block fake ARP spoofing attacks.
- **VLAN Isolation**: Cameras are placed on an isolated Virtual LAN (VLAN) separate from normal office jacks.
- **RTSPS (`rtsps://`) / TLS**: Using encrypted video protocols ensures camera streams stay unreadable even if someone taps the physical copper wire!
