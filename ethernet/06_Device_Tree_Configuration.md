# Ethernet in the Device Tree

In Embedded Linux, hardware is not automatically discovered via Plug-and-Play (like PCIe or USB on a desktop). Instead, the Linux kernel relies on a **Device Tree (`.dts` / `.dtsi` file)**—a structured data tree acting as a hardware blueprint.

To bring up Ethernet, the Device Tree must describe three main entities:
1. **The MAC** (Data controller inside CPU)
2. **The MDIO Bus** (Management control bus connected to CPU)
3. **The PHY Chip** (External physical layer chip sitting on the MDIO bus)

---

## 1. Mental Model: Connecting Hardware to Device Tree

Before looking at code, here is how Device Tree nodes map directly to real physical chips and buses on your board:

```
+-----------------------------------------------------------------------+
|  SoC (Main CPU)                                                       |
|                                                                       |
|  [ MAC Node (&mac0) ] ----------- Data Bus (RGMII) ----------+        |
|          |                                                   |        |
|          | phy-handle = <&phy0> (Software Pointer)           |        |
|          v                                                   v        |
|  [ MDIO Bus Node (&mdio) ]                                   |        |
|          |                                                   |        |
+----------|---------------------------------------------------|--------+
           | Control Bus (MDC/MDIO signals)                    |
           v                                                   |
+--------------------------------------------------------------|--------+
|  External Board                                              |        |
|                                                              v        |
|      +---------------------------------------------------------------+|
|      | PHY Chip (&phy0, reg = <1>)                                   ||
|      +---------------------------------------------------------------+|
|                                                                       |
+-----------------------------------------------------------------------+
```

---

## 2. Demystifying Device Tree Syntax for Beginners

If you are new to Device Tree notation, keep these golden rules in mind:
- **`&node_label`**: An **override/reference**. The CPU manufacturer already created the MAC node (`mac0`) in a base chip file (`.dtsi`). In your board file (`.dts`), `&mac0` lets you customize or turn on that existing hardware block.
- **`<&phy0>`**: A **phandle** (pointer). It lets one node point to another node anywhere else in the tree.
- **`name@address`** (e.g. `ethernet-phy@1`): The name and hardware unit-address of a device.
- **`reg = <1>`**: The specific register or bus address assigned to this chip on its parent bus.

---

## 3. Defining the MAC Node (`&mac0`)

The MAC lives inside the CPU. In your board `.dts`, you enable it and tell Linux how it physically connects to the PHY.

```dts
&mac0 {
    status = "okay";                     /* Turn on the MAC controller driver */
    phy-mode = "rgmii";                  /* The physical data bus protocol between MAC & PHY */
    phy-handle = <&phy0>;                /* Pointer to the PHY node defined under MDIO */
    
    /* Optional: Hardcoded MAC address if not stored in EEPROM / OTP fuse */
    /* local-mac-address = [ 00 11 22 33 44 55 ]; */
};
```

### Understanding `phy-mode`
This property tells the MAC driver which clock and data encoding standard to use over the physical data pins:
- `"mii"`: Legacy 10/100 Mbps standard (16 pins).
- `"rmii"`: Reduced MII (fewer pins, common on microcontroller/IoT boards).
- `"rgmii"`: Reduced Gigabit MII (1000 Mbps standard).
- `"rgmii-id"`, `"rgmii-rxid"`, `"rgmii-txid"`: **RGMII with Internal Delay**. These variants tell the MAC/PHY drivers to insert clock delay (usually 2ns) to ensure signals align perfectly at Gigabit speeds.

---

## 4. Defining the MDIO Bus and PHY Node

The PHY chip is controlled over the MDIO bus. Therefore, the PHY node **must be placed inside the MDIO bus node** as a child.

