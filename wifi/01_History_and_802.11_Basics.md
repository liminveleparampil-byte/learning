# History and IEEE 802.11 Basics

Wi-Fi (Wireless Fidelity) is the trade name for wireless local area network (WLAN) technologies governed by the **IEEE 802.11** family of standards.

While Ethernet uses physical copper twisted pairs to transmit electrical signals, Wi-Fi transmits radio frequency (RF) electromagnetic waves through the air.

---

## 1. Evolution of Wi-Fi Standards

The Wi-Fi Alliance introduced consumer-friendly generation names (Wi-Fi 4, 5, 6, 7) to simplify IEEE standard names:

| Wi-Fi Generation | IEEE Standard | Year | Frequencies Used | Max Theoretical Speed | Key Features |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Legacy** | 802.11b / 802.11a / 802.11g | 1999–2003 | 2.4 GHz / 5 GHz | 11–54 Mbps | DSSS, OFDM introduction |
| **Wi-Fi 4** | **802.11n** | 2009 | 2.4 GHz, 5 GHz | 600 Mbps | **MIMO** (Multiple Antennas), 40MHz channels |
| **Wi-Fi 5** | **802.11ac** | 2013 | 5 GHz | 3.5 Gbps | **MU-MIMO**, 80/160MHz channels, 256-QAM |
| **Wi-Fi 6** | **802.11ax** | 2019 | 2.4 GHz, 5 GHz | 9.6 Gbps | **OFDMA** (sub-carriers for IoT), 1024-QAM |
| **Wi-Fi 6E** | **802.11ax (Extended)** | 2021 | **6 GHz Band** | 9.6 Gbps | Uncluttered 6 GHz spectrum, zero legacy interference |
| **Wi-Fi 7** | **802.11be** | 2024 | 2.4 GHz, 5 GHz, 6 GHz | 46 Gbps | **320MHz channels**, 4096-QAM, Multi-Link Operation (MLO) |

---

## 2. Frequency Bands: 2.4 GHz vs 5 GHz vs 6 GHz

| Band | Characteristics | Pros | Cons | Ideal For |
| :--- | :--- | :--- | :--- | :--- |
| **2.4 GHz** | Longer wavelength (~12.5 cm). Easily penetrates walls and solid objects. | Great range and wall penetration. | Extreme congestion (Bluetooth, microwaves, neighbors). Only 3 non-overlapping channels (1, 6, 11). | Low-bandwidth IoT devices, long range. |
| **5 GHz** | Shorter wavelength (~6 cm). Bounces off solid walls. | High speed, less congestion, many channels (up to 24 non-overlapping). | Poor wall penetration and shorter range. | Video streaming, gaming, high-speed data. |
---

### Concurrent Dual-Radio Hardware in Routers

Does a router transmit both frequencies simultaneously 24/7? **YES, absolutely!**

A Dual-Band Wi-Fi router physically contains **two completely separate radio chips and transceivers inside its hardware enclosure**:
- **Radio 1 (2.4 GHz Hardware Circuit)**: Continuously broadcasts Beacon frames on 2.4 GHz (e.g., Channel 6).
- **Radio 2 (5 GHz Hardware Circuit)**: Continuously broadcasts Beacon frames on 5 GHz (e.g., Channel 36).

Because 2.4 GHz and 5 GHz are on completely different frequency bands, both radio chips transmit through the air at the **exact same time** without interfering with each other—just like two different FM radio stations (e.g., 91.1 FM and 106.1 FM) broadcast simultaneously without colliding!

---

## 2.1 Intuitive Deep Dive: Frequency vs. Wavelength Demystified

If radio waves are invisible, how do we visualize **Frequency** and **Wavelength**?

### 1. What is Frequency ($f$)?
Think of frequency as **vibration speed** through the air per second ($1 \text{ Hz} = 1 \text{ vibration per second}$).
- **2.4 GHz**: Vibrates **2.4 Billion times per second**.
- **5 GHz**: Vibrates **5.0 Billion times per second** (more than 2x faster!).
- **6 GHz**: Vibrates **6.0 Billion times per second**.

> **Why Frequency = Data Speed**: Because a 5 GHz wave vibrates twice as fast per second as a 2.4 GHz wave, it can encode and carry **twice as many 1s and 0s per second**! Higher frequency = higher data speed.

---

### 2. What is Wavelength ($\lambda$)?
Wavelength is the **physical distance** (in centimeters) between two consecutive peaks of the radio wave.

Because all radio waves travel through air at the speed of light ($c = 3 \times 10^8 \text{ m/s}$), there is a strict physics law:
$$\text{Wavelength } (\lambda) = \frac{\text{Speed of Light } (c)}{\text{Frequency } (f)}$$

- **2.4 GHz Wave**: Physical length of one wave cycle = **~12.5 cm** (about the size of a CD/DVD).
- **5 GHz Wave**: Physical length of one wave cycle = **~6.0 cm** (about the size of a golf ball).
- **6 GHz Wave**: Physical length of one wave cycle = **~5.0 cm** (about the size of a coin).

---

### 3. The Sound Analogy: Bass vs. Treble (Why Wavelength Matters!)

Think of listening to music played in a room behind a closed wooden door:
- **Low Pitch / Deep Bass (Long Wavelength / Low Frequency)**: The deep bass booms right through walls and doors! You can hear it from anywhere in the house.
- **High Pitch / Whistle (Short Wavelength / High Frequency)**: The high pitch sound is completely stopped and blocked by closing the door.

