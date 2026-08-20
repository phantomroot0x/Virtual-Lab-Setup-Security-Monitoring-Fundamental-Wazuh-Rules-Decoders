# 🛡️ Wazuh SOC Detection & Monitoring Lab

<p align="center">

<img src="https://img.shields.io/badge/SOC-Detection%20Lab-00ff9c?style=for-the-badge&logo=shield&logoColor=white" />
<img src="https://img.shields.io/badge/Wazuh-SIEM-00a8ff?style=for-the-badge&logo=wazuh&logoColor=white" />
<img src="https://img.shields.io/badge/Kali%20Linux-Agent-557C94?style=for-the-badge&logo=kalilinux&logoColor=white" />
<img src="https://img.shields.io/badge/VirtualBox-Lab-183A61?style=for-the-badge&logo=virtualbox&logoColor=white" />

<br>

<img src="https://img.shields.io/badge/MITRE%20ATT%26CK-T1110-red?style=flat-square" />
<img src="https://img.shields.io/badge/Detection-Validated-success?style=flat-square" />
<img src="https://img.shields.io/badge/RBAC-Read--Only-blue?style=flat-square" />

</p>

<p align="center">
  <b>🔎 Practical Security Monitoring • Custom Detection Engineering • SOC Operations</b>
</p>

---

## 🛰️ Project Overview

This project documents the development of a **hands-on Security Operations Center (SOC) monitoring lab** using **Wazuh SIEM**, **Kali Linux**, and **VirtualBox**.

The lab progresses from building the virtual security environment to developing and validating a custom detection pipeline:

```text
                ┌─────────────────────────────┐
                │        SECURITY EVENT       │
                │     Failed Login Attempt    │
                └──────────────┬──────────────┘
                               │
                               ▼
                ┌─────────────────────────────┐
                │        Kali Linux            │
                │       Wazuh Agent            │
                └──────────────┬──────────────┘
                               │
                         Log Forwarding
                               │
                               ▼
                ┌─────────────────────────────┐
                │       Wazuh Manager         │
                │                             │
                │  ┌───────────────────────┐  │
                │  │ Custom Decoder        │  │
                │  │ Extract username/IP   │  │
                │  └───────────┬───────────┘  │
                │              ▼              │
                │  ┌───────────────────────┐  │
                │  │ Custom Detection Rule │  │
                │  │ Rule ID: 100003       │  │
                │  │ Level: 10              │  │
                │  └───────────┬───────────┘  │
                └──────────────┼──────────────┘
                               │
                               ▼
                ┌─────────────────────────────┐
                │       Wazuh Dashboard       │
                │                             │
                │  Alert → Investigation →    │
                │  Visualization → Response  │
                └─────────────────────────────┘
```

---

# 🎯 Objectives

The primary objectives of this project were to:

* Build an isolated SOC laboratory environment.
* Deploy and configure a Wazuh Manager.
* Connect a Kali Linux endpoint as a Wazuh Agent.
* Validate endpoint-to-manager communication.
* Generate controlled security events.
* Test authentication-failure detection.
* Test File Integrity Monitoring (FIM).
* Generate network reconnaissance activity using Nmap.
* Develop a custom Wazuh decoder.
* Develop a custom Wazuh detection rule.
* Map the detection to **MITRE ATT&CK T1110 — Brute Force**.
* Validate the detection using `wazuh-logtest`.
* Verify the alert in the Wazuh Dashboard.
* Build a saved search and visualization.
* Configure a read-only SOC Analyst role using RBAC.

---

# 🏗️ Lab Architecture

```text
                         ┌───────────────────┐
                         │    HOST SYSTEM    │
                         │      Windows      │
                         └─────────┬─────────┘
                                   │
                         VirtualBox NAT Network
                           192.168.100.0/24
                                   │
                 ┌─────────────────┴─────────────────┐
                 │                                   │
                 ▼                                   ▼
       ┌──────────────────┐               ┌────────────────────┐
       │    Kali Linux    │               │    Wazuh Server    │
       │                  │               │                    │
       │ 192.168.100.4    │               │ 192.168.100.3      │
       │                  │               │                    │
       │  Wazuh Agent     │──────────────▶│ Wazuh Manager      │
       │  Nmap            │     Logs      │ Wazuh Indexer      │
       │  Test Events     │               │ Wazuh Dashboard   │
       └──────────────────┘               └────────────────────┘
```

### Network Configuration

