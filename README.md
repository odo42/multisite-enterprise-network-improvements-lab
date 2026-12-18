# Multi-Site Enterprise Network & Improvements Lab

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco-Packet%20Tracer-1BA0D7?logo=cisco&logoColor=white)
![EIGRP](https://img.shields.io/badge/Routing-EIGRP%20%2B%20Static-00599C)
![VLAN & VTP](https://img.shields.io/badge/Switching-VLAN%20%26%20VTP-007ACC)
![EtherChannel](https://img.shields.io/badge/L2-EtherChannel%20(LACP)-008080)
![DHCP](https://img.shields.io/badge/Services-DHCP%20%26%20Relay-2EA44F)
![NAT/PAT](https://img.shields.io/badge/Edge-NAT%20%2F%20PAT-6F42C1)
![ACL](https://img.shields.io/badge/Security-Extended%20ACLs-D73A49)
![SSH v2](https://img.shields.io/badge/Hardening-SSH%20v2-4B5563)

A five-site Cisco Packet Tracer lab connecting **Lomme**, **Roubaix**, **Dunkerque**, **Marc-en-Barœul**, and **Villeneuve-d'Ascq** to a simulated ISP (**FAI**). It pairs core routing and switching configs with a documented security review and hardening roadmap.

![Network topology](images/topology.png)

## Lab Scope

| Segment | Role | Key Technologies |
|---|---|---|
| **Lomme** | Core router, Internet edge | EIGRP AS 1, NAT/PAT, centralized DHCP (13 pools), ACL, TFTP backups |
| **Roubaix** | Campus distribution & access | 2× L3 switches, 4× access switches, VTP (`red.a.fr`, `red.b.fr`), SVIs |
| **Dunkerque** | Router-on-a-stick campus | VTP (`red.fr`), 802.1Q subinterfaces, 3× LACP EtherChannels |
| **Branches** | Marc-en-Barœul & Villeneuve-d'Ascq | Static routing, `redistribute static`, DHCP relay (`ip helper-address`) |
| **FAI** | Simulated ISP & Internet host | NAT outside boundary (`209.161.47.2/24`) |

- **Security baseline:** SSH v2, local secret credentials, passive routing interfaces on user LANs, and an outbound extended ACL on Lomme `g0/1` blocking ICMP from the Roubaix side to the TFTP LAN (`192.168.100.0/24`).
- **Addressing highlights:** `10.59.x.0/30` WAN links, `192.168.10-100.0/24` core/VLAN subnets, `192.168.150/151/200/201.0/24` branches, and `1.1.1.0/24`, `2.2.2.0/24`, `3.3.3.0/24` lab switch-management ranges (full map in [`docs/addressing-plan.md`](docs/addressing-plan.md)).
- **Notable trade-offs:** Branches use static routing intentionally for contrast; Dunkerque PCs use VLANs 10/20/30 (avoiding a VLAN 40 clash with Roubaix); serial links follow the diagram labels (`s0/0/1` to Roubaix, `s0/0/0` to Dunkerque).

## Repository Layout

```text
├── topology/          # topology.pkt Packet Tracer file
├── configs/           # router and switch IOS configurations
├── images/            # topology diagrams
└── docs/              # addressing-plan, build-guide, verification, security-review
```

## Quick Start

1. Cable the topology per [`docs/build-guide.md`](docs/build-guide.md) (Cisco 2911, 2960, and 3650 models).
2. Apply `configs/` in order: routers → VTP servers (`SW-A1`, `SW-B1`, `SW-D1`) → remaining switches.
3. Verify TFTP (`192.168.100.1/24`), Internet server (`209.161.47.2/24`), DHCP leases, and [`docs/verification.md`](docs/verification.md).

> Lab-only credentials: SSH `admin` / `mourad`, enable `class`.

## Infrastructure Improvements & Recommendations

Summarized from [`docs/security-review.md`](docs/security-review.md), which documents the current lab design gaps and how to evolve this topology toward a production-ready enterprise network:

### Remediation Roadmap (by Priority)

1. **Credentials and management access** — Unique strong passwords, AAA with TACACS+/RADIUS, and VTY `access-class` limited to a dedicated management subnet.
2. **A real firewall policy instead of NAT alone** — Replace NAT + single ICMP ACL with a stateful firewall and least-privilege inter-VLAN ACLs.
3. **Redundancy at Lomme and for the remote sites** — Second router with HSRP/VRRP, backup ISP with a floating default route, dynamic routing (or floating statics) for branches, and local/redundant DHCP.
4. **Layer 2 hardening** — Rapid-PVST (fixed root bridge, BPDU guard, PortFast), dedicated management VLAN + unused native VLAN, port security, restricted trunks, DHCP snooping.
5. **Authenticated routing and VTPv3** — EIGRP key-chain authentication, SCP/SFTP instead of TFTP, and VTPv3 or transparent mode with a strong password.

### Key Areas Covered

| Category | Current Gaps | Recommended Upgrades |
|---|---|---|
| **Infrastructure & Availability** | Single point of failure at Lomme; single ISP/serial links; static branch routes; WAN-dependent DHCP; router-on-a-stick at Dunkerque. | Dual routers (HSRP/VRRP) with split roles, backup ISP with floating default route, dynamic routing or floating statics, local/redundant DHCP, multilayer switch at Dunkerque. |
| **Switching** | VTP revision/password risks; no deliberate STP design; VLAN 1 used for management & native VLAN; open unused ports & unrestricted trunks; no L2 spoofing defense. | VTPv3 or transparent mode, Rapid-PVST (fixed root bridge, BPDU guard, PortFast), dedicated management & unused native VLAN, shut unused ports, port security, trunk VLAN pruning, DHCP snooping. |
| **Security** | Shared credentials; unrestricted SSH sources; NAT + single ICMP ACL only; unauthenticated TFTP, EIGRP, and serial links. | Unique strong passwords + AAA (TACACS+/RADIUS), VTY `access-class`, stateful firewall & least-privilege inter-VLAN ACLs, SCP/SFTP, EIGRP key-chain auth. |
| **Addressing & Operations** | Public IP ranges (`1.1.1.0`, `2.2.2.0`, `3.3.3.0`) used privately; no monitoring/logging; manual inconsistent configs. | Re-address management to RFC 1918 space, deploy NTP + central Syslog + SNMPv3, and standardize with config templates, automated backups, and an updated addressing plan. |
