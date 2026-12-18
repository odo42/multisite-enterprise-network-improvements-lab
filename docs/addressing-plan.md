# Addressing plan

## Point-to-point links (/30)

| Network | Side A | Side B | DCE (clock rate 64000) |
|---|---|---|---|
| 10.59.0.0/30 | Lomme `s0/0/1` .2 | Roubaix `s0/0/0` .1 | Roubaix |
| 10.59.1.0/30 | Lomme `s0/1/0` .1 | Marc `s0/0/1` .2 | Lomme |
| 10.59.2.0/30 | Lomme `s0/0/0` .1 | Dunkerque `s0/0/1` .2 | Dunkerque |
| 10.59.3.0/30 | Roubaix `s0/0/1` .1 | Dunkerque `s0/0/0` .2 | Dunkerque |
| 10.59.4.0/30 | Marc `s0/0/0` .1 | Villeneuve `s0/0/1` .2 | Marc |
| 10.59.5.0/30 | L3-A `g1/0/1` .1 | L3-B `g1/0/1` .2 | none (Ethernet) |
| 10.59.59.0/30 | Lomme `g0/0` .1 | FAI `g0/0` .2 | none (Ethernet) |

## LANs

| Network | Gateway | Devices |
|---|---|---|
| 192.168.100.0/24 | Lomme `g0/1` .254 | TFTP server .1 |
| 209.161.47.0/24 | FAI `g0/1` .1 | Internet server .2 |
| 192.168.0.0/24 | Roubaix `g0/0` .254 | L3-B `g1/0/4` .1 |
| 192.168.150.0/24, 192.168.151.0/24 | Marc `g0/0`, `g0/1` .254 | SW-MB150 .150, SW-MB151 .151 |
| 192.168.200.0/24, 192.168.201.0/24 | Villeneuve `g0/0`, `g0/1` .254 | SW-VA200 .200, SW-VA201 .201 |

## VLANs and management (VLAN 1)

| Site | VLAN | Subnet | Gateway | VTP domain |
|---|---|---|---|---|
| Dunkerque | 10, 20, 30 | 192.168.10/20/30.0/24 | Dunkerque `g0/0.<vlan>` .254 | red.fr |
| Dunkerque | 1 (mgmt) | 1.1.1.0/24 | 1.1.1.254 (SW-D1 .1, SW-D2 .2, SW-D3 .3) | red.fr |
| Roubaix A | 40, 50, 60 | 192.168.40/50/60.0/24 | L3-A SVIs .254 | red.a.fr |
| Roubaix A | 1 (mgmt) | 3.3.3.0/24 | 3.3.3.254 (SW-A1 .2, SW-A2 .3) | red.a.fr |
| Roubaix B | 70, 80, 90 | 192.168.70/80/90.0/24 | L3-B SVIs .254 | red.b.fr |
| Roubaix B | 1 (mgmt) | 2.2.2.0/24 | 2.2.2.254 (SW-B1 .4, SW-B2 .1) | red.b.fr |

## Credentials (lab only)

SSH: `admin` / `mourad`. Privileged EXEC: `class`. VTP password: `red`.
