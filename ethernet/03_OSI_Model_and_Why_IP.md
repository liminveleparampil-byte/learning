# Beyond Ethernet: Why We Need IP Addresses

If every Ethernet device has a unique, permanent MAC address burned into its hardware, you might wonder: **Why do we even need IP addresses? Why can't computers just talk to each other using MAC addresses?**

## 1. The Limitation of MAC Addresses
Imagine MAC addresses are like **Social Security Numbers (SSNs)**. Every person has a unique SSN, but your SSN doesn't tell the post office *where you live*. If you want to send a letter to someone using only their SSN, the postman would have to knock on every door in the world asking, "Is your SSN 123-45-678?"

Ethernet networks work exactly like this. To find a MAC address, an Ethernet switch essentially has to broadcast messages to everyone on the local network. 
- This works fine for a single building (a Local Area Network, or LAN).
- This **fails completely** for the global Internet. If billions of computers broadcasted messages to find MAC addresses, the internet would instantly crash from the sheer volume of "noise."

## 2. Why IP (Internet Protocol) Came into View
To solve this, we needed a logical address system, similar to a **Mailing Address** (Country > State > City > Street > House Number). 

This is where the **Internet Protocol (IP)** comes in. It operates at "Layer 3" (the Network Layer), sitting right on top of Ethernet (Layer 2).

- **Routing**: IP addresses are hierarchical. A router can look at an IP address like `104.244.42.1` and immediately know, "Ah, this belongs to a network in California." It routes the traffic in that general direction without needing to know exactly who the final computer is.
- **Network Independence**: Ethernet is just one physical medium. Your phone uses Wi-Fi. Your TV might use Fiber Optics. A server might use Ethernet. The **IP** system is universal. It takes an IP packet and can wrap it in an Ethernet frame, then strip it and wrap it in a Wi-Fi frame, allowing completely different technologies to talk to each other.

### The Flow of Data
1. You want to reach `Google.com` (IP Address).
2. Your computer wraps your request in an **IP Packet** addressed to Google's IP.
3. Your computer then wraps that IP packet inside an **Ethernet Frame** addressed to your home Router's MAC address.
4. Your router receives the Ethernet frame, strips it away, looks at the IP packet, and forwards it to the next router using a new hardware frame.

## 3. IPv4 vs. IPv6
When IP was first designed in the 1980s, the creators used a 32-bit numbering system.

### IPv4 (Internet Protocol version 4)
- **Format**: Four numbers separated by dots (e.g., `192.168.1.1`).
- **The 32-bit Math**: Computers only see binary. An IPv4 address is exactly **32 bits** long. To make it readable, we split those 32 bits into four 8-bit chunks. `192` in binary is `11000000`, `168` is `10101000`, and so on. So `192.168.1.1` is actually `11000000101010000000000100000001`!
- **Who hands out IP Addresses?**: The global IP space is managed by **IANA** (Internet Assigned Numbers Authority). They give massive blocks to 5 Regional Internet Registries (RIRs like ARIN for North America, RIPE for Europe). The RIRs sell them to your local ISPs. Because of this top-down geographic distribution, databases can map an IP address to a specific country or city! *(Note: `192.168.x.x` is an exception. It is a "Private" block that IANA reserved so anyone can use it inside their home without asking for permission).*
- **The Shortage**: 32 bits means there are only about **4.3 billion** unique addresses possible. With smartphones and smart TVs, we completely ran out of IPv4 addresses around 2011.

### IPv6 (Internet Protocol version 6)
To fix the shortage, engineers created IPv6, which uses a massive 128-bit numbering system.
- **Format**: Eight groups of hexadecimal numbers separated by colons (e.g., `2001:0db8:85a3:0000:0000:8a2e:0370:7334`).
- **The Solution**: IPv6 provides approximately 340 undecillion addresses (340 followed by 36 zeros). That is enough addresses to assign an IP to every single atom on the surface of the Earth. With IPv6, every device can have a permanent, globally unique address again without complex workarounds.
