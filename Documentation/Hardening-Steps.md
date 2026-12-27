# Server Hardening Steps

This document explains the security configurations performed on the Debian 13 server.

## 1. SSH Security
- Installed and enabled the SSH service.
- Disabled root login through SSH.
- Checked the SSH configuration for errors.

## 2. Firewall Configuration
- Installed and enabled UFW.
- Allowed SSH traffic on port 22.
- Blocked incoming connections by default.
- Allowed outgoing connections.

## 3. Fail2Ban Configuration
- Installed Fail2Ban.
- Enabled the SSH protection jail.
- Set the maximum login attempts to 5.
- Configured a 10-minute ban time.

## 4. Automatic Security Updates
- Enabled automatic package list updates.
- Enabled automatic security upgrades.
- Configured Debian security updates.

## Security Settings and Justification

### 1. UFW Firewall
- **Configuration:** Default incoming traffic is denied, and outgoing traffic is allowed.
- **Reason:** Blocks unwanted incoming network connections.
- **Risk reduced:** Reduces the chance of unauthorized access to network services.
- **Limitation:** SSH port 22 is allowed from any IP address. Restricting SSH to trusted IP addresses would provide stronger protection.

### 2. SSH Hardening
- **Configuration:** Root login is disabled using `PermitRootLogin no`.
- **Reason:** Prevents direct remote login using the root account.
- **Risk reduced:** Reduces the risk of attackers gaining direct root access.
- **Limitation:** Password authentication remains enabled. SSH key-only authentication was not configured.

### 3. Fail2Ban
- **Configuration:** Maximum 5 failed attempts, a 10-minute detection window, and a 10-minute ban.
- **Reason:** Detects repeated failed SSH login attempts and temporarily blocks the source IP.
- **Risk reduced:** Makes repeated password-guessing attempts more difficult.
- **Limitation:** It does not completely prevent brute-force attacks.

### 4. Automatic Security Updates
- **Configuration:** Automatic package-list updates and unattended security updates are enabled.
- **Reason:** Helps keep the server updated with available security patches.
- **Risk reduced:** Reduces exposure to known vulnerabilities in outdated software.
- **Limitation:** Updates do not guarantee protection against every vulnerability.

## Security Limitations and Out of Scope

The following improvements were not implemented in this project:

- SSH key-only authentication.
- Restricting SSH access to a trusted management IP address.
- Advanced Linux kernel security settings using sysctl.
- Application-level security hardening.

These improvements were kept outside the current project scope to maintain a beginner-friendly server-hardening lab. They are possible future improvements.

## Conclusion
These configurations improve the security of the Debian server and help protect it against common security risks.
