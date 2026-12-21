# NTA-001 — FTP Protocol Security Analysis

## Assessment Information

| Attribute | Details |
|---|---|
| Assessment ID | NTA-001 |
| Analyst | M. Schoenbeck |
| Certification | CompTIA Security+ |
| Assessment Date | December 20, 2026 |
| Assessment Type | Network Traffic and Protocol Security Analysis |
| Environment | Isolated VirtualBox Home Lab |
| Status | Complete — Limited Scope |

## 1. Executive Summary

This assessment investigated the network behavior and security limitations of the File Transfer Protocol (FTP) within a controlled virtualized environment.

Using Wireshark, network traffic between an FTP client and server was captured and analyzed to evaluate connection establishment, authentication, encryption negotiation, command execution, directory enumeration, and file transfers.

The assessment confirmed that traditional FTP permits authentication credentials and directory metadata to be transmitted without encryption. The client was also observed continuing with plaintext authentication after the server rejected TLS negotiation.

These observations demonstrate the confidentiality risks associated with legacy protocols and configurations that permit unencrypted fallback.

## 2. Assessment Objectives

- Analyze TCP connection establishment.
- Investigate network connectivity and host firewall behavior.
- Examine FTP authentication and encryption negotiation.
- Identify plaintext credential exposure.
- Evaluate optional and mandatory encryption policies.
- Analyze FTP commands and server responses.
- Identify separate FTP control and data connections.
- Examine passive-mode port negotiation.
- Investigate directory metadata and file content exposure.

## 3. Lab Environment

| System | Role | Platform |
|---|---|---|
| FTP Server | File hosting and authentication | Windows / FileZilla Server |
| FTP Client | Authorized FTP access | Windows / FileZilla Client |
| Analysis Workstation | Passive network traffic analysis | Kali Linux / Wireshark |
| Hypervisor | Virtual machine hosting | Oracle VirtualBox |

### Network Configuration

| Device | IP Address |
|---|---|
| FTP Server | 192.168.50.20 |
| FTP Client | 192.168.50.30 |

All testing was conducted within an authorized laboratory environment.

## 4. Methodology

The assessment followed a structured investigative process:

1. Configure the laboratory environment.
2. Establish baseline network connectivity.
3. Investigate unexpected connectivity behavior.
4. Capture network traffic.
5. Identify protocol commands and responses.
6. Interpret packet-level evidence.
7. Perform controlled configuration changes.
8. Document observations and security implications.

Wireshark display filters and TCP stream reconstruction were used to isolate relevant network conversations.

## 5. Network Connectivity Investigation

Initial connectivity testing revealed asymmetric ICMP behavior.

The FTP server responded to ICMP echo requests originating from the client and analysis workstation. However, the FTP client did not respond to inbound echo requests.

Investigation of the Windows Firewall configuration identified:

- An active Public network profile.
- Default inbound traffic blocking.
- A disabled inbound ICMPv4 echo request rule for the Public profile.

These observations were consistent with host-based firewall restrictions rather than a general network connectivity failure.

The investigation demonstrated the importance of distinguishing host firewall behavior from network configuration and routing problems.

## 6. TCP Connection Establishment

The FTP client established a TCP connection to server port 21 using a dynamically assigned ephemeral source port.

The captured connection used the following five-tuple:

| Attribute | Value |
|---|---|
| Source IP | 192.168.50.30 |
| Destination IP | 192.168.50.20 |
| Source Port | 49161 |
| Destination Port | 21 |
| Transport Protocol | TCP |

The TCP three-way handshake consisted of:

1. SYN
2. SYN-ACK
3. ACK

Successful completion established the transport-layer connection before FTP application-layer communication began.

Evidence: E-017.

## 7. FTP Authentication and Encryption Analysis

The FTP client was initially configured to use explicit FTP over TLS if available.

The captured session showed the following sequence:

| Command or Response | Interpretation |
|---|---|
| 220 | FTP service ready |
| AUTH TLS | Client requests TLS |
| 502 | Server rejects TLS negotiation |
| AUTH SSL | Client attempts alternative encryption negotiation |
| 502 | Server rejects encryption negotiation |
| USER | Username transmitted |
| 331 | Password requested |
| PASS | Password transmitted |
| 230 | Authentication successful |

Both authentication fields were observable in plaintext.

The client configuration permitted continued communication despite unsuccessful encryption negotiation. This represents fail-open behavior with respect to the encryption requirement.

A subsequent controlled test was performed with explicit TLS configured as mandatory. The corresponding evidence was collected separately to evaluate fail-closed behavior.

