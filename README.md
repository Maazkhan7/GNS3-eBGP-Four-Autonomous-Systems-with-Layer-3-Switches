<div align="center">

# GNS3: eBGP Between Four Autonomous Systems

![Lab](https://img.shields.io/badge/Lab-GNS3-0A66C2)
![Level](https://img.shields.io/badge/Level-CCNA-1f6feb)
![Topic](https://img.shields.io/badge/Topic-GNS3-2ea44f)

</div>

---

## Overview

My first BGP lab. Two routers and two layer 3 switches, and each one is its own autonomous system. BGP is the only routing protocol from PC to PC.

| Item | Detail |
|---|---|
| **Lab date** | 30 April 2026 |
| **SW-1** | AS 400: 200.100.100.0/24 and 200.100.150.0/24 |
| **R1** | AS 110 |
| **R2** | AS 120 |
| **SW-2** | AS 130: 192.168.3.0/24 and 192.168.4.0/24 |
| **Management** | SSH |

## Topology

<p align="center">
  <img src="topology.png" alt="Topology" width="900">
</p>

## Key Configuration

```cisco
! R2
router bgp 120
 network 1.1.1.0
 network 20.1.1.0
 neighbor 1.1.1.2 remote-as 110
 neighbor 20.1.1.2 remote-as 130
 no auto-summary
```

## Verification

### R2 BGP routes

Four BGP routes with administrative distance 20, the value for eBGP.

![R2 BGP routes](01-r2-bgp-routes.png)

### Ping end to end

PC1 reaches 192.168.3.2 across four autonomous systems. TTL 60 means four routers.

![Ping end to end](02-ping-end-to-end.png)

> 📝 **Note:** The diagram shows the link R2 to SW-2 as 30.1.1.0, but the saved configuration and the output use 20.1.1.0. The configuration files are correct.

## Key Takeaways

- eBGP routes have distance 20, so they win against OSPF (110) and RIP (120).
- BGP neighbors are always configured by hand on both sides.
- A `network` statement works only if the exact route is already in the routing table. For subnets like 1.1.1.0/24, add the mask.

## Files

| File | Description |
|---|---|
| `gns3-project.gns3` | GNS3 project file |
| `configs/R1.cfg` | Saved router configuration, passwords removed |
| `configs/R2.cfg` | Saved router configuration, passwords removed |
| `topology.png` | Network diagram |
| `01-r2-bgp-routes.png` to `02-ping-end-to-end.png` | Verification screenshots |

*Lab completed on 30 April 2026. Uploaded to GitHub in December 2026.*

---

<div align="center">

**Maaz Khan** · CCNA-Certified Network & NOC Engineer

[Portfolio](https://maazkhan7.github.io) · [More labs](https://github.com/Maazkhan7?tab=repositories)

</div>
