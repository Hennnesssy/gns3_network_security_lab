# Firewall (firewalld) per host

Exported from the running lab. Raw state: `configs/<host>/firewalld.txt`; permanent XML files: `configs/<host>/firewalld/`.

**Model.** Every interface is in a zone. A zone controls traffic *to the host itself*. Traffic *passing through* a router from one zone to another is controlled by **policies** (firewalld ≥ 0.9): a policy has ingress zones, egress zones, and either a target (`ACCEPT`) or services / rich rules on top of `CONTINUE`. With no matching policy, forwarded traffic between zones is rejected. Policies only matter on hosts that forward packets, which is why they live on router1 and router2; the end hosts are protected by their zones.

Parent interfaces (bonds and physical NICs) are in `trusted` on every host. They carry only tagged frames; the real filtering is on the VLAN sub-interfaces.

---

## router1 (edge)

| Zone | Interfaces | Settings |
|---|---|---|
| external | ens5, ens6 (uplinks) | masquerade; forward-port `17777/tcp → 10.0.2.2:22`; no services open to the router itself |
| dmz | bond0.2 | service ssh; masquerade; forward |
| routers | bond0.10 | service ssh (transit link to router2) |
| trusted | bond0, ens3, ens4 | target ACCEPT |

| Policy | Ingress → Egress | Target / rules | Purpose |
|---|---|---|---|
| `intrnal_intrnet` | dmz, routers → external | ACCEPT | Internal networks reach the internet (then masqueraded) |
| `intrnet_dmz_ssh` | external → dmz | ACCEPT | Lets the DNAT'd SSH from outside reach the jump host |

Note: `intrnet_dmz_ssh` accepts all forwarded traffic external → dmz. In practice only the DNAT'd port arrives there, but a rich rule limited to 10.0.2.2:22/tcp would be stricter (see "What I would improve" in the README).

## router2 (internal core firewall)

| Zone | Interface | Settings |
|---|---|---|
| routers | bond0.10 | nothing open to the router |
| dmz | bond0.2 | service ssh |
| users | bond1.3 | nothing open |
| servers | bond1.4 | nothing open |
| management | ens7 | service ssh (sshd listens only on 10.0.5.1) |
| trusted | bond0, bond1, ens3–ens6 | target ACCEPT |

| Policy | Ingress → Egress | Rules | Purpose |
|---|---|---|---|
| `jh_srv1_ssh` | dmz → management | `rule family=ipv4 source address=10.0.2.2/32 destination address=10.0.5.2/32 port 22/tcp accept` | Only the jump host may SSH into server1 |
| `srv1_routr1_ssh` | management → routers | `source 10.0.5.2/32 destination 10.0.10.1/32 port 22/tcp accept` | server1 manages router1 |
| `srv1_user1_ssh` | management → users | `source 10.0.5.2/32 destination 10.0.3.101/32 port 22/tcp accept` | server1 manages user1 |
| `log_srv1_wazh` | routers, dmz, users → management | `source ipset=wazuh_sources destination 10.0.5.2/32 service wazuh-custom accept` | Logs and agent traffic to Wazuh |
| `users_intrnet` | users → routers | services dns, http, https; `rule protocol icmp accept` | Internet for users |
| `servers_intrnet` | servers → routers | services dns, http, https; `rule protocol icmp accept` | Internet for servers |
| `user_srv1_data` | users → servers | `source 10.0.3.0/24 destination 10.0.4.0/24 protocol icmp accept` | Users can reach the server VLAN (ICMP only) |

Everything else between zones is rejected, for example users → management (test: `Packet filtered`).

Custom objects:

```xml
<!-- services/wazuh-custom.xml -->
<service>
  <description>Wazuh Agent and Syslog ports</description>
  <port port="514" protocol="tcp"/>
  <port port="514" protocol="udp"/>
  <port port="1514" protocol="udp"/>
  <port port="1514" protocol="tcp"/>
  <port port="1515" protocol="tcp"/>
</service>

<!-- ipsets/wazuh_sources.xml -->
<ipset type="hash:net">
  <entry>10.0.2.2/32</entry>    <!-- jumphost1 (agent) -->
  <entry>10.0.10.1/32</entry>   <!-- router1 (syslog) -->
  <entry>10.0.3.0/24</entry>    <!-- users VLAN (agent on user1) -->
</ipset>
```

How the Wazuh path was built:

```bash
firewall-cmd --permanent --new-service=wazuh-custom
firewall-cmd --permanent --service=wazuh-custom --add-port={514/udp,514/tcp,1514/tcp,1514/udp,1515/tcp}
firewall-cmd --permanent --new-ipset=wazuh_sources --type=hash:net
firewall-cmd --permanent --ipset=wazuh_sources --add-entry={10.0.2.2/32,10.0.10.1/32,10.0.3.0/24}
firewall-cmd --permanent --new-policy=log_srv1_wazh
firewall-cmd --permanent --policy=log_srv1_wazh --add-ingress-zone={routers,dmz,users} --add-egress-zone=management
firewall-cmd --permanent --policy=log_srv1_wazh --add-rich-rule='rule family="ipv4" source ipset="wazuh_sources" destination address="10.0.5.2/32" service name="wazuh-custom" accept'
firewall-cmd --reload
```

## jumphost1 (bastion, DMZ)

| Zone | Interfaces | Settings |
|---|---|---|
| dmz | bond0.2 | service ssh only, target default (everything else rejected), no masquerade |
| trusted | bond0, ens3, ens4 | target ACCEPT |

No policies (the host does not forward, `ip_forward = 0`).

## server1 (Wazuh manager, management node)

| Zone | Interfaces | Settings |
|---|---|---|
| management | ens5 (OOB) | service ssh; ports 514/udp, 514/tcp, 1514/tcp, 1514/udp, 1515/tcp (syslog, agent events, agent enrollment) |
| public | bond0.4 (production) | default services ssh, cockpit, dhcpv6-client; sshd does not listen here (ListenAddress 10.0.5.2) |
| trusted | bond0, ens3, ens4 | target ACCEPT |

## user1 (workstation)

| Zone | Interfaces | Settings |
|---|---|---|
| public | bond0, bond0.3, ens3, ens4 | services ssh, cockpit, dhcpv6-client |

SSH into user1 is only reachable from server1 because router2's `srv1_user1_ssh` is the only policy that lets SSH into the users zone.

## Communication matrix (what the policies allow)

| From \ To | Internet | DMZ (jump host) | Management (server1) | Users | Servers | router1 |
|---|---|---|---|---|---|---|
| Internet | – | SSH via DNAT :17777 | ✗ | ✗ | ✗ | ✗ |
| DMZ (jump host) | ✓ | – | SSH to 10.0.5.2, Wazuh agent | ✗ | ✗ | – |
| Management (server1) | ✓ (via VLAN 4) | ✗ | – | SSH to user1 | ✓ (same host) | SSH |
| Users | dns/http/https/icmp | ✗ | Wazuh agent only | – | ICMP | ✗ |
| Servers | dns/http/https/icmp | ✗ | ✗ | ✗ | – | ✗ |
| router1 | ✓ | ✓ | syslog only | ✗ | ✗ | – |
