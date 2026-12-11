# TCP Three-Way Handshake Analysis Using Wireshark

## Project Overview

This project analyzes TCP communication using Wireshark. It focuses on the TCP three-way handshake, connection termination, retransmission analysis, duplicate acknowledgements, and TLS-encrypted communication.

## Objectives

- Understand how TCP connections are established.
- Examine TCP sequence and acknowledgement numbers.
- Analyze TCP connection termination.
- Identify retransmissions and duplicate acknowledgements.
- Use Follow TCP Stream to inspect network communication.

## Tools and Technologies

- Wireshark
- TCP/IP
- TLS 1.3
- Wi-Fi network interface
- PCAPNG packet capture

## Investigation Environment

| Field | Value |
|---|---|
| Client IP | `192.168.1.199` |
| Server IP | `216.239.34.157` |
| Client Port | `50092` |
| Server Port | `443` |
| TCP Stream | `6` |
| Total Packets Captured | `10,293` |
| Packets Dropped | `0` |

## Key Findings

### 1. TCP Three-Way Handshake

The following packets demonstrated a successfully completed TCP connection establishment:

| Stage | Packet | TCP Flags |
|---|---:|---|
| SYN | 728 | SYN |
| SYN-ACK | 911 | SYN, ACK |
| Final ACK | 912 | ACK |

### 2. TCP Connection Termination

The investigation identified the following packets:

- Packet 1041: FIN, ACK
- Packet 1166: ACK
- Packet 1176: FIN, ACK
- Packet 1179: ACK

These packets show both endpoints participating in the connection closure.

### 3. TCP Retransmission Analysis

Wireshark did not identify any retransmissions in the selected TCP stream using the retransmission display filter.

### 4. TCP Duplicate ACK Analysis

One duplicate acknowledgement was identified:

- Packet: 1149
- Original ACK: Packet 1030
- Acknowledgement number: 1835
- SACK information: SLE 1909, SRE 1910

This observation may be consistent with out-of-order data or a possible missing segment, but it does not independently prove packet loss.

### 5. Follow TCP Stream

The Follow TCP Stream feature showed encrypted communication over TLS.

The application data was not readable in ASCII because the connection used TLS encryption.

## Investigation Conclusion

The investigation successfully demonstrated TCP connection establishment and termination using Wireshark.

It also provided practical experience examining TCP flags, sequence numbers, acknowledgement numbers, retransmission indicators, duplicate acknowledgements, and encrypted network traffic.

No malicious activity or network attack was established from this investigation.

## Evidence

The `evidence` folder contains the screenshots collected during the investigation:

1. `01_tcp_three_way_handshake.png`
2. `02_tcp_syn_packet_details.png`
3. `03_tcp_syn_ack_packet_details.png`
4. `04_tcp_final_ack_packet_details.png`
5. `05_tcp_fin_packets.png`
6. `06_tcp_connection_termination_ack.png`
7. `07_tcp_duplicate_ack.png`
8. `08_tcp_original_and_duplicate_ack_comparison.png`
9. `09_tcp_follow_stream_analysis.png`

The original PCAPNG capture should also be retained as supporting evidence.

## Limitations

- The investigation focused on one selected TCP stream.
- The duplicate ACK does not prove packet loss.
- No retransmissions were identified by the selected filter.
- TLS-encrypted application content was not decrypted.
- Findings apply only to the captured traffic.

**Project Status:** Practical investigation and evidence collection completed.
