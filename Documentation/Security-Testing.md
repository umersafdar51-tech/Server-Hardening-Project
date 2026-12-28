# Security Testing

## 1. Introduction

Security testing was performed using Kali Linux as the testing machine and Debian 13 as the target server.

The purpose was to check network connectivity, identify exposed services, and observe how the firewall affected incoming network traffic.

Both virtual machines communicated through an isolated VirtualBox internal network.

## 2. Tools Used

- Kali Linux
- Nmap
- Ping
- SSH
- UFW Firewall

## 3. Network Connectivity Test

Kali Linux was used to test connectivity with the Debian server.

Target IP address: `192.168.50.10`

Testing machine IP address: `192.168.50.11`

The following command was used:

```bash
ping 192.168.50.10
```

**Result:**

The Debian server responded to ping requests from Kali Linux.

After configuring persistent network settings and rebooting both virtual machines, connectivity was tested again.

SSH access was also successfully verified from Kali Linux to the Debian server.

## 4. Controlled Baseline Scan

A controlled baseline Nmap scan was performed on 28 December 2026 while UFW was temporarily disabled in the isolated lab environment.

This scan was captured after the initial hardening work. Therefore, it is a controlled comparison baseline and not the original historical before-hardening scan.

**Command used:**

```bash
sudo nmap -sV -oN before-hardening-controlled-baseline.txt 192.168.50.10
```

**Observed results:**

- Target host was up.
- 999 TCP ports were reported closed.
- TCP port 22 was open.
- OpenSSH service was detected on port 22.

**Security interpretation:**

The scan showed that SSH was accessible and the other scanned ports were closed. UFW was temporarily disabled during this test, so this result provides a comparison point for observing firewall filtering.

## 5. Nmap Scan After Hardening

After re-enabling UFW and applying the hardening configurations, another Nmap scan was performed.

**Command used:**

```bash
sudo nmap -sV -oN after-hardening.txt 192.168.50.10
```

**Observed results:**

- Target host was up.
- 999 TCP ports were reported filtered.
- TCP port 22 remained open.
- OpenSSH service was detected on port 22.

**Security interpretation:**

The firewall was filtering incoming traffic. SSH remained accessible for remote administration.

## 6. Scan Comparison

| Result | Controlled Baseline | After Hardening |
|---|---|---|
| Firewall | UFW temporarily disabled | UFW enabled |
| Closed TCP ports | 999 | Not reported |
| Filtered TCP ports | Not reported | 999 |
| SSH port 22 | Open | Open |

**Explanation:**

A closed port means the target responded but no service was listening on that port. A filtered port means the firewall prevented Nmap from determining whether the port was open or closed.

The results demonstrate the effect of UFW filtering incoming traffic. They do not independently prove that every security risk has been eliminated.

## 7. Evidence Files

The following raw Nmap output files are stored in the `Scan-Results` folder:

- `before-hardening-controlled-baseline.txt`
- `after-hardening.txt`

Both files contain the Nmap output collected during their respective tests.

## 8. Testing Limitations

- The original historical before-hardening Nmap output was not preserved.
- The controlled baseline scan was captured later with UFW temporarily disabled.
- A live Fail2Ban IP ban test was not completed.
- SSH password authentication remains enabled.
- SSH is not restricted exclusively to the Kali testing machine because general SSH allow rules remain configured.
- Advanced kernel-level security settings were outside the scope of this project.
- Nmap results show network exposure at the time of testing and do not guarantee complete system security.

## 9. Conclusion

Security testing demonstrated that the Debian server remained reachable through SSH after hardening while UFW filtered the other scanned TCP ports.

The controlled baseline and after-hardening scans provide evidence of the firewall's filtering behavior. Connectivity and SSH access were also verified after rebooting both virtual machines.

Further testing, including a live Fail2Ban ban test and additional security checks, would improve the evaluation of the server's security.
