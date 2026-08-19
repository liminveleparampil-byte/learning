# Ethernet Bring-up in Embedded Linux

"Bring-up" is the process of powering on a new custom circuit board for the first time and getting the hardware working in Linux. Here is exactly what happens during a successful Ethernet bring-up.

## 1. The Kernel Boot Sequence

When the Linux kernel boots, it parses the Device Tree.
1. It sees the `&mac0` node and loads the **MAC Driver**.
2. It sees the `&mdio` node and registers an MDIO bus.
3. The MAC driver scans the MDIO bus to see if the PHY chip is physically present and responding. It does this by reading PHY Register `0x02` and `0x03` (the standard registers that hold the PHY chip's Hardware ID/Manufacturer ID).
4. If a chip responds, Linux loads the specific **PHY Driver** for that chip.
5. The MAC and PHY drivers are bound together. A network interface (like `eth0`) is created.

## 2. Checking `dmesg` for Success

If the hardware and Device Tree are correct, running the `dmesg` command in the terminal will show logs similar to this:
```bash
# dmesg | grep eth
fec 2188000.ethernet eth0: registered PHC clock
fec 2188000.ethernet eth0: MDIO bus registered
Generic PHY 2188000.ethernet:01: attached PHY driver [Generic PHY]
```
This tells us the MAC driver (`fec`) successfully found the PHY on the MDIO bus and attached a driver to it!

## 3. What if it fails? (Common Bring-up Issues)

If you type `ifconfig -a` or `ip link` and `eth0` doesn't exist, the bring-up failed. Common reasons include:

- **Missing Clocks/Power**: The PHY chip on the board isn't getting power, or its 25MHz crystal oscillator isn't ticking.
- **Wrong MDIO Address**: The device tree says the PHY is at address `reg = <1>`, but the hardware engineers wired the pins so it's actually at address `0`. The MAC scans address 1, hears nothing, and gives up.
- **Wrong `phy-mode`**: You set `phy-mode = "rgmii"`, but the hardware needs `rgmii-id` (internal delays) to keep the data lines perfectly synced at high speeds. If this is wrong, the interface might show up, but pinging will suffer massive packet loss.
- **Reset GPIO**: The PHY chip often has a hardware reset pin wired to the CPU. If the device tree doesn't specify this `reset-gpios` property, the PHY might be held in a permanent hardware reset state and will never wake up.
