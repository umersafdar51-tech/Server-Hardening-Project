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

- **Debian 13:** Server operating system.
- **Kali Linux:** Testing machine.
- **Oracle VirtualBox:** Used to run both virtual machines.
- **UFW:** Firewall configuration.
- **Fail2Ban:** Protection against repeated failed SSH login attempts.
- **OpenSSH:** Secure remote access.
- **Unattended-Upgrades:** Automatic security updates.
- **Nmap:** Network scanning and port testing.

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

I used Nmap from Kali Linux to scan the Debian server after applying the security configurations.

### After-Hardening Scan

The saved Nmap scan showed:

- The Debian server was reachable.
- SSH port 22 was open.
- The other 999 scanned TCP ports were filtered.

This showed that the firewall was filtering incoming network traffic.

The original before-hardening scan was not preserved, so a reliable raw before-and-after comparison could not be included.

### SSH Connectivity Test

After configuring permanent IP addresses and restarting both virtual machines, I verified:

- Kali could ping the Debian server.
- Kali could successfully connect to Debian through SSH.
- Both machines retained their internal IP addresses after reboot.

## Project Evidence

The repository contains the following folders:

- **Configuration-Files:** Contains SSH, Fail2Ban and automatic update configuration files.
- **Scan-Results:** Contains the saved Nmap scan output.
- **Documentation:** Contains the hardening steps and security testing documentation.

## Limitations and Out of Scope

- The original raw before-hardening Nmap scan was not preserved.
- A live Fail2Ban IP ban test was not completed.
- SSH password authentication remains enabled; SSH key-only authentication was not implemented.
- Advanced kernel security settings were not included in this project.
- The general SSH allow rule means SSH is not restricted exclusively to the Kali testing machine.
- This project demonstrates basic server hardening and does not guarantee complete server security.

## Conclusion

In this project, I improved the security of a Debian 13 server using SSH hardening, UFW firewall, Fail2Ban and automatic security updates.

I also used Kali Linux and Nmap to test the server and verified that remote SSH access worked after restarting both virtual machines.

This project helped me understand practical server security, firewall configuration, remote access and basic system hardening.
