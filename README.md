# NTA-001 — FTP Protocol Security Analysis

![Status](https://img.shields.io/badge/Status-Complete-green)
![Category](https://img.shields.io/badge/Category-Network%20Security-blue)
![Tool](https://img.shields.io/badge/Tool-Wireshark-blue)

## Overview

A practical network traffic analysis assessment investigating the security limitations of traditional FTP within an isolated virtualized laboratory.

The project examines network connectivity, TCP connection establishment, plaintext authentication, encryption negotiation, passive-mode data connections and information disclosure.

## Key Findings

| Finding | Severity | Status |
|---|---|---|
| Cleartext FTP credential transmission | High | Confirmed |
| Unencrypted directory metadata | Medium | Confirmed |

Severity ratings are qualitative and dependent on deployment conditions.

## Technical Skills Demonstrated

- Network traffic analysis
- Packet capture and TCP stream reconstruction
- Network and host firewall troubleshooting
- TCP connection lifecycle analysis
- Application-layer protocol analysis
- Passive FTP port negotiation
- Security control evaluation
- Vulnerability documentation
- Evidence-based investigation

## Tools

- Wireshark
- Kali Linux
- Oracle VirtualBox
- FileZilla
- Windows Firewall
- Netstat
- Netsh

## Selected Evidence

### FTP Authentication

![FTP Authentication](assessments/001-ftp-security-analysis/evidence/screenshots/18-ftp-authentication.png)

Plaintext authentication following unsuccessful TLS negotiation.

### Directory Metadata Exposure

![Directory Listing](assessments/001-ftp-security-analysis/evidence/screenshots/20-ftp-directory-listing.png)

Readable directory metadata reconstructed from an FTP data stream.

### Passive Data Connection

![FTP Data Connection](assessments/001-ftp-security-analysis/evidence/screenshots/21-ftp-data-connection.png)

Analysis of separate FTP control and data connections.

## Documentation

- [Laboratory Setup](assessments/001-ftp-security-analysis/LAB_SETUP.md)
- [Investigation Log](assessments/001-ftp-security-analysis/INVESTIGATION_LOG.md)
- [Technical Assessment Report](assessments/001-ftp-security-analysis/TECHNICAL_REPORT.md)
- [Evidence Register](assessments/001-ftp-security-analysis/evidence/README.md)

## Future Work

- Compare plaintext FTP against encrypted FTPS or SFTP.
- Evaluate encrypted file transfer configurations.
- Investigate additional application-layer protocols.
- Explore detection opportunities using IDS and SIEM platforms.

## Authorization

All testing was performed within an authorized personal laboratory for educational and professional development purposes.

## Author

**M. Schoenbeck**  
CompTIA Security+ Certified
