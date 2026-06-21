# Lab Results
## Before & After DAI — Comparison

**Author:** Ahmed El Euch  
**Project:** arp-spoofing-dai-lab

---

## Attack Phase Results (No Defense)

| Observation | Detail |
|-------------|--------|
| **Victim ARP cache** | `192.168.10.20 → 08:00:27:dd:ee:ff` (Kali's MAC — poisoned) |
| **Attacker ARP cache** | Both victim and server mapped to local interfaces |
| **HTTP POST intercepted** | `username=alice&password=Summer2026!` — visible in plaintext |
| **Victim connectivity** | Unaffected — IP forwarding on Kali relays traffic transparently |
| **Detection difficulty** | Very low — ARP traffic is background noise on any LAN |
| **Time to compromise** | < 5 seconds after script launch |

### Wireshark Evidence (Before DAI)

```
Frame 38: POST /login.php HTTP/1.1
  Source:      192.168.10.11 (victim)
  Destination: 192.168.10.20 (server)
  Delivered to: 08:00:27:dd:ee:ff (Kali's MAC — MitM position)

  HTTP Form Data:
    username = alice
    password = Summer2026!
```

---

## Defense Phase Results (DHCP Snooping + DAI Active)

| Observation | Detail |
|-------------|--------|
| **DAI drop counter** | 47 drops within ~60 seconds of attack re-launch |
| **Victim ARP cache** | `192.168.10.20 → 08:00:27:ff:ee:dd` (HTTPServer's real MAC — correct) |
| **HTTP traffic intercepted** | None — Wireshark on Kali shows zero victim traffic |
| **Victim connectivity** | Direct path to HTTPServer-1 maintained |
| **Switch log** | `%SW_DAI-4-DHCP_SNOOPING_DENY: 47 packets dropped on Gi0/3` |
| **Attack detectability** | High — logged, counted, and port can be err-disabled automatically |

### DAI Statistics Output

```
show ip arp inspection statistics vlan 10

Vlan  Forwarded  Dropped  DHCP Drops  ACL Drops
  10         12       47          47          0
```

---

## Key Takeaways

1. **ARP spoofing requires zero privileges on the target** — only L2 connectivity to the same segment.
2. **The attack is silent** — no crashes, no alerts, no user-visible errors.
3. **DAI blocked 100% of forged frames** — the binding table correctly identified every poisoned reply.
4. **Operational cost of DAI**: one manual `ip source binding` entry per static-IP host.
5. **Defense-in-depth is essential**: DAI stops the poisoning, but HTTPS is still required to protect credentials even if DAI were bypassed.
