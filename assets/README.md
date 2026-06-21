# Assets

## screenshots/

Place your lab screenshots here. Suggested filenames:

| File | Content |
|------|---------|
| `topology.png` | GNS3 canvas showing the full topology |
| `login_form.png` | Browser showing the login form on HTTPServer-1 |
| `arp_poisoned.png` | `ip neigh show` on victim with Kali's MAC |
| `wireshark_creds.png` | Wireshark POST packet showing credentials |
| `wireshark_arp_spoof.png` | Wireshark ARP view showing gratuitous replies |
| `dai_binding_table.png` | `show ip dhcp snooping binding` output |
| `dai_drops.png` | `show ip arp inspection statistics` output |
| `arp_clean.png` | `ip neigh show` on victim with correct MAC after DAI |

## pcaps/

Place your Wireshark capture files here:

| File | Content |
|------|---------|
| `mitm_capture.pcap` | Captured before DAI — contains intercepted HTTP POST |
| `mitm_after_dai.pcap` | Captured after DAI — no interception, clean ARP |

To open a pcap:
```bash
wireshark assets/pcaps/mitm_capture.pcap

# Extract credentials from CLI:
tshark -r assets/pcaps/mitm_capture.pcap \
  -Y "http.request.method==POST" \
  -T fields -e http.file_data
```