```dts
&mdio {
    status = "okay";

    /* The external PHY chip connected to the MDIO bus */
    phy0: ethernet-phy@1 {
        compatible = "ethernet-phy-ieee802.3-c22"; /* Standard IEEE 802.3 Clause 22 PHY protocol */
        reg = <1>;                               /* PHY address (0 to 31) on the MDIO control bus */
        
        /* Optional: Hardware interrupt pin wired from PHY to CPU GPIO */
        interrupt-parent = <&gpio1>;
        interrupts = <24 IRQ_TYPE_LEVEL_LOW>; 
    };
};
```

### Key PHY Properties:
- **`phy0:`**: This is a label. It allows `phy-handle = <&phy0>` in the MAC node to point directly to this PHY.
- **`reg = <1>`**: The MDIO hardware address (0 to 31). On physical PCBs, this address is determined by pull-up/pull-down resistors connected to the PHY's address configuration pins.

---

## 5. How It All Works Together (The Full Picture)

During Linux kernel boot:
1. The **MAC driver** initializes `&mac0`.
2. The MAC driver sees `phy-handle = <&phy0>` and asks Linux to find `phy0`.
3. The **MDIO bus driver** scans the MDIO bus at address `reg = <1>` (specified in `phy0`).
4. Linux reads the PHY ID register over MDIO, binds the appropriate **PHY driver** (e.g., Realtek, Marvell), and links the MAC and PHY drivers together.

---

## 6. Common Beginner Pitfalls & Checkpoints

| Issue | Cause | Fix in Device Tree |
| :--- | :--- | :--- |
| **No Link / Carrier** | Wrong `phy-mode` selected | Match `phy-mode` to schematic (e.g. `"rgmii-id"` vs `"rgmii"`). |
| **PHY Not Found** | Incorrect `reg` address | Check schematic pin straps (PHY addresses range from 0–31). |
| **MAC Driver Error** | Missing `phy-handle` | Ensure `phy-handle = <&phy0>` points to a valid PHY node. |

---

## 7. Scenario: 2 MACs or PHY Nodes in Device Tree vs. 1 Physical Chip

This is a very common scenario in real-world embedded systems! Most modern SoCs (like NXP i.MX, Rockchip, or TI Sitara) are manufactured with **2 internal MAC hardware controllers**, but a specific board might only wire up **1 physical Ethernet port and 1 PHY chip**.

Here is how Linux handles this depending on how the Device Tree is written:

### Case 1: The Standard Way (`status = "disabled"`)
- **In base SoC blueprint (`.dtsi`)**: The vendor defines both `mac0` and `mac1`, but sets `status = "disabled";` for both.
- **In board blueprint (`.dts`)**: You only enable the MAC physically present on your board:
  ```dts
  &mac0 {
      status = "okay";          /* Enabled: physically wired to PHY0 */
      phy-handle = <&phy0>;
  };
  /* &mac1 is left untouched, so it stays status = "disabled" */
  ```
- **What Linux does**: Linux scans the tree at boot and **completely ignores disabled nodes**. It won't allocate memory or run driver code for `mac1`.

### Case 2: What if BOTH MACs are accidentally enabled (`status = "okay"`)?
If both MAC nodes are set to `status = "okay"` in `.dts`, but MAC1 has no PHY chip wired to it:
- **`eth0` (MAC0)**: Driver initializes, finds `phy0`, and works fine.
- **`eth1` (MAC1)**: The MAC1 driver initializes, but when it attempts to talk to a PHY, the hardware MDIO bus reads all 1s (`0xFFFF`).
- **What Linux does**: `eth1` will show up in `ip link` / `ifconfig -a`, but `dmesg` will show an error:
  `eth1: Could not attach to PHY` or `eth1: Link is Down`. It becomes a "ghost" network interface that can never establish a link.

### Case 3: Two PHY nodes under `&mdio`, but only 1 PHY chip soldered on PCB
If the `.dts` defines `phy0: ethernet-phy@1` and `phy1: ethernet-phy@2`, but address 2 is an empty un-populated spot on the PCB:
- **What Linux does**: During boot, the MDIO bus driver probes every registered PHY address. Address 1 returns a valid PHY ID (e.g., Realtek/Marvell ID). Address 2 returns `0xFFFF` (nothing connected).
- Linux logs a warning in `dmesg` (`mdiobus_scan: no PHY found at address 2`), unregisters the phantom `phy1` node, and carries on normally.