| Component           | Configuration          |
| ------------------- | ---------------------- |
| Network             | VirtualBox NAT Network |
| Subnet              | `192.168.100.0/24`     |
| Wazuh Server        | `192.168.100.3`        |
| Kali Linux          | `192.168.100.4`        |
| Monitoring Platform | Wazuh                  |
| Endpoint            | Kali Linux             |

The lab used a NAT Network with both Kali Linux and Wazuh connected to the same `192.168.100.0/24` subnet.

---

# 🧰 Technology Stack

| Technology             | Purpose                                      |
| ---------------------- | -------------------------------------------- |
| 🛡️ **Wazuh**          | SIEM, log analysis, detection and monitoring |
| 🐉 **Kali Linux**      | Security testing endpoint                    |
| 📦 **VirtualBox**      | Virtualized laboratory infrastructure        |
| 🔎 **Nmap**            | Network reconnaissance testing               |
| 📊 **Wazuh Dashboard** | Alert investigation and visualization        |
| 🧪 **wazuh-logtest**   | Decoder and rule validation                  |
| 🎯 **MITRE ATT&CK**    | Adversary technique mapping                  |
| 🔐 **RBAC**            | Least-privilege SOC access control           |

---

# 🚀 Phase 1 — Virtual SOC Lab Setup

## 1. Virtualization

Hardware virtualization was verified in BIOS/UEFI before deploying the virtual machines.

VirtualBox was then used to host the security laboratory.

## 2. Kali Linux

Kali Linux was imported as a pre-built VirtualBox image and configured as the monitored security endpoint.

Initial system maintenance:

```bash
sudo apt update && sudo apt upgrade -y
```

A clean VM snapshot was also created before continuing with the laboratory activities.

## 3. Security Tool Validation

The following security tools were verified:

```bash
msfconsole --version
nmap --version
wireshark --version
```

## 4. Wazuh Deployment

The Wazuh OVA was imported into VirtualBox and configured with the required resources.

The deployment consists of:

```text
Wazuh Agent
     │
     ▼
Wazuh Manager
     │
     ├── Wazuh Indexer
     │
     └── Wazuh Dashboard
```

The three core Wazuh services were verified as active:

```bash
sudo systemctl status wazuh-manager
sudo systemctl status wazuh-indexer
sudo systemctl status wazuh-dashboard
```

---

# 🔗 Phase 2 — Wazuh Agent Deployment

The Kali Linux machine was configured as a Wazuh endpoint.

### Install prerequisites

```bash
sudo apt install curl gnupg apt-transport-https -y
```

### Add Wazuh GPG Key

```bash
curl -s https://packages.wazuh.com/key/GPG-KEY-WAZUH | \
sudo gpg --dearmor -o /usr/share/keyrings/wazuh.gpg
```

### Add Repository

```bash
echo "deb [signed-by=/usr/share/keyrings/wazuh.gpg] \
https://packages.wazuh.com/4.x/apt/ stable main" | \
sudo tee /etc/apt/sources.list.d/wazuh.list

sudo apt update
```

### Install Agent

```bash
WAZUH_MANAGER="192.168.100.3" \
sudo apt install wazuh-agent -y
```

### Start Agent

```bash
sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
```

The agent was successfully connected to the Wazuh Manager and appeared as **Active** in the Dashboard.

---

# 🧪 Phase 3 — Detection Validation

Before developing custom detection logic, several security events were generated to verify the monitoring environment.

## 🔴 Test 1 — Failed SSH Logins

Five failed SSH authentication attempts were generated:

```bash
for i in {1..5}; do
  ssh wronguser@192.168.100.3 2>/dev/null || true
done
```

### Result

Wazuh successfully detected the authentication failures and generated security alerts.

---

## 🟠 Test 2 — File Integrity Monitoring

A file was created, modified and deleted within `/etc`.

```bash
sudo touch /etc/test_wazuh_lab.txt

echo 'Wazuh FIM test' | \
sudo tee /etc/testfile_wazuh_lab.txt

sudo rm /etc/testfile_wazuh_lab.txt
```

### Result

Wazuh generated File Integrity Monitoring events for the file activity.

---

## 🟡 Test 3 — Network Reconnaissance

An Nmap scan was performed against the Wazuh server:

```bash
sudo nmap -sS -sV -O 192.168.100.3
```

### Important Finding

The scan itself did **not** produce a dedicated port-scan alert in Wazuh.

Instead, Wazuh generated **Rule ID 5402**, associated with execution of a privileged command.

This demonstrated an important SOC lesson:

