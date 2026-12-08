# Project 06: Shodan & Internet Reconnaissance

## Project Overview

This project explores Shodan, a search engine that indexes internet-connected devices and publicly exposed network services. The goal was to understand how security professionals use internet reconnaissance to identify exposed services and investigate potential security risks.

## Objectives

- Understand how Shodan identifies internet-facing services.
- Learn what service banners reveal.
- Practice using Shodan search filters.
- Identify common ports and services.
- Understand IoT security risks.
- Explore how reconnaissance supports SOC operations.

## Tools Used

- Shodan: https://www.shodan.io
- Web browser
- CVE database: https://www.cve.org/

## Exercise 1: HTTPS Service Discovery

I searched Shodan using the following filter:

`port:443`

Shodan displayed approximately 10,495,059 results during my exercise.

### Findings

- Port 443 is commonly used for HTTPS.
- HTTPS secures web communication through encryption.
- An open port does not automatically indicate a vulnerability.
- Additional investigation is necessary to determine whether a service is expected and properly secured.

## Exercise 2: Understanding Service Banners

A service banner can reveal information such as:

- IP address
- Open port
- Service name
- Software product and version
- Organization or network information

This information can help security professionals understand what services are publicly exposed.

A banner does not necessarily reveal passwords, private information, or whether a device has been compromised.

## Exercise 3: IoT Reconnaissance — Simulated IP Camera Investigation

I explored a hypothetical scenario involving an internet-exposed IP security camera.

### Simulated Device Information

| Field | Example |
|---|---|
| Device | IP Camera |
| Public exposure | Yes |
| Service | HTTPS |
| Port | 443 |
| Firmware | Outdated |
| Authentication | Unknown |

*Note: This was a simulated example, not a scan of a real camera.*

### Security Risks

Internet-exposed IoT devices may face risks such as:

- Weak or default credentials
- Outdated firmware
- Known software vulnerabilities
- Unnecessary public access
- Poor access controls

### Recommended Security Actions

A security analyst should:

1. Determine whether public access is necessary.
2. Restrict unnecessary access through firewall rules or secure network configuration.
3. Review authentication and access controls.
4. Identify the device's firmware version.
5. Research known vulnerabilities.
6. Recommend updates or other appropriate mitigations.

## Exercise 4: CVE Research Fundamentals

A CVE (Common Vulnerabilities and Exposures) is an identifier assigned to a publicly documented cybersecurity vulnerability.

Security analysts can use CVE records to research affected products, vulnerable versions, potential impacts, and available fixes.

Official resource: https://www.cve.org/

An outdated firmware version should be investigated rather than automatically treated as proof that a device is compromised.

## SOC Analyst Application

Shodan and external reconnaissance can support security operations by helping analysts:

- Identify internet-facing assets.
- Investigate unexpected exposed services.
- Review software and firmware information.
- Research known vulnerabilities.
- Identify unnecessary public access.
- Document findings and recommend remediation.

## Skills Practiced

- Internet reconnaissance fundamentals
- Shodan search filters
- Port and service identification
- Banner analysis
- IoT security awareness
- Vulnerability research fundamentals
- CVE identification concepts
- Attack surface awareness
- SOC analyst investigation principles

## Conclusion

This project introduced Shodan as an internet reconnaissance tool and explored how publicly visible service information can support cybersecurity investigations.

I learned how to interpret basic search results, distinguish exposure from vulnerability, understand IoT security risks, and identify appropriate defensive actions when potentially vulnerable devices are exposed.

The exercises strengthened my understanding of reconnaissance and its role in security operations and external attack surface management.
