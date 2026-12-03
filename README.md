# Wazuh Home Lab: Build Write-up

**Author:** Asiljon

**Status:** Phase 0 (infrastructure and log collection) complete. Next: Phase 1, adversary simulation with Atomic Red Team.

---

![App Screenshot](images/wazuhdashboard.png)

---

## 1. Objective

Build a self-contained home SOC lab around **Wazuh** (open-source SIEM/XDR) to practise:

- deploying and running Wazuh,
- collecting endpoint telemetry from Linux and Windows,
- generating, finding and triaging security alerts,
- and later, simulating attacker techniques and writing custom detection rules.

---

## 2. Architecture decisions

### 2.1 Multi-node vs single-node

The original plan was a **multi-node** Wazuh deployment. The options considered were:

| Option | Layout | RAM needed | What it teaches |
|---|---|---|---|
| A | 1 all-in-one node + 1 worker manager | min ~10 GB | Manager clustering only |
| B | 3 nodes (indexer cluster + master/worker managers + HAProxy) | min ~18–22 GB | Full HA: indexer quorum and manager failover |
| Single-node | 1 all-in-one server | min ~8 GB | Wazuh itself: rules, decoders, alerts, agents |

**Decision: single-node (all-in-one).**

Reasons:
- A useful indexer cluster needs at least 3 nodes, so it can keep a working majority when one node fails. That is expensive on a single home PC.
- The main goal is **detection engineering** (rules, alerts, triage), and a single node covers all of it.
- Clustering can be learned later by building Option B from scratch. Converting a single-node install into a cluster is harder than starting fresh, because certificates must be regenerated.

### 2.2 Hypervisor

The plan started on **Oracle VirtualBox** and moved to **VMware Workstation Pro** (free for personal use since May 2024).

- In VirtualBox, the design needed **two adapters per VM** (NAT Network + Host-only).
- In VMware, **one NAT adapter (VMnet8)** is enough, because the host gets its own virtual interface on VMnet8 and can reach the VMs directly.

### 2.3 Operating system choices

| Role | Considered | Chosen | Why |
|---|---|---|---|
| Wazuh server | Ubuntu 22.04 / 24.04 / 26.04 | **Ubuntu Server 24.04.5 LTS (noble)** | On Wazuh's supported OS list. Ubuntu 26.04 (resolute) is not officially supported by Wazuh 4.14 yet. |
| Linux endpoint | — | **Ubuntu Server 24.04.5 LTS** | Same ISO, simplest agent |
| Windows endpoint | Windows 11 Home, Windows 11 Enterprise Eval, Server 2025 Eval | **Windows Server 2022 Standard Evaluation (Desktop Experience)** | See below |

**Why not Windows 11 Home:**
- Setup requires a Microsoft account. The "Learn more" local-account workaround was patched in October 2026.
- It needs TPM 2.0 and Secure Boot, which in VMware means VM encryption plus a vTPM.
- It needs a paid licence to activate.

**Why not Windows 11 Enterprise Eval:** it has the same Microsoft-account requirement and the same TPM requirement.

**Why Server 2022 Eval:**
- Free for 180 days.
- No Microsoft account and no TPM needed.
- Supports the Wazuh agent and Sysmon fully.
- Can later be promoted to an Active Directory domain controller.
- Most published Wazuh and Sysmon guides target Server 2019/2022.

> **Mistake caught during the install:** the first Ubuntu ISO turned out to be **26.04** (the mirror log showed `resolute`). The install was restarted from a 24.04 ISO, confirmed when the mirror log showed `noble`.

---

## 3. Lab inventory

### 3.1 Host

- **OS:** Windows, running VMware Workstation Pro (Workstation 26H2)
- **Hardware:** _not yet recorded. Record CPU cores, logical processors and RAM from Task Manager → Performance._

### 3.2 Virtual machines

