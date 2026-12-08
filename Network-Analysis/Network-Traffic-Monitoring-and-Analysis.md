# Network Traffic Monitoring and Analysis

## Objective

The objective of this lab was to learn network traffic analysis using Wireshark. The investigation focused on capturing packets, understanding network protocols, analysing DNS and TCP traffic, and examining HTTPS connections secured with TLS 1.3.

## Tools and Environment

- **Operating System:** Windows 11
- **Tool:** Wireshark
- **Network Interface:** Wi-Fi
- **Purpose:** Packet capture and network traffic analysis

## Practical Investigation

### 1. Live Network Traffic Capture

Captured live network packets using Wireshark and examined the protocols appearing in the network traffic.

### 2. DNS Analysis

Inspected DNS queries and responses, including a request for `edge.microsoft.com`. Examined DNS record information and learned how CNAME records work.

### 3. TCP Analysis

Examined TCP communication, source and destination ports, and TCP flags. Studied the three-way handshake: SYN, SYN-ACK, and ACK.

### 4. HTTPS and TLS Analysis

Inspected encrypted HTTPS communication and investigated the TLS handshake.

Observed:
- Client Hello
- Server Hello
- Supported Versions extension
- TLS 1.3 negotiation
- Encrypted Application Data

Also observed a connection to `threat.api.mcafee.com`.

## Key Findings

- DNS translates domain names into IP addresses.
- TCP provides reliable and ordered data delivery.
- TCP flags help identify connection establishment and termination.
- HTTPS uses TLS to encrypt communication.
- TLS 1.3 protects application data exchanged between the client and server.
- Wireshark helps SOC analysts investigate network connections and understand communication patterns.

## Screenshots

### Live Network Traffic
Shows captured network packets and the protocols observed during the capture.

### DNS Analysis
Shows DNS queries and responses, including domain and record information.

### TCP Analysis
Shows TCP packet details, ports, and communication flags.

### TLS Client Hello
Shows the Client Hello message, requested server name, and IP addresses.

### TLS Server Hello
Shows the Server Hello message and the supported TLS 1.3 version.

## Conclusion

This lab provided practical experience in capturing and analysing network traffic using Wireshark. It introduced important networking protocols and demonstrated how encrypted connections can be investigated from a SOC Analyst perspective.