**Wi-Fi works the exact same way:**
- **2.4 GHz (Long ~12.5 cm wave)**: Acts like deep bass. It easily bends around furniture and passes through drywall and concrete walls. **Result**: Great range & wall penetration, but lower data speed.
- **5 GHz & 6 GHz (Short ~5–6 cm wave)**: Acts like a high-pitched whistle. It gets absorbed or reflected by walls, water (human bodies), and furniture. **Result**: Extreme speed, but poor wall penetration.

---

### 4. Why Embedded Engineers Care About Wavelength

If you are an embedded engineer designing a board or choosing Wi-Fi modules, **wavelength dictates your PCB hardware design**:

1. **Antenna Size on PCB**:
   A radio antenna must be an exact fraction (usually $\frac{1}{4}$ or $\frac{1}{2}$) of the physical wavelength to resonate cleanly.
   - For **2.4 GHz** ($\lambda = 12.5\text{ cm}$), a $\frac{1}{4}$-wave trace antenna on a PCB is **~3.1 cm long**.
   - For **5 GHz** ($\lambda = 6.0\text{ cm}$), a $\frac{1}{4}$-wave trace antenna is **only ~1.5 cm long**!
   - This is why 5 GHz antennas on PCBs are less than half the physical size of 2.4 GHz antennas.

2. **Dual-Band Antennas**:
   Modern Wi-Fi chipsets (like Realtek `RTL8822DS` or TI `WL1837`) connect to dual-band PCB trace antennas designed with two resonant segments to handle both 3.1 cm and 1.5 cm wavelengths simultaneously.

---

### 5. The Golden Rule of Wireless Physics: The Fundamental Trade-off

$$\begin{aligned}
\text{High Frequency (5 / 6 GHz)} &\longrightarrow \text{Shorter Wavelength} \longrightarrow \mathbf{\text{Maximum Speed}} \text{ but } \mathbf{\text{Worse Wall Penetration}} \\
\text{Low Frequency (2.4 GHz)} &\longrightarrow \text{Longer Wavelength} \longrightarrow \mathbf{\text{Lower Speed}} \text{ but } \mathbf{\text{Better Wall Penetration}}
\end{aligned}$$

#### How Real-World Devices Handle This Trade-off:
- **Why Routers Show `Home_2.4G` vs `Home_5G`**: This is the exact reason home routers broadcast two separate Wi-Fi names!
  - **`MyHome_5G`**: Connect to this when you are in the same room as the router for ultra-fast 4K streaming and gaming.
  - **`MyHome_2.4G`**: Connect to this when you are upstairs, in the garage, or connecting smart home devices (smart bulbs, security cameras) far from the router.
- **Automatic Band Steering**: Modern routers combine both under one name (`MyHome`) and steer devices between bands.

#### Who Decides When to Switch: Your Device or The Router?
In IEEE 802.11 Wi-Fi, **the ultimate decision to switch bands is ALWAYS made by YOUR DEVICE (the client: phone, laptop, or embedded board)**.

Here is how both work together:
1. **Your Client Device (The Decider)**:
   - Your phone or board continuously monitors the signal strength (**RSSI** in dBm).
   - When 5 GHz signal drops below a threshold (e.g. `-75 dBm`), the device's Wi-Fi driver (`wpa_supplicant` in Linux / iOS / Android) scans for a better signal and decides to switch to 2.4 GHz.
2. **The Wi-Fi Router (The Helper)**:
   - Modern routers use IEEE standards **802.11k** (Neighbor Report) and **802.11v** (BSS Transition Management).
   - If the router detects your device's 5 GHz signal fading, it sends an 802.11v message suggesting: *"Hey device, 5 GHz is weak, I recommend switching to 2.4 GHz!"*
   - The router *suggests*, but your device makes the final choice to switch.

## 3. Channels and Bandwidth

A Wi-Fi frequency band is divided into **Channels** (like radio stations):
- **2.4 GHz Band**: 20 MHz wide channels. Only **Channels 1, 6, and 11** do not overlap each other!
- **Channel Bonding**: Wi-Fi combines adjacent 20 MHz channels into wider channels (**40 MHz**, **80 MHz**, **160 MHz**, **320 MHz**) to increase speed, but wider channels are more prone to interference.

---

## 4. CSMA/CA (Carrier Sense Multiple Access with Collision Avoidance)

In Ethernet, devices use **CSMA/CD (Collision Detection)**: they send data and listen for a collision (voltage spike). If a collision happens, they stop and retry.

In Wi-Fi, radio transceivers **cannot transmit and listen at the exact same time** on the same frequency (half-duplex). Therefore, Wi-Fi cannot detect collisions while transmitting!

Instead, Wi-Fi uses **CSMA/CA (Collision Avoidance)**:
1. **Listen (Carrier Sense)**: Before transmitting, the Wi-Fi chip listens to the air to see if the frequency is clear.
2. **Random Backoff**: If the air is busy, the device picks a random timer and waits.
3. **RTS/CTS (Optional)**: A device sends a tiny "Request to Send" frame to the Access Point. The AP replies with a "Clear to Send" frame, telling all other devices to pause transmitting for a few milliseconds.
4. **ACK (Acknowledgment)**: Because the sender cannot detect collisions, every unicast data frame **must be explicitly acknowledged** by the receiver with an ACK frame. If no ACK is received, the frame is retransmitted.
