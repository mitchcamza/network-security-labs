# SSH Brute Force Detection & Mitigation Lab

## Overview

This lab simulates an **SSH brute force attack** within a virtualized environment and demonstrates how to **detect, analyze, and mitigate** the attack using network traffic analysis and firewall-based access control.

The objective is to build practical skills in:

* Identifying abnormal network behavior
* Analyzing traffic using Wireshark
* Implementing secure access controls (IP allowlisting)



---

## Objectives

* Simulate SSH brute force activity from an attacker machine
* Capture and analyze network traffic during the attack
* Identify patterns associated with brute force attempts
* Implement firewall rules to restrict SSH access
* Validate mitigation effectiveness through re-testing

---

## Lab Environment

### Virtual Machines

* **Attacker:** Kali Linux
* **Target:** Ubuntu Server
* **Network:** Internal virtual network (isolated)

---

## Network Diagram

```mermaid
flowchart LR
    A[Kali Linux<br>Attacker] -->|SSH Brute Force / Nmap Scan| B[Internal Virtual Network]
    C["Client VM<br/>(Optional)"] --> B
    B --> D[Ubuntu Server<br>Target]

    subgraph Network Environment
        B
    end

    style A fill:#ffcccc,stroke:#ff0000,stroke-width:2px
    style D fill:#ccffcc,stroke:#00aa00,stroke-width:2px
    style C fill:#cce5ff,stroke:#0066cc,stroke-width:2px
```
---

## Tools Used

* [Wireshark](https://www.wireshark.org) (traffic capture & analysis)
* [Nmap](https://nmap.org/book/man.html) (network scanning)
* [Hydra](https://www.kali.org/tools/hydra/) (ssh attack simulation)
* [UFW](https://help.ubuntu.com/community/UFW) (firewall configuration)

---

## Attack Simulation

### 1. Network Scan

A SYN scan was performed to identify open ports on the target machine:

```bash
nmap -sS <target-ip>
```

Expected outcome:

* Port 22 (SSH) identified as open

![nmap scan](./screenshots/nmap-scan.png)

---

### 2. SSH Brute Force Simulation

Repeated SSH login attempts were made to simulate a brute force attack:

```bash
hydra -l <user> -P <path-to-wordlist> ssh://<target-ip-address>
```

Observed behavior:

* Multiple failed authentication attempts
* Repeated connection attempts over a short period
* In this case, the target user's password was found in the wordlist and we successfully established an SSH connection to the target!

![ssh successful attempt using hydra](./screenshots/ssh-attempts.png)

---

## 🔍 Traffic Analysis Overview (Wireshark)

Traffic was captured during the attack to analyze patterns.

### Display Filters Used

```bash
# Show all packets with SYN flag set
tcp.flags.syn == true 

# Show packets with both SYN and ACK flags set (TCP handshake response)
tcp.flags.syn == true && tcp.flags.ack == true

# Show all traffic on SSH port (port 22)
tcp.port == 22
```

### Observations

* Repeated TCP connection attempts (SYN packets) during the port scan
* Consistent source IP generating high-frequency requests
![Repeated TCP connection attempts](./screenshots/wireshark-syn.png)

* TCP handshake completion (SYN-ACK response) confirms port 22 is open and reachable
![TCP Handshake completion](./screenshots/wireshark-syn-ack.png)

* Multiple SSH session initiations during the brute force attempt
![Multiple SSH sessions](./screenshots/wireshark-tcp-22.png)

---

## Mitigation Strategy (IP Allowlisting)

Instead of disabling SSH entirely, access was restricted to a **trusted IP address** using firewall rules.

Note: IP allowlisting is just one of many mitigation methods; other approaches include Fail2Ban, enforcing SSH key-based authentication, rate limiting, and IDS/IPS-based protections.

### UFW Configuration

Allow SSH only from a trusted IP:

```bash
sudo ufw allow from <trusted-ip> to any port 22 proto tcp
```

Deny all other SSH access:

```bash
sudo ufw deny 22
```

Verify rules:

```bash
sudo ufw status numbered
```

![ufw rules](./screenshots/ufw-status-numbered.png)

---

### Security Rationale

* Reduces exposure to brute force attacks
* Enforces **least privilege access**
* Reflects real-world production practices

---

## Validation

After applying firewall rules:

* Attack simulation was repeated
* Unauthorized SSH attempts were blocked
* Traffic patterns showed reduced/denied connections

![SSH traffic blocked](./screenshots/blocked-ssh-traffic.png)
![Wireshark SSH trafiic blocked](./screenshots/wireshark-blocked-ssh-traffic.png)

---

## Before vs After Comparison

| Scenario          | Behavior                                            |
| ----------------- | --------------------------------------------------- |
| Before Mitigation | Repeated successful connection attempts to SSH port |
| After Mitigation  | Unauthorized connections blocked by firewall        |

---

## Future Improvements

* Implement Fail2Ban for automated blocking
* Enforce SSH key-based authentication
* Introduce network segmentation between attacker and target
* Expand detection using IDS tools (e.g., Suricata)

---
