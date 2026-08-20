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

---

## 6. Demystifying RF Hardware: Generation, Modulation & Channels

### 1. How is a Frequency Created and Controlled in Hardware?
- Inside every Wi-Fi chip, there is a tiny **Quartz Crystal Oscillator** (a tiny piece of quartz crystal that vibrates at a precise frequency when electricity is applied).
- An **RF Synthesizer (Phase-Locked Loop / PLL)** inside the chip multiplies that crystal vibration up to the exact target frequency (e.g. 2,412,000,000 vibrations per second for 2.4 GHz Channel 1).

### 2. How Do We Transfer Data Through a Radio Wave? (Modulation)
Imagine holding a flashlight in the dark:
- If you leave the light ON constantly, you aren't sending any message.
- But if you flash the light **ON and OFF (Morse Code)**, or change its **brightness (dim vs. bright)**, you can transmit secret messages!

In Wi-Fi, turning 1s and 0s into wave variations is called **Modulation**:
- **Amplitude Modulation (AM)**: Louder wave peak = `1`, Quieter wave peak = `0`.
- **Phase Shift Modulation (PSK)**: Flipping the direction of the wave cycle = changing from `1` to `0`.
- **QAM (Quadrature Amplitude Modulation)**: Combining amplitude and phase shifts to pack up to 10 or 12 bits of data into a single wave pulse!

### 3. How Does Radio Communication Work (Tx $\rightarrow$ Rx)?
1. **Transmitter (Tx)**: The Wi-Fi chip takes 1s and 0s from Linux, modulates them into an RF signal, amplifies it, and sends it to the **Antenna**.
2. **The Air**: The antenna vibrates electrons, shooting an invisible electromagnetic radio wave into the air.
3. **Receiver (Rx)**: The radio wave hits the remote antenna, wiggling electrons in the metal to create a tiny AC micro-voltage. The receiver chip amplifies that micro-voltage, demodulates the wave back into 1s and 0s, and hands them to the operating system!

### 4. What Are Channels?
A frequency band (like 2.4 GHz) is not a single point—it is a wide range of spectrum (from 2.400 GHz to 2.483 GHz).

Think of a **Highway with 11 Lanes** or **FM Radio Stations**:
- If all Wi-Fi routers drove in the exact same lane, they would constantly crash into each other.
- So, the 2.4 GHz spectrum is sliced into **11 Channels (Lanes)**:
  - **Channel 1** = 2.412 GHz
  - **Channel 6** = 2.437 GHz
  - **Channel 11** = 2.462 GHz
- By putting your router on Channel 6 and your neighbor's router on Channel 1, both routers transmit simultaneously on separate lanes without colliding!

### 5. Do Air Particles or Wind Disturb Wi-Fi?
**No!** Air particles, wind, or sound waves do **NOT** disturb Wi-Fi radio waves.

- **Sound Waves (Mechanical)**: Sound requires physical air molecules to bump into each other. If you suck all the air out of a room, sound stops working.
- **Wi-Fi (Electromagnetic Waves)**: Wi-Fi is an **Electromagnetic Wave** (just like light or X-rays). It does **not** rely on air particles at all—in fact, Wi-Fi radio waves travel perfectly through the empty vacuum of outer space! Moving air, wind, or dust particles have zero effect on Wi-Fi.

### What ACTUALLY Causes Wi-Fi Disturbance & Interference?
1. **Water Molecules ($H_2O$)**: Water absorbs 2.4 GHz radio waves (this is literally how microwave ovens cook food—2.45 GHz excites water molecules!). High humidity, rain, or **human bodies** (which are 60%+ water) absorb and weaken Wi-Fi signals.
2. **Metal & Dense Obstacles**: Metal sheets, mirrors, and reinforced concrete reflect or block radio waves.
3. **RF Noise (Electromagnetic Interference)**:
   - Microwave ovens (leak 2.4 GHz RF noise).
   - Bluetooth devices (share the 2.4 GHz spectrum).
   - Other nearby Wi-Fi routers operating on the exact same channel.
