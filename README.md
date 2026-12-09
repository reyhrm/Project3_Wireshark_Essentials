# Project 3: Wireshark Essentials

**Author:** Reinaldo Hermelo  
**Completed:** October 20, 2026  
**Full write-up:** [Project3_Wireshark_Essentials_Report.docx](Project3_Wireshark_Essentials_Report.docx)

## Overview
I installed Wireshark on my Mac, captured live network traffic, filtered it, and examined an encrypted stream. The goal was to see what normal traffic looks like and why encryption matters.

## Tools
Wireshark 4.6.9, macOS, Wi-Fi interface (`en0`).

## Steps

### 1. Download and install Wireshark
![Wireshark download page](images/01-wireshark-download.png)
![Installation completed](images/02-install-complete.png)

### 2. Choose a capture interface
I selected the active Wi-Fi interface, `en0`.

![Interface selection](images/03-interface-selection.png)

### 3. Capture live traffic, then stop
The capture ran for about two minutes and collected about 7,800 packets.

![Live capture](images/04-live-capture.png)
![Stopped capture](images/05-stopped-capture.png)

### 4. Filter traffic
I filtered by IP address (`ip.addr == 8.8.8.8`) to isolate the ICMP ping requests I sent, then by protocol (`tls`).

![Filtered IP traffic](images/06-filtered-ip-traffic.png)
![TLS traffic](images/07-tls-traffic.png)

### 5. Follow a TCP stream
Following the stream showed only unreadable scrambled text, because the content is encrypted.

![Follow TCP stream](images/08-follow-tcp-stream.png)

### 6. Save the capture
I saved the capture as a `.pcapng` file.

![Saved PCAP file](images/09-saved-pcap.png)

## Reflection

**What surprised me most?** How much traffic my Mac sends and receives without me doing anything. Much of the capture was background activity such as QUIC, ICMP errors, and IPv6 neighbor messages.

**Why is encryption important?** Most of my traffic was TLS and QUIC, and the followed stream was unreadable. Without encryption, anyone on the same network could capture a stream like that and read the page content, passwords, or messages.

**How does Wireshark help during an incident?** It shows which devices talked to which IP addresses, over which protocols, and when. An analyst can filter on a suspicious IP, spot unusual protocols or transfers, and rebuild a session. A saved capture also works as evidence.

**How does this connect to SOC work?** Threat hunters look for traffic that does not look normal, and SOC analysts use packet captures to confirm whether an alert is a real attack or a false alarm. The filters and stream-following used here are the same basic skills.

## Skills Demonstrated
Packet capture, display filters, protocol identification, TCP stream analysis, evidence handling, technical documentation.

## Safety Note
The capture was taken on my own device. Private details are limited to my local network address.
