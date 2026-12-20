# Supporting Evidence — NTA-001

## Overview

This directory contains supporting evidence collected during the FTP Protocol Security Analysis assessment. Evidence includes virtual laboratory configurations, network connectivity tests, packet-level observations, firewall configurations, and security control validation.

All testing was conducted within a personally owned VirtualBox laboratory environment.

## Phase 1 — Laboratory Configuration

| Evidence ID | Screenshot | Description |
|---|---|---|
| E-001 | [01-virtualbox-inventory.png](screenshots/01-virtualbox-inventory.png) | VirtualBox laboratory machine inventory |
| E-002 | [02-server-network.png](screenshots/02-server-network.png) | FTP server virtual network configuration |
| E-003 | [03-client-network.png](screenshots/03-client-network.png) | FTP client virtual network configuration |
| E-004 | [04-kali-network.png](screenshots/04-kali-network.png) | Kali analysis workstation network configuration |
| E-005 | [05-server-ip.png](screenshots/05-server-ip.png) | FTP server IP configuration |
| E-006 | [06-client-ip.png](screenshots/06-client-ip.png) | FTP client IP configuration |
| E-007 | [07-kali-ip.png](screenshots/07-kali-ip.png) | Kali network interface configuration |
| E-008 | [08-ftp-service.png](screenshots/08-ftp-service.png) | FileZilla Server administration interface and TLS configuration warning |
| E-008A | [08a-ftp-listener.png](screenshots/08a-ftp-listener.png) | TCP port 21 listening on IPv4 and IPv6 interfaces |

## Phase 2 — Connectivity Investigation

### Initial Connectivity Testing

| Evidence ID | Screenshot | Description |
|---|---|---|
| E-009 | [09-kali-to-server.webp](screenshots/09-kali-to-server.webp) | Successful ICMP connectivity from Kali to the FTP server |
| E-010 | [10-kali-to-client.webp](screenshots/10-kali-to-client.webp) | Unsuccessful ICMP connectivity from Kali to the FTP client |
| E-011 | [11-client-to-server.png](screenshots/11-client-to-server.png) | Successful ICMP connectivity from the FTP client to the server |
| E-012 | [12-server-to-client.png](screenshots/12-server-to-client.png) | Unsuccessful ICMP connectivity from the FTP server to the client |
| E-013 | [13-icmp-success-capture.png](screenshots/13-icmp-success-capture.png) | Packet capture of successful ICMP communication |
| E-014 | [14-icmp-failure-capture.png](screenshots/14-icmp-failure-capture.png) | Packet capture of unsuccessful ICMP communication |

### Firewall Investigation

| Evidence ID | Screenshot | Description |
|---|---|---|
| E-015 | [15-client-firewall.png](screenshots/15-client-firewall.png) | Windows Firewall inbound rule configuration |
| E-015A | [15a-client-firewall-profile.png](screenshots/15a-client-firewall-profile.png) | Active Public firewall profile and default traffic policy |
| E-015B | [15b-client-icmp-rules.png](screenshots/15b-client-icmp-rules.png) | ICMPv4 inbound rules and profile applicability |

### Security Control Validation

| Evidence ID | Screenshot | Description |
|---|---|---|
| E-015C | [15c-icmp-rule-enabled.png](screenshots/15c-icmp-rule-enabled.png) | Temporary activation of the Public profile ICMPv4 inbound rule |
| E-015D | [15d-icmp-retest.png](screenshots/15d-icmp-retest.png) | Connectivity retest following firewall rule modification |
| E-015E | [15e-firewall-restored.png](screenshots/15e-firewall-restored.png) | Restoration of the original firewall rule configuration |
| E-015F | [15f-icmp-final-retest.png](screenshots/15f-icmp-final-retest.png) | Final connectivity test following configuration restoration |

## Phase 3 — FTP Traffic Analysis

### FTP Authentication and Encryption Analysis

| Evidence ID | Screenshot | Description |
|---|---|---|
| E-018 | [18-ftp-authentication.webp](screenshots/18-ftp-authentication.webp) | TCP handshake, TLS rejection, plaintext credential transmission, and successful authentication |
| E-018A | [18a-ftp-client-config.webp](screenshots/18a-ftp-client-config.webp) | Client configuration permitting unencrypted FTP fallback |
## Phase 4 — Secure Protocol Comparison

Pending testing.

## Packet Capture Register

Reviewed laboratory packet captures are provided to support independent verification and reproducibility of the assessment.

| Capture ID | Filename | Description |
|---|---|---|
| PCAP-001 | [001-icmp-baseline.pcapng](captures/001-icmp-baseline.pcapng) | Baseline ICMP connectivity investigation |

Original, unfiltered packet captures are retained privately. Public captures are reviewed for sensitive information before publication.

## Evidence Handling Standards

- Original evidence is retained locally where practical.
- Public evidence is reviewed for sensitive information before publication.
- Disposable credentials and non-sensitive test files are used during protocol security testing.
- Raw packet captures are excluded from the public repository unless explicitly reviewed and approved for publication.
- Evidence filenames are maintained consistently throughout the investigation log and technical report.
- Observed results are distinguished from hypotheses and theoretical security implications.

## Related Documentation

- [Assessment Overview](../README.md)
- [Laboratory Setup](../LAB_SETUP.md)
- [Investigation Log](../INVESTIGATION_LOG.md)
- [Technical Report](../TECHNICAL_REPORT.md)
