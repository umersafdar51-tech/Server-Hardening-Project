## Debian Server Hardening Project

##  Introduction

This project is about improving the security of a Debian 13 server. The main goal is to protect the server from unauthorized access and reduce possible security risks.

I used Kali Linux as a testing machine to check the server before and after applying security settings.

##  Project Objectives

- Improve the security of a Debian server.
- Disable remote root login through SSH.
- Configure a firewall to control incoming and outgoing traffic.
- Use Fail2Ban to protect SSH against repeated failed login attempts.
- Enable automatic security updates.
- Compare the server's security before and after hardening.

## Tools and Technologies

- **Debian 13:** Used as the server operating system.
- **Kali Linux:** Used for network testing.
- **Oracle VirtualBox:** Used to run both virtual machines.
- **UFW:** Used to configure the firewall.
- **Fail2Ban:** Used to protect SSH from repeated failed login attempts.
- **OpenSSH:** Used for secure remote access.
- **Unattended-Upgrades:** Used to configure automatic security updates.
- **Nmap:** Used to scan and check open and filtered ports.

## Security Configurations

### A. SSH Hardening

- Disabled remote root login.
- Kept normal user access available.
- Verified the SSH service was running.

### B. Firewall Configuration

- Enabled UFW firewall.
- Blocked incoming connections by default.
- Allowed outgoing connections.
- Allowed SSH traffic on port 22.

### C. Fail2Ban Configuration

- Enabled the SSH protection jail.
- Set maximum failed attempts to 5.
- Set the detection period to 10 minutes.
- Set the ban duration to 10 minutes.

### D. Automatic Security Updates

- Configured automatic package list updates.
- Enabled unattended upgrades.
- Added the Debian security update source.
- Performed a dry-run test.

## 5. Security Testing

I used Nmap from Kali Linux to scan the Debian server before and after applying security configurations.

### Before Hardening

The initial scan showed:
- The server was reachable.
- SSH port 22 was open.
- Other 999 scanned TCP ports were closed.

### After Hardening

The post-hardening scan showed:
- The server was up.
- SSH port 22 was open.
- Other scanned TCP ports were filtered.

This showed that the firewall was filtering network traffic.

##  Project Evidence

Screenshots of the testing and security configurations are available in these folders:

- `Before Hardening`
- `After Hardening`

##  Conclusion

In this project, I learned how to improve the security of a Debian server using basic security tools. I configured SSH security, UFW firewall, Fail2Ban and automatic security updates.

I also used Kali Linux and Nmap to check the server before and after hardening.

This project helped me understand practical server security and basic system hardening.

##  Limitations

- A live Fail2Ban IP ban test was not completed.
- SSH connectivity from Kali could not be confirmed in the final network test.
- The project demonstrates basic server hardening and does not guarantee complete server security.
  
