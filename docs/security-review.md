# Security and design review

Weaknesses of this lab design and the recommended improvements.

## Infrastructure and availability

| Weakness | Recommendation |
|---|---|
| Lomme is a single point of failure (NAT, DHCP, ACL, Internet) | Second router with HSRP/VRRP, roles split across devices |
| One ISP link and single serial links | Backup ISP with a floating default route |
| Static routes toward Marc and Villeneuve | Dynamic routing, or floating statics with IP SLA tracking |
| Centralized DHCP depends on the WAN | Local DHCP per site or a redundant server |
| Dunkerque uses router-on-a-stick | Multilayer switch for inter-VLAN routing |

## Switching

| Weakness | Recommendation |
|---|---|
| VTP: a higher revision can wipe VLANs, weak password | VTPv3 or transparent mode, strong password |
| No deliberate STP design | Rapid-PVST, fixed root bridge, BPDU guard, portfast |
| VLAN 1 used for management and as native VLAN | Dedicated management VLAN, unused native VLAN |
| Open unused ports, trunks allow all VLANs | Shut unused ports, port security, restrict allowed VLANs |
| No Layer 2 attack protection | DHCP snooping and Dynamic ARP Inspection |

## Security

| Weakness | Recommendation |
|---|---|
| Same credentials on every device | Unique strong passwords, AAA with TACACS+ or RADIUS |
| SSH reachable from any source | VTY `access-class` limited to a management subnet |
| NAT only, one ICMP ACL, no segmentation | Stateful firewall and least-privilege ACLs between VLANs |
| TFTP, EIGRP and serial links unauthenticated | SCP/SFTP, EIGRP key-chain authentication, PPP CHAP |

## Addressing and operations

| Weakness | Recommendation |
|---|---|
| 1.1.1.0, 2.2.2.0, 3.3.3.0 are public ranges used privately | Move to RFC 1918 space |
| No monitoring or logging | NTP, central syslog, SNMPv3 |
| Manual, inconsistent configuration | Templates, automated backups, documented addressing plan |

## Priorities

1. Credentials and management access
2. A real firewall policy instead of NAT alone
3. Redundancy at Lomme and for the remote sites
4. Layer 2 hardening
5. Authenticated routing and VTPv3
