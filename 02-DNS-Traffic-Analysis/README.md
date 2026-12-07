# Lab 2: DNS Traffic Analysis

## 1. Objective
The objective of this lab was to capture and analyze DNS traffic using Wireshark and understand how DNS translates domain names into IP addresses.

## 2. Lab Environment
- Virtualization: Oracle VirtualBox
- Operating System: Ubuntu 24.04 LTS
- Target System: Ubuntu virtual machine
- Network Analysis Tool: Wireshark

## 3. Tools and Commands

**Wireshark display filter:**
`dns`

**Commands used to generate DNS queries:**
```bash
nslookup example.com
nslookup openai.com
```

## 4. Procedure
1. Started Wireshark on the Ubuntu NAT network interface.
2. Applied the DNS display filter.
3. Used `nslookup` to generate DNS queries.
4. Examined DNS query and response packets.
5. Identified queried domain names, record types, and returned IP addresses.

## 5. Findings
The packet capture showed DNS queries and responses for the requested domain names.

The investigation identified:
- DNS query names, including `example.com` and `openai.com`.
- DNS record type A, which returns an IPv4 address.
- DNS responses containing IPv4 addresses for `openai.com`.

The observed response included:
- `172.64.154.211`
- `104.18.33.45`

## 6. Security Relevance
DNS analysis can help security analysts investigate suspicious domain lookups and possible malware communication.

Unusual patterns, such as frequent requests or long, random-looking subdomain names, may warrant further investigation. These patterns alone do not prove malicious activity.

## 7. Lessons Learned
- How DNS translates domain names into IP addresses.
- How to identify DNS queries and responses in Wireshark.
- The difference between A and AAAA DNS records.
- How DNS traffic can provide useful information during security investigations.

## 8. Evidence
Redacted screenshots
