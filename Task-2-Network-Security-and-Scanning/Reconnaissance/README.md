# Network Reconnaissance Report

## 1. Introduction

Network reconnaissance is the process of collecting information about a target domain, host, or network before performing further security analysis.

In this practical, different reconnaissance techniques were explored using Kali Linux and publicly available information sources.

Active host discovery and banner grabbing were performed only against the isolated Metasploitable2 lab.

## 2. WHOIS Lookup

**Objective:** Collect domain registration and name server information.

**Command:**
```bash
whois example.com
```

**Observations:**
- Domain: example.com
- Registrar: RESERVED-Internet Assigned Numbers Authority
- Registry creation date: 1995-08-14
- Expiration date: 2027-08-13
- DNSSEC: Signed delegation
- Name servers: Cloudflare name servers

**Learning:** WHOIS provides domain registration details, registrar information, name servers and domain status.

## 3. DNS Lookup

**Objective:** Identify the IP addresses associated with a domain.

**Command:**
```bash
nslookup example.com
```

**Observed DNS information:**

| Record | Value |
|---|---|
| DNS Server | 192.168.159.2 |
| IPv4 Address | 104.20.23.154 |
| IPv4 Address | 172.66.147.243 |
| IPv6 Address | 2606:4700:10::6814:179a |
| IPv6 Address | 2606:4700:10::ac42:93f3 |

**Learning:** DNS translates domain names into IP addresses that computers use to communicate over networks.

## 4. Google Dorking

**Objective:** Explore how search operators can locate publicly indexed information.

**Search queries explored:**
```text
site:example.com
site:example.com filetype:pdf
site:example.com intitle:example
```

**Observation:** Search operators helped filter indexed results based on domain, file type and page title.

## 5. Shodan Exploration

**Objective:** Explore Shodan as a search engine for Internet-connected devices.

**Observation:** Shodan search filters required login. A public host page was explored separately, but it was not verified as belonging to example.com.

**Learning:** Shodan can help security researchers understand exposed Internet-facing services. Search results must be verified before associating a host with a domain.

## 6. Ping Sweep / Host Discovery

**Objective:** Identify active hosts in the isolated lab network.

**Command:**
```bash
sudo nmap -sn 192.168.137.0/24
```

A privileged scan was also performed:
```bash
sudo nmap -sn 192.168.137.0/24
```

**Identified hosts:**

| IP Address | Device |
|---|---|
| 192.168.137.130 | Kali Linux |
| 192.168.137.131 | Metasploitable2 |
| 192.168.137.1 | VMware Host Adapter |
| 192.168.137.254 | VMware Host-Only Service |

**Learning:** Nmap host discovery helps identify active devices within a local network. Privileged scanning can use ARP discovery on a local Ethernet network.

## 7. Banner Grabbing

**Objective:** Identify the service banner exposed by an FTP server.

**Command:**
```bash
nc -nv 192.168.137.131 21
```

**Observed banner:**
```text
220 (vsFTPd 2.3.4)
```

**Learning:** Banner grabbing can reveal service names and versions, helping administrators identify outdated services that may require security updates.

## 8. Conclusion

This practical introduced passive and active reconnaissance techniques. WHOIS and DNS lookup provided domain information, Google Dorking and Shodan demonstrated public information discovery, while Nmap and Netcat helped identify active lab hosts and service banners.

All active testing was limited to the isolated Metasploitable2 virtual lab.
