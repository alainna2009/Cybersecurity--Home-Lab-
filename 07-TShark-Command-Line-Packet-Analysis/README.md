# Project 07: TShark Command-Line Packet Analysis

## Project Overview

This project focused on using TShark, the command-line version of Wireshark, to capture and analyze network traffic in an Ubuntu virtual machine.

The goal was to understand DNS queries and responses, examine TCP connection behavior, and identify important packet flags from a command-line perspective.

## Lab Environment

- **Operating System:** Ubuntu Desktop
- **Virtualization:** Oracle VirtualBox
- **Packet Analysis Tool:** TShark 4.6.4
- **HTTP Testing:** Python 3 HTTP server
- **DNS Server Used:** Google DNS (8.8.8.8)
- **Test Domain:** example.com

## 1. Installing and Identifying TShark

Installed TShark using:

```bash
sudo apt update
sudo apt install tshark -y
```

Verified the installation:

```bash
tshark --version
```

Identified available capture interfaces:

```bash
sudo tshark -D
```

## 2. DNS Traffic Analysis

Captured DNS traffic using:

```bash
sudo tshark -i any -f "udp port 53"
```

Generated a DNS request:

```bash
nslookup example.com 8.8.8.8
```

### Observed DNS Traffic

**DNS query:**
- Source: 10.0.2.15
- Destination: 8.8.8.8
- Domain: example.com
- Query type: A (IPv4)

**DNS response:**
- Source: 8.8.8.8
- Destination: 10.0.2.15
- Returned IPv4 addresses: 104.20.23.154 and 172.66.147.143

### DNS Record Types

- A record: Resolves a domain to an IPv4 address.
- AAAA record: Resolves a domain to an IPv6 address.

Also examined DNS packet details, including the Internet record class (IN), TTL, and IPv6 data length.

## 3. Capture Filters and Display Filters

Learned the difference between capture and display filters.

- `-f` applies a capture filter.
- `-Y` applies a display filter.
- `-V` displays detailed packet information.
- `-T fields` displays selected packet fields.

Example:

```bash
sudo tshark -i any -f "udp port 53" -Y dns -V
```

## 4. TCP Traffic Analysis

Captured TCP traffic using:

```bash
sudo tshark -i any -f "tcp port 80"
```

An initial connection attempt produced:

- SYN
- RST, ACK

This showed that the connection was reset rather than successfully established.

For a successful local HTTP test, started a Python HTTP server:

```bash
python3 -m http.server 8000
```

Captured traffic on port 8000:

```bash
sudo tshark -i any -f "tcp port 8000"
```

Generated an HTTP request from another terminal:

```bash
curl http://127.0.0.1:8000
```

The HTTP server logged a successful GET request with status code **200**.

### Observed TCP Flags

The successful connection showed:

1. SYN — Client requests a TCP connection.
2. SYN-ACK — Server acknowledges and responds.
3. ACK — Client acknowledges the server's response.
4. FIN-ACK — A side begins a graceful connection shutdown.

### TCP Flag Definitions

- SYN: Initiates a TCP connection.
- ACK: Acknowledges received TCP information.
- RST: Resets or refuses a connection.
- FIN: Begins a graceful connection shutdown.

## 5. Security Operations Center (SOC) Relevance

TShark can help security analysts investigate network activity from the command line.

Skills practiced in this lab included:

- Identifying DNS requests and responses.
- Recognizing IPv4 and IPv6 DNS record types.
- Filtering network traffic.
- Identifying TCP connection attempts.
- Distinguishing successful connections from reset connections.
- Recognizing TCP handshake and connection termination behavior.

A single packet does not establish that malicious activity occurred. Analysts must examine surrounding traffic and supporting evidence before drawing conclusions.

## 6. Key Takeaways

This lab provided practical experience using TShark to inspect DNS and TCP traffic without relying entirely on Wireshark's graphical interface.

I learned how to identify important packet fields, apply capture filters, interpret TCP flags, and connect packet-level observations to common SOC investigation tasks.

**Project Status:** Completed
