# Network Traffic Analysis Using Wireshark and Zeek

## Overview

This project demonstrates how network traffic can be captured and analysed using Wireshark and Zeek. I captured live traffic from my laptop and analysed six protocols
in `demo.pcapng` to understand how devices communicate, look up domain names and establish secure connections.

## Tools Used

Wireshark, Zeek, Kali Linux, VMware Workstation and Podman.

## Methodology

1. I captured traffic on the Wi-Fi interface in Wireshark.
2. I saved the capture as `demo.pcapng` and transferred it to Kali Linux.
3. I ran Zeek using Podman to generate nine log files.
4. I examined the logs to identify protocols, destination ports, DNS activity and unusual events.
5. I applied display filters in Wireshark to inspect individual packets and compare them with the Zeek records.

## Protocol Analysis

Zeek recorded **50 connections** in `conn.log`. The table shows how the six protocols appeared in the capture.

| Protocol | Zeek records | What I found                                                     | Wireshark display filter       |
| -------- | ------------ | ---------------------------------------------------------------  | ------------------------------ |
|   TCP    |     24       | TCP connections included TLS traffic on port 443.                |      `tcp`                     |
|   UDP    |     24       | UDP carried DNS on port 53 and QUIC on port 443.                 |      `udp`                     |
|   ICMPv6 |     2        | IPv6 devices exchanged neighbour discovery messages.             |      `icmpv6`                  |
|   DNS    |     41       | All 41 records in `dns.log` used UDP port 53.                    |      `dns && udp.port == 53`   |
|   TLS    |     4        | `ssl.log` showed one TLS 1.2 session and three TLS 1.3 sessions. |      `tls && tcp.port == 443`  |
|   QUIC   |     2        | Both entries in `quic.log` used QUIC version 1.                  |      `quic && udp.port == 443` |

Only the first three rows count towards the 50 connections. A single UDP connection can carry several DNS requests. Wireshark shows individual packets, so its counts  
can differ from Zeek's.

## Other Findings

* The three certificate fingerprints in `x509.log` matched the certificate chain in `ssl.log`.
* `files.log` and `ocsp.log` referred to the same certificate status response. The reported status was `good`.
* `weird.log` flagged one IPv4 packet with a total length field of zero (`ip_hdr_len_zero`). This alone does not prove an attack.
* `packet_filter.log` confirmed that Zeek applied its capture filter successfully.

## Conclusion

Through this project, I learned how to capture network traffic, read Zeek logs and identify different protocols. Wireshark helped me inspect individual packets, while 
Zeek helped me understand how they formed connections. I also learned why checking the port alone is not enough. In this capture, both TLS and QUIC used port 443, but 
TLS ran over TCP and QUIC ran over UDP.