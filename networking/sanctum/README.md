<p align="center">
  <img src="../../assets/banners/architecture.webp" alt="UNSC Sanctum network architecture" width="100%" />
</p>

# UNSC Sanctum

[← Networking](../README.md) | [UNSC Citadel](../home-base/README.md) | [UniFi Edge Security](../../security/udm-se/README.md)

UNSC Sanctum is the UniFi side of the Maryland deployment: the household Internet edge, residential switching and Wi-Fi, and local firewall zones. [UNSC Citadel](../home-base/README.md) is the separate non-UniFi lab. The two share an Internet edge, not a single security boundary.

## UniFi Architecture

| Layer | Role |
| --- | --- |
| **Gateway** | The Dream Machine SE provides Internet access, household DHCP and DNS, UniFi Network, and edge firewall policy. Xfinity and T-Mobile provide the two WAN paths. |
| **Distribution and access** | UniFi switches and access points serve the household's wired and wireless clients. Residential distribution bypasses the Nexus, so a Citadel fabric outage need not take household networking down. |
| **Lab handoff** | The UDM has a DMZ and routed handoffs to Citadel. Cerberus handles detailed lab routing and security policy; the UDM enforces its own edge zones. |

## Firewall Zones

![UNSC Sanctum UniFi UDM zone map](udm-zone-map.svg)

Household clients, IoT devices, infrastructure management, and VPN access are separated into distinct zones. The UDM treats traffic addressed to its own services as Gateway traffic. BlueLine, GreenLine, and RedLine represent lab-facing domains at the UniFi edge, not copies of the Citadel policy matrix.

The local web-console test confirmed that it was unreachable from household Wi-Fi without the management VPN and reachable over WireGuard. This describes the tested web access path, not a claim that the rule blocks unrelated gateway services.
