# How Addresses are Managed (IP and MAC)

You might wonder how a global network stays organized without everyone accidentally using the exact same addresses. Here is how the math and the management work behind the scenes.

## 1. How is `192.168.1.1` a 32-bit number?

Computers only understand 1s and 0s (binary). Humans are terrible at reading binary.
An IPv4 address is exactly **32 bits** long. To make it readable for humans, we split those 32 bits into four chunks of 8 bits (called "octets"). 

An 8-bit number can range from `0` to `255`. 

Let's look at `192.168.1.1` in binary:
- **`192`** in binary is `11000000` (8 bits)
- **`168`** in binary is `10101000` (8 bits)
- **`1`** in binary is `00000001` (8 bits)
- **`1`** in binary is `00000001` (8 bits)

If a computer looks at `192.168.1.1`, it actually just sees this continuous 32-bit string:
`11000000101010000000000100000001`

*(8 + 8 + 8 + 8 = 32 bits!)*

## 2. Who gives out IP Addresses? (And do they map to countries?)

You asked if the first number (like `192`) means a specific country. The answer is **no, but kind of.** It's not a hardcoded country code like a telephone number (`+1` for US, `+91` for India), but they are geographically distributed.

The global IP address space is managed by **IANA** (Internet Assigned Numbers Authority). 
IANA doesn't hand out IPs to individuals. Instead, they chop the internet into massive blocks and give them to 5 **Regional Internet Registries (RIRs)**:
- **ARIN**: North America
- **RIPE NCC**: Europe, Middle East, Central Asia
- **APNIC**: Asia Pacific
- **LACNIC**: Latin America
- **AFRINIC**: Africa

These RIRs then chop their blocks up and sell them to your local ISPs (like Comcast, Jio, Vodafone). 
Because of this top-down distribution, companies can build **GeoIP Databases**. If you see an IP address starting with `114.x.x.x`, a GeoIP database can check who bought that block and tell you it belongs to China Telecom.

*(Note: `192.168.x.x` is a special exception. It is a "Private" IP block. IANA reserved it so that ANYONE in the world can use it inside their own house or office without asking for permission. That is why almost every home router in the world defaults to `192.168.1.1`!)*

## 3. How do manufacturers avoid using the same MAC address?

If every network card needs a globally unique MAC address, how do companies like Apple, Intel, and Realtek guarantee they don't accidentally print the same MAC address on two different chips? 

This is managed by the **IEEE** (Institute of Electrical and Electronics Engineers). 

A MAC address is 48 bits long (usually written as 6 pairs of characters, like `00:1A:2B:3C:4D:5E`).
The IEEE splits the MAC address perfectly in half:

### The First Half: The OUI (Organizationally Unique Identifier)
The first 24 bits (`00:1A:2B`) are the manufacturer's ID. 
If a company wants to build network chips, they must pay the IEEE a fee to "buy" an OUI. 
Once Apple buys `00:1A:2B`, the IEEE publicly registers it. No other company in the world is allowed to manufacture a chip starting with those numbers. 

### The Second Half: The Device ID
The remaining 24 bits (`3C:4D:5E`) are controlled entirely by the manufacturer. 
Since the manufacturer knows they are the *only* ones allowed to use their OUI, all they have to do is make sure their own assembly line counts up sequentially (1, 2, 3...) for the second half. 

Because the first half is globally unique, and the manufacturer guarantees the second half is unique inside their own factory, the final 48-bit MAC address is guaranteed to be unique across the entire planet!
