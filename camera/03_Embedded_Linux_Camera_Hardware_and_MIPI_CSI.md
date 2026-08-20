# Embedded Camera Modules: Hardware Architecture & MIPI-CSI Connections

When an embedded camera module (like a Sony IMX or OmniVision sensor) is plugged into an Embedded Linux board (such as an NXP, Raspberry Pi, Jetson, or custom SoC board), what components are physically on the camera module PCB, and how does it talk to the main processor?

---

## 1. What Hardware Is on an Embedded Camera Module?

An embedded camera module PCB contains **4 main hardware components**:

```
 [ Lens Assembly (M12 Lens + VCM Auto-Focus) ]
                       |
                       v
 [ CMOS Image Sensor Chip (Sony IMX / OmniVision) ] <--- Power LDOs (1.2V / 1.8V / 2.8V)
                       |
                       +---> [ I2C EEPROM (Calibration Data) ]
                       |
                       v
 [ MIPI-CSI Ribbon Cable / Connector ] === (To Main Linux Board) ===>
```

### 1. Lens Assembly & Auto-Focus Motor
- **Glass/Plastic Lens**: Focuses light rays onto the CMOS sensor.
- **Voice Coil Motor (VCM)**: A tiny magnetic coil motor that shifts the lens back and forth for **Auto-Focus (AF)** control.

### 2. CMOS Image Sensor Chip (The Brain)
- Examples: **Sony IMX219, IMX477, OmniVision OV5647**.
- Contains the silicon pixel array, Bayer color filter matrix, Analog-to-Digital Converters (ADCs), and an **Electronic Rolling Shutter**.
- **Output**: Generates raw uncompressed pixel data (known as **RAW Bayer** format).

### 3. $I^2C$ EEPROM Chip
- A tiny 8-pin memory chip storing factory lens shading calibration tables, module serial number, and sensor identification data.

### 4. Power Regulators (LDOs)
- Onboard Low-Dropout Regulators (LDOs) convert the main board voltage down into clean power rails required by the sensor ($1.2\text{V}$ digital core, $1.8\text{V}$ I/O, $2.8\text{V}$ analog pixel array).

---

## 2. How the Camera Module Connects to the Main Board

The camera module connects to the main Linux board via a ribbon cable or high-speed connector carrying two distinct signal buses:

```
[ Camera Module ] <--- I2C Bus (Control Commands: Set Exposure, Gain, FPS) --- [ Linux Board (SoC) ]
[ Camera Module ] ---> MIPI-CSI-2 Lanes (High-Speed RAW Video Data @ Gbps) ---> [ Linux Board (SoC) ]
```

### A. The $I^2C$ Bus (Control Signals)
- **Low-Speed Control Line**: Operating at 100 kHz – 400 kHz.
- **Purpose**: The Linux kernel driver uses the $I^2C$ bus to write register commands to the sensor:
  - Setting **Shutter / Exposure time** (e.g. write register `0x0100`).
  - Setting **Sensor Gain / ISO** (e.g. write register `0x0157`).
  - Changing resolution and frame rate (e.g. 1080p @ 30 FPS).

### B. MIPI-CSI-2 Lanes (High-Speed Video Stream)
- **High-Speed Differential Data Lines**: Uses 1, 2, or 4 high-speed differential pairs (MIPI-CSI-2 protocol).
- **Purpose**: Streams raw video pixels at speeds up to **1.5+ Gbps per lane** directly into the main SoC's memory!

### C. Clock & Control Pins
- **MCLK (Master Clock)**: The main Linux board sends a 24 MHz clock signal *into* the camera to drive the sensor's internal timing.
- **PWDN / RESET Pins**: GPIO pins used by Linux to power down or reset the camera sensor chip.

---

## 3. What Hardware Is inside the Main SoC Board?

Once the RAW video stream enters the main board, two dedicated hardware blocks process it:

1. **MIPI-CSI Receiver Controller**: Deserializes the incoming high-speed differential MIPI signals.
2. **Hardware ISP (Image Signal Processor)**: 
   - Receives raw, uncompressed RAW Bayer data.
   - Performs real-time **Demosaicing** (converting RAW into full RGB/YUV).
   - Performs **3A Algorithms**: Auto-Exposure (AE), Auto-White-Balance (AWB), and Auto-Focus (AF).
   - Performs **Denoising** and outputs clean YUV420 / NV12 frames ready for video streaming (RTSP/WebRTC) or AI inference!
