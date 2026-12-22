# Task 2 — Network Security & Scanning

<p align="center">
  <img src="https://img.shields.io/badge/Internship-ApexPlanet-blue?style=for-the-badge" alt="ApexPlanet Internship">
  <img src="https://img.shields.io/badge/Focus-Network%20Security-red?style=for-the-badge" alt="Network Security">
  <img src="https://img.shields.io/badge/Platform-Kali%20Linux-purple?style=for-the-badge" alt="Kali Linux">
  <img src="https://img.shields.io/badge/Status-Completed-success?style=for-the-badge" alt="Completed">
</p>

<p align="center">
  <b>Hands-on Network Reconnaissance, Port Scanning, Vulnerability Assessment, Packet Analysis & Firewall Configuration</b>
</p>

---

## About This Project

This repository documents **Task 2: Network Security & Scanning**, completed as part of the Cybersecurity & Ethical Hacking Internship at **ApexPlanet Software Pvt. Ltd.**

The objective of this task was to gain practical experience in identifying network services, performing reconnaissance, examining potential security weaknesses, analysing network traffic, and understanding basic firewall configurations.

Instead of relying only on theoretical concepts, I performed hands-on exercises in an isolated virtual lab using Kali Linux and Metasploitable2.

## Objectives

- Understand passive and active network reconnaissance.
- Discover active hosts and identify exposed network services.
- Perform TCP and UDP port scanning using Nmap.
- Identify service versions and operating system information.
- Investigate potential vulnerabilities using Nmap NSE scripts.
- Analyse HTTP, FTP, DNS and TCP traffic using Wireshark.
- Understand firewall filtering and verify its impact through network scans.

## Lab Environment

All active testing was performed inside a controlled VMware Host-Only network.

| Component | Configuration |
|---|---|
| Host System | Windows |
| Virtualization | VMware Workstation |
| Attacker Machine | Kali Linux |
| Target Machine | Metasploitable2 |
| Network Configuration | Host-Only |
| Kali IP Address | `192.168.137.130` |
| Target IP Address | `192.168.137.131` |

### Tools & Technologies

| Tool | Purpose |
|---|---|
| Kali Linux | Security testing environment |
| Nmap | Host discovery, port and service scanning |
| Wireshark | Network packet analysis |
| Netcat | Banner grabbing |
| WHOIS | Domain registration information |
| nslookup | DNS lookup |
| iptables | Linux firewall configuration |
| VMware Workstation | Virtual lab environment |

---

## Practical Activities

### 01 — Network Reconnaissance

Performed reconnaissance exercises to understand how network and domain information can be collected.

**Activities performed:**
- WHOIS lookup
- DNS enumeration using `nslookup`
- Google Dorking
- Shodan exploration
- Network host discovery using Nmap
- Service banner grabbing using Netcat

**Key Observation:**

Successfully identified the active machines in the isolated lab network and retrieved the FTP service banner from the Metasploitable2 target.

### 02 — Port & Service Scanning

Used Nmap to investigate the exposed TCP and UDP services running on Metasploitable2.

**Scanning techniques:**

| Scan Type | Command |
|---|---|
| TCP SYN Scan | `sudo nmap -sS 192.168.137.131` |
| UDP Scan | `sudo nmap -sU --top-ports 20 192.168.137.131` |
| Service Detection | `sudo nmap -sV 192.168.137.131` |
| OS Detection | `sudo nmap -O 192.168.137.131` |

**Key Findings:**

- Identified 23 open TCP ports during the TCP SYN scan.
- Discovered UDP services including DNS and NetBIOS.
- Identified service versions such as vsftpd, OpenSSH, Apache, MySQL and PostgreSQL.
- Detected an older Linux 2.6 kernel family through OS fingerprinting.

These findings demonstrate how exposed services can increase a system's attack surface.

### 03 — Vulnerability Assessment

Performed vulnerability checks using Nmap's NSE vulnerability scripts.

**Command used:**

```bash
sudo nmap -sV --script vuln 192.168.137.131
```

**Key Observation:**

- The FTP service running vsftpd 2.3.4 was flagged by the `ftp-vsftpd-backdoor` script.
- The script reported a root-level response associated with CVE-2011-2523.
- Additional SSH vulnerability references were reported based on version information and require separate verification.

**Important:** These are Nmap NSE-based findings. A dedicated OpenVAS or Nessus vulnerability scan was not performed, so this section does not claim a complete vulnerability assessment.

### 04 — Network Traffic Analysis with Wireshark

Captured and examined network packets to understand how different protocols communicate.

**Traffic analysed:**

| Protocol / Traffic | Analysis |
|---|---|
| HTTP | Observed HTTP requests and responses |
| FTP | Inspected FTP control traffic and observed plaintext login credentials in the lab |
| DNS | Examined DNS queries and corresponding responses |
| TCP | Analysed SYN and SYN-ACK packets during a controlled Nmap scan |

**Key Learning:**

- HTTP traffic can expose request and response information.
- Unencrypted FTP can transmit usernames and passwords in readable form.
- DNS queries and responses help explain domain name resolution.
- TCP SYN and SYN-ACK packets are important parts of the TCP connection establishment process.

**Note:** TCP SYN traffic was analysed using a controlled scan. No actual SYN flood or denial-of-service attack was performed.

### 05 — Firewall Configuration Using iptables

Explored basic Linux firewall filtering by temporarily blocking TCP port 80 on Metasploitable2.

**Firewall rule used:**

```bash
sudo iptables -I INPUT 1 -p tcp --dport 80 -j DROP
```

**Verification command:**

```bash
sudo iptables -L INPUT -n -v --line-numbers
```

**Testing procedure:**

1. Performed an Nmap scan before applying the firewall rule.
2. Added a temporary rule to block incoming TCP traffic on port 80.
3. Repeated the Nmap scan to observe the effect of the firewall.
4. Removed the temporary rule.
5. Performed another scan to verify that port 80 was accessible again.

**Rule removal:**

```bash
sudo iptables -D INPUT -p tcp --dport 80 -j DROP
```

This exercise demonstrated how firewall rules can control incoming network traffic and affect port visibility during network scanning.

---

## Repository Structure

```text
Task-2-Network-Security-and-Scanning/
│
├── README.md
│
├── Reconnaissance/
│
├── Nmap-Scanning/
│
├── Vulnerability-Scanning/
│
├── Wireshark-Analysis/
│
├── Firewall-Basics/
│
├── Reports/
│
└── Screenshots/
```

Detailed reports, command outputs and supporting screenshots will be organized in the corresponding directories.

## Key Learning Outcomes

Through this task, I gained practical experience in:

- Performing basic network reconnaissance.
- Discovering hosts and identifying exposed services.
- Using Nmap for TCP, UDP, service and OS detection.
- Investigating potential vulnerabilities using NSE scripts.
- Analysing network protocols and packet behaviour with Wireshark.
- Understanding the security risks of unencrypted FTP communication.
- Configuring and verifying basic firewall rules using iptables.

## Scope & Ethical Considerations

All active scanning and firewall testing were conducted against my own intentionally vulnerable Metasploitable2 virtual machine within an isolated Host-Only lab network.

No unauthorised systems or public IP addresses were targeted.

---

## Internship Information

**Organization:** ApexPlanet Software Pvt. Ltd.  
**Internship:** Cybersecurity & Ethical Hacking  
**Task:** Task 2 — Network Security & Scanning  
**Environment:** Kali Linux + Metasploitable2

---

<p align="center">
  <b>Learning by Doing | Building Practical Cybersecurity Skills</b>
</p> intentionally vulnerable Metasploitable2 virtual machine in an isolated lab environment.
