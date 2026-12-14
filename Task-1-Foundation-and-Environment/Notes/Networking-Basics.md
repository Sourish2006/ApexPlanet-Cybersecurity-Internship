# Networking Basics

**ApexPlanet Cybersecurity Internship – Task 1**

## 1. Introduction to Computer Networking

Computer networking is the process of connecting two or more devices to share data and resources.

In cybersecurity, networking knowledge helps professionals understand communication between devices, monitor network traffic, and identify suspicious activities.

## 2. OSI Model

The OSI (Open Systems Interconnection) model explains how data travels between devices through seven layers.

| Layer | Name | Main Function |
|---|---|---|
| 7 | Application | Provides network services to applications. |
| 6 | Presentation | Handles data formatting, encryption, and compression. |
| 5 | Session | Establishes and manages communication sessions. |
| 4 | Transport | Provides end-to-end data delivery using TCP or UDP. |
| 3 | Network | Handles logical addressing and routing using IP. |
| 2 | Data Link | Handles frames and MAC addressing. |
| 1 | Physical | Transmits raw bits through physical media. |

**Example:** When a user opens a website, data passes through these layers during communication.

## 3. TCP/IP Model

The TCP/IP model is used for communication over the Internet.

It consists of four layers:

| Layer | Function | Examples |
|---|---|---|
| Application | Provides network services to applications. | HTTP, HTTPS, DNS |
| Transport | Manages end-to-end communication. | TCP, UDP |
| Internet | Handles IP addressing and routing. | IPv4, IPv6 |
| Network Access | Handles communication over the local network. | Ethernet, Wi-Fi |

**TCP:** A connection-oriented protocol that provides reliable data delivery.

**UDP:** A connectionless protocol that sends data without guaranteeing delivery.

## 4. DNS (Domain Name System)

DNS translates human-readable domain names into IP addresses.

**Example:**

When a user enters `google.com`, DNS helps find the IP address associated with that domain.

**Importance in Cybersecurity:**
- Helps investigate suspicious domains.
- Helps identify malicious DNS requests.
- Supports network monitoring and threat detection.

## 5. HTTP and HTTPS

### HTTP

HTTP (Hypertext Transfer Protocol) is used to transfer data between web browsers and web servers.

- Default port: 80
- Data is not encrypted by HTTP itself.

### HTTPS

HTTPS (Hypertext Transfer Protocol Secure) is the secure version of HTTP.

- Default port: 443
- Uses TLS to protect communication through encryption and authentication.

**Difference:** HTTPS provides protection against eavesdropping and tampering when correctly configured.

## 6. IP Addressing

An IP address is a logical address assigned to a device on a network. It helps devices communicate with each other.

### Types of IP Addresses

**IPv4:** Uses a 32-bit address.

Example: `192.168.1.10`

**IPv6:** Uses a 128-bit address.

Example: `2001:db8::1`

### Public IP Address

A public IP address is used for communication over the Internet and is globally routable.

### Private IP Address

Private IP addresses are used inside local networks.

Common private IPv4 ranges:

| Class | Private IP Range |
|---|---|
| Class A | 10.0.0.0 – 10.255.255.255 |
| Class B | 172.16.0.0 – 172.31.255.255 |
| Class C | 192.168.0.0 – 192.168.255.255 |

## 7. Subnetting

Subnetting is the process of dividing a large IP network into smaller networks called subnets.

It helps improve network organization, address management, and network security.

**Example:**

`192.168.1.0/24`

Here, `/24` represents the network prefix length.

The subnet mask is `255.255.255.0`.

## 8. NAT (Network Address Translation)

NAT is a technique that translates private IP addresses into public IP addresses and vice versa.

It is commonly used in routers to allow multiple devices in a private network to share one public IP address.

**Example:**

Multiple devices connected to a home Wi-Fi router can access the Internet using the router's public IP address.

## 9. Importance of Networking in Cybersecurity

Networking knowledge helps cybersecurity professionals to:

- Understand how devices communicate.
- Monitor network traffic.
- Identify suspicious connections.
- Investigate network attacks.
- Understand IP addresses and open ports.
- Detect unusual DNS requests and network activities.

## Conclusion

Networking is a fundamental part of cybersecurity. Understanding the OSI model, TCP/IP, DNS, HTTP/HTTPS, IP addressing, subnetting, and NAT helps security professionals monitor networks and investigate potential security threats.
