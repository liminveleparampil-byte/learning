# Wi-Fi Security, Authentication, and Embedded Architecture

Wireless security operates at multiple layers to protect data from over-the-air eavesdropping, unauthorized device connection, and spoofing.

---

## 1. Evolution of Wi-Fi Security Protocols

| Security Standard | Encryption Cipher | Authentication Method | Security Level | Key Vulnerability |
| :--- | :--- | :--- | :--- | :--- |
| **WEP** (Legacy) | RC4 | Static Key | ❌ **Broken** | Easily cracked in <60 seconds. |
| **WPA** | TKIP | PSK (Pre-Shared Key) | ❌ **Deprecated** | Flawed TKIP MIC algorithm. |
| **WPA2-Personal** | AES-CCMP | PSK (Pre-Shared Key) | ⚠️ **Good** | Vulnerable to offline dictionary attacks if 4-Way Handshake is captured. |
| **WPA2-Enterprise** | AES-CCMP | 802.1X / RADIUS (EAP-TLS) | ✅ **High** | Requires a central RADIUS authentication server. |
| **WPA3-Personal** | AES-GCMP-256 | SAE (Simultaneous Authentication of Equals) | 🔒 **Maximum** | Immune to offline dictionary attacks; mandates PMF (Protected Management Frames). |

---

## 2. The 4-Way Handshake (How WPA2 Secures Your Connection)

When your embedded board connects to a WPA2 Access Point, it negotiates secret encryption keys without ever sending the actual password over the air:

1. **Pairwise Master Key (PMK)**: Derived locally from `Wi-Fi Password + SSID Name`.
2. **Message 1 (AP $\rightarrow$ Board)**: AP sends a random number (`ANonce`).
3. **Message 2 (Board $\rightarrow$ AP)**: Board generates its own random number (`SNonce`), calculates the **Pairwise Transient Key (PTK)** locally, and sends `SNonce` + MIC hash to AP.
4. **Message 3 (AP $\rightarrow$ Board)**: AP calculates PTK locally, verifies MIC, and sends GTK (Group Transient Key for broadcast traffic).
5. **Message 4 (Board $\rightarrow$ AP)**: Board confirms keys are active. All subsequent 802.11 frames are encrypted using PTK.

---

## 3. Case Study: Secure Production Embedded Camera Architecture

### System Design Overview
An industrial embedded Linux camera device boots up with the following architecture:
- **Services Started on Boot**: AI Inference Pipeline, ISP Camera Driver, Video Streaming Engine, ONVIF Server, and Local Storage Recorder.
- **Stand-alone Fallback Mode**: If no server is connected, the device records video locally to onboard storage (e.g. eMMC / SD / NVMe).
- **Secure Server Connection**: A central App connects using **HTTPS + Secret Key / Certificates (mTLS)** to manage all camera functions (live streaming, AI metadata, controls).

---

### Security Evaluation of This Architecture

$$\begin{aligned}
\mathbf{\text{Overall Security Level:}} &\quad \mathbf{\text{EXCELLENT (Enterprise-Grade Security)}} \\
\text{Air Eavesdropping (Monitor Mode):} &\quad \mathbf{\text{IMPOSSIBLE (Encrypted by TLS + WPA2/3)}} \\
\text{Wired Tapping / ARP Spoofing:} &\quad \mathbf{\text{IMPOSSIBLE (Encrypted by TLS)}} \\
\text{Unauthorized Device Control:} &\quad \mathbf{\text{BLOCKED (Requires Client Certificate)}}
\end{aligned}$$

#### Why This Design Is Extremely Secure:
1. **mTLS (Mutual TLS / Client Certificates)**:
   - Standard TLS only authenticates the camera (Server). **mTLS** requires BOTH the camera AND the connecting App to present valid cryptographic X.509 certificates.
   - An attacker on the same local network cannot even establish a TCP/TLS connection to control the camera because they lack the valid client certificate key pair!
2. **End-to-End Encryption (HTTPS)**:
   - Video streaming payloads, AI metadata, and control commands are wrapped inside TLS.
   - Anyone sniffing Wi-Fi (Monitor Mode) or Ethernet (ARP Spoofing) only sees unreadable encrypted binary noise.
3. **Local Storage Fallback Protection**:
   - If an attacker attempts a Denial-of-Service (DoS) or network jamming attack, the camera gracefully falls back to local recording—preventing any video loss.

---

### Advanced Hardening Recommendations for Production

| Threat Vector | Mitigation Strategy |
| :--- | :--- |
| **Physical SD Card Theft** | Encrypt onboard storage using Linux **LUKS / dm-crypt** tied to a hardware Secure Element / TPM / NXP CAAM crypto engine. |
| **ONVIF Protocol Leak** | Ensure the ONVIF service binds **exclusively to HTTPS/TLS** (block unencrypted HTTP port 80 ONVIF endpoints). |
| **Wi-Fi Deauth Jamming** | Enforce **WPA3-Personal or WPA2-PMF (Protected Management Frames)** so attackers cannot send fake Deauthentication frames to disconnect the camera from Wi-Fi. |

---

### 4. Vulnerability Breakdown: Plain RTSP (`rtsp://`) over Ethernet — The Remaining Weak Link

Great job implementing **HTTPS ONVIF** and **Encrypted Storage (LUKS)**! However, if the camera **still runs a plain `rtsp://` video streaming server over Ethernet**:

