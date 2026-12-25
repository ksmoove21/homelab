# UNSC Homelab

UNSC is my multi-site infrastructure homelab, built around systems, storage, networking, and virtualization. It brings together enterprise hardware, virtualized platforms, and cloud services for hands-on engineering and experimentation.

## Recent Engineering Highlights · October–December 2026

- **[UNSC FleetNET](https://github.com/ksmoove21/unsc-fleetnet):** Built out an independently routed, multi-site network with two Internet borders and dual-homed branches. Moved internal BGP sessions to loopbacks and verified that branch traffic could detour through the other border during a tunnel failure.
- **[CrowdSec on FleetNET](security/threat-intelligence/README.md):** Extended centralized threat decisions to selected MikroTik border routers so matching Internet traffic can be blocked before it enters branch tunnels. Site firewalls still control which services are published.
- **Technotron public DNS:** Brought up an Internet-facing DNS service as part of the homelab’s public-service infrastructure.
- **Graylog network visibility:** Integrated NetFlow from four FleetNET routers and built a traffic dashboard to investigate flows across the borders and branches.

## The Lab

<p align="center">
  <img src="assets/unsc-rack.jpg" alt="UNSC Homelab Rack" width="450" />
</p>

## Architecture

```mermaid
%%{init: {'theme':'dark','themeVariables': {'background':'#111113','primaryColor':'#19191c','primaryTextColor':'#f3e7e8','primaryBorderColor':'#d77b85','lineColor':'#d77b85','clusterBkg':'#121215','clusterBorder':'#ae626b'}}}%%
flowchart TB
    X(["Xfinity"])
    T(["T-Mobile"])

    subgraph HOME["MARYLAND"]
        subgraph SANCTUM["UNSC SANCTUM"]
            EDGE["UNSC-SANCTUM-EDGE"]
        end
        direction TB
        subgraph CITADEL["UNSC CITADEL"]
        CORE["UNSC-CORE-01"]
        CER["Cerberus"]
        BORDER["UNSC-BORDER-01"]
        MD["c4331-md01"]

        subgraph LAB["COMPUTE & SERVICES"]
            direction LR
            COMPUTE["Mercury · Neptune · Uranus"]
            EVE["Earth · Jupiter · Mars<br/>Reach · Titan · Venus"]
            ALPHA["Alpha"]
            JANUS["Janus · Hornet"]
        end

        CORE --> CER
        CORE <-. "40 GbE" .-> BORDER
        CER <-->|"40 GbE"| BORDER
        BORDER --- COMPUTE
        BORDER --- EVE
        BORDER --- ALPHA
        BORDER --- JANUS
        CER --- MD
        end
        EDGE --> CORE
    end

    subgraph CYBER["CYBERTRON"]
        direction TB
        NY["C8000V-NY01"]
        CHIM["Chimera"]
        ESXI["Cybertron"]
        NY --- CHIM
        CHIM --- ESXI
    end

    subgraph NJ["VULTR NEW JERSEY"]
        direction TB
        NJEDGE["C8000V-NJ01"]
        DN42["UNSC-DN42-EDGE02"]
        CS["CrowdSec"]
        DASH["Dashy"]
        FIT["fitgibbon"]
        NJEDGE --- DN42
    end

    FABRIC(["SD-WAN"])
    X --> EDGE
    T -.-> EDGE
    MD --- FABRIC
    NY --- FABRIC
    NJEDGE --- FABRIC

    classDef device fill:#19191c,stroke:#d77b85,color:#f3e7e8,stroke-width:1.5px
    classDef security fill:#2b1a20,stroke:#ff929d,color:#fff3f4,stroke-width:2px
    classDef service fill:#211c29,stroke:#b991d5,color:#f3e7f7,stroke-width:1.3px
    class X,T,EDGE,CORE,BORDER,MD,COMPUTE,EVE,ALPHA,JANUS,NY,ESXI,NJEDGE,DN42,FABRIC device
    class CER,CHIM security
    class CS,DASH,FIT service
    style HOME fill:#111113,stroke:#ae626b,color:#f3e7e8
    style LAB fill:#161619,stroke:#77717f,color:#f3e7e8
    style CYBER fill:#111113,stroke:#ae626b,color:#f3e7e8
    style NJ fill:#111113,stroke:#ae626b,color:#f3e7e8
```

*Core to Border and Border to Cerberus are 40 GbE physical links. Cerberus is the routed security boundary for protected lab networks.*

## Explore the Infrastructure

[UNSC Sanctum](networking/sanctum/README.md) · [UNSC Citadel](networking/home-base/README.md)

<table>
  <tr>
    <td valign="top" width="50%">
      <h3><a href="networking/README.md">Networking</a></h3>
      <p>Routing · Switching · SD-WAN · Inter-Site Connectivity</p>
    </td>
    <td valign="top" width="50%">
      <h3><a href="security/README.md">Security</a></h3>
      <p>Segmentation · Firewall Policy · IPS · CrowdSec</p>
    </td>
  </tr>
</table>

## Hardware & Platforms

| Category | Platforms |
| --- | --- |
| Networking | Cisco Nexus, Cisco ISR/C8000V, MikroTik, UniFi |
| Security | Palo Alto PA-5220, VM-Series |
| Compute | Dell PowerEdge, Cisco UCS |
| Virtualization | VMware vSphere, Microsoft Hyper-V, EVE-NG |
| Storage | TrueNAS SCALE, QNAP, Windows Storage Spaces |

## Services

| Area | Services |
| --- | --- |
| Identity & Access | Active Directory, DNS, PKI, Windows NPS |
| File & Storage | Windows File Server (DFS), NFS, iSCSI, FileZilla FTP Server |
| Backup & Configuration | Veeam, Luminous (configuration backup) |
| Networking & Labs | Catalyst SD-WAN, Nexus Dashboard, EVE-NG, UniFi Network Optimizer |
| Monitoring & Security | CrowdSec, LibreNMS, Graylog, sexygraph |
| Applications & Communications | Plex, Dashy, IIS SMTP Relay, Cisco Unified Communications Manager 14 (internal VoIP) |

## Related Projects

- [Homelab Projects Directory](https://github.com/ksmoove21/homelab-projects)
- [EVE-NG Automation](https://github.com/ksmoove21/eve-ng-automation)
- [UNSC DN42](https://github.com/ksmoove21/unsc-dn42)
