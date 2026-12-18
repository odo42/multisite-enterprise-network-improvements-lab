# Verification checklist

| Area | Command | Expected result | Done |
|---|---|---|---|
| Serial links | `show ip interface brief` | All serial interfaces up/up | [ ] |
| EIGRP | `show ip eigrp neighbors` | Neighbours on Lomme, Roubaix, Dunkerque and both L3 switches | [ ] |
| Static routing | `show ip route` on Marc/Villeneuve | Default route plus the static routes | [ ] |
| VTP | `show vtp status` | Correct domain, clients learned the VLANs | [ ] |
| Trunks | `show interfaces trunk` | Expected trunks, VLANs allowed | [ ] |
| EtherChannel | `show etherchannel summary` | Port-channels in `SU` state | [ ] |
| Inter-VLAN routing | ping each gateway from a PC | Replies from every SVI/subinterface | [ ] |
| DHCP | `show ip dhcp binding` | Leases for every PC subnet | [ ] |
| NAT | `show ip nat translations` | PC addresses translated to 10.59.59.1 | [ ] |
| Internet | ping `209.161.47.2` from a PC | Replies | [ ] |
| ACL | ping `192.168.100.1` from the Roubaix side | Denied, while TFTP still works | [ ] |
| SSH | `ssh -l admin <ip>` | Login with `admin` | [ ] |
