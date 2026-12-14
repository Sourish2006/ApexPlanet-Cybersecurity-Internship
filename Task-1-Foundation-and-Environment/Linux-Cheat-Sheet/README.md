# Linux Cheat Sheet

**ApexPlanet Cybersecurity Internship – Task 1**  
**Topic:** Linux Fundamentals

This cheat sheet contains basic Linux commands used for file management, permission management, package management, and network troubleshooting.

## 1. File System Navigation

| Command | Description | Example |
|---|---|---|
| `pwd` | Displays the current working directory. | `pwd` |
| `ls` | Lists files and directories. | `ls` |
| `cd` | Changes the current directory. | `cd /home/kali` |
| `cd ..` | Moves to the parent directory. | `cd ..` |
| `ls -l` | Displays files with detailed information. | `ls -l` |
| `ls -a` | Displays all files, including hidden files. | `ls -a` |

## 2. File Permissions and Ownership

Linux uses file permissions to control who can read, write, and execute files.

**Permission Types:**
- `r` – Read: Allows reading a file.
- `w` – Write: Allows modifying a file.
- `x` – Execute: Allows executing a file.

| Command | Description | Example |
|---|---|---|
| `chmod` | Changes file or directory permissions. | `chmod 755 file.sh` |
| `chmod +x` | Adds execute permission to a file. | `chmod +x script.sh` |
| `chown` | Changes file ownership. | `sudo chown kali:kali file.txt` |
| `ls -l` | Displays file permissions and ownership. | `ls -l` |

**Example:**

```bash
chmod 755 script.sh
```

This gives the owner read, write, and execute permissions, while the group and others get read and execute permissions.

## 3. Package Management

Package management commands are used to install, update, and manage software in Linux.

### APT Commands

| Command | Description |
|---|---|
| `sudo apt update` | Updates the package lists. |
| `sudo apt upgrade` | Upgrades installed packages. |
| `sudo apt install nmap` | Installs the Nmap package. |
| `sudo apt remove nmap` | Removes the Nmap package. |
| `apt search wireshark` | Searches for a package. |

### DPKG Commands

| Command | Description |
|---|---|
| `dpkg -l` | Lists installed packages. |
| `dpkg -i package.deb` | Installs a local Debian package. |
| `dpkg -r package-name` | Removes an installed package. |
| `dpkg -s package-name` | Displays package information. |

**Note:** APT manages packages and dependencies, while DPKG works directly with Debian package files.

## 4. Networking Commands

Networking commands help check network connectivity, inspect network interfaces, and troubleshoot network problems.

| Command | Description | Example |
|---|---|---|
| `ifconfig` | Displays network interface information. | `ifconfig` |
| `ping` | Tests connectivity between two devices. | `ping -c 4 192.168.137.131` |
| `netstat` | Displays network connections and statistics. | `netstat -tuln` |
| `traceroute` | Shows the network path to a destination. | `traceroute google.com` |

**Useful Options:**

- `ping -c 4`: Sends four ping packets.
- `netstat -tuln`: Displays listening TCP and UDP ports.
- `ifconfig`: Shows IP addresses and network interface status.

**Note:** If these commands are not installed, they may need additional packages:
- `ifconfig` – `net-tools`
- `netstat` – `net-tools`
- `traceroute` – `traceroute`

## Conclusion

Linux commands are essential for cybersecurity professionals. They help manage files, control permissions, install security tools, inspect network interfaces, and troubleshoot connectivity issues.
