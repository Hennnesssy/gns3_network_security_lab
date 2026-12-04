# Wazuh SIEM

## Deployment

| Host | Role | Method |
|---|---|---|
| server1 (10.0.5.2) | Wazuh 4.14 all-in-one: manager, indexer, dashboard (agent 000) | installation assistant |
| jumphost1 (10.0.2.2) | agent 002 | `wazuh-agent` from the official repo, `<server><address>10.0.5.2</address>` |
| user1 (10.0.3.101) | agent 001 | same |
| router1, router2 | agentless | `rsyslog`: `*.* @10.0.5.2:514` (UDP) |

Agent install on AlmaLinux:

```bash
rpm --import https://packages.wazuh.com/key/GPG-KEY-WAZUH
cat > /etc/yum.repos.d/wazuh.repo <<'R'
[wazuh]
name=Wazuh repository
baseurl=https://packages.wazuh.com/4.x/yum/
gpgcheck=1
gpgkey=https://packages.wazuh.com/key/GPG-KEY-WAZUH
enabled=1
R
dnf install -y wazuh-agent
# set the manager address in /var/ossec/etc/ossec.conf:  <client><server><address>10.0.5.2</address>
systemctl enable --now wazuh-agent
```

Why no agent on the routers: they forward all traffic, so I kept them as light as possible and used standard agentless syslog, which is also how real network devices are monitored.

## Manager configuration (relevant parts)

Full file: [configs/server1/wazuh/ossec.conf](../configs/server1/wazuh/ossec.conf).

```xml
<remote>                       <!-- agents -->
  <connection>secure</connection>
  <port>1514</port>
  <protocol>tcp</protocol>
</remote>

<remote>                       <!-- routers, agentless -->
  <connection>syslog</connection>
  <port>514</port>
  <protocol>udp</protocol>
  <allowed-ips>10.0.5.0/24</allowed-ips>   <!-- router2 (management link) -->
  <allowed-ips>10.0.10.1/30</allowed-ips>  <!-- router1 (transit VLAN) -->
</remote>
```

Agents collect `journald`, `/var/log/audit/audit.log`, run FIM (syscheck) on `/etc`, `/usr/bin`, `/usr/sbin`, `/bin`, `/sbin`, `/boot`, SCA and syscollector.

## Network path for the logs

server1 is inside the isolated management network, so traffic to it crosses router2. See [firewall.md](firewall.md#router2-internal-core-firewall): custom service `wazuh-custom`, ipset `wazuh_sources`, policy `log_srv1_wazh`. On server1 itself the ports are open only in the `management` zone.

```
jumphost1 ──1514/tcp──┐
user1 ─────1514/tcp───┤  router2: policy log_srv1_wazh   ┌─────────────┐
router1 ───514/udp────┤  (ipset wazuh_sources only) ────►│ server1     │
router2 ───514/udp──────(directly on the OOB link)──────►│ 10.0.5.2    │
                                                         └─────────────┘
```

## Detection scenarios

### 1. sudo password brute force on the jump host (T1110.001)

Scenario: the attacker already has a shell as `alma` on jumphost1 and guesses the sudo password.

```
Rule: 5557 (level 5)  "unix_chkpwd: Password check failed."
Agent: 002 (jumphost1)  IP: 10.0.2.2
MITRE: T1110.001 Password Guessing  (tactic: Credential Access)
full_log: Jan 20 00:49:43 jumphost1 unix_chkpwd: password check failed for user (alma)
```

![](../images/wazuh/sudo-bruteforce-jumphost1.png)

### 2. Privilege escalation with sudo on user1 (T1548.003)

```
Rule: 5402  "Successful sudo to ROOT executed."
Agent: 001 (user1)  IP: 10.0.3.101
data.srcuser: alma   data.dstuser: root
data.command: /bin/nano /etc/test_file
MITRE: T1548.003 Sudo and Sudo Caching  (tactic: Privilege Escalation)
```

![](../images/wazuh/sudo-privesc-user1.png)

### 3. Failed sudo on router1, collected over syslog

```
Agent: 000 (server1, collecting syslog)   location: 10.0.10.1
full_log: Jan 19 19:37:07 router1 unix_chkpwd: password check failed for user (alma)
Rule: 5557
```

![](../images/wazuh/router1-syslog.png)

This proves that the agentless path works end to end: rsyslog on router1 → router2 policy → server1 management zone → manager decoders → alert.

## Triage notes (how I would handle these as SOC L1)

- **5557 repeated on one host in a short time** → treat as brute force of a local account. Check who owns the session (`last`, `/var/log/secure` via Wazuh), where the session came from (jump host = external entry point), and whether a 5402 for the same user follows. If yes, escalate as a successful privilege escalation.
- **5402 with an unusual command** (editing files under `/etc`, adding users, changing sudoers) → check the FIM (syscheck) alerts for the same file and time.
- **Same pattern on a router** → higher priority, because routers should only be touched from server1 via the management path.

## Next steps

- Custom rule: frequency-based escalation for 5557 (e.g. 5 events in 120 s → level 10).
- Active response (`disable-account` / `firewall-drop`) for confirmed brute force.
- Switch router syslog to TCP or TLS, enable vulnerability detection.
