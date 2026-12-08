# 05 - Nmap Network Scanning and Service Discovery

## Project Overview

This lab demonstrates basic network reconnaissance and service discovery using Nmap. Kali Linux was used as the scanning machine, while a Windows 10 virtual machine served as the authorized target.

The lab also included a defender-side investigation of Windows Firewall profiles and standard user permissions.

## Lab Environment

| Component | Details |
|---|---|
| Scanner | Kali Linux |
| Target | Windows 10 |
| Scanning Tool | Nmap 7.95 |
| Scanner IP | 192.168.56.105 |
| Target IP | 192.168.56.107 |
| Network | VirtualBox Host-Only |

## 1. Network Configuration

Configured Kali Linux with a Host-Only network connection.

Verified the scanner's IP address using:

```bash
ip -4 addr show eth0
```

Verified the target's IP address using:

```cmd
ipconfig
```

The two virtual machines were assigned addresses within the same subnet.

## 2. Host Discovery

**Command:**

```bash
nmap -sn 192.168.56.107
```

**Purpose:**

Performed host discovery without conducting a port scan.

**Observation:**

Nmap reported results consistent with the Windows target being online.

## 3. Default TCP Port Scan

**Command:**

```bash
nmap 192.168.56.107
```

**Purpose:**

Scanned Nmap's default 1,000 most common TCP ports.

**Observation:**

All 1,000 TCP ports were reported as filtered, with no responses received.

This indicated that Nmap could not determine whether those ports were open or closed.

## 4. Targeted Windows Port Scan

**Command:**

```bash
nmap -Pn -p 135,139,445,3389 192.168.56.107
```

**Purpose:**

Scanned four commonly used Windows networking ports while skipping host discovery.

| Port | Service | Description |
|---|---|---|
| 135 | MSRPC | Microsoft Remote Procedure Call |
| 139 | NetBIOS-SSN | NetBIOS Session Service |
| 445 | Microsoft-DS | SMB file sharing |
| 3389 | MS-WBT-Server | Remote Desktop |

**Observation:**

All four ports were classified as filtered.

## 5. Service and Version Detection

**Command:**

```bash
nmap -sV -Pn 192.168.56.107
```

**Purpose:**

Attempted to identify services and their versions on discovered open ports.

**Observation:**

All 1,000 scanned TCP ports were filtered, and no responses were received. Nmap could not identify service versions.

## 6. Windows Defender Investigation

Switched to the Windows 10 virtual machine to inspect its firewall configuration.

**PowerShell command:**

```powershell
Get-NetFirewallProfile | Select-Object Name, Enabled, DefaultInboundAction, DefaultOutboundAction
```

**Observations:**

- Domain firewall profile: Enabled
- Private firewall profile: Enabled
- Public firewall profile: Enabled
- Inbound and outbound default action fields displayed as NotConfigured.

The results confirmed that the firewall was enabled across all three profiles. The displayed NotConfigured values were not treated as proof of the effective traffic policy.

## 7. Standard User Permissions

The Windows account used for the investigation was a standard user account.

**Command:**

```powershell
whoami /groups
```

**Observation:**

The account displayed membership in the `BUILTIN\Users` group.

This demonstrated the Principle of Least Privilege (PoLP), which limits user permissions to what is necessary for everyday activities.

## 8. Security Analysis

The Nmap results showed that the target's scanned TCP ports were filtered and did not respond to the probes.

This behavior was consistent with network filtering, potentially from Windows Defender Firewall.

However, the scan did not establish that all Windows services were disabled or that the system was completely secure.

Further investigation would be necessary to assess:

- Installed software and patch levels
- Account and password security
- Firewall rules and effective policies
- Endpoint protection
- Potential system vulnerabilities

## 9. Skills Practiced

- Nmap host discovery
- TCP port scanning
- Targeted port enumeration
- Service and version detection
- Understanding open, closed, and filtered port states
- Windows Defender Firewall inspection
- Windows user permissions
- Principle of Least Privilege
- Network reconnaissance and security analysis

## 10. Conclusion

This lab provided practical experience using Nmap to identify a target host and examine its network exposure.

It also demonstrated how firewall filtering can affect scanning results and why security analysts must distinguish between observed evidence and assumptions.

The exercise reinforced the importance of combining offensive security testing with defensive security investigation.

**Environment:** Authorized VirtualBox home lab. All scanning was performed against my own Windows 10 virtual machine.
