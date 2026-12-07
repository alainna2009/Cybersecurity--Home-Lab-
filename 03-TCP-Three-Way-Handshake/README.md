# Lab 3: TCP Three-Way Handshake Analysis

## 1. Objective
The objective of this lab was to capture and analyze TCP traffic using Wireshark and identify the three stages of the TCP three-way handshake.

## 2. Lab Environment
- Virtualization: Oracle VirtualBox
- Operating System: Ubuntu 24.04 LTS
- Network Interface: NAT (enp0s3)
- Network Analysis Tool: Wireshark

## 3. Tools and Commands

**Wireshark display filter:**
```text
tcp
```

**Additional display filters:**

```text
tcp.flags.syn == 1
tcp.flags.syn == 0 && tcp.flags.ack == 1
```

**Command used to generate traffic:**

```bash
curl https://www.google.com
```

## 4. Procedure
1. Started Wireshark on the Ubuntu NAT network interface.
2. Applied the TCP display filter.
3. Generated network traffic using the curl command.
4. Examined TCP packets and identified the SYN, SYN-ACK, and ACK flags.
5. Used display filters to isolate relevant handshake packets.

## 5. Findings
The packet capture showed the three stages of the TCP three-way handshake:

- **SYN:** The client initiates a connection request.
- **SYN-ACK:** The server acknowledges the request and sends its own synchronization response.
- **ACK:** The client acknowledges the server's response, completing the handshake.

This process establishes