---

## 8. Interface Naming: Who Decides `eth0` vs `eth1`?

When Linux boots up, how does it decide whether a MAC becomes `eth0` or `eth1`? Why might the single active MAC hardware show up as `eth0` on DTB #A, but as `eth1` on DTB #B?

There are two main mechanisms that control this:

### 1. The `aliases` Node in Device Tree (The Primary Decider)
At the top of most `.dts` / `.dtsi` files, there is an `aliases` block. This block explicitly maps standard kernel device names (`ethernet0`, `ethernet1`) to MAC node labels:

```dts
/ {
    aliases {
        ethernet0 = &mac0;   /* Hardcodes mac0 to index 0 (eth0) */
        ethernet1 = &mac1;   /* Hardcodes mac1 to index 1 (eth1) */
    };
};
```

#### Why it changes between different DTBs:
- **DTB #A**: Has `ethernet0 = &mac0;`. When `&mac0` is enabled, Linux assigns it `eth0`.
- **DTB #B**: Has `ethernet0 = &mac1; ethernet1 = &mac0;`. Even if `&mac1` is **disabled** on your board, the alias `ethernet0` was explicitly reserved for `mac1`. Therefore, when `&mac0` boots up, Linux assigns it index 1 -> **`eth1`**!

### 2. Driver Probe Order Fallback (When no `aliases` are defined)
If no `aliases` block exists in the Device Tree, the Linux kernel assigns names dynamically on a **first-come, first-served basis** as MAC drivers register (`eth0`, `eth1`, `eth2`...).

- If `mac0` initializes first -> `mac0` becomes `eth0`.
- If a DTB disables `mac0` and only enables `mac1`, and no alias exists, `mac1` is the first to register -> `mac1` becomes `eth0`!

---

### 3. Other Naming Mechanisms Beyond the `aliases` Block

Besides the `aliases` block, there are several other layers in Linux where network interfaces can be assigned names:

#### A. Device Tree `label` Property (Common in Routers / DSA Switches)
In networking hardware like routers (e.g. running OpenWrt), individual Ethernet switch ports use a `label` property directly inside their DT node:
```dts
&switch_port0 {
    label = "wan";       /* Names the physical port "wan" instead of eth0 */
};
&switch_port1 {
    label = "lan1";      /* Names the physical port "lan1" */
};
```

#### B. Userspace `udev` Rules (`/etc/udev/rules.d/`)
On traditional Linux desktop/server distributions, `udev` catches network interface creation events and renames them based on MAC addresses:
```ini
# /etc/udev/rules.d/70-persistent-net.rules
SUBSYSTEM=="net", ACTION=="add", ATTR{address}=="00:11:22:33:44:55", NAME="eth0"
```

#### C. `systemd-udevd` Predictable Interface Naming
Modern systemd Linux distros bypass `ethX` names altogether and name interfaces based on hardware location/bus path (e.g., `end0` for embedded ethernet, `enp3s0` for PCI ethernet).

#### D. Systemd `.link` Files (`/etc/systemd/network/`)
You can force interface names using systemd link unit files:
```ini
[Match]
MACAddress=00:11:22:33:44:55

[Link]
Name=primary0
```

#### E. Kernel Command Line (`bootargs`)
Passing `net.ifnames=0` in U-Boot `bootargs` disables systemd's predictable naming and forces Linux to stick to traditional `ethX` names assigned by Device Tree `aliases` or kernel probe order.

---

## 9. The Duplicate MAC Address Issue on Dual-MAC SoCs (NXP Case Study)

In production or custom board development (especially with NXP i.MX6 / i.MX7 / i.MX8 / i.MX9 SoCs), developers often encounter a severe bug: **both Ethernet interfaces (`eth0` and `eth1`) end up with the exact same MAC address!**

