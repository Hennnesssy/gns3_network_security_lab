# Secure, fault-tolerant network lab with Wazuh SIEM (GNS3 + AlmaLinux)

A small enterprise network built from scratch in GNS3, where **every router, server and workstation is an AlmaLinux 9.6 VM** configured by hand from the command line (`nmcli`, `firewalld`, `rsyslog`, `sshd`). It has redundant links (bonding), VLAN segmentation, zone-based firewalling, an SSH bastion host, an out-of-band management network, and a **Wazuh SIEM** that collects logs from every node and detects attacks mapped to MITRE ATT&CK.

This was my engineering diploma project (Akademia Bialska, Computer Science, 2026). All configuration files in [`configs/`](configs/) were exported from the running lab, not written for this README.

| | |
|---|---|
| **Platform** | GNS3, QEMU/KVM, 5 × AlmaLinux 9.6 VMs, 5 GNS3 Ethernet switches |
| **Networking** | Bonding (active-backup), 802.1Q VLANs, static routing, NAT/masquerade, DNAT, policy-based routing |
| **Security** | firewalld zones + policies + rich rules + ipsets, SSH keys only, bastion host with `ProxyJump`, OOB management |
| **Monitoring** | Wazuh 4.14 all-in-one (manager, indexer, dashboard), 2 agents, agentless syslog from both routers |

The lab covers two areas: the **network** (bonding, VLANs, static and policy-based routing, firewalld zones and policies, a bastion host, OOB management) and **security monitoring** (Wazuh manager and agents, router logs over syslog, firewalld paths for Wazuh traffic with a custom service + ipset + policy, and tested detections for sudo brute force and privilege escalation).

---

## Topology

![GNS3 topology](images/topology-running.png)

- **router1** is the edge router: NAT to the outside world and the only way in (DNAT `:17777` → jump host `:22`).
- **router2** is the internal core router and firewall between all internal zones.
- **jumphost1** sits in the DMZ and is the only machine reachable from outside.
- **server1** runs the Wazuh stack and is the internal management node; it has a separate physical link to an isolated management switch (Switch5).
- **user1** is an ordinary workstation.
- Every host has **two NICs going to two different switches**, bonded together, and the switch pairs are linked with an inter-switch link (e7–e7), so any single cable or switch can fail.

### Addressing and zones (live state)

| Host | Interface | Members | VLAN | IP | firewalld zone |
|---|---|---|---|---|---|
| router1 | `bond0.10` | ens3+ens4 | 10 | 10.0.10.1/30 | routers |
| | `bond0.2` | ens3+ens4 | 2 | 10.0.2.1/29 | dmz |
| | `ens5`, `ens6` | – | – | 10.10.10.2/24, 172.16.1.2/24 (uplinks via host TAP) | external |
| jumphost1 | `bond0.2` | ens3+ens4 | 2 | 10.0.2.2/29 | dmz |
| router2 | `bond0.10` | ens3+ens4 | 10 | 10.0.10.2/30 | routers |
| | `bond0.2` | ens3+ens4 | 2 | 10.0.2.3/29 | dmz |
| | `bond1.3` | ens5+ens6 | 3 | 10.0.3.1/24 | users |
| | `bond1.4` | ens5+ens6 | 4 | 10.0.4.1/24 | servers |
| | `ens7` | – | OOB | 10.0.5.1/30 | management |
| server1 | `bond0.4` | ens3+ens4 | 4 | 10.0.4.101/24 | public |
| | `ens5` | – | OOB | 10.0.5.2/30 | management |
| user1 | `bond0.3` | ens3+ens4 | 3 | 10.0.3.101/24 | public |

GNS3 adapter `eN` shows up inside the VM as `ens(N+3)`. Subnet sizes follow the role: /30 for point-to-point links, /29 for the small DMZ, /24 for user and server LANs. Full physical port map: [docs/network.md](docs/network.md).

---

## How it works

### 1. Redundant links (bonding, active-backup)

GNS3's built-in switches cannot do LACP, so each host uses **mode 1 (active-backup)** with `miimon=100`. One NIC carries traffic; when it loses link, the kernel moves traffic to the other NIC and sends a gratuitous ARP so the switches relearn the MAC.

```bash
nmcli con add type bond con-name bond0 ifname bond0 bond.options "mode=active-backup,miimon=100" ipv4.method disabled ipv6.method disabled
nmcli con add type ethernet con-name bond-slave-ens3 ifname ens3 master bond0
nmcli con add type ethernet con-name bond-slave-ens4 ifname ens4 master bond0
```

**Failover test:** I shut the active link on router1 while pinging it from the jump host: 2 of 24 pings lost, then traffic continued on the backup NIC with no manual action (`Link Failure Count: 1` in `/proc/net/bonding/bond0`).

### 2. VLANs (802.1Q on the hosts)

The GNS3 switches have no CLI, so tagging is done **on the Linux hosts**: VLAN sub-interfaces on top of the bonds, and the switch ports simply pass tagged frames.

