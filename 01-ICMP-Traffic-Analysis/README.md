# Lab 1: ICMP Traffic Analysis

Documentation and findings from my first Wireshark network traffic analysis lab.
# Lab 1: ICMP Traffic Analysis

## 1. Objective
The objective of this lab was to capture and analyze ICMP network traffic using Wireshark and understand how devices communicate using Echo Requests and Echo Replies.

## 2. Lab Environment
- Virtualization: Oracle VirtualBox
- Operating System: Ubuntu 24.04 LTS
- Target System: Windows 10
- Network Analysis Tool: Wireshark

## 3. Tools and Commands

**Wireshark display filter:**
```text
icmp
```

**Windows command used to generate traffic:**
```cmd
ping 192.168.56.111
```

## 4. Procedure
1. Started Wireshark on the Ubuntu host-only network interface.
2. Applied the ICMP display filter.
3. Opened Command Prompt on the Windows 10 virtual machine.
4. Used the ping command to generate ICMP traffic toward Ubuntu.
5. Examined the captured packets and identified their source and destination IP addresses.

## 5. Findings

The packet capture showed ICMP traffic between the Windows 10 and Ubuntu virtual machines.

- ICMP Type 8: Echo Request.
- ICMP Type 0: Echo Reply.
- Source and destination IP addresses identified the communicating systems.

The capture demonstrated how ICMP can be used to test network connectivity.

## 6. Security Relevance

ICMP traffic can help security analysts identify network discovery activity.

Large numbers of Echo Requests directed toward multiple IP addresses may indicate host discovery or reconnaissance activity and may warrant further investigation.

## 7. Lessons Learned

- How to capture network traffic using Wireshark.
- How to identify ICMP Echo Requests and Echo Replies.
- How to interpret source and destination IP addresses.
- How ICMP can support network troubleshooting and security investigations.

## 8. Evidence

Redacted screenshots of the Wireshark ICMP packet capture are included in this repository.

