# Laboratory Setup

## Hardware and Virtualization
## Virtual Machine Inventory
## Network Topology
## FTP Server Configuration
### FTP Server Configuration

The laboratory utilizes FileZilla Server 0.9.59 beta running on a Windows virtual machine.

The server administration interface was successfully accessed locally through TCP port 14147. Local network socket inspection confirmed that TCP port 21 was listening on both IPv4 and IPv6 interfaces.

The FileZilla administration interface reported that FTP over TLS was not enabled. This configuration provides a baseline for evaluating the confidentiality risks associated with unencrypted FTP communications.

**Supporting evidence:**

- [FTP Server Administration Interface](evidence/screenshots/08-ftp-service.png)
- [TCP Listener Verification](evidence/screenshots/08a-ftp-listener.png)
## FTP Client Configuration
## Wireshark Configuration
## Connectivity Verification
## Network Isolation Verification
