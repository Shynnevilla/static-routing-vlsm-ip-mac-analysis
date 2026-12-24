# Static Routing, VLSM & IP/MAC Analysis

A Cisco Packet Tracer networking lab that designs and configures a small corporate network, then traces how IPv4 and Ethernet addressing behave across switches and routers.

## Project scope

- Plan seven subnets from a `/24` address block using VLSM.
- Build a topology with three routers, department/server LANs, and two point-to-point links.
- Configure interface addressing and static routes (no dynamic routing and no default routes).
- Configure DHCP with relay agents, DNS, and a web server.
- Use Packet Tracer Simulation mode to inspect IP addresses, MAC addresses, ARP, and TTL at each hop.

## Requirements

- Cisco Packet Tracer 8.2 or later.
- Address block: `192.168.XX.0/24`, where `XX` is calculated from the group members' student IDs. Replace `XX` consistently in the design and service records.

## Deliverables

The lab brief requires a finished Packet Tracer file, router configurations, and a report. Add the completed artifacts here as they are produced:

```text
Config/
  Lab.pkt
  R1.txt
  R2.txt
  R3.txt
Report.pdf
```

See [`docs/project-brief.pdf`](docs/project-brief.pdf) for the original assignment and its detailed requirements.