No active downgrade attack was performed.

Evidence: E-018 through E-018D, PCAP-002 and PCAP-003.

## 8. FTP Command Analysis

Application-layer analysis identified several FTP commands used during normal client operation.

| Command | Function |
|---|---|
| USER | Submit username |
| PASS | Submit password |
| SYST | Request server system information |
| FEAT | Request supported features |
| PWD | Request current working directory |
| TYPE I | Configure binary transfer representation |
| PASV | Request passive data connection |
| MLSD | Request machine-readable directory listing |
| RETR | Retrieve a file |

These commands demonstrate the amount of application-layer information available to an observer when encryption is absent.

Evidence: E-019.

## 9. Passive FTP Data Connection Analysis

FTP establishes separate TCP connections for control traffic and data transfers.

The control connection remained associated with server port 21, while a separate data connection was negotiated using passive mode.

The server returned the following passive-mode parameters:

`227 Entering Passive Mode (192,168,50,20,235,16)`

The negotiated data port was calculated using:

`Port = (235 × 256) + 16`

`Port = 60176`

The resulting data connection was identified as:

| Attribute | Value |
|---|---|
| Source IP | 192.168.50.30 |
| Destination IP | 192.168.50.20 |
| Source Port | 49165 |
| Destination Port | 60176 |
| Transport Protocol | TCP |

The client initiated the passive-mode data connection.

The investigation also demonstrated that a lack of visible packets does not necessarily indicate connection termination. TCP flags and subsequent protocol responses must be examined before determining connection state.

Evidence: E-021.

## 10. Directory Metadata Disclosure

The FTP client requested a directory listing using the MLSD command.

TCP stream analysis revealed readable directory metadata, including filenames, file sizes and modification timestamps.

The captured listing included documents with filenames suggesting financial and personally identifiable information.

The presence of these filenames demonstrates that unencrypted directory enumeration can expose potentially sensitive information even before a file is downloaded.

Evidence: E-020 and PCAP-004.

## 11. File Transfer Analysis

## 11. File Transfer Analysis

An authorized FTP file download was performed to evaluate the confidentiality of transferred file contents.

The client requested `Employee PII.txt` using the RETR command.

The server negotiated a passive data connection using the following response:

`227 Entering Passive Mode (192,168,50,20,205,224)`

The negotiated server port was calculated as:

`(205 × 256) + 224 = 52704`

| Attribute | Value |
|---|---|
| Client IP | 192.168.50.30 |
| Client Data Port | 49164 |
| Server IP | 192.168.50.20 |
| Server Data Port | 52704 |
| Transport Protocol | TCP |
| Captured File Payload | 173 bytes |

Packet 24 contained 173 bytes of unencrypted file contents, matching the file size observed during the earlier directory enumeration.

The server subsequently returned response code 226, confirming successful transfer completion.

This demonstrated that an observer with access to the relevant network traffic could recover file contents without independently authenticating to the FTP server.

File upload testing was excluded because server write permissions were not established.

Evidence: E-023, E-024 and PCAP-004.

### 11.1 TCP Session Termination

A separate capture was collected to examine FTP control connection termination.

The client initiated graceful TCP closure using the following sequence:

| Packet | Direction | Flags |
|---|---|---|
| 1 | Client to Server | FIN, ACK |
| 2 | Server to Client | ACK |
| 3 | Server to Client | FIN, ACK |
| 4 | Client to Server | ACK |

The termination sequence completed in approximately 0.953 milliseconds.

No TCP reset was observed. FTP application-layer logout commands were not present in the termination capture.

Evidence: E-025 and PCAP-005.

### 11.2 Protocol Hierarchy Analysis

Wireshark protocol hierarchy statistics were examined for the file download capture.

| Metric | Observed Value |
|---|---|
| Total Frames | 41 |
| Total Captured Bytes | 3,180 |
| TCP Packets | 39 |
| FTP Control Packets | 19 |
| FTP Data Packets | 1 |
| ARP Packets | 2 |
| FTP Data Payload | 173 bytes |
| TCP Conversations | 3 |

Protocol hierarchy categories overlap because application-layer protocols are encapsulated within transport and network-layer protocols.

Evidence: E-026.

### 11.3 TCP Conversation Analysis

Three TCP conversations were identified within the file download capture.

| Client Port | Server Port | Packets | Classification |
|---|---|---|---|
| 49162 | 21 | 5 | FTP control session timeout |
| 49163 | 21 | 26 | FTP control session |
| 49164 | 52704 | 8 | Passive FTP data connection |

