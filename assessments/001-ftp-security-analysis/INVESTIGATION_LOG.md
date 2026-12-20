# Investigation Log

## Investigation 001 — Asymmetric ICMP Connectivity

**Date:** December 20, 2026

**Objective:** Determine the cause of asymmetric ICMP connectivity within the isolated VirtualBox laboratory.

### Initial Observations

The FTP client could successfully initiate ICMP echo requests to the FTP server. However, both the FTP server and Kali analysis workstation experienced 100% packet loss when initiating ICMP echo requests to the FTP client.

### Investigation Procedure

The active Windows Firewall profile and inbound ICMPv4 rules were inspected using the Windows Firewall with Advanced Security interface and the netsh command-line utility.

### Observed Results

- The FTP client was operating under the Public firewall profile.
- Windows Firewall was enabled.
- The default firewall policy was BlockInbound,AllowOutbound.
- The Private profile ICMPv4 echo request allow rule was enabled.
- The Public profile ICMPv4 echo request allow rule was disabled.
- The Domain profile ICMPv4 echo request allow rule was disabled.
- Firewall logging for allowed and dropped connections was disabled.

### Technical Interpretation

The observed firewall configuration is consistent with the asymmetric ICMP connectivity results. The client can initiate outbound communication while unsolicited inbound ICMP echo requests are subject to the default inbound blocking policy.

The enabled Private profile rule does not apply because the active network profile is Public.

### Preliminary Conclusion

The client's host-based firewall configuration is the probable cause of the observed asymmetric ICMP connectivity. Controlled rule modification and repeat testing are required to conclusively validate causation.

### Supporting Evidence

- [Kali-to-Server Connectivity](evidence/screenshots/09-kali-to-server.webp)
- [Kali-to-Client Connectivity](evidence/screenshots/10-kali-to-client.webp)
- [Client-to-Server Connectivity](evidence/screenshots/11-client-to-server.png)
- [Server-to-Client Connectivity](evidence/screenshots/12-server-to-client.png)
- [Client Firewall Profile](evidence/screenshots/15a-client-firewall-profile.png)
- [Client ICMP Rules](evidence/screenshots/15b-client-icmp-rules.png)
- [Windows Firewall Interface](evidence/screenshots/15-client-firewall.png)

### Validation Testing

Pending.

### Security Implications

The observed behavior demonstrates the effectiveness of profile-based host firewall controls in restricting unsolicited inbound network communication. Failed ICMP connectivity alone does not establish that a host is offline or that application-layer services are inaccessible.


Template:
## Investigation Entry 001

- Date:
- Objective:
- Expected behavior:
- Procedure:
- Display filter:
- Observations:
- Technical interpretation:
- Security implications:
- Supporting evidence:
- Next steps:
