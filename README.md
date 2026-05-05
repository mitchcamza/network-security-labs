# Network Security Lab Portfolio

This repository contains hands-on labs focused on **network traffic analysis, attack simulation, and security controls**.

The goal is to demonstrate practical skills aligned with a **Network Security Analyst role**, including:

* Identifying abnormal network behavior
* Analyzing packet-level traffic
* Simulating real-world attack scenarios
* Implementing and validating mitigation strategies

---

## Focus Areas

* **Traffic Analysis** — Wireshark, packet inspection, protocol behavior
* **Attack Simulation** — Nmap scans, brute force attempts, abnormal traffic generation
* **Detection & Investigation** — identifying patterns in malicious activity
* **Security Controls** — firewall rules, access control, segmentation concepts

---

## Labs

### SSH Brute Force Detection & Mitigation

[ssh-brute-force-detection](./labs/ssh-brute-force-detection/README.md)

Simulates an SSH brute-force attack in a virtualized environment and demonstrates detection and mitigation techniques.

**Key Concepts:**

* Identifying repeated authentication attempts
* Analyzing SSH traffic using Wireshark
* Detecting abnormal connection patterns
* Implementing IP allowlisting using firewall rules
* Validating mitigation through re-testing

---

## Planned Labs

### Port Scanning Detection

* Detect SYN scans using Wireshark
* Analyze TCP handshake anomalies
* Identify reconnaissance activity

---

### DNS Traffic Analysis

* Capture and analyze DNS queries
* Identify suspicious or abnormal request patterns
* Understand DNS as a potential attack vector

---

### Firewall & Network Segmentation

* Simulate segmented networks
* Apply access control rules between systems
* Validate isolation and restricted communication

---

### Authentication & Access Hardening

* Enforce SSH key-based authentication
* Disable password-based login
* Explore layered access control strategies

---

## Getting Started

1. Navigate to the `labs/` directory
2. Select a lab and follow its README
3. Each lab includes:

   * Environment setup
   * Attack/traffic simulation
   * Analysis steps
   * Mitigation and validation

---

## License

This repository is licensed under the MIT License.
