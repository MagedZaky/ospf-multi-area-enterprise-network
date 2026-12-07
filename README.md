# Multi-Area OSPF Enterprise Network

A Cisco Packet Tracer project demonstrating a multi-area enterprise network with route redistribution and VLAN-based LANs.

## Project files

- `OSPF_Project.pkt` — the Packet Tracer topology and saved device configurations.
- `OSPF_Project Complete Technical Report.docx` and `.pdf` — the technical report.
- `OSPF_Project – Technical Presentation#.pptx` — the project presentation.

## Design overview

- OSPF process 1 across five areas: Area 0 backbone, Area 1 normal, Area 2 stub, Area 3 totally stubby, and Area 4 NSSA.
- 12 Cisco 2911 routers, three multilayer switches, five Layer 2 switches, and eight PCs.
- EIGRP AS 100 and RIPv2 domains connected through route redistribution.
- Eight VLANs (10–80), with DHCP, HSRPv2, LACP EtherChannel, VTP, SSH, and Layer 2 protections.

## Open the topology

Open `OSPF_Project.pkt` in Cisco Packet Tracer 8.2 or a compatible version.

## Verification note

The accompanying report says the saved project does not include OSPF neighbor tables, routing tables, ping results, or traceroute results. It documents the saved configuration and expected behavior; it does not claim that runtime connectivity tests passed. Use the verification commands in the report to check the topology in Packet Tracer.