| VMware VM name | Hostname | OS | vCPU | RAM | Disk | IP | Role |
|---|---|---|---|---|---|---|---|
| wazuh | `server` | Ubuntu Server 24.04.5 LTS | 6 | 16 GB | 60 GB | 192.168.211.10 | Wazuh indexer + manager + dashboard (all-in-one) |
| agent-linux | `agent-linux` | Ubuntu Server 24.04.5 LTS | 1–2 | 2–4 GB | 20 GB | 192.168.211.20 | Linux endpoint (Wazuh agent) |
| agent-win | `AGENT-WINDOWS` | Windows Server 2022 Std Eval (Desktop Experience) | 2 | 4 GB | 60 GB | 192.168.211.30 | Windows endpoint (Wazuh agent + Sysmon) |

> **Open item:** the Wazuh VM's 16 GB / 6 vCPU is double the recommended lab size (8 GB / 4 vCPU). See §10 (soft lockup).

### 3.3 Network

| Setting | Value |
|---|---|
| VMware network | VMnet8 (NAT), one adapter per VM |
| Subnet | 192.168.211.0/24 (VMware's own default; not changed) |
| Gateway / DNS | 192.168.211.2 (VMware NAT service) |
| Host (PC) address | 192.168.211.1 |
| DHCP range | .128–.254 (static VM addresses are kept below .128) |
| Linux interface name | `ens32` |

**Traffic flows:**
- Agents → Wazuh manager: TCP **1514** (events), TCP **1515** (enrolment)
- Host browser → dashboard: **https://192.168.211.10** (TCP 443)
- Wazuh API: TCP 55000
- All VMs → internet through VMware NAT (packages, updates, Windows activation)

---

## 4. Software versions

| Component | Version |
|---|---|
| Wazuh (manager, indexer, dashboard, Filebeat) | **4.14.11** |
| Wazuh agents | 4.14.11 (installed from the dashboard's deployment wizard, so they match the server) |
| Ubuntu | 24.04.5 LTS, kernel 6.8.0-151-generic |
| Sysmon | Latest from Sysinternals (`Sysmon64.exe`) |
| Sysmon config | SwiftOnSecurity `sysmonconfig-export.xml` |
| chrony | 4.5 |
| open-vm-tools | 13.0.10 |

---

## 5. Build log: Wazuh server

### 5.0 Prepare VMware

1. Install VMware Workstation Pro. Broadcom says that for personal use, as of May 6th 2024 Workstation Pro is now free after registering for a customer account at support.broadcom.com.
2. Download the ISOs.
3. Fix the NAT subnet so the IPs above work. Go to Edit → Virtual Network Editor → Change Settings (needs admin) and select VMnet8 (NAT). Set the subnet to 192.168.211.0, mask 255.255.255.0, then click Apply.
- VMware adds a NAT network (VMnet8) for you during installation, and the New Virtual Machine wizard configures the VM to use the default NAT network, so every new VM will land on this subnet automatically
- On VMware NAT the gateway and DNS are at .2 (192.168.211.2) and your host is at .1. [Likely] DHCP hands out .128–.254, so the static addresses .10/.20/.30 won't clash with it.



### 5.1 VM creation (VMware)

1. File → New Virtual Machine → Typical. Choose "Installer disc image file" and select the Ubuntu ISO.
2. If VMware offers "Easy Install", skip it or turn it off. Do the install by hand so you control the network and disk settings.
3. Guest OS: Linux → Ubuntu 64-bit. Name it wazuh.
4. Disk: 60 GB, Store as a single file.
5. Click Customize Hardware:
- Memory 16 GB, processors 6.
- Network Adapter: NAT.
- Remove the sound card and printer.

### 5.2 Ubuntu Server installation

1. Choose your language and keyboard, then Ubuntu Server (not the minimized version).
2. Network screen: select the adapter (ens32), then Edit IPv4 → Manual:
- Subnet 192.168.80.0/24
- Address 192.168.80.10
- Gateway 192.168.80.2
- Name servers 192.168.80.2,1.1.1.1
3. Leave the proxy blank and keep the default mirror.
4. Storage: Use an entire disk. [Likely] Watch out here: the installer's default LVM layout only allocates part of the disk. On the summary screen, edit ubuntu-lv and set it to the maximum size, or you'll run out of space later.
5. Profile: hostname server, plus your username and password.
6. Skip Ubuntu Pro. Tick Install OpenSSH server. Don't select any snaps.
7. Reboot. Remove the ISO if VMware prompts you to.

### 5.3 Post-install preparation

Done over SSH from the host (`ssh server@192.168.211.10`):

```bash
sudo apt update && sudo apt -y upgrade
sudo apt -y install open-vm-tools curl chrony     # chrony replaced systemd-timesyncd
sudo timedatectl set-timezone Asia/Tashkent
timedatectl                                       # "System clock synchronized: yes"
ping -c 3 packages.wazuh.com                      # 0% packet loss
```

![App Screenshot](images/server%20ip%20settings.png)

Notes:
- `libssl3t64` / `openssl` updates were "deferred due to phasing". This is Ubuntu rolling updates out gradually, and is harmless.
- Accurate time matters: TLS between Wazuh components and the timestamps on alerts both depend on it.

### 5.4 Wazuh installation (all-in-one)

```bash
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh && sudo bash ./wazuh-install.sh -a
```

![App Screenshot](images/wazuh%20installed.png)

---

![App Screenshot](images/password%20save.png)

Credentials:
- Dashboard user: `admin`.
- All generated passwords are stored in `~/wazuh-install-files.tar`. To read them:
  ```bash
  sudo tar -O -xvf wazuh-install-files.tar wazuh-install-files/wazuh-passwords.txt
  ```
- **Security note:** the generated passwords were pasted. That is acceptable for an isolated lab; in any real environment they would be rotated straight away.

### 5.5 Post-install hardening

```bash
# Stop Ubuntu offering the upgrade to 26.04 (not supported by Wazuh)
sudo sed -i 's/^Prompt=.*/Prompt=never/' /etc/update-manager/release-upgrades

# Disable the Wazuh apt repo so 'apt upgrade' can't upgrade Wazuh components out of step
sudo sed -i 's/^deb /#deb /' /etc/apt/sources.list.d/wazuh.list
sudo apt update
```

### 5.6 Verification

```bash
sudo systemctl status wazuh-indexer wazuh-manager wazuh-dashboard --no-pager | grep Active
# all three: active (running)
```

- Dashboard reachable from the host at https://192.168.211.10. The self-signed certificate warning is expected.
- `hostname -I` → 192.168.211.10.

---

## 6. Build log: Linux agent (agent-linux)

### 6.1 VM and OS

- Same process as the server, with these differences: hostname `agent-linux`, IP **192.168.211.20**, 20 GB disk, `ubuntu-lv` extended to the full disk, OpenSSH installed.
- Recommended sizing for an agent is 2 GB / 1 vCPU. The wizard default of 4 GB / 2 vCPU is more than an agent needs.

![App Screenshot](images/linux%20agent%20ip%20setting.png)

### 6.2 Preparation

```bash
sudo apt update && sudo apt -y upgrade
sudo apt -y install open-vm-tools curl chrony
sudo timedatectl set-timezone Asia/Tashkent
sudo sed -i 's/^Prompt=.*/Prompt=never/' /etc/update-manager/release-upgrades
nc -zv 192.168.211.10 1514     # succeeded
nc -zv 192.168.211.10 1515     # succeeded
```

![App Screenshot](images/prep%20agent%20linux.png)

### 6.3 Agent enrolment

- Dashboard → *Agents management → Summary → Deploy new agent* → Linux DEB amd64, server 192.168.211.10, name `agent-linux`, group default.
- Ran the generated `wget … && sudo WAZUH_MANAGER='192.168.211.10' WAZUH_AGENT_NAME='agent-linux' dpkg -i …` command, then:
  ```bash
  sudo systemctl daemon-reload
  sudo systemctl enable --now wazuh-agent
  ```

![App Screenshot](images/1.%20install%20the%20agent.png)

---

![App Screenshot](images/2.%20install%20the%20agent.png)

---

![App Screenshot](images/3.%20install%20the%20agent.png)

---

![App Screenshot](images/4.%20install%20the%20agent.png)

### 6.4 Validation

- The agent showed as **Active** in the dashboard.
- Failed SSH logins from the host (`ssh fakeuser@192.168.211.20`) produced sshd authentication-failure and non-existent-user alerts.

![App Screenshot](images/5.%20install%20the%20agent.png)

---

![App Screenshot](images/7.%20testing%20with%20false%20data.png)

---

![App Screenshot](images/6.%20dashboard%20demonstration%20after%20many%20failure.png)

---

## 7. Build log: Windows agent (agent-win, Windows Server 2022)

### 7.1 VM creation

1. New VM → Typical → **"I will install the operating system later"**. This avoids VMware Easy Install, which can't select the Desktop Experience edition.
2. Guest OS: Windows Server 2022. Disk 60 GB, single file.
3. 4 GB RAM, 2 vCPU, NAT. ISO attached with "Connect at power on". Sound card and printer removed. **No encryption or vTPM**, since Server 2022 doesn't need them.

### 7.2 Installation

- Pressed a key at "Press any key to boot from CD or DVD". It only waits about 5 seconds; if missed, the VM tries a network boot and has to be restarted.
- Edition: **Windows Server 2022 Standard Evaluation (Desktop Experience)**. The default selection is Server Core, which has no desktop.
- Custom install onto the 60 GB disk; set a complex Administrator password.
- In VMware, Ctrl+Alt+Del is sent as **Ctrl+Alt+Insert**.

### 7.3 Configuration

| Task | How |
|---|---|
| VMware Tools | *VM → Install VMware Tools* → `setup64.exe` → reboot (enables copy/paste) |
| Hostname | Server Manager → Local Server → `AGENT-WINDOWS` |
| Static IP | `ncpa.cpl` → Ethernet0 → IPv4: 192.168.211.30 / 255.255.255.0, gateway and DNS 192.168.211.2 |
| Time zone | Tashkent |
| Activation | `slmgr /xpr`. The evaluation must activate online within 10 days, which happens automatically through NAT |
| Connectivity | `Test-NetConnection 192.168.211.10 -Port 1514` / `-Port 1515` → `TcpTestSucceeded : True` |

Note: Windows Firewall blocks incoming ping by default. This doesn't matter, because the agent connects outward to the server.

![App Screenshot](images/windows%20agent%20ip%20settings.png)

---

![App Screenshot](images/8.%20testing%20connection%20windows%20agent.png)



### 7.4 Agent enrolment

- Dashboard → Deploy new agent → Windows MSI, server 192.168.211.10, agent name `agent-windows`.
- Ran the generated `Invoke-WebRequest … ; msiexec.exe /i … /q WAZUH_MANAGER='192.168.211.10' …` in an administrator PowerShell, then `NET START Wazuh`.
- The agent showed as **Active**. Failed logons at the lock screen produced Windows logon-failure alerts (event 4625).

![App Screenshot](images/9.%20deploy%20new%20agent.png)

---

![App Screenshot](images/10.%20deploy%201.png)

---

![App Screenshot](images/11.%20deploy%202.png)

---

![App Screenshot](images/13.%20start%20wazuh.png)

---

![App Screenshot](images/14.%20wazuh%20active.png)

---

![App Screenshot](images/check.png)

---

![App Screenshot](images/15.%20testing.png)

### 7.5 Sysmon

```powershell
mkdir C:\Tools\Sysmon -Force; cd C:\Tools\Sysmon
Invoke-WebRequest https://download.sysinternals.com/files/Sysmon.zip -OutFile Sysmon.zip -UseBasicParsing
Expand-Archive Sysmon.zip -DestinationPath . -Force
Invoke-WebRequest https://raw.githubusercontent.com/SwiftOnSecurity/sysmon-config/master/sysmonconfig-export.xml -OutFile sysmonconfig.xml -UseBasicParsing
.\Sysmon64.exe -accepteula -i sysmonconfig.xml
Get-Service Sysmon64      # Running
```

![App Screenshot](images/16.sysmon.png)

---

![App Screenshot](images/17.sysmon%20active.png)

---

![App Screenshot](images/18.%20event%20viewer.png)

### 7.6 PowerShell script block logging

PowerShell script block logging is off by default. It was enabled through the policy registry key:

```powershell
New-Item -Path "HKLM:\SOFTWARE\Policies\Microsoft\Windows\PowerShell\ScriptBlockLogging" -Force
Set-ItemProperty -Path "HKLM:\SOFTWARE\Policies\Microsoft\Windows\PowerShell\ScriptBlockLogging" -Name EnableScriptBlockLogging -Value 1
```

![App Screenshot](images/0001.png)

---

## 8. Centralised agent configuration (agent groups)

Instead of editing `ossec.conf` on each Windows machine, the log-collection config is pushed from the manager through an **agent group** called `windows`.

- **Dashboard:** *Agents management → Groups → windows → Files → agent.conf*
- **On the manager:** `/var/ossec/etc/shared/windows/agent.conf`
- `agent-windows` was assigned to the `windows` group.

![App Screenshot](images/19.add%20group.png)

---

![App Screenshot](images/20.edit%20agents%20conf.png)

---

![App Screenshot](images/23.%20update%20agent.conf.png)

---

![App Screenshot](images/22.%20move%20agent.png)

### Final `agent.conf`

```xml
<agent_config os="Windows">

  <!-- Sysmon: processes, network connections, file creation, registry -->
  <localfile>
    <location>Microsoft-Windows-Sysmon/Operational</location>
    <log_format>eventchannel</log_format>
  </localfile>

  <!-- Windows Defender: detections, blocks, real-time protection changes -->
  <localfile>
    <location>Microsoft-Windows-Windows Defender/Operational</location>
    <log_format>eventchannel</log_format>
  </localfile>

  <!-- PowerShell: script block logging (event 4104) -->
  <localfile>
    <location>Microsoft-Windows-PowerShell/Operational</location>
    <log_format>eventchannel</log_format>
  </localfile>

</agent_config>
```

Application, Security and System are **not** listed here, because the agent's default `ossec.conf` already collects them and listing them again would create duplicate events.

### Verification chain

| Check | Command | Result |
|---|---|---|
| XML is valid | `sudo /var/ossec/bin/verify-agent-conf` (manager) | `windows/agent.conf: OK`, `default/agent.conf: OK` |
| Config reached the agent | `Select-String "C:\Program Files (x86)\ossec-agent\shared\agent.conf" -Pattern "Defender\|PowerShell"` | Lines present |
| Agent is reading the logs | `Select-String "...\ossec-agent\ossec.log" -Pattern "Analyzing event log"` | Application, Security, System, Sysmon/Operational, Windows Defender/Operational, PowerShell/Operational (15:08:37) |

![App Screenshot](images/1111.png)

---

![App Screenshot](images/2222.png)

---

![App Screenshot](images/3333.png)

---

## 9. Detection validation

### 9.1 Test activity on agent-windows

```powershell
whoami /all
whoami /groups
net user
net localgroup administrators
certutil.exe -urlcache -f https://www.google.com C:\Users\Public\test.txt
```

`certutil` was **blocked by Defender through AMSI** ("This script contains malicious content and has been blocked by your antivirus software" / `ScriptContainedMaliciousContent`). The command never ran.

![App Screenshot](images/4444.png)

![App Screenshot](images/7777.png)

### 9.2 Alerts observed

| Rule ID | Level | Description | Log source | Assessment |
|---|---|---|---|---|
| 92031 | 3 | Discovery activity executed | Sysmon | ✅ `whoami` / `net` test activity |
| 92033 | 3 | Discovery activity spawned via PowerShell execution | Sysmon | ✅ Test activity |
| 92021 | 3 | PowerShell was used to delete files or directories | Sysmon | Likely the agent's own security configuration scan |
| 92066 | 4 | `SysWOW64\SecEdit.exe` in a suspicious location, launched by PowerShell | Sysmon | **False positive:** the agent's security configuration (SCA) scan |
| 92201 | 9 | PowerShell created a scripting file under Windows Temp or a user data folder | Sysmon | **False positive:** the SCA scan |
| 92213 | **15** | Executable file dropped in a folder commonly used by malware (15:10:10) | Sysmon | ⚠️ **Not yet triaged** |
| 62123 | **12** | Defender detected Severe potentially unwanted software (powershell.exe) | Defender | ✅ The blocked `certutil` attempt |
| 62124 | 3 | Defender performed an action to protect from unwanted software | Defender | ✅ The block itself |
| 62128 | 3 | Defender platform running and healthy | Defender | Informational |
| 4625 logon failures | — | Windows failed logon | Security | ✅ Wrong-password test |
| sshd auth failures | — | SSH authentication failed / non-existent user | agent-linux | ✅ SSH test |

---

![App Screenshot](images/5555.png)

---

![App Screenshot](images/6666.png)


### 9.3 Useful searches and fields

**Threat Hunting → Events searches:**
```
data.win.system.channel: "Microsoft-Windows-Sysmon/Operational"
data.win.system.channel: "Microsoft-Windows-Windows Defender/Operational"
data.win.system.eventID: 4104
rule.mitre.id: T1547.001
```

**Useful columns:**
- `data.win.eventdata.commandLine`: the exact command that ran
- `data.win.eventdata.parentCommandLine`: what launched it
- `data.win.eventdata.image`: the program's full path
- `data.win.eventdata.user`: which account ran it
- `data.win.eventdata.targetFilename`: the file written (for file-creation events)

---

## 10. Findings and lessons learned

1. **Blocked commands may only appear in one log.** The `certutil` attempt was blocked by AMSI before PowerShell logged it, so there was **no 4104 event** for it; searching for "certutil" only found the search itself. The only record was the **Defender log** (62123/62124). Before the Defender channel was collected, the attempt was completely invisible to Wazuh. Collecting several log sources is necessary, not optional.
2. **Wazuh can flag its own activity.** Rules 92066 and 92201 fired **6 seconds after the agent restarted** (15:08:37 → 15:08:43). The 32-bit agent runs its SCA checks with `SysWOW64` PowerShell and `SecEdit.exe`, which match Wazuh's own suspicious-activity rules. These are candidates for a tuning rule.
3. **Most Sysmon events never become alerts.** Wazuh only alerts on events that match a rule; ordinary process starts stay at level 0. Expect a handful of alerts per action, not thousands.
4. **Soft lockup on the Wazuh VM.** One `watchdog: BUG: soft lockup - CPU#4 stuck for 22s!` appeared at about 17:09, during the dashboard install, the most CPU-heavy stage. All services recovered, and only one lockup was seen. The likely cause is host overcommitment: 16 GB / 6 vCPU for the server plus the agents, or Hyper-V/VBS on the Windows host slowing VMware down. The 11-minute dashboard install points the same way. Check after each new VM with:
   ```bash
   sudo dmesg | grep -i "soft lockup"
   ```
5. **Renaming the manager affects dashboard filters.** Threat Hunting pins a `manager.name: <hostname>` filter automatically. Alerts stored under an old hostname would be hidden by it. (Here the hostname was `server` from the start, so nothing was lost.)
6. **Use the dashboard's deployment wizard for agents.** It guarantees the agent version matches the server.
7. **Plan VM sizes before building.** VMware wizard defaults and generous settings add up quickly. Agents need about 2 GB; the indexer is the component that actually needs RAM.

---

## 11. Operations

### 11.1 Shutdown order

1. Agents first: `sudo poweroff` on agent-linux; *Start → Shut down* on agent-windows.
2. The Wazuh server last: `sudo poweroff`.
3. Close VMware, then shut down the host.

**Never shut down the host with VMs still running.** A forced power-off can corrupt the indexer's data.

### 11.2 Startup order

1. Host → VMware → **Wazuh server first**. Wait 3–5 minutes for the indexer; the message "dashboard server is not ready yet" is normal during that time.
2. Start the agents. They reconnect automatically: services are enabled at boot, and agents keep retrying until the manager answers.
3. Health check:
   ```bash
   sudo systemctl status wazuh-indexer wazuh-manager wazuh-dashboard --no-pager | grep Active
   ```

VMware *Suspend* is fine for short breaks; chrony corrects the clock after resume. For longer breaks, shut down properly.

### 11.3 Snapshots (recommended)

| VM | Snapshot | State |
|---|---|---|
| wazuh | `clean-ubuntu` | OS prepared, before Wazuh |
| wazuh | `wazuh-installed` | Wazuh installed and verified |
| agent-linux | `clean-ubuntu` | OS prepared |
| agent-linux | `agent-enrolled` | Agent active |
| agent-windows | `clean-win` | OS configured, before the agent |
| agent-windows | `agent-enrolled` | Agent active |
| agent-windows | `sysmon-enabled` | Sysmon and all log channels collected |
| agent-windows | `pre-atomic` | **Take before Phase 1** |

---

## 12. Open items

- [ ] **Triage rule 92213 (level 15)** from 15:10:10: check `data.win.eventdata.image` and `targetFilename`, then decide whether it's benign or suspicious.
- [ ] Record the host's hardware (cores, threads, RAM) and right-size the VMs. The Wazuh VM should probably be 8 GB / 4 vCPU unless the host has 32 GB or more.
- [ ] Confirm the Windows evaluation's expiry date (`slmgr /xpr`) and note it here.
- [ ] Write a tuning rule for the SCA false positives (92066 / 92201 when the parent process is the Wazuh agent).
- [ ] Save a Threat Hunting view with the `commandLine`, `parentCommandLine` and `image` columns.

---

## 13. Next steps

### Phase 1: Atomic Red Team on agent-windows

- Snapshot `pre-atomic`. Add a Defender exclusion for `C:\AtomicRedTeam` and turn off real-time protection. Turning it off should itself raise a Defender alert (event 5001).
- Install `Invoke-AtomicRedTeam` and `-getAtomics`.
- For each technique: `-ShowDetailsBrief` → `-GetPrereqs` → run → search `rule.mitre.id` → `-Cleanup`.
- First techniques: T1087.001, T1547.001, T1053.005, T1136.001, T1003.001.
- Record each result (detected? rule ID, level). Write custom rules for the gaps.
- Re-enable Defender afterwards, or revert to the snapshot.

### Phase 2: Kali Linux

- Kali VM at 192.168.211.40 (2 GB / 2 vCPU). Power off agent-windows while it runs, to save host resources.
- Hydra SSH brute force against agent-linux, which should trigger Wazuh's brute-force rules.
- nmap scan, which is expected to be mostly invisible to a host-based SIEM.
- Configure **Active Response** so a brute-force alert automatically blocks the attacker's IP.

### Later

- File integrity monitoring in real time on Linux.
- Wazuh vulnerability detection review.
- Promote the Windows server to an AD domain controller for identity-attack scenarios.
- Multi-node Wazuh (Option B) as a separate project.
