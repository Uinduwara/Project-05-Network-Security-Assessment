
# Security Findings, Risk Assessment & Remediation Log

## 1. Project Information

- **Project:** Network Security Assessment Using Nmap
- **Assessment Date:** 29 November 2026
- **Assessment Network:** VirtualBox Host-only Network
- **Network Range:** `192.168.60.0/24`
- **Scanner:** Kali Linux — `192.168.60.3`
- **Primary Target:** Ubuntu 24.04 LTS — `192.168.60.4`
- **Additional Target:** Windows 11 — `192.168.60.1`
- **Tool:** Nmap 7.95

[Return to Project README](../README.md)

## 2. Risk Classification Criteria

| Severity | Description |
|---|---|
| High | Security weaknesses with potentially significant impact and substantial exposure |
| Medium | Security weaknesses that increase exposure or attack surface and require remediation or further investigation |
| Low | Limited-impact weaknesses, information disclosure issues, or security hardening opportunities |

Severity ratings are qualitative assessments based on the observed exposure and potential security impact within the controlled lab environment.

A formal Common Vulnerability Scoring System (CVSS) calculation was not performed.

## 3. Findings Summary

| ID | Finding | Asset | Severity | Status |
|---|---|---|---|---|
| F-01 | Unencrypted HTTP service | Ubuntu | Medium | Pending |
| F-02 | Missing HTTP security headers | Ubuntu | Medium | Remediated |
| F-03 | AnyDesk remote access exposure | Windows | Medium | Pending |
| F-04 | SSH access control | Ubuntu | Low | Authorized access verified |
| F-05 | Apache server banner disclosure | Ubuntu | Low | Remediated |
| F-06 | Avahi/mDNS service exposure | Ubuntu | Low | Locally remediated; remote inconclusive |

## 4. Detailed Security Findings

### F-01: Unencrypted HTTP Service

- **Asset:** Ubuntu 24.04 LTS — `192.168.60.4`
- **Port:** TCP 80
- **Severity:** Medium
- **Status:** Pending remediation

**Observation**

The assessment identified an Apache HTTP service running on TCP port 80. The web service was accessible through an unencrypted HTTP connection.

**Security Impact**

HTTP does not provide transport-layer encryption or cryptographic integrity protection.

An attacker with a suitable network position could potentially intercept or modify transmitted information. The risk would increase if sensitive information or authentication credentials were transmitted.

**Recommendation**

- Configure HTTPS using a valid TLS certificate trusted by the intended clients.
- Redirect HTTP requests to HTTPS after successful configuration.
- Enable secure TLS protocols, such as TLS 1.2 and TLS 1.3.
- Disable obsolete TLS protocols and weak cipher suites.
- Verify HTTPS functionality and certificate validity.

**Verification**

TCP port 80 remained accessible during the assessment. HTTPS implementation was not completed or verified.

The finding remains pending remediation.

---

### F-02: Missing HTTP Security Headers

- **Asset:** Ubuntu 24.04 LTS — `192.168.60.4`
- **Port:** TCP 80
- **Severity:** Medium
- **Status:** Remediated

**Observation**

The initial Apache web server configuration did not include the selected HTTP security response headers.

**Security Impact**

Missing HTTP security headers may reduce browser-side security protections and increase exposure to clickjacking, MIME-type sniffing, and unintended disclosure of referrer information.

**Remediation**

The following HTTP response headers were configured:

| Header | Security Purpose |
|---|---|
| `X-Frame-Options: DENY` | Reduces clickjacking risks |
| `X-Content-Type-Options: nosniff` | Restricts MIME-type sniffing |
| `Referrer-Policy: no-referrer` | Prevents transmission of referrer information |

**Verification**

Post-remediation verification confirmed the presence of the three configured HTTP security response headers.

**Supporting Evidence**

- [Ubuntu post-remediation verification](../scans/09-ubuntu-post-remediation-verification.nmap)

**Limitation**

These headers improve selected browser-side security protections but do not encrypt HTTP traffic or eliminate all web application vulnerabilities.

---

### F-03: AnyDesk Remote Access Exposure