The conversation statistics confirmed that FTP commands and file contents were transported using separate TCP connections.

Evidence: E-026A.

## 12. Security Findings

### NTA-001-F001 — Cleartext FTP Credential Transmission

| Attribute | Details |
|---|---|
| Severity | High — Context Dependent |
| Status | Confirmed |
| Classification | CWE-319 |
| Security Impact | Confidentiality |
| Affected Service | FTP |
| Evidence | E-018, PCAP-002 |

**Description**

The FTP service permitted authentication credentials to be transmitted without encryption following unsuccessful TLS negotiation.

**Impact**

An observer with access to the relevant network traffic could obtain authentication credentials. Depending on account permissions and credential reuse, this could result in unauthorized access or additional security exposure.

**Recommendation**

- Disable unencrypted FTP authentication.
- Require encrypted connections.
- Consider migrating to SFTP or properly configured FTPS.
- Prevent automatic fallback to plaintext communication.
- Rotate credentials previously transmitted over insecure connections.

### NTA-001-F002 — Unencrypted FTP Directory Metadata

| Attribute | Details |
|---|---|
| Severity | Medium — Context Dependent |
| Status | Confirmed |
| Classification | CWE-319 |
| Security Impact | Confidentiality |
| Evidence | E-020, PCAP-004 |

**Description**

FTP directory metadata was transmitted without encryption and was readable through passive packet analysis.

**Impact**

An observer could identify potentially sensitive documents, file sizes and modification timestamps. Such information could support further reconnaissance or unauthorized information collection.

**Recommendation**

Require encryption for both FTP control and data connections or migrate to an encrypted file transfer protocol.

### Additional Security Observations

- The FTP client permitted unencrypted fallback when encryption was optional.
- The FTP service disclosed its software name and version through the service banner.
- Host-based firewall rules affected inbound ICMP connectivity.
- Separate FTP data connections introduced additional dynamically negotiated network ports.

These observations provide supporting context and are not presented as independently validated vulnerabilities.

### NTA-001-F003 — Cleartext FTP File Content Transmission

| Attribute | Details |
|---|---|
| Severity | High — Context Dependent |
| Status | Confirmed |
| Classification | CWE-319 |
| Security Impact | Confidentiality |
| Affected Service | FTP Data Channel |
| Evidence | E-023, E-024, PCAP-004 |

**Description**

File contents were transmitted over an unencrypted FTP data connection and were directly observable through passive packet analysis.

The captured file payload contained 173 bytes, matching the advertised size of the requested document.

**Impact**

An observer with access to the relevant network traffic could recover transferred file contents without authenticating to the FTP server.

In a production environment, this could expose confidential documents, financial information, employee records or other sensitive data.

**Recommendation**

- Replace traditional FTP with an encrypted file transfer protocol.
- Require encryption for both authentication and file transfers.
- If using FTPS, enforce private data channel protection.
- Prevent fallback to unencrypted communication.
- Restrict access to legacy file transfer services until migration is complete.

## 13. Assessment Limitations

- Testing was limited to an authorized virtualized laboratory.
- File upload permissions were not validated.
- An operational encrypted FTP or SFTP comparison was deferred.
- No active man-in-the-middle or downgrade attacks were performed.
- Severity ratings are qualitative and dependent on deployment conditions.
- Production network exposure and business impact were not evaluated.

## 14. Conclusion

The assessment demonstrated how passive network traffic analysis can identify confidentiality weaknesses associated with traditional FTP.

Captured evidence confirmed plaintext credential transmission, application-layer command visibility, directory metadata disclosure and separate control and data connections.

The investigation also demonstrated the importance of enforcing security requirements rather than relying on optional encryption settings.

This project provided practical experience in packet analysis, network troubleshooting, TCP connection analysis, protocol interpretation, security control evaluation and technical documentation.

## 15. Tools and References

- Wireshark
- Kali Linux
- Oracle VirtualBox
- FileZilla Client
- FileZilla Server
- Windows Firewall
- Windows Netstat and Netsh
- RFC 959 — File Transfer Protocol
- RFC 4217 — Securing FTP with TLS
- RFC 3659 — Extensions to FTP
- MITRE CWE-319 — Cleartext Transmission of Sensitive Information

## 16. Authorization and Learning Disclosure

All assessment activities were conducted within an authorized personal laboratory.

This project was developed alongside the Kali Linux Hacking Lab for Beginners course.

AI assistance was used for technical guidance, analytical review and documentation organization. Laboratory configuration, packet capture and practical testing were performed by the analyst.
