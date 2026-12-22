# Nmap Port & Service Scanning Report

## 1. Introduction

Nmap (Network Mapper) is a network scanning tool used to discover hosts, identify open ports, detect services and obtain operating system information.

This practical was performed against the Metasploitable2 virtual machine in an isolated Host-Only network.

## 2. Target Information

| Parameter | Details |
|---|---|
| Target | Metasploitable2 |
| Target IP | 192.168.137.131 |
| Attacker | Kali Linux |
| Tool | Nmap |

## 3. TCP SYN Scan

**Objective:** Identify open TCP ports on the target.

**Command:**
```bash
sudo nmap -sS 192.168.137.131
```

**Result:** 23 open TCP ports were identified.

| Port | Service |
|---|---|
| 21 | FTP |
| 22 | SSH |
| 23 | Telnet |
| 25 | SMTP |
| 53 | DNS |
| 80 | HTTP |
| 111 | RPCBind |
| 139 | NetBIOS |
| 445 | SMB |
| 512 | Exec |
| 513 | Login |
| 514 | Shell |
| 1099 | Java RMI |
| 1524 | Bindshell |
| 2049 | NFS |
| 2121 | FTP |
| 3306 | MySQL |
| 5432 | PostgreSQL |
| 5900 | VNC |
| 6000 | X11 |
| 6667 | IRC |
| 8009 | AJP13 |
| 8180 | HTTP Proxy / Tomcat |

## 4. UDP Scan

**Objective:** Identify UDP services and their port states.

**Command:**
```bash
sudo nmap -sU --top-ports 20 192.168.137.131
```

**Important observations:**

- UDP port 53: Open
- UDP port 137: Open
- UDP ports 68, 69 and 138: Open|Filtered
- Several other tested ports were closed.

**Learning:** UDP scanning helps identify services that communicate without TCP connections. The `open|filtered` state means Nmap could not determine whether a port was open or filtered.

## 5. Service Version Detection

**Objective:** Identify the software and version running on open ports.

**Command:**
```bash
sudo nmap -sV 192.168.137.131
```

**Selected findings:**

| Port | Detected Service / Version |
|---|---|
| 21 | vsftpd 2.3.4 |
| 22 | OpenSSH 4.7p1 |
| 25 | Postfix SMTP |
| 53 | ISC BIND 9.4.2 |
| 80 | Apache httpd 2.2.8 |
| 3306 | MySQL 5.0.51a |
| 5432 | PostgreSQL 8.3.x |
| 5900 | VNC protocol 3.3 |
| 6667 | UnrealIRCd |

## 6. Operating System Detection

**Objective:** Estimate the target operating system.

**Command:**
```bash
sudo nmap -O 192.168.137.131
```

**Observed results:**

- Device type: General purpose
- Operating system family: Linux
- Estimated kernel range: Linux 2.6.9–2.6.33
- Network distance: 1 hop

**Learning:** OS detection uses network responses and fingerprinting to estimate the operating system of a target.

## 7. Key Findings

- 23 open TCP ports were identified.
- Multiple services were running older software versions.
- UDP services were discovered.
- The target was identified as a Linux-based system.
- Several exposed services may increase the attack surface.

## 8. Conclusion

Nmap scanning provided practical experience in TCP and UDP scanning, service identification and operating system detection.

The results demonstrate why network administrators should regularly review exposed services, remove unnecessary services and maintain updated software.

## 9. Lab Safety

All scans were performed against the intentionally vulnerable Metasploitable2 virtual machine within an isolated Host-Only network. No unauthorised external systems were scanned.
