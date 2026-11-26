# BGP and MPLS Lab Topologies

Author: Umer Farooq

Two GNS3/Dynamips-style lab topologies with full router configurations, IP address tables and diagrams.

| # | Topology | Focus | Folder |
|---|----------|-------|--------|
| 1 | MPLS + BGP, indirect iBGP neighbourship | OSPF + LDP core, PE/P roles, multi-AS eBGP | [`topology-1-mpls-bgp`]

## Topology 1 at a glance

![Topology 1](topology-1-mpls-bgp/images/MPLS.png)

- AS 200: R2 (PE) - R3 (P) - R4 (P) - R5 (PE), OSPF 10 area 0 with LDP.
- R2 and R5 peer iBGP over loopbacks; R3 and R4 run no BGP.
- AS 100 (R1), AS 300 (R6, R7, R8), AS 400 (R9) and AS 500 (R10) connect over eBGP.

## Repository layout

```
.
├── README.md
├── topology-1-mpls-bgp/
│   ├── README.md          # diagram, IP tables, routing design, verified output
│   ├── images/MPLS.png
│   └── configs/R1.cfg ... R10.cfg
```

## How to use

1. Build the topology in GNS3 (or similar) following the diagram and the interface tables.
2. Paste each `configs/Rx.cfg` into the matching router, or load it with `copy` or the lab's startup-config import.
3. Check the verification commands listed in each topology README.

## Status

| Topology | State |
|----------|-------|
| 1 | Built from configurations and outputs captured on the lab devices |

## License

Free to use for learning and lab practice.
