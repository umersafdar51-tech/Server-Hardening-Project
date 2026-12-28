# Debian Server Hardening Project

## Introduction

This project focuses on improving the security of a Debian 13 server. The main goal is to protect the server from unauthorized access and reduce possible security risks.

I used Kali Linux as a testing machine to check the Debian server and verify the security configurations.

## Project Objectives

- Improve the security of a Debian server.
- Disable remote root login through SSH.
- Configure a firewall to control incoming and outgoing traffic.
- Use Fail2Ban to protect SSH against repeated failed login attempts.
- Enable automatic security updates.
- Test the server using Nmap and verify SSH connectivity.

## Tools and Technologies

- Debian 13: Server operating system.
- Kali Linux: Testing machine.
- Oracle VirtualBox: Virtual machine software.
- UFW: Firewall configuration.
- Fail2Ban: Protection against repeated failed SSH login attempts.
- OpenSSH: Secure remote access.
- Unattended-Upgrades: Automatic security updates.
- Nmap: Network scanning and port testing.

## Security Configurations

### A. SSH Hardening

- Disabled remote root login.
- Kept normal user password authentication available.
- Verified that the SSH service was running.
- Tested remote SSH access from Kali Linux.

### B. Firewall Configuration

- Enabled UFW firewall.
- Set incoming traffic to deny by default.
- Allowed outgoing traffic.
- Configured SSH access on port 22.
- Added an SSH rule for the Kali testing machine on the internal network.

**Note:** A general SSH allow rule also remains enabled, so SSH is not restricted exclusively to Kali.

### C. Fail2Ban Configuration

- Enabled the SSH protection jail.
- Set maximum failed attempts to 5.
- Set the detection period to 10 minutes.
- Set the ban duration to 10 minutes.
- Verified the effective Fail2Ban settings.

### D. Automatic Security Updates

- Configured automatic package list updates.
- Enabled unattended upgrades.
- Configured the Debian security update source.
- Performed a dry-run test.

## Security Testing

I used Nmap from Kali Linux to scan the Debian server and observe the effect of firewall configuration.

### Controlled Baseline Scan

A controlled baseline scan was captured on 28 December 2026 while UFW was temporarily disabled in the isolated lab environment.

The results showed:

- The Debian server was reachable.
- SSH port 22 was open.
- 999 TCP ports were reported closed.

**Important:** This is a controlled comparison baseline, not the original historical before-hardening scan.

### After-Hardening Scan

After enabling UFW, another Nmap scan was performed.

The results showed:

- The Debian server was reachable.
- SSH port 22 remained open.
- 999 TCP ports were reported filtered.

This demonstrated that UFW was filtering incoming network traffic.

### Scan Comparison

| Result | Controlled Baseline | After Hardening |
|---|---|---|
| UFW status | Temporarily disabled | Enabled |
| Closed TCP ports | 999 | Not reported |
| Filtered TCP ports | Not reported | 999 |
| SSH port 22 | Open | Open |

A closed port means the target responded but no service was listening. A filtered port means the firewall prevented Nmap from determining whether the port was open or closed.

This comparison demonstrates firewall filtering behavior. It does not prove that every security risk has been eliminated.

### SSH Connectivity Test

After configuring permanent IP addresses and restarting both virtual machines, I verified:

- Kali could ping the Debian server.
- Kali could successfully connect to Debian through SSH.
- Both machines retained their internal IP addresses after reboot.

## Project Evidence

The repository contains the following folders:

- `Configuration-Files`: Contains SSH, Fail2Ban and automatic update configuration files.
- `Scan-Results`: Contains raw Nmap scan outputs.
- `Documentation`: Contains hardening steps and security testing documentation.

## Limitations and Out of Scope

- The original historical before-hardening Nmap scan was not preserved; a controlled baseline was captured later.
- A live Fail2Ban IP ban test was not completed.
- SSH password authentication remains enabled; SSH key-only authentication was not implemented.
- Advanced kernel security settings were not included in this project.
- The general SSH allow rule means SSH is not restricted exclusively to the Kali testing machine.
- This project demonstrates basic server hardening and does not guarantee complete server security.

## Conclusion

In this project, I improved the security of a Debian 13 server using SSH hardening, UFW firewall, Fail2Ban and automatic security updates.

I used Kali Linux and Nmap to test the server and compare firewall behavior before and after enabling UFW. I also verified remote SSH access after restarting both virtual machines.

This project helped me understand practical server security, firewall configuration, remote access and basic system hardening.
