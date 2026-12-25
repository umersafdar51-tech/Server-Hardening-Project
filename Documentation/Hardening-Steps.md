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

## Conclusion
These configurations improve the security of the Debian server and help protect it against common security risks.