```bash
nmcli con add type vlan con-name vlan3 dev bond1 id 3 ipv4.method manual ipv4.addresses 10.0.3.1/24
```

| VLAN | Purpose |
|---|---|
| 10 | Transit link router1 ↔ router2 |
| 2 | DMZ (jump host) |
| 3 | Users |
| 4 | Servers |
| OOB | Separate physical management network through Switch5, not routed to the internet |

### 3. Routing, NAT and policy-based routing

- router1: default route to the uplinks, `10.0.0.0/8 via 10.0.10.2` back to the internal network, masquerade on the `external` zone.
- router2: default route to router1 over VLAN 10; routes between VLANs 3, 4, DMZ and management.
- jumphost1: default via router1, `10.0.0.0/8 via 10.0.2.3` (router2) for internal access.
- **server1 has two interfaces with two gateways**, so replies to management traffic could leave through the production interface (asymmetric routing). I fixed it with **source-based policy routing**: traffic from 10.0.5.2 uses its own table 205 via the management gateway, traffic from 10.0.4.101 uses table 204.

```bash
nmcli con mod mgmt-link ipv4.routes "10.0.0.0/8 10.0.5.1 table=205" ipv4.routing-rules "priority 100 from 10.0.5.2 table 205"
nmcli con mod vlan4     ipv4.routes "0.0.0.0/0 10.0.4.1 table=204" ipv4.routing-rules "priority 100 from 10.0.4.101 table 204"
```

### 4. Zone-based firewall (firewalld)

![Traffic flows](images/traffic.png)

Black: admin traffic (outside → jump host → server1 → devices). Red: server VLAN. Orange: user VLAN to the internet through router2 → router1.

Each interface belongs to a zone, and traffic between zones is **blocked unless a policy allows it**. router2 is the internal firewall; its policies are the core of the segmentation:

| Policy (router2) | From → To | What is allowed |
|---|---|---|
| `jh_srv1_ssh` | dmz → management | TCP/22 **only** 10.0.2.2 (jump host) → 10.0.5.2 (server1) |
| `srv1_routr1_ssh` | management → routers | TCP/22 only 10.0.5.2 → 10.0.10.1 |
| `srv1_user1_ssh` | management → users | TCP/22 only 10.0.5.2 → 10.0.3.101 |
| `log_srv1_wazh` | routers, dmz, users → management | Wazuh/syslog ports, only from ipset `wazuh_sources`, only to 10.0.5.2 |
| `users_intrnet` / `servers_intrnet` | users / servers → routers | DNS, HTTP, HTTPS, ICMP (internet access) |
| `user_srv1_data` | users → servers | ICMP 10.0.3.0/24 → 10.0.4.0/24 |

router1 has `intrnal_intrnet` (dmz, routers → external) and `intrnet_dmz_ssh` (external → dmz, for the DNAT to the jump host). All zones, policies, rich rules and ipsets per host: [docs/firewall.md](docs/firewall.md) and [`configs/*/firewalld/`](configs/).

**Tests** ([docs/tests.md](docs/tests.md)): from user1, `ping 10.0.5.2` → `Packet filtered` from router2. `nc -zv 10.0.5.2 22` succeeds from the jump host and fails from user1.

### 5. Admin access: bastion host, keys only, OOB

- The only thing exposed to the outside is **router1:17777**, forwarded to the jump host's SSH.
- On every host: `PermitRootLogin no`, `PasswordAuthentication no`; server1 and router2 `sshd` listen **only on their management IP**.
- Separate key pairs per device group (jump host, servers, routers, users).
- Admins never log in hop by hop by hand. One `ssh d_router1` goes laptop → jump host → server1 → router1 through `ProxyJump`:

```sshconfig
Host d_jumphost1
    Hostname <router1-external-ip>
    Port 17777
    IdentityFile ~/.ssh/keys/lab/jumphost
Host d_server1
    Hostname 10.0.5.2
    IdentityFile ~/.ssh/keys/lab/servers
    ProxyJump d_jumphost1
Host d_router1
    Hostname 10.0.10.1
    IdentityFile ~/.ssh/keys/lab/routers
    ProxyJump d_server1
```

---

## Security monitoring with Wazuh

![Wazuh agents](images/wazuh/agents.png)

**Architecture:** Wazuh 4.14 all-in-one on server1 (manager + indexer + dashboard). It sits in the isolated management network, so every log source has to cross router2's firewall to reach it.

| Source | How logs get to Wazuh |
|---|---|
| jumphost1, user1 | Wazuh agent → `10.0.5.2:1514/tcp` (enrolled through 1515/tcp) |
| router1, router2 | No agent (kept the routers lean). `rsyslog` forwards everything: `*.* @10.0.5.2:514` (UDP) |
| server1 | Local agent 000 (the manager itself) |

**Getting the traffic through the firewalls** (router2), instead of opening the management network wide:

