# Topology 1: MPLS + BGP (Indirect iBGP Neighbourship)

Author: Umer Farooq

AS 200 runs an MPLS core (OSPF + LDP) with two PE routers (R2, R5) and two P routers (R3, R4).
R2 and R5 form an **indirect (multi-hop) iBGP session** over their loopbacks. The P routers carry **no BGP**: they forward labelled traffic only. AS 100, AS 300, AS 400 and AS 500 are connected over eBGP.

![Topology 1](images/MPLS.png)

## Diagram (renders on GitHub)

```mermaid
graph LR
  subgraph AS100["AS 100"]
    R1["R1<br/>Lo1 1.1.1.1/24"]
  end
  subgraph AS200["AS 200 - MPLS core (OSPF 10 area 0 + LDP)"]
    R2["R2 (PE)<br/>Lo1 2.2.2.2/24"]
    R3["R3 (P)<br/>Lo1 3.3.3.3/24"]
    R4["R4 (P)<br/>Lo1 4.4.4.4/24"]
    R5["R5 (PE)<br/>Lo1 5.5.5.5/24"]
  end
  subgraph AS300["AS 300"]
    R6["R6<br/>Lo1 6.6.6.6/24<br/>Lo2 60.60.60.60/24"]
    R7["R7"]
    R8["R8"]
  end
  subgraph AS400["AS 400"]
    R9["R9<br/>Lo1 9.9.9.9/24"]
  end
  subgraph AS500["AS 500"]
    R10["R10<br/>Lo1 10.10.10.10/24"]
  end
  R1 ---|"192.168.12.0/24 eBGP"| R2
  R2 ---|"192.168.23.0/24"| R3
  R3 ---|"192.168.34.0/24"| R4
  R4 ---|"192.168.45.0/24"| R5
  R5 ---|"192.168.56.0/24 eBGP"| R6
  R6 ---|"192.168.67.0/24 iBGP"| R7
  R6 ---|"192.168.68.0/24 iBGP"| R8
  R7 ---|"192.168.78.0/24 iBGP"| R8
  R7 ---|"192.168.79.0/24 eBGP"| R9
  R7 ---|"192.168.107.0/24 eBGP"| R10
  R8 ---|"192.168.108.0/24 eBGP"| R10
  R9 ---|"192.168.109.0/24 eBGP"| R10
```

## Router / Interface / IP mapping

| Router | AS  | Role | Interface | IP address | Connected to |
|--------|-----|------|-----------|------------|--------------|
| R1  | 100 | Customer | Loopback1 | 1.1.1.1/24 | (advertised in BGP) |
|     |     |          | Fa0/0 | 192.168.12.1/24 | R2 Fa0/0 |
| R2  | 200 | PE | Loopback1 | 2.2.2.2/24 | (OSPF, iBGP source) |
|     |     |    | Fa0/0 | 192.168.12.2/24 | R1 Fa0/0 |
|     |     |    | Fa1/0 | 192.168.23.2/24 | R3 Fa0/0 |
| R3  | 200 | P  | Loopback1 | 3.3.3.3/24 | (OSPF) |
|     |     |    | Fa0/0 | 192.168.23.3/24 | R2 Fa1/0 |
|     |     |    | Fa1/0 | 192.168.34.3/24 | R4 Fa0/0 |
| R4  | 200 | P  | Loopback1 | 4.4.4.4/24 | (OSPF) |
|     |     |    | Fa0/0 | 192.168.34.4/24 | R3 Fa1/0 |
|     |     |    | Fa1/0 | 192.168.45.4/24 | R5 Fa0/0 |
| R5  | 200 | PE | Loopback1 | 5.5.5.5/24 | (OSPF, iBGP source) |
|     |     |    | Fa0/0 | 192.168.45.5/24 | R4 Fa1/0 |
|     |     |    | Fa1/0 | 192.168.56.5/24 | R6 Fa0/0 |
| R6  | 300 | Border | Loopback1 | 6.6.6.6/24 | (advertised in BGP) |
|     |     |        | Loopback2 | 60.60.60.60/24 | (advertised in BGP) |
|     |     |        | Fa0/0 | 192.168.56.6/24 | R5 Fa1/0 |
|     |     |        | Fa1/0 | 192.168.67.6/24 | R7 Fa0/0 |
|     |     |        | Fa1/1 | 192.168.68.6/24 | R8 Fa0/0 |
| R7  | 300 | Border | Fa0/0 | 192.168.67.7/24 | R6 Fa1/0 |
|     |     |        | Fa1/0 | 192.168.79.7/24 | R9 Fa0/0 |
|     |     |        | Fa1/1 | 192.168.78.7/24 | R8 Fa1/1 |
|     |     |        | Fa2/0 | 192.168.107.7/24 | R10 Fa1/1 |
| R8  | 300 | Border | Fa0/0 | 192.168.68.8/24 | R6 Fa1/1 |
|     |     |        | Fa1/0 | 192.168.108.8/24 | R10 Fa0/0 |
|     |     |        | Fa1/1 | 192.168.78.8/24 | R7 Fa1/1 |
| R9  | 400 | Customer | Loopback1 | 9.9.9.9/24 | (advertised in BGP) |
|     |     |          | Fa0/0 | 192.168.79.9/24 | R7 Fa1/0 |
|     |     |          | Fa1/0 | 192.168.109.9/24 | R10 Fa1/0 |
| R10 | 500 | Customer | Loopback1 | 10.10.10.10/24 | (advertised in BGP) |
|     |     |          | Fa0/0 | 192.168.108.10/24 | R8 Fa1/0 |
|     |     |          | Fa1/0 | 192.168.109.10/24 | R9 Fa1/0 |
|     |     |          | Fa1/1 | 192.168.107.10/24 | R7 Fa2/0 |

