# Lab 4: HTTP vs. HTTPS Traffic Analysis

## 1. Objective
The objective of this lab was to compare HTTP and HTTPS traffic using Wireshark and understand how encryption protects data transmitted across a network.

## 2. Lab Environment
- Virtualization: Oracle VirtualBox
- Operating System: Ubuntu 24.04 LTS
- Network Analysis Tool: Wireshark
- Web Browser: Firefox
- Local HTTP Server: Python 3

## 3. Tools and Commands

**Wireshark display filters:**

```text
http
tls
```

**Commands used to create a local HTTP server:**

```bash
mkdir -p ~/http-lab
cd ~/http-lab
nano index.html
python3 -m http.server 8000
```

**Local test address:**

```text
http://127.0.0.1:8000
```

**HTTPS website visited:**

```text
https://www.google.com
```

## 4. Procedure

### HTTP Analysis
1. Created a simple HTML page for testing.
2. Started a local Python HTTP server on port 8000.
3. Opened the local webpage in Firefox.
4. Captured traffic using Wireshark on the loopback interface.
5. Applied the HTTP display filter.
6. Examined the HTTP GET request and request URI.

### HTTPS Analysis
1. Stopped the HTTP capture.
2. Started a new capture on the Ubuntu NAT interface.
3. Applied the TLS display filter.
4. Open
