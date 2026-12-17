\# Task 5 — Capture and Analyze Network Traffic Using Wireshark



\## Project Overview



This project demonstrates live network traffic capture and protocol analysis using Wireshark. Controlled network traffic was generated to understand packet structure, network communication, domain name resolution, connectivity testing, TCP connection establishment and encrypted communication.



This task was performed as part of the Elevate Labs Cyber Security Internship.



\## Objectives



\- Capture live network traffic using Wireshark.

\- Understand network packet structure.

\- Identify and analyze different network protocols.

\- Apply protocol-specific display filters.

\- Examine TCP connection establishment and termination.

\- Understand encrypted network communication.

\- Export and document packet capture results.



\## Tools and Technologies



\- Wireshark 5.0.1

\- Windows 11

\- Windows PowerShell 5.1

\- Npcap

\- NSLookup

\- Ping

\- cURL

\- GitHub



\## Experimental Environment



| Parameter | Details |

|---|---|

| Capture date | 17 December 2026 |

| Network interface | Wi-Fi |

| Test destination | 1.1.1.1 |

| Capture format | PCAP |

| Total captured packets | 36 |

| Total captured bytes | 6,655 |

| Reported dropped packets | 0 |

| Major protocols analyzed | 5 |



\## Implementation Procedure



\### 1. Configure Wireshark



Wireshark was installed on Windows, and the active Wi-Fi interface was selected for live packet capture.



\### 2. Apply Capture Filter



The following capture filter was applied to restrict the experiment to controlled test traffic:



```text

host 1.1.1.1 and (icmp or port 53 or tcp port 443)

```



\### 3. Generate Network Traffic



The following commands were executed using Windows PowerShell.



\*\*DNS traffic:\*\*



```powershell

nslookup example.com 1.1.1.1

```



\*\*ICMP traffic:\*\*



```powershell

ping -n 5 1.1.1.1

```



\*\*TCP and TLS traffic:\*\*



```powershell

curl.exe -I https://1.1.1.1

```



\### 4. Capture and Export Packets



The live capture was stopped after generating the required network traffic.



The captured packets were saved in PCAP format as:



`network-traffic.pcap`



\### 5. Protocol Hierarchy Analysis



The Statistics → Protocol Hierarchy feature was used to identify protocols, packet counts and traffic distribution.



\## Protocol Analysis Results



| Protocol | Packets | Percentage | Display Filter |

|---|---:|---:|---|

| Ethernet | 36 | 100% | eth |

| IPv4 | 36 | 100% | ip |

| TCP | 16 | 44.4% | tcp |

| UDP | 10 | 27.8% | udp |

| DNS | 10 | 27.8% | dns |

| ICMP | 10 | 27.8% | icmp |

| TLS | 7 | 19.4% | tls |



Protocol percentages overlap because multiple protocols operate within the same packet. DNS was transported over UDP, while TLS was transported over TCP.



\## Detailed Protocol Analysis



\### DNS — Domain Name System



\- Packets identified: 10

\- Frames: 1–10

\- Transport protocol: UDP

\- Server port: 53

\- Observed PTR, A and AAAA queries.

\- Identified DNS query responses and unsuccessful DNS suffix lookups.

\- Successfully resolved example.com to IPv4 and IPv6 addresses.



\### TCP — Transmission Control Protocol



\- Packets identified: 16

\- Frames: 21–36

\- Destination port: 443

\- Client source port: 31854

\- Observed connection establishment, acknowledgements and connection termination.



The TCP three-way handshake was successfully identified:



| Frame | TCP Flag | Description |

|---|---|---|

| 21 | SYN | Client initiates connection |

| 22 | SYN, ACK | Server acknowledges connection request |

| 23 | ACK | Client confirms connection |



FIN and ACK packets were also observed during connection termination.



\### ICMP — Internet Control Message Protocol



\- Packets identified: 10

\- Frames: 11–20

\- Echo requests: 5

\- Echo replies: 5

\- Packet loss: 0%

\- Minimum round-trip time: 24 ms

\- Maximum round-trip time: 30 ms

\- Average round-trip time: 26 ms



The results confirmed successful network connectivity to the test destination.



\### UDP — User Datagram Protocol



\- Packets identified: 10

\- Frames: 1–10

\- Observed DNS queries and responses over UDP port 53.

\- Demonstrated connectionless transport without a TCP-style connection establishment process.



\### TLS — Transport Layer Security



\- Packets identified: 7

\- TLS version: 1.3

\- Destination service port: 443

\- Observed Client Hello, Server Hello and encrypted application data.

\- Demonstrated encrypted communication over TCP.



The HTTPS request returned HTTP status 301 Moved Permanently in the PowerShell output. The encrypted HTTP response was not directly decoded in Wireshark.



\## Security Analysis



The experiment demonstrated how network packet analysis can reveal communication patterns, protocol behavior and connection metadata.



Traditional DNS queries were visible in plaintext, while TLS-protected application data remained encrypted.



Packet captures can assist cybersecurity professionals in network troubleshooting, incident investigation, traffic monitoring and identifying suspicious communication patterns.



\## Security Recommendations



\- Prefer encrypted communication protocols such as HTTPS.

\- Use encrypted DNS where appropriate.

\- Monitor unusual network traffic and unexpected connections.

\- Avoid transmitting sensitive information over unencrypted protocols.

\- Restrict packet capture activities to authorized networks.

\- Protect packet capture files from unauthorized access.

\- Remove sensitive network identifiers before publicly sharing captures.



\## Limitations



\- The experiment involved a small, controlled traffic sample.

\- Only traffic matching the configured capture filter was recorded.

\- Encrypted TLS application data was not decrypted.

\- The capture does not represent all network activity.

\- Protocol counts overlap across network layers.



\## Repository Structure



\- README.md — Project documentation.

\- captures/ — Network packet capture file.

\- reports/ — Technical packet analysis report.

\- screenshots/ — Wireshark implementation and protocol analysis evidence.



\## Key Learning Outcomes



\- Live network packet capture.

\- Wireshark capture and display filtering.

\- DNS query and response analysis.

\- TCP three-way handshake analysis.

\- ICMP connectivity testing.

\- UDP communication analysis.

\- TLS encrypted traffic identification.

\- Network troubleshooting and protocol interpretation.

\- Cybersecurity technical documentation.



\## Conclusion



The experiment successfully captured 36 network packets containing 6,655 bytes of traffic. Five major protocols — DNS, TCP, ICMP, UDP and TLS — were identified and analyzed.



The results demonstrated successful domain name resolution, network connectivity, TCP connection establishment and encrypted communication.



This task provided practical experience in network traffic monitoring, packet inspection and protocol analysis using Wireshark.



\## Ethical Disclaimer



This project was conducted for educational purposes using controlled test traffic generated from the local system. Packet captures should only be performed on authorized networks, and sensitive network information must be protected before public distribution.

