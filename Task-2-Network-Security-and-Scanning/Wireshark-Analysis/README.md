# Wireshark Network Traffic Analysis Report

## 1. Introduction

Wireshark is a network protocol analyzer used to capture and inspect network packets.

In this practical, Wireshark was used to examine HTTP, FTP, DNS and TCP traffic generated within the cybersecurity lab environment.

## 2. Lab Environment

| Component | Details |
|---|---|
| Operating System | Kali Linux |
| Target Machine | Metasploitable2 |
| Packet Analyzer | Wireshark |
| Network Interface | eth0 / eth1 |
| Target IP | 192.168.137.131 |

## 3. HTTP Traffic Analysis

**Objective:** Observe HTTP requests and responses.

**Activity:**

- Opened the Metasploitable2 web server using a browser.
- Generated HTTP traffic.
- Captured packets using Wireshark.
- Inspected HTTP requests and responses.

**Display Filter:**

```text
http
```

**Observation:**

HTTP traffic included requests to web application paths such as `/dvwa/` and `/dvwa/login.php`, along with HTTP response codes such as 200 and 302.

**Learning:**

HTTP communicates without encryption. Sensitive information transmitted over unencrypted HTTP may be exposed to network observers.

## 4. FTP Traffic Analysis

**Objective:** Inspect FTP control traffic and understand the risks of unencrypted communication.

**Command:**

```bash
ftp 192.168.137.131
```

Lab login credentials used:

```text
Username: msfadmin
Password: msfadmin
```

**Display Filter:**

```text
ftp
```

**Observed FTP messages:**

```text
220 (vsFTPd 2.3.4)
USER msfadmin
331 Please specify the password.
PASS msfadmin
230 Login successful.
```

**Observation:**

The FTP control packets exposed the username and password in readable form.

**Learning:**

Traditional FTP does not encrypt its control traffic. SFTP or FTPS should be used when secure file transfer is required.

## 5. DNS Traffic Analysis

**Objective:** Observe DNS queries and responses.

**Command:**

```bash
nslookup youtube.com 192.168.159.2
```

**Display Filter:**

```text
dns
```

**Observation:**

DNS query and response packets for `youtube.com` were captured through the NAT interface.

**Learning:**

DNS translates domain names into IP addresses. Wireshark helps identify DNS queries, response records and associated network activity.

## 6. TCP SYN and SYN-ACK Analysis

**Objective:** Understand TCP connection initiation and response packets.

**Command:**

```bash
sudo nmap -sS -p 80 192.168.137.131
```

**Display Filters:**

Outgoing SYN packets:

```text
tcp.flags.syn == 1 && tcp.flags.ack == 0
```

SYN-ACK responses:

```text
tcp.flags.syn == 1 && tcp.flags.ack == 1
```

**Observation:**

The packet capture showed TCP SYN packets sent by the scanning machine and SYN-ACK responses from the target.

**Learning:**

SYN and SYN-ACK packets are important parts of TCP connection establishment. Repeated or abnormal SYN traffic can be relevant when investigating possible SYN flood activity.

**Note:** This practical analysed normal SYN scan traffic. No actual SYN flood or denial-of-service attack was performed.

## 7. Key Learning Outcomes

- Captured and inspected HTTP requests and responses.
- Observed plaintext FTP authentication traffic in a controlled lab.
- Examined DNS query and response packets.
- Identified TCP SYN and SYN-ACK packets.
- Practiced using Wireshark display filters.

## 8. Conclusion

This practical provided hands-on experience in network packet analysis and protocol inspection. It demonstrated how Wireshark can help security analysts understand network communication and identify potentially insecure traffic.

## 9. Ethical Considerations

All packet captures were performed within the controlled virtual lab environment using Kali Linux and Metasploitable2.