> **SIEM visibility does not automatically equal network intrusion detection.**

Dedicated network-scan detection would require integration with a Network IDS such as **Suricata or Zeek**.

---

# ⚙️ Phase 4 — Custom Detection Engineering

The main detection-engineering objective was to create a custom pipeline capable of detecting failed-login events from an application log.

```text
Raw Log
   │
   ▼
Custom Decoder
   │
   ├── username
   └── srcip
   │
   ▼
Custom Rule
   │
   ├── Rule ID: 100003
   ├── Level: 10
   └── MITRE: T1110
   │
   ▼
Wazuh Alert
   │
   ▼
Dashboard Investigation
```

---

# 🧩 Custom Log Source

The Wazuh Agent was configured to monitor:

```text
/var/log/myapp.log
```

Configuration:

```xml
<localfile>
  <log_format>syslog</log_format>
  <location>/var/log/myapp.log</location>
</localfile>
```

The custom log source was added to the agent configuration so events could be forwarded to the Wazuh Manager.

---

# 🔍 Custom Wazuh Decoder

A custom decoder was created to parse failed-login messages.

```xml
<decoder name="custom_failed_login">
  <prematch>^ALERT:</prematch>
  <regex>^ALERT: User (\w+) failed login from ([0-9.]+)</regex>
  <order>username,srcip</order>
</decoder>
```

### Extracted Fields

| Field      | Description                              |
| ---------- | ---------------------------------------- |
| `username` | Account associated with the failed login |
| `srcip`    | Source IP address                        |

The decoder's responsibility is to **extract structured information** from raw log data.

---

# 🚨 Custom Detection Rule

A custom Wazuh rule was created using Rule ID `100003`.

```xml
<group name="my_app">
  <rule id="100003" level="10">
    <decoded_as>custom_failed_login</decoded_as>

    <description>
      Custom App: Failed login attempt detected
      for user $(username) from $(srcip)
    </description>

    <mitre>
      <id>T1110</id>
    </mitre>

  </rule>
</group>
```

### Detection Metadata

| Property     | Value             |
| ------------ | ----------------- |
| Rule ID      | `100003`          |
| Severity     | `10`              |
| Detection    | Failed Login      |
| MITRE ATT&CK | `T1110`           |
| Technique    | Brute Force       |
| Tactic       | Credential Access |

The rule was designed to evaluate the fields extracted by the custom decoder and generate an alert when the expected failed-login event was observed.

---

# 🧪 Detection Testing

A controlled test event was generated:

```bash
echo 'APP_ALERT: user=admin src_ip=192.168.1.50 action=failed_login msg="Invalid password attempt"' \
>> /var/log/myapp.log
```

The event was then tested using:

```bash
sudo /var/ossec/bin/wazuh-logtest
```

`wazuh-logtest` was used to validate the decoding and rule-matching process before relying on live traffic.

---

# 📡 Live Alert Validation

After offline validation, the event was generated again through the monitored endpoint.

The resulting event was verified in:

```text
Wazuh Dashboard
       │
       ├── Threat Hunting → Events
       │
       └── Discover
              │
              └── rule.id:100003
```

The live event exposed fields including:

```text
agent.ip
data.action
data.srcuser
data.src_ip
decoder.name
full_log
rule.description
rule.mitre.id
rule.mitre.tactic
rule.mitre.technique
```

This validated the complete:

**Agent → Manager → Decoder → Rule → Alert → Dashboard**

pipeline.

---

# 📊 SOC Visualization

A saved search named:

```text
My_App Failed Logins
```

was created using:

```text
rule.id:100003
```

A visualization named:

```text
Login Failure Trend
```

was then added to:

```text
MyApp Security Dashboard
```

This provides a simple SOC-style view for monitoring failed-login activity over time.

---

# 🔐 Phase 5 — SOC Analyst RBAC

The project also demonstrates **least-privilege access** using Wazuh Role-Based Access Control.

### Configuration

```text
SOC Analyst
     │
     ▼
Read-Only Role
     │
     ├── View Security Events       ✅
     ├── View Dashboards            ✅
     ├── Investigate Alerts         ✅
     │
     ├── Modify Rules               ❌
     ├── Administrative Changes     ❌
     └── Unrestricted API Access    ❌
```

The read-only SOC Analyst account was tested through a private/incognito browser session to verify that security events could be viewed while administrative capabilities remained restricted.

---

# 🎯 MITRE ATT&CK Mapping

