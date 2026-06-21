<div align="center">

# 🕵️ ARP Spoofing & Dynamic ARP Inspection Lab

**A full Man-in-the-Middle attack — execution, credential capture, and surgical defense on Cisco IOSv-L2**

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=flat&logo=python&logoColor=white)
![Scapy](https://img.shields.io/badge/Scapy-2.5.x-009688?style=flat)
![GNS3](https://img.shields.io/badge/GNS3-Lab-brightgreen?style=flat)
![Cisco IOS](https://img.shields.io/badge/Cisco-IOSv--L2-1BA0D7?style=flat&logo=cisco&logoColor=white)
![Wireshark](https://img.shields.io/badge/Wireshark-4.x-1679A7?style=flat&logo=wireshark&logoColor=white)
![Level](https://img.shields.io/badge/Level-Advanced-red?style=flat)

> ⚠️ **Disclaimer:** This project was conducted entirely within an isolated GNS3 virtual lab.
> All techniques are for **educational purposes only**. Performing ARP spoofing on
> networks without explicit authorization is **illegal and unethical**.

</div>

---

## 📖 What This Project Covers

| Phase | Description |
|-------|-------------|
| 🔧 **Setup** | GNS3 topology · VLAN design · DHCP · NAT via Cisco IOSv |
| 🌐 **Target** | Apache + PHP login portal on HTTPServer-1 over plaintext HTTP |
| ☠️ **Attack** | Bidirectional ARP cache poisoning via custom Scapy tool |
| 👁️ **Capture** | HTTP credentials intercepted live in Wireshark |
| 🛡️ **Defense** | DHCP Snooping + DAI on Cisco IOSv-L2 switch |
| ✅ **Proof** | DAI drop counters — attack blocked at ingress, ARP cache clean |
| 🔬 **Analysis** | Protocol-level write-up explaining exactly why DAI works |

---

## 🖧 Lab Topology

```
                        [ NAT Node ]
                             |
                    ┌──────[R1]──────┐
                    │  192.168.10.1  │
                    │  DHCP Server   │
                    │  NAT Gateway   │
                    └───────┬────────┘
                            │
               ┌────[layer2switch-1]────┐
               │    Cisco IOSv-L2       │
               │  DHCP Snooping + DAI   │
               └──────┬────┬────┬───────┘
                      │    │    │
          ┌───────────┘    │    └──────────────┐
          │                │                   │
  [Ubuntu Victim]   [Kali Attacker]    [HTTPServer-1]
   192.168.10.11    192.168.10.12      192.168.10.20
      DHCP              DHCP              Static
```

**VLAN 10 — 192.168.10.0/24** — single broadcast domain, all hosts on the same L2 segment.

---

## 🗂️ Repository Structure

```
arp-spoofing-dai-lab/
│
├── README.md
│
├── attack/
│   ├── arp_spoof.py          ← Custom Scapy ARP poisoner (bidirectional, with restore)
│   ├── modify_http.py        ← Live HTTP traffic modification via NFQUEUE
│   └── requirements.txt
│
├── defense/
│   ├── switch_config.ios     ← Full IOSv-L2 config: DHCP snooping + DAI
│   ├── router_config.ios     ← R1: DHCP server + NAT
│   └── static_binding.ios    ← Static ip source binding for static-IP hosts
│
├── analysis/
│   ├── protocol_analysis.md  ← Why ARP is exploitable & why DAI stops it
│   └── results.md            ← Before/after comparison + key findings
│
├── report/
│   └── arp_spoofing_dai_report.tex  ← Full LaTeX report (Overleaf-ready)
│
└── assets/
    ├── screenshots/          ← Lab screenshots
    └── pcaps/
        ├── mitm_capture.pcap      ← Before DAI — credentials visible
        └── mitm_after_dai.pcap    ← After DAI — no interception
```

---

## ⚡ Quick Start

### Prerequisites

```bash
# On Kali Linux (attacker node in GNS3)
sudo apt install python3 python3-pip wireshark tcpdump
pip install -r attack/requirements.txt

# Enable IP forwarding (mandatory — without this, MitM becomes a DoS)
sudo sysctl -w net.ipv4.ip_forward=1
sudo sysctl -w net.ipv4.conf.all.send_redirects=0
```

### Run the Attack

```bash
# Edit VICTIM_IP and SERVER_IP at the top of the script first
sudo python3 attack/arp_spoof.py
```

### Capture Traffic

```bash
sudo tcpdump -i eth0 -w assets/pcaps/mitm_capture.pcap \
  host <victim_ip> and host <server_ip>

# Or with tshark to extract credentials directly:
tshark -r assets/pcaps/mitm_capture.pcap \
  -Y "http.request.method==POST" -T fields -e http.file_data
```

### Apply the Defense

Push `defense/switch_config.ios` to your Cisco IOSv-L2 switch, then verify:

```
show ip dhcp snooping binding
show ip arp inspection statistics vlan 10
```

---

## 🔬 Key Findings

- **ARP (RFC 826) is stateless and unauthenticated** — gratuitous replies are accepted unconditionally by every host, with no prior request needed.
- **IP forwarding makes the MitM transparent** — victims notice no connectivity errors while all traffic flows through the attacker.
- **DHCP Snooping builds the ground truth** — the binding table is populated from observed DHCP handshakes on the trusted uplink only; attackers on untrusted ports cannot inject entries.
- **DAI validates every ARP frame at ingress** — forged replies are dropped at the ASIC before they reach the switching fabric or any victim's cache.
- **Static IP hosts need manual bindings** — `ip source binding` is required for any host not using DHCP, an important operational consideration.

---

## 📄 Full Report

The complete technical report is in [`report/arp_spoofing_dai_report.tex`](report/arp_spoofing_dai_report.tex).
Open it directly on [Overleaf](https://www.overleaf.com) — upload the `.tex` file and your screenshots.

---

## 🧰 Tools & Versions

| Tool | Version | Purpose |
|------|---------|---------|
| GNS3 | 2.x | Virtual network emulation |
| Cisco IOSv-L2 | IOS 15.x | Managed switch with DAI support |
| Kali Linux | 2025.4 | Attacker OS |
| Python + Scapy | 3.x / 2.5.x | Custom ARP poisoning tool |
| Wireshark / tshark | 4.x | Packet capture & analysis |
| Apache2 + PHP | 2.4.x / 8.x | Target web server |

---

## 📬 Author

**Ahmed El Euch**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/ahmed-el-euch)

---

<div align="center">
<sub>Built in GNS3 · Written with curiosity</sub>
</div>
