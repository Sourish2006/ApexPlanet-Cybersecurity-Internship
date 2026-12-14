# Netcat Practical Report

## 1. Objective

To understand the basic working of Netcat (nc) by establishing a TCP connection between Kali Linux and Metasploitable 2 and transferring a simple text message.

## 2. Lab Environment

| Component | Details |
|---|---|
| Attacker Machine | Kali Linux |
| Target Machine | Metasploitable 2 |
| Kali Host-Only IP | 192.168.137.130 |
| Metasploitable IP | 192.168.137.131 |
| Protocol | TCP |
| Port | 4444 |
| Tool | Netcat (nc) |

## 3. Practical Steps

### Step 1: Verify Netcat

Checked Netcat installation and available options:

```bash
nc -h
```

Netcat version displayed: `1.10-50.1`

### Step 2: Start the Listener on Kali Linux

Executed on Kali:

```bash
nc -lvnp 4444
```

Output:

```text
listening on [any] 4444 ...
```

Kali started listening for incoming TCP connections on port 4444.

### Step 3: Connect from Metasploitable 2

Executed on Metasploitable:

```bash
nc -v 192.168.137.130 4444
```

Kali displayed:

```text
connect to [192.168.137.130] from (UNKNOWN) [192.168.137.131] 35495
```

This confirmed that the TCP connection was established successfully.

### Step 4: Test Message Transfer

Sent a simple text message from Metasploitable 2 to Kali:

```text
Hello from Metasploitable
```

The message was successfully received on Kali Linux.

## 4. Observations

- Netcat successfully established a TCP connection between the two virtual machines.
- Kali Linux acted as the listener.
- Metasploitable 2 acted as the client.
- Communication took place through port 4444.
- A simple text message was transferred successfully.

## 5. Learning Outcomes

- Understood the basic working of Netcat.
- Learned how to create a TCP listener.
- Learned how to connect to a remote host using an IP address and port.
- Practiced basic communication between two machines in an isolated virtual lab.

## 6. Conclusion

The Netcat practical was completed successfully. A TCP connection was established between Kali Linux and Metasploitable 2, and a test message was transferred successfully.

**Note:** All activities were performed within my own isolated virtual lab environment.
