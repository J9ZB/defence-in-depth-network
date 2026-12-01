# Defence in Depth: Secure Multi-Branch Enterprise Network

Team project designing and building a secure network for **Gulf Tech Solutions**, a fictional company with an HQ in **Manama** and branches in **Riyadh, Dubai and Doha**. The network applies layered security (Defence in Depth) and was built and tested in **EVE-NG**.

IT8505 *Implementing Firewall Technologies*, Bahrain Polytechnic (Sep – Dec 2025)
Team: Abdulrahman Elsayed, Younis Fehaid, Ali Naser, Hamad Ebrahim

## Security layers

| Layer | What was implemented |
|---|---|
| **Segmentation** | VLANs per department: 10 HR, 20 Marketing, 30 Sales, 40 R&D, 50 Management, 100 DMZ. ACL keeps R&D isolated except from Management |
| **Layer 2 hardening** | Port security (sticky MAC), DHCP snooping, Dynamic ARP Inspection, IP Source Guard, PortFast + BPDU Guard |
| **Perimeter** | Two Cisco **ASA** firewalls in a high-availability pair at HQ |
| **Intrusion prevention** | Cisco IOS IPS inline (signature-based), with a separate IDS in the DMZ |
| **Inter-branch VPN** | Tunnel overlay with two hubs (Manama and Doha) linking all four sites |
| **AAA** | Central RADIUS server, plus role-based CLI views (e.g. an *auditor* view and a read-only *intern* view) |
| **Logging** | Central syslog server collecting IPS alerts and device logs |

## Addressing (summary)

| Site | Range | Notes |
|---|---|---|
| Manama (HQ) | `10.10.0.0/16` | /24 per VLAN, e.g. HR `10.10.10.0/24`, DMZ `10.10.100.0/24` |
| Dubai | `10.20.0.0/16` | same VLAN layout |
| Riyadh | `10.30.0.0/16` | same VLAN layout |
| Doha | `10.40.0.0/16` | same VLAN layout |
| WAN links | `201.10.0.0/30` blocks | point-to-point links between sites |
| Tunnels | `172.31.0.0/24`, `172.31.1.0/24` | hub: Manama (Tunnel0) and Doha (Tunnel1) |
| Loopbacks | `10.255.0.x/32` | router IDs and management |

## Files

| File | What it is |
|---|---|
| `configs/` | Startup configs of the HQ switches and IPS router, pulled from the EVE-NG lab |

## Testing
- Pings between departments and branches to confirm allowed and denied traffic
- A port scan from outside showed no open ports, because the IPS dropped the packets, and the syslog server captured the alerts
- RADIUS login and RBAC views checked per user role

## Skills shown
Network security design · Cisco IOS · Cisco ASA · VLANs & ACLs · Layer 2 security · IPS/IDS · VPN · RADIUS/AAA · EVE-NG · teamwork
