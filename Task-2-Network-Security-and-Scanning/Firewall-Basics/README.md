# Firewall Configuration and Testing Report

## 1. Introduction

A firewall is a network security mechanism that controls incoming and outgoing traffic based on predefined rules.

In this practical, Linux `iptables` was used to temporarily block incoming TCP traffic on port 80 of the Metasploitable2 virtual machine.

The effect of the firewall rule was verified using Nmap scans before and after applying the rule.

## 2. Lab Environment

| Component | Details |
|---|---|
| Attacker Machine | Kali Linux |
| Target Machine | Metasploitable2 |
| Target IP | 192.168.137.131 |
| Firewall Tool | iptables |
| Verification Tool | Nmap |
| Network | VMware Host-Only |

## 3. Initial Firewall Inspection

**Command:**

```bash
sudo iptables -L -n -v
```

**Observation:**

The initial firewall configuration showed ACCEPT policies for INPUT, OUTPUT and FORWARD chains, with no custom filtering rules displayed.

## 4. Baseline Port Scan

Before applying the firewall rule, an Nmap scan was performed.

**Command:**

```bash
sudo nmap -sS -p 80 192.168.137.131
```

**Result:**

```text
80/tcp open http
```

**Observation:** Port 80 was accessible before the firewall rule was applied.

## 5. Blocking TCP Port 80

The following rule was inserted into the INPUT chain:

```bash
sudo iptables -I INPUT 1 -p tcp --dport 80 -j DROP
```

**Explanation:**

- `-I INPUT 1`: Insert the rule at the first position in the INPUT chain.
- `-p tcp`: Match TCP traffic.
- `--dport 80`: Match destination port 80.
- `-j DROP`: Silently discard matching packets.

**Verification command:**

```bash
sudo iptables -L INPUT -n -v --line-numbers
```

**Observation:** The DROP rule for TCP port 80 appeared in the INPUT chain.

## 6. Scan After Applying Firewall Rule

The target was scanned again from Kali Linux.

**Command:**

```bash
sudo nmap -sS -p 80 192.168.137.131
```

**Expected firewall behaviour:** The port should appear as filtered when the DROP rule prevents Nmap from receiving a response.

## 7. Removing the Temporary Firewall Rule

After completing the test, the inserted rule was removed.

**Command:**

```bash
sudo iptables -D INPUT -p tcp --dport 80 -j DROP
```

**Verification command:**

```bash
sudo iptables -L INPUT -n -v --line-numbers
```

**Observation:** The temporary DROP rule was no longer present.

## 8. Final Port Verification

A final Nmap scan was performed after removing the rule.

**Command:**

```bash
sudo nmap -sS -p 80 192.168.137.131
```

**Result:**

```text
80/tcp open http
```

**Observation:** Port 80 became accessible again after removing the firewall rule.

## 9. Key Learning Outcomes

- Understood basic firewall chains and policies.
- Learned to insert and remove iptables rules.
- Observed how DROP rules affect network traffic.
- Used Nmap to compare port states before and after firewall configuration.
- Verified that removing the temporary rule restored access to the service.

## 10. Conclusion

This practical demonstrated how iptables can control incoming network traffic and how Nmap can be used to verify firewall behaviour.

The temporary firewall rule was removed after testing, restoring the original port accessibility.

## 11. Ethical Considerations

All firewall configuration and scanning activities were performed on the intentionally vulnerable Metasploitable2 virtual machine in an isolated lab environment.
