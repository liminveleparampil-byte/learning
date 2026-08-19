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
