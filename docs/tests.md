# Verification tests

## 1. Link failover (bonding)

Continuous ping from jumphost1 to router1 (10.0.2.1), then the active link of router1's bond0 was cut on the switch.

```
Bonding Mode: fault-tolerance (active-backup)
Currently Active Slave: ens4
Slave Interface: ens3
MII Status: down
Link Failure Count: 1
Slave Interface: ens4
MII Status: up

--- 10.0.2.1 ping statistics ---
24 packets transmitted, 22 received, 8.33333% packet loss
```

Result: the backup link took over automatically; 2 packets lost during the switch-over.

| Before | After |
|---|---|
| ![](../images/tests/failover-before.png) | ![](../images/tests/failover-after.png) |

## 2. Internet access through NAT + DNS

`ping -c 5 google.com` from server1 and user1: 0 % loss, ~60–70 ms RTT. This checks routing through router2 → router1, masquerade, the `*_intrnet` policies and DNS.

| server1 | user1 |
|---|---|
| ![](../images/tests/internet-server1.png) | ![](../images/tests/internet-user1.png) |

## 3. Management network is isolated

From user1: `ping 10.0.5.2` → `From 10.0.3.1 icmp_seq=1 Packet filtered`. router2 rejects users → management because no policy allows it.

![](../images/tests/mgmt-isolation-user1.png)

## 4. SSH to server1 only from the jump host

From jumphost1 `nc -zv 10.0.5.2 22` → `Connected` (allowed by `jh_srv1_ssh`), and password login is refused (`Permission denied (publickey,...)`). The same attempt from user1 fails.

![](../images/tests/ssh-from-jumphost1.png)

## 5. Wazuh detections

See [wazuh.md](wazuh.md).