## Link subnets

| Subnet | Endpoints | Protocol |
|--------|-----------|----------|
| 192.168.12.0/24  | R1 .1 - R2 .2   | eBGP (100-200) |
| 192.168.23.0/24  | R2 .2 - R3 .3   | OSPF / LDP |
| 192.168.34.0/24  | R3 .3 - R4 .4   | OSPF / LDP |
| 192.168.45.0/24  | R4 .4 - R5 .5   | OSPF / LDP |
| 192.168.56.0/24  | R5 .5 - R6 .6   | eBGP (200-300) |
| 192.168.67.0/24  | R6 .6 - R7 .7   | iBGP (300) |
| 192.168.68.0/24  | R6 .6 - R8 .8   | iBGP (300) |
| 192.168.78.0/24  | R7 .7 - R8 .8   | iBGP (300) |
| 192.168.79.0/24  | R7 .7 - R9 .9   | eBGP (300-400) |
| 192.168.107.0/24 | R7 .7 - R10 .10 | eBGP (300-500) |
| 192.168.108.0/24 | R8 .8 - R10 .10 | eBGP (300-500) |
| 192.168.109.0/24 | R9 .9 - R10 .10 | eBGP (400-500) |

## Routing design

| Domain | Protocol | Details |
|--------|----------|---------|
| AS 200 core | OSPF 10, area 0 | Router IDs `x.x.x.10` (R2=2.2.2.10 ... R5=5.5.5.10); `mpls ldp autoconfig` under OSPF |
| AS 200 label distribution | LDP | `mpls label protocol ldp`; enabled on all core interfaces by OSPF autoconfig |
| AS 200 iBGP | R2 <-> R5 | Peered on Loopback1 (`update-source`), `next-hop-self` on both PEs |
| AS 300 iBGP | R6, R7, R8 | Full mesh over directly connected links, `next-hop-self` |
| eBGP | all AS borders | Peered on directly connected interface addresses |

## BGP advertisements

| Router | Originates |
|--------|------------|
| R1  | 1.1.1.0/24 |
| R6  | 6.6.6.0/24, 60.60.60.0/24 |
| R9  | 9.9.9.0/24 |
| R10 | 10.10.10.0/24 |

## Verified output (captured from the lab)

R1 BGP table:

```
   Network          Next Hop            Metric LocPrf Weight Path
*> 1.1.1.0/24       0.0.0.0                  0         32768 i
*> 6.6.6.0/24       192.168.12.2                           0 200 300 i
*> 9.9.9.0/24       192.168.12.2                           0 200 300 400 i
*> 10.10.10.0/24    192.168.12.2                           0 200 300 500 i
*> 60.60.60.0/24    192.168.12.2                           0 200 300 i
```

R2 LFIB (labels toward R5's loopback via P routers):

```
Local      Outgoing   Prefix           Bytes Label   Outgoing   Next Hop
Label      Label      or Tunnel Id     Switched      interface
16         No Label   3.3.3.3/32       0             Fa1/0      192.168.23.3
17         17         4.4.4.4/32       0             Fa1/0      192.168.23.3
18         18         5.5.5.5/32       0             Fa1/0      192.168.23.3
19         Pop Label  192.168.34.0/24  0             Fa1/0      192.168.23.3
20         19         192.168.45.0/24  0             Fa1/0      192.168.23.3
```

`show ip bgp` on R3 returns `% BGP not active`, confirming the P routers do not run BGP.

## Useful verification commands

```
show ip bgp summary
show ip bgp
show ip ospf neighbor
show ip ospf database
show mpls ldp neighbor
show mpls forwarding-table
traceroute 6.6.6.6 source 1.1.1.1
```

## Notes

- Loopbacks use /24 masks, so OSPF advertises them as /32 host routes (the mask on the interface differs from the advertised one). The `network` statements use `0.0.0.255` wildcards to match.
- R7 and R8 have no loopback, so their BGP router IDs come from the highest interface IP.
- R6, R7, R8 do not run MPLS (`show mpls forwarding-table` reports MPLS not enabled), which is expected.
- Configs in `configs/` are trimmed to the relevant lines; unused interfaces (shutdown) and default lines are removed.
