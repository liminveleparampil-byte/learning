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
| **6 GHz** | Ultra-short wavelength (~5 cm). Clean spectrum. | Massive bandwidth (320MHz channels), zero legacy device congestion. | Requires direct line-of-sight or thin walls. | Wi-Fi 6E/7 high-density corporate environments. |

---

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