1. Custom firewalld service [`wazuh-custom`](configs/router2/firewalld/services/wazuh-custom.xml) that groups 514/tcp+udp, 1514/tcp+udp, 1515/tcp.
2. ipset [`wazuh_sources`](configs/router2/firewalld/ipsets/wazuh_sources.xml) with only the allowed senders: 10.0.2.2 (jump host), 10.0.10.1 (router1), 10.0.3.0/24 (users).
3. Policy [`log_srv1_wazh`](configs/router2/firewalld/policies/log_srv1_wazh.xml): routers/dmz/users → management, rich rule `source ipset=wazuh_sources destination 10.0.5.2 service wazuh-custom accept`.
4. On server1, the same ports are open only in the `management` zone; the manager's `<remote>` syslog block accepts only the router addresses ([ossec.conf](configs/server1/wazuh/ossec.conf)).

### Detections tested

| Scenario | Where | Wazuh rule | MITRE ATT&CK |
|---|---|---|---|
| Brute force of `sudo` password (attacker already has a shell on the jump host) | jumphost1 (agent) | 5557 `unix_chkpwd: Password check failed` (level 5), repeated | T1110.001 Password Guessing (Credential Access) |
| Privilege escalation: `sudo nano /etc/test_file` as user `alma` → root | user1 (agent) | 5402 `Successful sudo to ROOT executed` | T1548.003 Sudo and Sudo Caching (Privilege Escalation) |
| Failed `sudo` on a network device | router1 (agentless, syslog) | 5557, `location: 10.0.10.1` | T1110.001 |

<table><tr>
<td><img src="images/wazuh/sudo-bruteforce-jumphost1.png" alt="sudo brute force alerts"></td>
<td><img src="images/wazuh/sudo-privesc-user1.png" alt="sudo privilege escalation alert"></td>
<td><img src="images/wazuh/router1-syslog.png" alt="router1 syslog alerts"></td>
</tr></table>

Why this matters: SSH only accepts keys, so password brute force over the network is not possible. The realistic threat is **someone who already got a session and tries to become root**, and that is exactly what these alerts catch, including on routers that run no agent. Details and sample alerts: [docs/wazuh.md](docs/wazuh.md).

---

## What I would improve (self-review)

Exporting the live config for this repo was also an audit. These are real findings, kept here on purpose:

1. **router1 `intrnet_dmz_ssh` has `target: ACCEPT`**: it allows *all* forwarded traffic from outside into the DMZ, not only the DNAT'd SSH. It should be `CONTINUE` with a rich rule for 10.0.2.2:22/tcp only.
2. **Leftover default routes on router2**: `ipv4.gateway` is set on the downstream VLANs (bond1.3, bond1.4, bond0.2, ens7), which creates extra default routes. They have higher metrics, so they are not used, but they should be removed (`ipv4.never-default yes`).
3. **Unused services left open**: `ssh` and `cockpit` in the `public` zone on server1 (sshd only listens on the management IP, so not reachable, but still noise) and `cockpit` on user1.
4. **sshd hardening could go further**: `X11Forwarding no`, lower `MaxAuthTries`, `AllowUsers`; `AllowTcpForwarding` only on the hosts that act as jump points.
5. **Wazuh**: router logs travel over plain UDP syslog (should be TCP/TLS or the agent); vulnerability detection is disabled; detections use the default ruleset only. Next steps: a custom rule that raises severity for many 5557 events in a short time, and active response to lock the account.
6. Physical-interface parent links sit in the `trusted` zone; tagged sub-interfaces carry the real policy, but a stricter design would put the parents in `drop`.

---

## Repository layout

```
configs/<host>/network.txt          nmcli connections, addresses, routes, ip rules, bonding status
configs/<host>/firewalld.txt         runtime firewalld state (zones, policies, rich rules, ipsets)
configs/<host>/firewalld/            permanent XML: zones/, policies/, services/, ipsets/
configs/<host>/sshd_effective.txt    `sshd -T` security-relevant options
configs/<host>/rsyslog.conf          log forwarding (routers)
configs/<host>/wazuh/                ossec.conf (manager / agent), agent list
docs/                                network.md, firewall.md, wazuh.md, tests.md
images/                              topology, traffic flows, Wazuh and test screenshots
```

Secrets are not in the repo: no private keys, no Wazuh `client.keys` or passwords. The addresses are private lab addresses.

---

## Podsumowanie (PL)

Projekt inżynierski: odporna na awarie sieć w GNS3 na AlmaLinux 9.6 (bonding active-backup, VLAN 802.1Q, routing statyczny, NAT, PBR), segmentacja strefami firewalld z politykami i rich rules, dostęp administracyjny tylko przez jump host i klucze SSH, osobna sieć zarządzania (OOB) oraz Wazuh SIEM zbierający logi z agentów i routerów (syslog). Przetestowane wykrywanie brute force na sudo (T1110.001) i eskalacji uprawnień (T1548.003).
