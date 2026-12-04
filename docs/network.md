# Network: physical links, bonding, VLANs, routing

All values below come from the running lab (`configs/<host>/network.txt`).

## Physical cabling (GNS3)

GNS3 adapter `eN` = `ens(N+3)` inside the AlmaLinux VM.

| Device | GNS3 port | VM interface | Connected to | Role |
|---|---|---|---|---|
| router1 | e0 / e1 | ens3 / ens4 | Switch1 e0 / Switch2 e0 | bond0 |
| | e2 | ens5 | Cloud1 (tap0) | uplink 10.10.10.2/24 |
| | e3 | ens6 | Cloud2 (tap1) | uplink 172.16.1.2/24 |
| router2 | e0 / e1 | ens3 / ens4 | Switch1 e1 / Switch2 e1 | bond0 (towards router1 + DMZ) |
| | e2 / e3 | ens5 / ens6 | Switch3 e0 / Switch4 e0 | bond1 (users + servers) |
| | e4 | ens7 | Switch5 e0 | OOB management 10.0.5.1/30 |
| jumphost1 | e0 / e1 | ens3 / ens4 | Switch1 e2 / Switch2 e2 | bond0 |
| server1 | e0 / e1 | ens3 / ens4 | Switch3 e2 / Switch4 e2 | bond0 |
| | e2 | ens5 | Switch5 e1 | OOB management 10.0.5.2/30 |
| user1 | e0 / e1 | ens3 / ens4 | Switch3 e1 / Switch4 e1 | bond0 |
| Switch1 ↔ Switch2 | e7 | | | inter-switch link |
| Switch3 ↔ Switch4 | e7 | | | inter-switch link |

The inter-switch links are what make active-backup work with two independent switches: after a failover the gratuitous ARP reaches both switches, so both MAC tables are updated.

## Bonding

| Host | Bond | Slaves | Options |
|---|---|---|---|
| router1 | bond0 | ens3, ens4 | mode=active-backup, miimon=100 |
| router2 | bond0 | ens3, ens4 | mode=active-backup, miimon=100 |
| router2 | bond1 | ens5, ens6 | mode=active-backup, miimon=100 |
| jumphost1 | bond0 | ens3, ens4 | mode=active-backup, miimon=100 |
| server1 | bond0 | ens3, ens4 | mode=active-backup |
| user1 | bond0 | ens3, ens4 | mode=active-backup, miimon=100 |

Why active-backup and not 802.3ad (LACP): the GNS3 built-in switch is a simple L2 bridge without LACP. Active-backup needs nothing from the switch. Balance-rr / balance-xor were rejected because they need static EtherChannel on the switch and can reorder TCP packets.

## VLAN sub-interfaces

| Host | Parent | Sub-interface | VLAN | Address |
|---|---|---|---|---|
| router1 | bond0 | bond0.10 | 10 | 10.0.10.1/30 |
| router1 | bond0 | bond0.2 | 2 | 10.0.2.1/29 |
| router2 | bond0 | bond0.10 | 10 | 10.0.10.2/30 |
| router2 | bond0 | bond0.2 | 2 | 10.0.2.3/29 |
| router2 | bond1 | bond1.3 | 3 | 10.0.3.1/24 |
| router2 | bond1 | bond1.4 | 4 | 10.0.4.1/24 |
| jumphost1 | bond0 | bond0.2 | 2 | 10.0.2.2/29 |
| server1 | bond0 | bond0.4 | 4 | 10.0.4.101/24 |
| user1 | bond0 | bond0.3 | 3 | 10.0.3.101/24 |

The third octet matches the VLAN ID, which makes troubleshooting easier.

## Routing

| Host | Routes |
|---|---|
| router1 | default via 10.10.10.1 (ens5, metric 100), backup default via 172.16.1.1 (ens6, metric 101); `10.0.0.0/8 via 10.0.10.2` |
| router2 | default via 10.0.10.1 (bond0.10, metric 50); connected VLANs 2, 3, 4, 10 and 10.0.5.0/30 |
| jumphost1 | default via 10.0.2.1 (router1); `10.0.0.0/8 via 10.0.2.3` (router2) |
| server1 | main: default via 10.0.4.1; `10.0.3.0/24` and `10.0.10.0/24` via 10.0.5.1 (management path to user1 / router1) |
| | rule `from 10.0.5.2 lookup 205` → `10.0.0.0/8 via 10.0.5.1 dev ens5` |
| | rule `from 10.0.4.101 lookup 204` → `default via 10.0.4.1 dev bond0.4` |
| user1 | default via 10.0.3.1 |

### Policy-based routing on server1

server1 has a production address (10.0.4.101) and a management address (10.0.5.2). Without PBR a reply to an SSH session that came in on the management interface would follow the main default route and leave through the production interface; router2 would then drop it as asymmetric. The two `ip rule`s pin each source address to its own routing table, so traffic always returns the way it came.

```bash
ip rule
# 100: from 10.0.5.2 lookup 205 proto static
# 100: from 10.0.4.101 lookup 204 proto static
ip route show table 205
# 10.0.0.0/8 via 10.0.5.1 dev ens5 proto static metric 600
```

### NAT

router1 masquerades everything leaving the `external` zone (NAPT), and has one DNAT rule: `17777/tcp → 10.0.2.2:22`. DNS on all hosts: 1.1.1.1, 8.8.8.8.
