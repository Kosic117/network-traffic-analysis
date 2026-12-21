# NTA-001 — Investigation Log

**Analyst:** M. Schoenbeck  
**Date:** December 20, 2026

## Entry 001 — Laboratory Configuration

Configured an isolated virtualized environment containing an FTP server, FTP client and Kali Linux analysis workstation.

Verified FTP service availability and confirmed that the server was listening on TCP port 21.

## Entry 002 — Asymmetric Network Connectivity

### Observation

The FTP server responded to ICMP requests, but the FTP client did not respond to inbound ICMP requests.

### Hypothesis

The behavior was potentially caused by host-based firewall restrictions rather than incorrect IP configuration.

### Investigation

Examined the Windows Firewall profile and inbound ICMP rules using Windows administrative utilities.

Identified an active Public firewall profile and a disabled inbound ICMPv4 echo request rule.

### Conclusion

The firewall configuration was consistent with the observed asymmetric connectivity.

## Entry 003 — TCP Connection Establishment

Captured the FTP client's TCP three-way handshake.

Identified the client's ephemeral source port and the server's listening port.

Reviewed the relationship between ephemeral ports, service ports and network five-tuples.

### Learning Outcome

A network connection can be distinguished using source and destination IP addresses, source and destination ports, and the transport protocol.

## Entry 004 — Plaintext Authentication

### Observation

The client attempted TLS negotiation before authenticating.

The server rejected the encryption requests, after which the client transmitted authentication credentials in plaintext.

### Analysis

The client was configured to use encryption only when available.

This permitted unencrypted fallback and represented fail-open behavior with respect to encryption.

### Conclusion

Successful authentication does not guarantee confidentiality.

Confirmed finding NTA-001-F001.

## Entry 005 — Mandatory Encryption Test

### Objective

Evaluate the behavior of the FTP client when explicit TLS is mandatory rather than optional.

### Procedure

Changed the client encryption policy while maintaining the existing server configuration and network environment.

Captured the resulting connection attempt.

### Evidence

- E-018B
- E-018C
- E-018D
- PCAP-003

### Learning Outcome

Optional encryption and mandatory encryption represent different security policies. Mandatory encryption is intended to prevent authentication from continuing when secure negotiation fails.

## Entry 006 — FTP Application-Layer Analysis

Examined FTP commands and server responses using Wireshark.

Identified working directory requests, binary transfer configuration, passive-mode negotiation and directory enumeration.

Recognized that plaintext application protocols expose operational information in addition to authentication credentials.

## Entry 007 — Passive Data Connection

### Observation

The server returned a passive-mode response containing an IP address and two port parameters.

### Analysis

Calculated the negotiated data port:

`(235 × 256) + 16 = 60176`

Identified client source port 49165 and server destination port 60176.

### Learning Outcome

FTP uses separate TCP connections for commands and data.

Initially, connection state was incorrectly inferred from the absence of visible packets. Revisiting the capture with appropriate TCP display filters clarified the importance of examining FIN and RST flags and subsequent protocol responses.

## Entry 008 — Directory Metadata Exposure

Followed the FTP data stream associated with the directory listing.

Observed readable filenames, file sizes and modification timestamps.

Recognized that directory metadata can disclose potentially sensitive information without requiring an observer to download the underlying documents.

Confirmed finding NTA-001-F002.

## Entry 009 — File Download Analysis

Performed an FTP file download and collected packet evidence for transfer and stream analysis.

File upload testing was excluded because server write permissions had not been established.

## Entry 010 — Assessment Closure

Completed the assessment with a focus on plaintext FTP traffic and protocol security.

Deferred an operational encrypted protocol comparison to a future assessment.

Consolidated observations, evidence references, security findings and remediation recommendations into the technical report.

## Skills Developed

- Network connectivity troubleshooting
- Windows Firewall investigation
- Wireshark display filtering
- TCP three-way handshake analysis
- Network five-tuple identification
- FTP protocol interpretation
- Passive-mode port calculation
- TCP stream reconstruction
- Security policy evaluation
- Confidentiality risk identification
- Evidence collection and technical reporting

## Entry 010 — TCP Connection Termination

### Observation

Captured the termination of an FTP control connection.

### Analysis

The client initiated closure using FIN and ACK flags. The server acknowledged the request and subsequently transmitted its own FIN.

The client acknowledged the server's termination request.

### Conclusion

The TCP connection terminated gracefully without an observed reset.

## Entry 011 — Protocol and Conversation Statistics

Examined Wireshark protocol hierarchy and TCP conversation statistics.

Identified 41 captured frames, 39 TCP packets, 19 FTP control packets and one FTP data packet containing 173 bytes of file contents.

Three TCP conversations were identified, including separate FTP control and passive data connections.

### Learning Outcome

Protocol hierarchy statistics provide a high-level overview of captured traffic, while conversation statistics help distinguish individual network sessions and their associated ports.

Packet-level analysis remains necessary to establish the security significance of those conversations.
