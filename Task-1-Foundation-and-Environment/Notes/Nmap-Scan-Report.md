# Nmap Network Scanning Report

**ApexPlanet Cybersecurity Internship – Task 1**

## 1. Objective

The objective of this activity was to understand Nmap and perform network scanning to identify open ports, running services, and service versions on a target machine.

## 2. Lab Environment

| Component | Details |
|---|---|
| Attacker Machine | Kali Linux |
| Target Machine | Metasploitable 2 |
| Network Type | Host-Only Network |
| Kali IP Address | 192.168.137.130 |
| Target IP Address | 192.168.137.131 |
| Scanning Tool | Nmap 7.99 |

## 3. Basic Port Scanning

**Command:**

```bash
nmap 192.168.137.131
```

The basic Nmap scan successfully detected that the target host was active.

**Results:**
- Target host was up.
- 24 TCP ports were found open.
- 977 TCP ports were found closed.

## 4. Service and Version Detection

**Command:**

```bash
nmap -sV 192.168.137.131
```

The `-sV` option attempts to identify the services and their versions running on open ports.

### Scan Results

| Port | Service | Detected Version |
|---|---|---|
| 21 | FTP | vsftpd 2.3.4 |
| 22 | SSH | OpenSSH 4.7p1 |
| 23 | Telnet | Linux telnetd |
| 25 | SMTP | Postfix smtpd |
| 53 | DNS | ISC BIND 9.4.2 |
| 80 | HTTP | Apache 2.2.8 |
| 111 | RPC | rpcbind 2 |
| 139 | SMB | Samba 3.X–4.X |
| 445 | SMB | Samba 3.X–4.X |
| 512 | exec | netkit-rsh rexecd |
| 513 | login | Version not identified |
| 514 | shell | Netkit rshd |
| 1099 | Java RMI | GNU Classpath grmiregistry |
| 1524 | bindshell | Metasploitable root shell |
| 2049 | NFS | Versions 2–4 |
| 2121 | FTP | ProFTPD 1.3.1 |
| 3306 | MySQL | MySQL 5.0.51a |
| 5432 | PostgreSQL | PostgreSQL 8.3.x |
| 5900 | VNC | Protocol 3.3 |
| 6000 | X11 | Access denied |
| 6667 | IRC | UnrealIRCd |
| 8009 | AJP13 | Apache Jserv |
| 8180 | HTTP | Apache Tomcat/Coyote JSP 1.1 |

## 5. Security Observations

The scan revealed several security concerns in the target environment:

1. Multiple open ports increase the system's attack surface.
2. Telnet provides remote access without encryption.
3. Older software versions may contain known security vulnerabilities.
4. Exposed database and file-sharing services require proper access control.
5. Port 1524 was identified as a bindshell service, indicating a highly insecure lab configuration.

These findings demonstrate why unnecessary services should be disabled and software should be regularly updated.

## 6. Learning Outcomes

Through this activity, I learned:

- How to perform a basic Nmap port scan.
- How to identify open and closed ports.
- How to use the `-sV` option for service version detection.
- How to identify potentially risky network services.
- How network scanning helps security professionals understand a system's attack surface.

## 7. Conclusion

Nmap is an important network scanning tool used in cybersecurity. This activity helped me understand port scanning, service identification, and basic security assessment in an isolated virtual lab environment.

**Note:** This scan was performed only against my own Metasploitable 2 virtual machine in a Host-Only lab network.
