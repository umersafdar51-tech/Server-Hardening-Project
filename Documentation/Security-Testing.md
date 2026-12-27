# Security Testing

## Introduction
Security testing was performed using Kali Linux to check the Debian server before and after hardening.

## Tools Used
- Kali Linux
- Nmap
- Ping

## Before Hardening
A ping test and Nmap scan were performed to check connectivity and identify open ports on the Debian server.

The initial scan identified SSH running on port 22.

## After Hardening
Another Nmap scan was performed after applying the security configurations.

The earlier scan screenshot showed port 22 open and other scanned ports filtered.

## Testing Limitations
- A live Fail2Ban IP ban test was not completed.
- Final SSH connectivity from Kali Linux could not be confirmed because of network issues.
- Nmap results depend on network connectivity and firewall behavior.

## Security Testing and Results

### 1. Network Connectivity Test
Kali Linux was used as the testing machine, and Debian 13 was used as the target server.

The two virtual machines communicated over an isolated VirtualBox internal network.

**Purpose:** To confirm that the testing machine could reach the target server.

### 2. Nmap Scan After Hardening
Nmap was used to identify open ports and detect running services.

**Command used:**
```bash
sudo nmap -sV -oN after-hardening.txt 192.168.50.10
```

**Observed result:**
- Target host was reachable.
- TCP port 22 was open.
- SSH service was detected.
- Other scanned TCP ports were filtered.

**Security interpretation:** The firewall was filtering incoming traffic, while SSH remained accessible for remote administration.

### 3. Evidence
The raw Nmap output is stored in the `Scan-Results` folder as `after-hardening.txt`.

### 4. Testing Limitations
A genuine raw Nmap scan from before hardening was not preserved in the project evidence. Therefore, a verified before-and-after comparison cannot currently be presented.

The after-hardening scan confirms the observed network exposure at the time of testing, but it does not independently prove how much the attack surface was reduced.

## Conclusion
Security testing provided evidence of the server's network status before and after hardening. Further testing is needed to verify all security controls completely.
