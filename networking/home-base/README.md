<p align="center">
  <img src="../../assets/banners/architecture.webp" alt="UNSC Networking, UNSC Citadel" width="100%" />
</p>

# UNSC Citadel

[← Networking](../README.md) | [Architecture](../architecture/README.md) | [WAN](../wan/README.md)

UNSC Citadel is the non-UniFi lab in Maryland: the routed security boundary, high-speed fabric, compute, storage, and engineering environments. It shares Internet connectivity with [UNSC Sanctum](../sanctum/README.md), which owns the UniFi household edge and access network.

## Explore UNSC Citadel

<table>
<tr>
<td width="50%" valign="top">
<h3><a href="cerberus/README.md">Cerberus: Routing & BGP</a></h3>
<p>Palo Alto virtual routers, routing domains, and peerings.</p>
</td>
<td width="50%" valign="top">
<h3><a href="nexus/README.md">Nexus: VRF Fabric & BGP</a></h3>
<p>Service segmentation, VXLAN VNIs, and Cerberus peerings.</p>
</td>
</tr>
</table>

## Network Architecture

| Component | Role in the design |
| --- | --- |
| **UNSC-CORE-01** | MikroTik CRS326 bringing household and lab infrastructure together at a common aggregation point |
| **Cerberus** | PA-5220 providing lab virtual routers and inter-domain BGP exchange |
| **UNSC-BORDER-01** | Nexus 92160YC-X concentrating lab compute, storage, and firewall-facing traffic |
| **c4331-md01** | Catalyst SD-WAN edge for intersite connectivity and Hurricane Electric IPv6 transport |

## Why This Layout?

The MikroTik aggregation layer connects the lab to the shared edge. Household switching and Wi-Fi follow a separate distribution path and do not depend on the Nexus lab fabric.

Behind the shared aggregation layer, **Cerberus defines where the protected lab begins**. Its virtual routers handle production, personal, experimental, management, WAN, remote-access, and DN42 route exchange. [Security Architecture](../../security/README.md) explains the corresponding policy zones.

The Nexus provides the server/storage data plane. ESXi hosts connect at dual 10 GbE, while TrueNAS has dual 25 GbE links. **Core ↔ Border and Border ↔ Cerberus run at 40 GbE**, preserving port capacity and supporting concurrent storage and backup activity.

## Connected Infrastructure

UNSC Citadel hosts the vSphere compute and EVE-NG clusters, Alpha/TrueNAS storage, Janus/Hyper-V, Hornet backup and file services, and supporting identity, monitoring, and administration services.

[Explore Cerberus](cerberus/README.md) · [Security Architecture](../../security/README.md) · [Explore Nexus VRFs](nexus/README.md) · [View the overall topology](../../README.md#architecture) · [Homelab Projects](https://github.com/ksmoove21/homelab-projects)
