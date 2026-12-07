# Multi-Area OSPF Enterprise Network

A Cisco Packet Tracer lab demonstrating a multi-area enterprise network with OSPF, route redistribution, VLAN-based LANs, and supporting technical documentation.

## At a glance

| Item | Details |
|---|---|
| Simulation | [`OSPF_Project.pkt`](./OSPF_Project.pkt) |
| Technical report | [PDF report](./OSPF_Project%20Complete%20Technical%20Report.pdf) |
| Presentation | [Technical presentation](./OSPF_Project%20%E2%80%93%20Technical%20Presentation%23.pptx) |
| Packet Tracer version stated by the project | 8.2 or compatible |

## Design overview

- **Routing:** OSPF process 1 across five areas: Area 0 backbone, Area 1 normal, Area 2 stub, Area 3 totally stubby, and Area 4 NSSA.
- **Redistribution:** EIGRP AS 100 and RIPv2 domains are connected through route redistribution.
- **Devices:** 12 Cisco 2911 routers, three multilayer switches, five Layer 2 switches, and eight PCs.
- **LAN services and resilience:** eight VLANs (10–80), DHCP, HSRPv2, LACP EtherChannel, VTP, SSH, and Layer 2 protections.

## Files

| File | Purpose |
|---|---|
| `OSPF_Project.pkt` | Packet Tracer topology and saved device configuration |
| `OSPF_Project Complete Technical Report.pdf` | Design report and verification guidance |
| `OSPF_Project – Technical Presentation#.pptx` | Project presentation |

The repository currently includes the report as a PDF; there is no DOCX copy in the project files.

## Open the lab

1. Install Cisco Packet Tracer 8.2 or a compatible release.
2. Download or clone this repository.
3. Open `OSPF_Project.pkt` in Packet Tracer.
4. Use the report and presentation alongside the simulation when reviewing the topology and configuration.

## Verification status

The report documents the saved configuration and expected behavior, but the repository does not include captured OSPF neighbor tables, routing tables, ping results, or traceroute results. Treat runtime connectivity as unverified until you run the checks in Packet Tracer.

Useful checks include inspecting OSPF neighbors and routes, then testing reachability between the relevant LANs. The report contains the project-specific verification commands and expected behavior.

No license file is currently included. Add a license if you want to state explicit reuse terms.