- **The Vulnerability**: 
  - Control APIs, AI metadata, and ONVIF are 100% secure behind HTTPS + mTLS.
  - **HOWEVER**, if the live video feed itself is served over unencrypted `rtsp://`, the RTP video payload packets traveling over the Ethernet wire are **unencrypted**.
- **How an Attacker Can Exploit It**:
  - An attacker plugs a laptop into an open Ethernet wall jack in the building (or taps an outdoor camera's cable) and runs an **ARP Spoofing / Poisoning attack**.
  - The Ethernet switch gets tricked into sending the camera's plain `rtsp://` video packets through the attacker's laptop.
  - Even though the attacker **cannot control the camera or break HTTPS**, they **CAN watch the live video stream** in VLC/Wireshark because the video bytes flowing over the copper wire are unencrypted!

#### 3 Engineering Solutions to Seal This Final Weak Link:

1. **Upgrade Plain `rtsp://` to `rtsps://` (RTSP over TLS)**: 
   Wrap the RTSP stream in TLS encryption (supported by GStreamer, FFmpeg, and Live555).
2. **Tunnel Video Inside Your Existing mTLS HTTPS Connection (WebRTC / WebSockets)**: 
   Stream live video inside `wss://` (WebSockets over TLS) or **WebRTC (DTLS-SRTP)** directly inside your secure App connection.
3. **Switch-Level Lockdown (If Plain RTSP is Required for Legacy NVRs)**:
   - Enable **Dynamic ARP Inspection (DAI)** on managed Ethernet switches to block ARP spoofing.
   - Enforce **802.1X Port Security** so plugging an unauthorized laptop into a wall jack immediately shuts down the port.

---

### 5. Advanced Architecture Pattern: On-Demand Ephemeral RTSP Pipelines

Your architecture feature—where the RTSP video streaming pipeline **does NOT run 24/7**, but is **dynamically instantiated on-demand** only when an authenticated user connects, and **immediately destroyed on disconnect**:

#### Major Security & Engineering Benefits:
1. **Zero Port Attack Surface When Idle**: When nobody is actively watching the camera live, the RTSP port is completely closed/disabled. Network port scanners see zero open video ports.
2. **Zero Passive Data Leakage**: An attacker tapping the network wire when no user is watching captures **zero video packets** because the streaming engine isn't running!
3. **CPU & Thermal Efficiency**: Saves significant CPU/NPU video encoding cycles and reduces thermal heat on your embedded SoC.

#### The Only Remaining Security Window:
- **Active Session Window**: *While* an authorized user IS actively watching the live stream via plain `rtsp://`, unencrypted RTP video packets flow across the wire.
- **Conclusion**: If the server stream uses **WebRTC**, that remaining window is **completely closed**!

---

### 6. WebRTC Server Streaming: Built-in Mandatory Encryption (DTLS-SRTP)

Since your primary server stream uses **WebRTC**:

$$\mathbf{\text{Final Architecture Rating: 100\% AIRTIGHT \& BULLETPROOF!}} \quad \text{🏆}$$

#### Why WebRTC Makes Eavesdropping Completely Impossible:
Unlike RTSP (where encryption is optional), the **WebRTC Standard MANDATES Encryption** by default:
1. **Signaling Security**: Stream setup and SDP exchange travel inside **HTTPS / WSS (`wss://`)**.
2. **Media Payload Encryption (DTLS-SRTP)**: WebRTC encrypts all audio and video frames using **DTLS** (Datagram Transport Layer Security) and **SRTP** (Secure Real-time Transport Protocol) with **AES-128 or AES-256**.
3. **Over-The-Wire Verdict**: Even if an attacker taps the physical Ethernet cable or executes ARP spoofing while the WebRTC stream is active, **100% of the video bytes are AES encrypted**. The attacker sees nothing but unreadable binary noise!

---

### 7. Dual-Path Streaming Architecture Analysis (Server WebRTC vs. Direct VLC RTSP)

In your camera system, there are two distinct streaming paths:

```
                  +---> Path A: WebRTC (DTLS-SRTP) ---> Server App [100% AES Encrypted]
                  |
[ Embedded Cam ] -+
                  |
                  +---> Path B: Ephemeral Plain RTSP -> VLC Player [Password Auth, Unencrypted Video]
```

#### Detailed Security Assessment of Both Paths:

- **Path A (Server App via WebRTC)**:
  - **100% Encrypted & Bulletproof**. Even if an attacker taps the Ethernet cable or runs ARP spoofing, all WebRTC video bytes are AES encrypted.

- **Path B (Direct VLC via Plain RTSP)**:
  - **Password Protected**: Prevents unauthorized clients from starting an RTSP session.
  - **On-Demand Ephemeral**: RTSP server only runs while VLC is actively connected. When VLC stops, port 554 closes.
  - **Active Session Exposure**: *While* an operator is actively watching the stream in VLC, the video bytes (RTP over UDP/TCP) travel unencrypted over the Ethernet cable. An attacker executing an ARP spoofing attack *during that active VLC session* could capture the live feed.

#### How to Harden Path B (Direct Player Access):
1. **Use HLS over HTTPS (`https://camera_ip/stream.m3u8`)**: VLC Media Player natively plays HLS streams over HTTPS out of the box! This allows direct VLC playback while keeping 100% TLS encryption.
2. **Use RTSPS (`rtsps://camera_ip:322/live`)**: Wrap the RTSP stream in TLS, which VLC also supports natively via its TLS module.
