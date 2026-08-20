# Wi-Fi in Embedded Linux

This folder contains notes, resources, and technical guides about Wi-Fi technology, ranging from high-level IEEE 802.11 wireless networking fundamentals to low-level Embedded Linux hardware bring-up, Device Tree configurations, and driver stacks.

## Study Curriculum Flow

Recommended reading order to build your understanding step by step:

### Part 1: Wireless Networking Theory & Standards
1. **[01_History_and_802.11_Basics.md](./01_History_and_802.11_Basics.md)**: Evolution of Wi-Fi (Wi-Fi 4/5/6/6E/7), frequencies (2.4GHz, 5GHz, 6GHz), channels, and CSMA/CA (Collision Avoidance).
2. **[02_Wi-Fi_Architecture_and_Frames.md](./02_Wi-Fi_Architecture_and_Frames.md)**: Operating modes (STA, AP, P2P), 802.11 frame types (Management, Control, Data), Beacon frames, and the Association flow.
3. **[03_Security_and_Authentication.md](./03_Security_and_Authentication.md)**: WEP, WPA, WPA2 (PSK & Enterprise 802.1X), WPA3 (SAE), the 4-Way Handshake, and key exchange.

### Part 2: Embedded Hardware & Linux Kernel Stack
4. **[04_Embedded_Hardware_SDIO_PCIe_USB.md](./04_Embedded_Hardware_SDIO_PCIe_USB.md)**: Wi-Fi chipset hardware architecture (MAC, Baseband, RF FEM), host interface buses (SDIO, PCIe, USB), firmware loading (`/lib/firmware/`), and MIMO.
5. **[05_Device_Tree_and_Drivers.md](./05_Device_Tree_and_Drivers.md)**: Describing Wi-Fi chips in Device Tree (`.dts`), SDIO bus nodes, `wlan_en` power regulators, GPIO interrupts, and reset pins.
6. **[06_Linux_Wireless_Stack_cfg80211_mac80211.md](./06_Linux_Wireless_Stack_cfg80211_mac80211.md)**: The Linux kernel wireless architecture: FullMAC vs. SoftMAC, `cfg80211`, `mac80211`, `nl80211` netlink API, and `rfkill`.

### Part 3: Bring-Up, Configuration & Reference
7. **[07_Wi-Fi_Bringup_and_Tools.md](./07_Wi-Fi_Bringup_and_Tools.md)**: Practical bring-up commands (`iw`, `wpa_supplicant`, `hostapd`), scanning, connecting to AP, AP hotspot creation, and `dmesg` debugging.
8. **[08_Technical_Glossary.md](./08_Technical_Glossary.md)**: A comprehensive reference guide for Wi-Fi acronyms and concepts (SSID, BSSID, RSSI, SNR, SDIO, SAE, etc.).
