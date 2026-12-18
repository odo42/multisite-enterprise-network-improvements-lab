# Build guide

## 1. Devices and modules

| Device | Model | Notes |
|---|---|---|
| Routers | Cisco 2911 | Power off before inserting HWIC-2T modules. Lomme needs two, other serial routers one |
| L2 switches | Cisco 2960 | |
| L3 switches (L3-A, L3-B) | Cisco 3650-24PS | Add the power supply first |

## 2. Cabling

Follow `images/topology.jpg`. Router-to-router and router-to-host links use crossover cables, router-to-switch and switch-to-host links use straight-through, serial links use DCE/DTE cables (DCE end listed in the addressing plan).

## 3. Configuration order

1. Routers: FAI, Roubaix, Dunkerque, Marc, Villeneuve, Lomme.
2. VTP servers first: SW-A1, SW-B1, SW-D1.
3. L3 switches and the remaining VTP clients.
4. Servers: TFTP `192.168.100.1/24` gw `.254`, Internet server `209.161.47.2/24` gw `.1`.
5. PCs: set to DHCP last.

## 4. Save and back up

`write memory` on every device, then `copy running-config tftp` to `192.168.100.1`.