| Technique   | ID        | Tactic            | Detection Context             |
| ----------- | --------- | ----------------- | ----------------------------- |
| Brute Force | **T1110** | Credential Access | Custom failed-login detection |

The custom rule was mapped to **T1110 — Brute Force**, providing a standardized ATT&CK context for the detection.

---

# 📸 Evidence

Screenshots documenting the lab are organized in the project repository.

Suggested structure:

```text
screenshots/
├── 01-virtualization/
├── 02-virtualbox/
├── 03-kali/
├── 04-wazuh/
├── 05-agent/
├── 06-security-events/
├── 07-custom-decoder/
├── 08-custom-rule/
├── 09-logtest/
├── 10-dashboard/
└── 11-rbac/
```

Recommended evidence includes:

* VirtualBox network configuration
* Kali Linux setup
* Wazuh OVA deployment
* Wazuh service status
* Active Wazuh Agent
* Failed SSH alerts
* FIM alerts
* Nmap activity
* Custom decoder
* Custom rule
* `wazuh-logtest`
* Live Rule `100003` alert
* Login Failure Trend visualization
* Read-only SOC Analyst access

---

# 📁 Repository Structure

```text
wazuh-soc-detection-lab/
│
├── README.md
│
├── configs/
│   ├── custom_myapp_decoder.xml
│   ├── custom_myapp_rules.xml
│   └── ossec.conf.example
│
├── screenshots/
│   ├── 01-virtualization/
│   ├── 02-virtualbox/
│   ├── 03-kali/
│   ├── 04-wazuh/
│   ├── 05-agent/
│   ├── 06-security-events/
│   ├── 07-custom-decoder/
│   ├── 08-custom-rule/
│   ├── 09-logtest/
│   ├── 10-dashboard/
│   └── 11-rbac/
│
└── documentation/
    └── lab-report.pdf
```

---

# 🧠 Key SOC Lessons

### 01 — Detection Engineering

A SIEM becomes significantly more useful when analysts can create custom decoders and rules for organization-specific log sources.

### 02 — Detection ≠ Visibility

The Nmap test demonstrated that seeing command execution is not the same as detecting network reconnaissance. Network-level detection may require a dedicated IDS such as Suricata or Zeek.

### 03 — Validate Before Deployment

`wazuh-logtest` provides a fast way to test decoder and rule logic before relying on live events.

### 04 — Least Privilege Matters

A SOC analyst should not automatically receive administrative privileges. RBAC can separate investigation capabilities from configuration and administrative functions.

---

# 🏁 Final Result

The completed laboratory demonstrates an end-to-end SOC monitoring workflow:

```text
             SECURITY EVENT
                    │
                    ▼
             KALI LINUX
                    │
                    ▼
             WAZUH AGENT
                    │
                    ▼
             WAZUH MANAGER
                    │
          ┌─────────┴─────────┐
          ▼                   ▼
       DECODER               LOG
          │                 PARSING
          ▼
         RULE
          │
          ▼
     MITRE T1110
          │
          ▼
        ALERT
          │
          ▼
   WAZUH DASHBOARD
          │
     ┌────┴────┐
     ▼         ▼
 INVESTIGATE  VISUALIZE
```

The lab successfully demonstrated virtual SOC infrastructure, endpoint monitoring, security-event generation, custom detection engineering, decoder/rule validation, MITRE ATT&CK mapping, dashboard visualization, and least-privilege SOC access.

---

# 📚 Skills Demonstrated

```text
SOC OPERATIONS
████████████████████████████████████████

SIEM / WAZUH
████████████████████████████████████████

LOG ANALYSIS
████████████████████████████████████████

DETECTION ENGINEERING
████████████████████████████████████████

MITRE ATT&CK
████████████████████████████████████████

LINUX
████████████████████████████████████████

NETWORK SECURITY
████████████████████████████████████████

RBAC / LEAST PRIVILEGE
████████████████████████████████████████
```

---

# ⚠️ Lab Disclaimer

This project was performed in an isolated laboratory environment for **educational and defensive security monitoring purposes**.

All security events, authentication failures, file changes, and network scans were intentionally generated against the author's own virtual machines.

Do not reproduce security testing against systems without explicit authorization.

---

# 👤 Author

**Muhammad Zubair**

Cybersecurity Student | SOC & Security Monitoring

> Building practical cybersecurity skills through hands-on security labs, detection engineering, and defensive monitoring.

---

<p align="center">

### 🛡️ Detect • Investigate • Understand • Improve

**Built as a personal cybersecurity project**

</p>