- **Asset:** Windows 11 — `192.168.60.1`
- **Port:** TCP 7070
- **Severity:** Medium
- **Status:** Pending remediation

**Observation**

Nmap identified TCP port 7070 as open on the Windows system.

Local process investigation identified the listening application as `AnyDesk.exe`, with PID 6324 at the time of assessment.

The application was observed listening on:

- IPv4: `0.0.0.0:7070`
- IPv6: `[::]:7070`

**Security Impact**

A remote access application listening on all network interfaces may increase the system's attack surface.

The actual risk depends on application configuration, software version, authentication mechanisms, access controls, and firewall restrictions.

**Recommendation**

- Review AnyDesk security and remote access settings.
- Restrict access to authorized users and trusted networks where practical.
- Enable strong authentication and MFA where supported.
- Review Windows Defender Firewall inbound rules.
- Keep AnyDesk updated.
- Disable unnecessary remote access features.
- Preserve legitimate remote access requirements.

**Verification and Limitation**

The assessment confirmed TCP port 7070 exposure within the VirtualBox Host-only lab network.

Public Internet accessibility, unauthorized remote access, and the presence of an exploitable application vulnerability were not established.

Remediation remains pending because AnyDesk is required for legitimate remote access.

---

### F-04: SSH Access Control

- **Asset:** Ubuntu 24.04 LTS — `192.168.60.4`
- **Port:** TCP 22
- **Severity:** Low
- **Status:** Configured; authorized access verified

**Observation**

SSH access was configured through UFW firewall rules to permit connections from the authorized Kali management address, `192.168.60.3`.

The Ubuntu firewall was active, with incoming traffic denied by default and outgoing traffic allowed by default.

**Security Impact**

Unnecessary SSH exposure may increase the risk of unauthorized access, credential-based attacks, and exploitation of vulnerable service configurations.

Restricting SSH access to an authorized management address reduces unnecessary network exposure.

**Remediation**

- Denied incoming network traffic by default.
- Allowed outgoing network traffic by default.
- Permitted SSH access from `192.168.60.3`.

**Verification**

The UFW configuration was inspected, and a successful SSH connection from Kali Linux to Ubuntu was verified.

**Supporting Evidence**

- [Authorized SSH access verification](../screenshots/20-kali-ssh-access-verification.png)

**Verification Limitation**

Connection attempts from unauthorized source addresses were not independently tested.

The configured access restriction and authorized connectivity were verified, but comprehensive verification of unauthorized access prevention remains outstanding.

**Further Recommendations**

- Use SSH key-based authentication where practical.
- Disable direct root login.
- Maintain updated OpenSSH packages.
- Review authentication logs periodically.
- Verify that unauthorized SSH connections are blocked.

---

### F-05: Apache Server Banner Disclosure

- **Asset:** Ubuntu 24.04 LTS — `192.168.60.4`
- **Port:** TCP 80
- **Severity:** Low
- **Status:** Remediated

**Observation**

The initial HTTP response disclosed detailed Apache server information, including software version and operating system distribution.

**Security Impact**

Detailed server banners may assist attackers during reconnaissance by revealing software and operating system information.

Banner disclosure alone does not establish the presence of an exploitable vulnerability.

**Remediation**

The Apache configuration was updated with:

- `ServerTokens Prod`
- `ServerSignature Off`

`ServerTokens Prod` reduces the HTTP Server response header to the product name.

`ServerSignature Off` disables signature information on applicable Apache-generated pages.

**Verification**

Post-remediation results confirmed that the HTTP Server response header displayed only `Apache` rather than the previous detailed version and operating system information.

**Supporting Evidence**

- [Ubuntu post-remediation verification](../scans/09-ubuntu-post-remediation-verification.nmap)

**Verification Limitation**

The reduced HTTP response header verifies the banner reduction but does not independently verify signature removal from generated pages.

Banner reduction does not prevent all service fingerprinting techniques or resolve underlying software vulnerabilities.

---

### F-06: Avahi/mDNS Service Exposure

- **Asset:** Ubuntu 24.04 LTS — `192.168.60.4`
- **Port:** UDP 5353
- **Severity:** Low
- **Status:** Local remediation verified; remote verification inconclusive

