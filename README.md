
# Project 05: Network Security Assessment Using Nmap

## Project Overview

A controlled network security assessment conducted using Nmap within an isolated Oracle VirtualBox Host-only lab environment.

The project demonstrates practical skills in network reconnaissance, service enumeration, security configuration analysis, risk assessment, remediation, and evidence-based verification.

- **Assessment Date:** November 29, 2026
- **Assessment Tool:** Nmap 7.95
- **Network Range:** `192.168.60.0/24`
- **Environment:** VirtualBox Host-only Network
- **Project Type:** Cybersecurity Portfolio / Educational Lab

## Assessment Report

- [Download Full PDF Assessment Report](reports/Network-Security-Assessment-Report_P5.pdf)
- [View Detailed Security Findings and Risk Matrix](findings/security-findings-and-risk-matrix.md)

## Lab Environment

| System | IP Address | Role |
|---|---|---|
| Kali Linux | 192.168.60.3 | Assessment system |
| Ubuntu 24.04 LTS | 192.168.60.4 | Primary Linux target |
| Windows 11 | 192.168.60.1 | Windows assessment target |
| Unidentified device | 192.168.60.2 | Discovered host; identity unconfirmed |

## Project Objectives

- Discover active network hosts.
- Identify exposed TCP and UDP ports.
- Perform service and version detection.
- Investigate potential security weaknesses.
- Classify findings according to qualitative risk.
- Implement appropriate security hardening measures.
- Perform post-remediation verification.
- Maintain supporting technical evidence.

## Tools and Technologies

- Kali Linux
- Nmap 7.95
- Oracle VirtualBox
- Ubuntu 24.04 LTS
- Windows 11
- Apache HTTP Server
- Uncomplicated Firewall (UFW)
- OpenSSH
- Windows PowerShell
- curl
- AnyDesk
- Avahi/mDNS

## Assessment Methodology

1. Network host discovery
2. TCP and UDP port scanning
3. Service and version detection
4. Operating system fingerprinting
5. Nmap NSE security analysis
6. Security configuration investigation
7. Risk classification
8. Remediation and verification
9. Technical documentation

## Security Findings Summary

| ID | Target | Port | Finding | Severity | Status |
|---|---|---|---|---|---|
| F-01 | Ubuntu | 80/tcp | Unencrypted HTTP service | Medium | Pending |
| F-02 | Ubuntu | 80/tcp | Missing HTTP security headers | Medium | Remediated |
| F-03 | Windows | 7070/tcp | AnyDesk remote access exposure | Medium | Pending |
| F-04 | Ubuntu | 22/tcp | SSH access control | Low | Authorized access verified |
| F-05 | Ubuntu | 80/tcp | Apache server banner disclosure | Low | Remediated |
| F-06 | Ubuntu | 5353/udp | Avahi/mDNS service exposure | Low | Locally remediated; remote inconclusive |

## Risk Distribution

| Severity | Findings |
|---|---:|
| Critical | 0 |
| High | 0 |
| Medium | 3 |
| Low | 3 |
| **Total** | **6** |

Severity ratings are qualitative assessments for the controlled lab environment and are not based on formal CVSS calculations.

## Security Hardening Implemented

### Apache HTTP Security Headers

The following HTTP response headers were configured and verified:

- `X-Frame-Options: DENY`
- `X-Content-Type-Options: nosniff`
- `Referrer-Policy: no-referrer`

### Apache Banner Hardening

The Apache configuration was updated using:

```apache
ServerTokens Prod
ServerSignature Off
```

Post-remediation verification confirmed reduced HTTP server banner disclosure.

### SSH Access Control

- Enabled and configured UFW firewall protection.
- Restricted SSH access to the authorized Kali management address.
- Verified successful SSH connectivity from Kali Linux.
- Unauthorized source-address testing remains outstanding.

### Avahi/mDNS Hardening

- Stopped and disabled the Avahi service and socket.
- Verified local service and socket states.
- Confirmed that no local UDP port 5353 listener was observed.
- Final remote Nmap verification returned `open|filtered`.

The remote UDP result remains inconclusive.

## Outstanding Remediation

- Implement HTTPS with a trusted TLS certificate.
- Review and restrict AnyDesk remote access.
- Verify SSH access restrictions from unauthorized hosts.
- Perform additional remote UDP port 5353 verification.

## Repository Structure

```text
Project-05-Network-Security-Assessment/
├── README.md
├── findings/
│   └── security-findings-and-risk-matrix.md
├── reports/
│   └── Network-Security-Assessment-Report_Project5.pdf
├── scans/
└── screenshots/
```

- `findings/` - Detailed security findings and risk assessment.
- `reports/` - Final network security assessment report.
- `scans/` - Supporting Nmap scan outputs.
- `screenshots/` - Supporting investigation and verification evidence.

## Assessment Limitations

- The assessment was conducted within a controlled virtual lab.
- Findings represent the observed system configurations at the time of assessment.
- The identity of 192.168.60.2 was not independently confirmed.
- Nmap operating system detection results are estimates.
- UDP `open|filtered` results are inconclusive.
- Public Internet exposure of AnyDesk was not established.
- Successful vulnerability exploitation was not established.
- This assessment was not a comprehensive penetration test or compliance audit.

## Skills Demonstrated

- Network reconnaissance
- TCP and UDP port scanning
- Service enumeration
- Network security assessment
- Linux security hardening
- Apache web server configuration
- Firewall configuration
- Windows process investigation
- Qualitative risk assessment
- Remediation verification
- Evidence management
- Professional technical report writing

## Ethical Disclaimer

This project was conducted within a controlled virtual lab environment for educational and cybersecurity portfolio purposes.

All scanning and security assessment activities were limited to systems within the authorized assessment scope.

The techniques demonstrated should only be used on systems for which appropriate authorization has been obtained.

## Conclusion

This project demonstrated a structured approach to network security assessment, from initial discovery to security hardening and remediation verification.

Six security findings were documented, selected security controls were implemented, and outstanding risks were identified for future remediation.

The project emphasizes accurate technical reporting, responsible security assessment, and evidence-based conclusions.

## Author

**GitHub:** [uinduwara](https://github.com/uinduwara)

Cybersecurity Undergraduate | Cybersecurity Portfolio Project 05
