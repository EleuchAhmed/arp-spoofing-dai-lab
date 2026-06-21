# Protocol-Level Analysis
## Why ARP Is Exploitable — and Why DAI Stops It

**Author:** Ahmed El Euch  
**Project:** arp-spoofing-dai-lab

---

## 1. The ARP Trust Model (RFC 826)

ARP was defined in RFC 826 (1982) to solve a simple problem: given an IP address on a local Ethernet segment, find the corresponding MAC address so a frame can be delivered.

The resolution flow is:
1. Host A broadcasts: *"Who has 192.168.10.20? Tell 192.168.10.11"*
2. Host B replies: *"192.168.10.20 is at 08:00:27:ff:ee:dd"*
3. Host A caches this mapping and uses it for all subsequent frames to that IP.

### The Fatal Design Choice

RFC 826 specifies that a host receiving an ARP reply **must** update its cache with the sender's IP/MAC pair — **even if it never sent a request for that IP**.

This is the **gratuitous ARP** behavior: an unsolicited ARP reply that any host on the segment unconditionally absorbs. It was designed to support legitimate use cases (IP failover, NIC replacement), but it makes ARP spoofing trivially possible.

**ARP has no:**
- Cryptographic signature
- Sequence numbers
- Challenge-response verification
- Memory of whether a reply was solicited

---

## 2. The ARP Reply Packet — Key Fields

```
ARP Header (op=2, reply)
┌──────────────────────────────────────┐
│ Hardware type   : 1 (Ethernet)       │
│ Protocol type   : 0x0800 (IPv4)      │
│ Hardware size   : 6                  │
│ Protocol size   : 4                  │
│ Opcode          : 2 (reply)          │  ← No request needed
│ Sender MAC (hwsrc): 08:00:27:dd:ee:ff│  ← Attacker's MAC
│ Sender IP  (psrc): 192.168.10.20     │  ← Impersonated IP
│ Target MAC (hwdst): 08:00:27:aa:bb:cc│  ← Victim's real MAC
│ Target IP  (pdst): 192.168.10.11     │  ← Victim's IP
└──────────────────────────────────────┘
```

When the victim receives this, it updates its ARP cache:
`192.168.10.20 → 08:00:27:dd:ee:ff` (Kali's MAC, not HTTPServer's).

---

## 3. The MitM Traffic Flow

### Before Poisoning
```
Victim ──► Switch ──► HTTPServer-1
           (correct L2 forwarding)
```

### After Poisoning
```
Victim ──► Switch ──► Kali (attacker)
                         │
                         ▼ (IP forwarding enabled)
                      HTTPServer-1
```

Kali's IP forwarding (`net.ipv4.ip_forward=1`) relays packets transparently.
The TCP session succeeds, the victim sees no error, and every byte passes through Kali.

---

## 4. Why DHCP Snooping Is the Prerequisite for DAI

DAI is a policy engine — it needs a data source to know which IP/MAC pairs are legitimate. That source is the **DHCP snooping binding table**.

### How the binding table is populated

When a client obtains a DHCP lease, the switch observes the exchange:

| Step | Packet | Direction | Switch Action |
|------|--------|-----------|---------------|
| 1 | DHCPDISCOVER | Client → trusted uplink | Record source MAC + ingress port |
| 2 | DHCPOFFER | Trusted uplink → client | Pass through |
| 3 | DHCPREQUEST | Client → trusted uplink | Confirm MAC + requested IP |
| 4 | DHCPACK | Trusted uplink → client | **Commit binding: (MAC, IP, VLAN, port, lease)** |

### Why attackers cannot poison the binding table

- DHCPACK packets (which commit bindings) are only accepted from **trusted ports** (the uplink toward R1).
- Kali is on an untrusted host port (`Gi0/3`) — any DHCPACK it sends is dropped by DHCP snooping before it can create a false binding.
- An attacker cannot impersonate the DHCP server from an untrusted port.

---

## 5. How DAI Blocks the Attack — Step by Step

When Kali sends:
```
ARP reply: psrc=192.168.10.20, hwsrc=Kali_MAC
Arriving on: GigabitEthernet0/3 (untrusted)
```

The switch performs this lookup **at ingress, before the frame enters the switching fabric**:

```
DAI lookup on Gi0/3 (untrusted port):
  Query: Is there a binding for (Kali_MAC, 192.168.10.20) on Gi0/3?
  
  Binding table contains:
    08:00:27:ff:ee:dd → 192.168.10.20 on Gi0/2  ← HTTPServer-1's real entry
    08:00:27:dd:ee:ff → 192.168.10.12 on Gi0/3  ← Kali's actual binding

  Result: (Kali_MAC, 192.168.10.20) on Gi0/3 → NO MATCH

  Action: DROP. Increment DHCP Drops counter.
```

The forged frame is destroyed before it is ever forwarded or flooded. The victim never receives it. The ARP cache stays correct.

---

## 6. The Trust Boundary

Both DHCP snooping and DAI require the uplink toward R1 to be marked `trust`:

- **DHCP snooping trust**: allows DHCPACK/OFFER from R1 to create binding entries
- **DAI trust**: allows R1's own ARP replies to pass (R1 is not a DHCP client and has no binding entry)

If the uplink were not trusted, R1's ARP traffic would be dropped and the entire network would lose its gateway — a full outage. Trust placement is therefore a critical design decision: **trusted ports must be infrastructure-facing only**.

---

## 7. Known Limitations

| Limitation | Detail |
|------------|--------|
| Static IP hosts | Must be manually registered via `ip source binding` |
| Trusted port exposure | Attacker on a trusted port bypasses DAI entirely |
| HA / failover | Gratuitous ARPs for legitimate failover may be rate-limited |
| No encryption | DAI stops poisoning but data still travels in cleartext — HTTPS is essential |
| Platform dependency | DAI requires Cisco IOS Security feature set; not available on all SKUs |