**Observation**

Initial local investigation identified Avahi listening on UDP port 5353.

Avahi provides Multicast DNS (mDNS) functionality for local network service discovery.

**Security Impact**

Unnecessary service discovery functionality may disclose hostnames, available services, and other information to devices on the local network.

This information may assist attackers during network reconnaissance.

**Remediation**

The Avahi service and its associated socket were stopped and disabled.

**Local Verification**

Service and socket states were inspected using `systemctl`.

Local UDP listening sockets were inspected using `ss -ulpn`.

The verification confirmed:

- Avahi service disabled and inactive.
- Avahi socket disabled and inactive.
- No local UDP port 5353 listener observed.

**Remote Verification and Limitation**

The final remote Nmap scan reported UDP port 5353 as `open|filtered`.

This result indicates that Nmap could not determine whether the port was open or filtered.

The remote scan does not independently establish that UDP port 5353 is closed.

**Supporting Evidence**

- [Final Avahi UDP verification](../scans/17-ubuntu-avahi-final-verification.nmap)

**Final Assessment**

Local remediation was successfully verified. Definitive remote port-state verification remains outstanding.

## 5. Risk Distribution

| Severity | Number of Findings | Percentage |
|---|---:|---:|
| High | 0 | 0% |
| Medium | 3 | 50% |
| Low | 3 | 50% |
| **Total** | **6** | **100%** |

These values represent the original finding severity classifications, not calculated residual risk.

## 6. Remediation Summary

| Finding | Remediation Activity | Verification Status |
|---|---|---|
| F-01 | HTTPS implementation | Pending |
| F-02 | Selected HTTP security headers configured | Verified |
| F-03 | AnyDesk access review | Pending |
| F-04 | SSH restricted to Kali management IP | Authorized access verified |
| F-05 | Apache server banner reduced | Header reduction verified |
| F-06 | Avahi service and socket disabled | Local verification complete; remote inconclusive |

### Remediation Status Overview

- **Fully remediated:** 2 findings (F-02 and F-05)
- **Limited verification:** 2 findings (F-04 and F-06)
- **Pending remediation:** 2 findings (F-01 and F-03)

## 7. Remediation Priorities

| Priority | Finding | Recommended Action |
|---|---|---|
| 1 | F-01 | Implement HTTPS and secure TLS configuration |
| 2 | F-03 | Review and restrict AnyDesk remote access |
| 3 | F-04 | Verify unauthorized SSH access prevention |
| 4 | F-06 | Perform additional remote UDP verification |
| 5 | F-02 and F-05 | Maintain and periodically verify implemented controls |

The priority order is a qualitative recommendation for the assessed lab environment.

## 8. Assessment Limitations

- The assessment was conducted within a controlled VirtualBox Host-only network.
- Results represent the observed configurations at the time of assessment.
- The identity of `192.168.60.2` was not independently confirmed.
- Nmap operating system detection results are estimates.
- UDP `open|filtered` results are inconclusive.
- Public Internet exposure of AnyDesk was not established.
- Unauthorized SSH connection attempts were not independently tested.
- HTTPS implementation remained outstanding.
- Successful vulnerability exploitation was not established.
- Severity ratings were not based on formal CVSS calculations.
- The assessment was not a comprehensive penetration test, source-code review, or compliance audit.
- Results should not be generalized beyond the defined assessment scope.

## 9. Overall Conclusion

The assessment identified six security findings across the Ubuntu and Windows systems.

Selected HTTP security headers and reduced Apache server banner disclosure were successfully implemented and verified.

SSH access restrictions were configured, and authorized connectivity was verified. Unauthorized source-address testing remains outstanding.

The Avahi service and socket were disabled locally, and no UDP port 5353 listener was observed. However, remote UDP verification remained inconclusive.

HTTPS implementation and AnyDesk access review remain pending.

The project demonstrates practical skills in network reconnaissance, service enumeration, security configuration analysis, qualitative risk assessment, system hardening, and evidence-based remediation verification.

Future work should focus on completing outstanding remediation activities and performing additional verification.

---

[Return to Project README](../README.md)
