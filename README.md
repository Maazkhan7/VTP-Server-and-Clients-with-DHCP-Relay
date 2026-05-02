<div align="center">

# VTP Server and Clients with Router-on-a-Stick and DHCP

![Lab](https://img.shields.io/badge/Lab-Cisco%20Packet%20Tracer-0A66C2)
![Level](https://img.shields.io/badge/Level-CCNA-1f6feb)
![Topic](https://img.shields.io/badge/Topic-VTP-2ea44f)

</div>

---

## Overview

VLANs are created once on the core switch, and VTP carries them to four client switches. A router provides the gateways, and a server gives out the addresses.

| Item | Detail |
|---|---|
| **Lab date** | 3 May 2026 |
| **VTP server** | CORE-SW |
| **VTP clients** | 4 switches in two arms |
| **VLANs** | 10 to 60 |
| **Gateway** | 2911 router, router-on-a-stick |
| **DHCP** | Central server |

## Topology

<p align="center">
  <img src="topology.png" alt="Topology" width="900">
</p>

## Verification

### Core VTP counters

CORE-SW: 22 summary and 13 subset advertisements sent, 0 errors.

![Core VTP counters](01-core-vtp-counters.png)

### Client VTP counters

A client switch: 7 summary advertisements received.

![Client VTP counters](02-client-vtp-counters.png)

### DHCP server pools

Pools for VLANs 10 to 60.

![DHCP server pools](03-dhcp-server-pools.png)

## Key Takeaways

- Subset advertisements carry the real VLAN list. The server sends them when something changes.
- VTP copies the VLANs, not the port assignments. Access ports are still configured by hand.
- Before adding an old switch, reset its VTP revision number. A higher number can delete your VLANs.

## Files

| File | Description |
|---|---|
| `VTP-Server-and-Clients-with-DHCP-Relay.pkt` | Packet Tracer lab file |
| `topology.png` | Network diagram |
| `01-core-vtp-counters.png` to `03-dhcp-server-pools.png` | Verification screenshots |

*Lab completed on 3 May 2026. Uploaded to GitHub in December 2026.*

---

<div align="center">

**Maaz Khan** · CCNA-Certified Network & NOC Engineer

[Portfolio](https://maazkhan7.github.io) · [More labs](https://github.com/Maazkhan7?tab=repositories)

</div>
