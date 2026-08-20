# History and IEEE 802.11 Basics

Wi-Fi is the trade name for wireless local area network (WLAN) technologies governed by the **IEEE 802.11** standard family.

While Ethernet sends electrical signals through copper cables, Wi-Fi transmits radio waves through the air.

---

## 1. Evolution of Wi-Fi Standards

| Generation | Standard | Year | Frequency | Max Speed | Key Feature |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Legacy** | 802.11a/b/g | 1999–2003 | 2.4 GHz / 5 GHz | 11–54 Mbps | Original Wi-Fi standards |
| **Wi-Fi 4** | 802.11n | 2009 | 2.4 GHz, 5 GHz | 600 Mbps | Multiple Antennas (MIMO) |
| **Wi-Fi 5** | 802.11ac | 2013 | 5 GHz | 3.5 Gbps | High-speed 5GHz optimization |
| **Wi-Fi 6 / 6E** | 802.11ax | 2019–2021 | 2.4 GHz, 5 GHz, 6 GHz | 9.6 Gbps | 6GHz band, IoT optimization |
| **Wi-Fi 7** | 802.11be | 2024 | 2.4 GHz, 5 GHz, 6 GHz | 46 Gbps | Multi-Link Operation (MLO) |

---

## 2. Frequency Bands Demystified (2.4 GHz vs 5 GHz vs 6 GHz)

| Frequency Band | Range & Wall Penetration | Data Speed | Ideal For |
| :--- | :--- | :--- | :--- |
| **2.4 GHz** | **Long Range & High Wall Penetration** | Lower (~150 Mbps) | Smart home IoT, long-distance devices |
| **5 GHz** | **Medium Range (Blocked by thick walls)** | High (~1.3+ Gbps) | 4K Streaming, gaming, laptops |
| **6 GHz** | **Short Range (Line-of-Sight)** | Extreme (~4+ Gbps) | High-density corporate, ultra-fast transfers |

---

## 3. The Core Wireless Rule: Speed vs. Wall Penetration

- **Higher Frequency (5 GHz / 6 GHz)**: Vibrates faster $\rightarrow$ **Higher Speed**, but **poorer wall penetration**.
- **Lower Frequency (2.4 GHz)**: Vibrates slower $\rightarrow$ **Lower Speed**, but **easily passes through walls**.

### Why Routers Show `Home_2.4G` and `Home_5G`
- **`Home_5G`**: Use this when you are in the same room as the router for maximum speed.
- **`Home_2.4G`**: Use this when you are far away, upstairs, or connecting outdoor devices.

### Concurrent Dual-Radio Routers
Dual-Band routers contain **two separate radio chips inside**:
- Radio #1 broadcasts 2.4 GHz continuously 24/7.
- Radio #2 broadcasts 5 GHz continuously 24/7.
Both transmit simultaneously without interfering with each other (like two FM radio stations).

### Who Decides When to Switch Bands?
- **Your Client Device (Phone / Laptop / Embedded Board)** makes the final choice to switch based on signal strength (RSSI).
- **The Router** can send suggestions (802.11v/k), but your device always makes the final call.

---

## 4. Channels and Bandwidth

Frequency bands are split into **Channels** (like radio stations):
- **2.4 GHz Band**: Only **Channels 1, 6, and 11** do not overlap each other.
- **Channel Bonding**: Combining smaller 20 MHz channels into 40, 80, or 160 MHz channels for higher speed.

---

## 5. CSMA/CA (Collision Avoidance vs. Ethernet Collision Detection)

- **Ethernet (CSMA/CD)**: Wired devices listen for collisions while transmitting.
- **Wi-Fi (CSMA/CA)**: Wi-Fi radios cannot transmit and listen at the exact same time. Instead of detecting collisions, Wi-Fi **avoids collisions**:
  1. **Carrier Sense**: Listen to the air first.
  2. **Random Backoff**: Wait a random timer if the air is busy.
  3. **ACK Frame**: The receiver sends an explicit ACK frame to confirm data was received cleanly.
