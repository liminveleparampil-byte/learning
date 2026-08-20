# Testing and Troubleshooting Ethernet

Once your Ethernet interface (`eth0`) successfully shows up in the OS, you need to configure and test it.

## 1. Checking the Link State (`ethtool`)
Before sending IP packets, we check Layer 1 (the physical cable connection).
Run: `ethtool eth0`
This queries the PHY directly via MDIO. Look for:
- `Speed: 1000Mb/s` (Gigabit)
- `Duplex: Full`
- `Link detected: yes`

If the link is detected as "no", check your cable, check the switch on the other end, or check if the PHY is stuck in a low-power mode.

## 2. Bringing the Interface Up (`ip link`)
By default, interfaces might be administratively "down". You must turn them "up".
```bash
ip link set eth0 up
```
When you do this, the `dmesg` log will usually print a message saying the link is up and report the negotiated speed.

## 3. Assigning an IP Address (`ip addr`)
Ethernet relies on MAC addresses (Layer 2), but applications use IP addresses (Layer 3). We must assign an IP to our board.

You can use DHCP to ask a router for an IP:
```bash
udhcpc -i eth0  # or dhclient eth0
```

> [!NOTE]
> **Topology A: Board → Switch → Router (`udhcpc -i eth0`)**
> ```
> [ Board (DHCP Client) ] ---> [ Unmanaged Switch ] ---> [ Router (DHCP Server) ]
> ```
> **YES! This WILL work!** The unmanaged switch transparently forwards the board's DHCP broadcast packet to the router. The router receives it and assigns an IP address automatically.

> [!IMPORTANT]
> **Topology B: Board → NUC / PC Direct Cable (`udhcpc -i eth0`)**
> ```
> [ Board (DHCP Client) ] ------------ Direct Cable ------------> [ NUC (No DHCP Server by default) ]
> ```
> **NO! This WILL FAIL!** The NUC is a client device, not a router. Unless you explicitly run a DHCP server daemon (like `dnsmasq`) on the NUC, `udhcpc` will time out with no response. Use Static IP assignment for direct cable connections.

Or you can assign a static IP manually:
```bash
ip addr add 192.168.1.100/24 dev eth0
```

## 4. The Ultimate Test: `ping`
`ping` tests end-to-end connectivity by sending ICMP Echo Request packets and waiting for an Echo Reply.
```bash
ping 192.168.1.1
```
### What happens behind the scenes when you type ping?
1. **ARP Request**: Your board knows the destination IP (`192.168.1.1`), but it doesn't know the destination's hardware **MAC Address**. It sends out a broadcast Ethernet frame asking: *"Who has 192.168.1.1? Tell 192.168.1.100."*
2. **ARP Reply**: The router replies with its MAC Address.
3. **ICMP Request**: The MAC wraps the Ping packet in an Ethernet frame destined for the Router's MAC address and sends it out the RGMII bus to the PHY.
4. **ICMP Reply**: The router receives it, and sends the ping reply back. The terminal prints `64 bytes from 192.168.1.1: icmp_seq=1 ttl=64 time=0.5 ms`.

## 5. Packet Sniffing (`tcpdump`)
If ping fails, use `tcpdump` to watch the raw traffic leaving and entering your board.
```bash
tcpdump -i eth0 -n
```
If you see ARP requests going out, but no ARP replies coming back, the issue might be on the router's end, or the PHY might have a broken Receive (RX) clock line!

## 6. Overwriting the MAC Address at Runtime
If you suspect a MAC address collision or need to test spoofing:
```bash
ip link set dev eth0 down
ip link set dev eth0 address 02:11:22:33:44:55
ip link set dev eth0 up
```
*Note: Make sure the first byte is an even number ending in 2, 6, A, or E (e.g. `02:...`) to specify a valid Locally Administered unicast MAC address!*

## 7. Local Network (LAN) vs. Global Internet (IT Whitelisting)

### Local Network (LAN): Works Without IT Approval
- Devices on the same local subnet (e.g. `192.168.1.x` connected to a local lab switch or directly to your development PC) communicate strictly at **Layer 2 using MAC addresses (ARP)**.
- **IT Whitelisting Needed?**: **NO.** As long as every board on your local switch has a **unique MAC address** so packets don't collide, the boards can talk to each other, SSH, mount NFS root filesystems, and transfer files freely.
- Local switch traffic stays within your room/desk and never reaches the corporate firewall.

### Global Internet (WAN): Requires IT MAC Whitelisting
- To reach external websites (e.g. downloading Linux packages via `apt`, cloning git repositories, or pinging `8.8.8.8`), traffic must leave your local switch and pass through the corporate Gateway Router / Firewall.
- The company firewall inspects incoming frames. If a board's MAC address is not registered in IT's whitelist database, the firewall **blocks all outbound internet traffic**.

### Recommended Engineering Workflow in Corporate Labs:
1. **Set a Permanent Unique MAC**: Set a permanent MAC address on your board in U-Boot (`setenv ethaddr 02:XX:XX:XX:XX:XX; saveenv`) or OTP fuses so it never changes across reboots.
2. **Find the MAC**: Run `ip link show eth0` or `ifconfig eth0` in Linux.
3. **Register with IT**: Copy that MAC address and give it to your IT department to grant internet/gateway access.
4. **For Pure Local Dev**: If you don't need internet access on the board and just want to SSH from your host PC, connect the board to an unmanaged lab switch or USB-to-Ethernet adapter—no IT approval is necessary!
