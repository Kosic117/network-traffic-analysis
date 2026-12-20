## Phase 1 — Laboratory configuration

- [x] 01-virtualbox-inventory.png — VirtualBox Manager showing the FTP server, FTP client and Kali VMs.
- [x] 02-server-network.png — Server VirtualBox network settings showing Internal Network.
- [x] 03-client-network.png — Client VirtualBox network settings showing Internal Network.
- [x] 04-kali-network.png — Kali network settings showing Internal Network and promiscuous mode set to Allow VMs.
- [x] 05-server-ip.png — Server Command Prompt showing ipconfig /all.
- [x] 06-client-ip.png — Client Command Prompt showing ipconfig /all.
- [x] 07-kali-ip.png — Kali terminal showing ip -br addr.
- [X] 08-ftp-service.png — FileZilla Server interface showing the running FTP service.

## Phase 2 — Connectivity investigation

- [x] 09-kali-to-server.png — Successful ping from Kali to the FTP server.
- [x] 10-kali-to-client.png — Failed ping from Kali to the FTP client.
- [x] 11-client-to-server.png — Successful ping from the FTP client to the server.
- [x] 12-server-to-client.png — Failed ping from the FTP server to the client.
- [x] 13-icmp-success-capture.png — Wireshark showing ICMP echo requests and replies between the Windows VMs.
- [x] 14-icmp-failure-capture.png — Wireshark showing unanswered ICMP echo requests, if observed.
- [x] 15-client-firewall.png — Relevant client firewall rules, if investigated.

## Phase 3 — FTP traffic analysis

- [ ] 16-ftp-connection.png — FTP client successfully connected to the server.
- [ ] 17-tcp-handshake.png — TCP SYN, SYN-ACK and ACK packets.
- [ ] 18-ftp-authentication.png — FTP authentication traffic using disposable credentials.
- [ ] 19-ftp-commands.png — FTP commands and server response codes.
- [ ] 20-ftp-directory-listing.png — Directory listing request and response.
- [ ] 21-ftp-data-connection.png — Separate FTP control and data connections.
- [ ] 22-ftp-file-upload.png — Upload of a dummy test file.
- [ ] 23-ftp-file-download.png — Download of a dummy test file.
- [ ] 24-ftp-stream-analysis.png — Reconstructed FTP conversation using Follow TCP Stream.
- [ ] 25-tcp-termination.png — TCP session termination.
- [ ] 26-protocol-statistics.png — Wireshark protocol hierarchy or conversation statistics.

## Phase 4 — Optional security comparison

- [ ] 27-sftp-connection.png — Encrypted SFTP connection establishment.
- [ ] 28-sftp-file-transfer.png — Encrypted file transfer capture.
- [ ] 29-protocol-comparison.png — Comparison of FTP and SFTP traffic visibility.