### Why Duplicate MAC Addresses Break Networks
1. **DHCP Conflicts**: A DHCP server identifies clients by MAC address. If `eth0` and `eth1` send DHCP requests with identical MAC addresses, the DHCP server assigns them the **exact same IP address** or drops the request.
2. **Switch MAC Flapping**: Network switches store MAC addresses in a lookup table mapping `MAC Address -> Switch Port`. If the exact same MAC appears on two different cables, the switch gets confused, resulting in dropped packets and lost connectivity across both ports.

---

### Root Causes on NXP / Embedded Boards

#### 1. Unprogrammed or Single OCOTP (On-Chip OTP) Fuses
NXP SoCs store hardware MAC addresses in OTP fuses (OCOTP).
- If only Fuse Bank 0 is programmed in the factory (MAC0) and Fuse Bank 1 is empty (all zeroes), U-Boot fails to read a second unique MAC.
- In older U-Boot builds, if reading Fuse 1 fails, U-Boot improperly copies `ethaddr` into `eth1addr`.

#### 2. U-Boot Environment Misconfiguration (`ethaddr` vs `eth1addr`)
Before booting Linux, U-Boot runs an `fdt_fixup_ethernet()` function. It reads environment variables and patches the Device Tree in memory:
- `ethaddr` -> injected into `&fec1` node (`local-mac-address`).
- `eth1addr` -> injected into `&fec2` node (`local-mac-address`).

If `eth1addr` is missing or accidentally set equal to `ethaddr`, U-Boot writes the **exact same 6-byte MAC array into both Device Tree nodes**!

#### 3. Hardcoded Fallbacks in Device Tree
If both MAC nodes in the `.dts` file have an identical dummy MAC address hardcoded:
```dts
&fec1 { local-mac-address = [ 00 04 9f 00 00 00 ]; };
&fec2 { local-mac-address = [ 00 04 9f 00 00 00 ]; };
```
and U-Boot does not patch them, the Linux FEC driver (`fec_main.c`) will use those identical values for both interfaces.

---

### How to Fix Duplicate MAC Addresses

#### Option A: Set Distinct MAC Addresses in U-Boot (Recommended)
In the U-Boot console:
```sh
setenv ethaddr  00:04:9f:01:02:03
setenv eth1addr 00:04:9f:01:02:04   /* Increment the last byte by 1 */
saveenv
```
U-Boot will automatically patch both DT nodes dynamically before kernel boot.

#### Option B: Program OTP Fuses in Hardware
Program distinct MAC addresses into the NXP OCOTP Fuse registers during board manufacturing. Standard NXP convention:
- `MAC0` = `Base_MAC`
- `MAC1` = `Base_MAC + 1`

#### Option C: Hardcode Separate MACs in Device Tree (Development Only)
In your custom board `.dts`:
```dts
&fec1 {
    local-mac-address = [ 00 04 9f 01 02 03 ];
};

&fec2 {
    local-mac-address = [ 00 04 9f 01 02 04 ];
};
```

---

## 10. Multi-Board Production Issue: Why Two Separate Physical Boards Get the Same MAC Address

When manufacturing or testing **multiple physical boards** (e.g., Board A and Board B flashed with the exact same OS image), developers often hit a major obstacle: **Board A and Board B receive the exact same MAC address and end up with the same IP address on the network!**

### Why This Happens Across Separate Boards

1. **Flashing a Flashed Image with Static U-Boot Environment**:
   When you compile U-Boot or copy an SD card image (`sdcard.img`) containing a pre-saved U-Boot environment (`ethaddr=00:04:9f:01:02:03`), flashing that identical binary onto 100 boards causes **all 100 boards to boot with the exact same MAC address**.

2. **Unblown Factory Fuses + Hardcoded Fallback MAC**:
   If the factory test script has not yet burned unique MAC addresses into the NXP OCOTP fuses of each chip, U-Boot and the Linux FEC driver fall back to a hardcoded default MAC (e.g. NXP default `00:04:9f:00:00:00` or DT `local-mac-address`). Every unprogrammed board will run with that exact fallback address.

