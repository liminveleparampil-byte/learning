# Ethernet in the Device Tree

In Embedded Linux, the hardware isn't automatically discovered like it is on a desktop PC with PCIe/USB. Instead, the Linux kernel relies on a **Device Tree (.dts file)**—a text file that acts as a blueprint of the hardware.

To get Ethernet working, you must accurately describe both the MAC and the PHY in the Device Tree.

## 1. Defining the MAC Node
The MAC is built into the CPU, so its node is usually defined in the base `.dtsi` file provided by the CPU manufacturer (like NXP, TI, or Rockchip).

In your board-specific `.dts` file, you usually just enable it and tell it what type of physical interface it's using to talk to the PHY.

```dts
&mac0 {
    status = "okay";                     // Turn on the MAC driver
    phy-mode = "rgmii";                  // The data bus type connecting to the PHY
    phy-handle = <&phy0>;                // A pointer telling the MAC which PHY is its partner
    
    // Optional: Mac address if not burned into hardware
    // local-mac-address = [ 00 11 22 33 44 55 ]; 
};
```

### The `phy-mode` Property
This is crucial. It tells the MAC driver how to format the data on the pins. Common values:
- `"mii"`
- `"rmii"`
- `"rgmii"`, `"rgmii-id"`, `"rgmii-rxid"`, `"rgmii-txid"` *(The "id" variants add artificial delays to the clock signals to ensure data aligns perfectly at Gigabit speeds).*

## 2. Defining the MDIO Bus and the PHY Node
Next, we must define the MDIO control bus, and place the external PHY chip as a "child" on that bus.

```dts
&mdio {
    status = "okay";

    // The PHY chip sitting on the MDIO bus
    phy0: ethernet-phy@1 {
        compatible = "ethernet-phy-ieee802.3-c22"; // Standard generic PHY protocol
        reg = <1>;                               // The PHY's hardware address on the MDIO bus
        
        // Optional but recommended: Tell Linux if the PHY has an interrupt pin wired up
        // so it doesn't have to poll for link state changes.
        interrupt-parent = <&gpio1>;
        interrupts = <24 IRQ_TYPE_LEVEL_LOW>; 
    };
};
```

## Summary of the Relationship
1. The **`&mac0`** node describes the internal CPU hardware.
2. The **`phy-handle`** property acts as a software bridge, telling the MAC: "Hey, your analog partner is the device labeled `phy0`."
3. The **`phy0`** node describes the external chip on the board, including its MDIO address (`reg`) so the MAC knows how to talk to it.
