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

## Conclusion
Security testing provided evidence of the server's network status before and after hardening. Further testing is needed to verify all security controls completely.