---

### Industry Solutions for Multi-Board MAC Management

| Solution | Mechanism | Production Readiness |
| :--- | :--- | :--- |
| **1. Factory Fuse Burning** | Write unique IEEE-assigned MAC addresses into NXP OCOTP fuses per board serial number during factory test script. | **Mass Production Standard** |
| **2. External EEPROM Chip** | Populate a cheap I2C EEPROM (e.g. Microchip 24AA02E48) pre-programmed with a globally unique IEEE MAC address. | **Hardware Solution** |
| **3. Chip Unique ID (UID) Hashing** | U-Boot reads the SoC's unique 64-bit hardware Serial Number/UID and hashes it to auto-generate a deterministic, board-unique MAC address. | **Automated Firmware Solution** |
| **4. Kernel / Systemd Random MAC** | Kernel or systemd generates a random locally-assigned MAC address at every boot (`fec.random_mac=1` or `MACAddressPolicy=random`). | **R&D / Prototyping** |

---

## 11. Overwriting MAC Addresses: Can You Change It?

**Yes, absolutely!** 

Even though hardware fuses (OCOTP) cannot be changed once blown on silicon, the Ethernet MAC controller reads its active MAC address from **software-writeable RAM registers** inside the SoC. This means you can overwrite or override the MAC address at **runtime in Linux**, in **U-Boot**, or via **OS config files**.

### 1. Overwriting at Runtime in Linux (`ip link`)
You can change the MAC address live in Linux at any time (the interface must be down first):
```bash
# 1. Bring the interface down
ip link set dev eth0 down

# 2. Change the MAC address to a custom one
ip link set dev eth0 address 02:11:22:33:44:55

# 3. Bring the interface back up
ip link set dev eth0 up
```

### 2. Overwriting in U-Boot (Persistent across reboots)
In U-Boot console:
```sh
setenv ethaddr 02:11:22:33:44:55
saveenv
```
Before launching Linux, U-Boot will write this new MAC address directly into the Device Tree node (`local-mac-address`) in RAM.

### 3. Overwriting in Systemd / NetworkManager
- **Systemd (`/etc/systemd/network/10-eth0.link`)**:
  ```ini
  [Match]
  Name=eth0

  [Link]
  MACAddress=02:11:22:33:44:55
  ```
- **NetworkManager (`nmcli`)**:
  ```bash
  nmcli connection modify eth0 802-3-ethernet.cloned-mac-address 02:11:22:33:44:55
  ```

---

### 4. Router Reaction & Persistence (Temporary vs. Permanent)

#### Does the Router Require Permission?
- **No permission needed on standard home/office networks**: The router does not dictate or grant permission for MAC addresses. Your board decides what MAC address to attach to its outgoing Ethernet frames.
- When your board changes its MAC address and sends a DHCP request, the router treats it like a brand-new device that just plugged into the network and assigns it an IP address.
- **Enterprise Network Exceptions**: High-security corporate networks using **MAC Filtering** or **802.1X Port Security** will block unrecognized MAC addresses until authorized by a network admin.

#### Does Overwriting the MAC Address Survive a Reboot?

| Method Used | Survives Reboot? | Where the MAC is Saved |
| :--- | :--- | :--- |
| **`ip link set address ...`** (Runtime CLI) | ❌ **No (Temporary)** | Stored in volatile CPU RAM memory. Resets back to hardware/DT default upon reboot. |
| **U-Boot Console** (`setenv ethaddr` + `saveenv`) | ✅ **Yes (Permanent)** | Saved into Non-Volatile Flash memory (SPI Flash / eMMC). Re-applied on every boot. |
| **OS Config Files** (Systemd `.link` / `udev`) | ✅ **Yes (Permanent)** | Saved on disk in `/etc/`. Linux OS re-applies the change automatically during boot. |
| **Device Tree `.dts`** (`local-mac-address`) | ✅ **Yes (Permanent)** | Compiled into the DTB file on the boot partition. |

