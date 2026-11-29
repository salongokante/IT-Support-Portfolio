# Project 5 – Network Troubleshooting and IT Support

## Project Overview

This project demonstrates practical Windows network troubleshooting skills through a series of hands-on exercises and a simulated IT Support incident.

The objective was to investigate network connectivity, identify DNS problems, perform troubleshooting tests, apply corrective actions and verify that the network was working correctly.

The project was performed using a Windows 11 Pro laptop and built-in Windows networking tools.

## Project Information

| Category | Details |
|---|---|
| Project | Network Troubleshooting |
| Project Number | 05 |
| Role | IT Support Technician – Lab Simulation |
| Operating System | Windows 11 Pro |
| Environment | Personal laptop / home network |
| Tools | CMD, PowerShell, Windows networking tools |
| Project Type | Practical hands-on lab |
| Status | Completed |

## Learning Objectives

- Understand IPv4 network configuration.
- Identify IP addresses, subnet masks and default gateways.
- Investigate DHCP and DNS settings.
- Test local network connectivity.
- Test external internet connectivity.
- Troubleshoot DNS resolution failures.
- Analyse network routes.
- Identify network troubleshooting root causes.
- Document and resolve IT Support incidents.

## Exercises Completed

### Exercise 1 – Network Configuration

**Command:** `ipconfig /all`

Investigated the laptop's network configuration.

Key findings:

| Setting | Result |
|---|---|
| Active adapter | Wi-Fi 2 |
| IPv4 address | 192.168.0.16 |
| Subnet mask | 255.255.255.0 |
| Default gateway | 192.168.0.1 |
| DHCP server | 192.168.0.1 |
| DNS server | 192.168.0.1 |

**Outcome:** Identified the active network adapter and understood the laptop's IP configuration.

### Exercise 2 – Router Connectivity

**Command:** `ping 192.168.0.1`

Results:
- Packets sent: 4
- Packets received: 4
- Packet loss: 0%
- Average response time: 6 ms

**Outcome:** Confirmed successful communication with the home router.

### Exercise 3 – Internet Connectivity

**Command:** `ping 8.8.8.8`

Results:
- Packets sent: 4
- Packets received: 4
- Packet loss: 0%
- Average response time: 11 ms

**Outcome:** Confirmed external IP connectivity during the test.

### Exercise 4 – DNS Resolution

**Command:** `nslookup google.com`

Findings:
- DNS server: 192.168.0.1
- DNS resolution successful.
- Google returned IPv4 and IPv6 addresses.

**Outcome:** Confirmed that the laptop could resolve domain names into IP addresses.

### Exercise 5 – Traceroute Analysis

**Command:** `tracert google.com`

Findings:
- Hop 1: Home router – 192.168.0.1
- Hop 2: ISP network – 100.65.248.123
- Hop 3: Google – 64.233.162.139

**Outcome:** Identified the network route to Google and analysed response times across three hops.

### Exercise 6 – Simulated IT Support Incident

**Ticket ID:** 005  
**Issue:** User connected to Wi-Fi but unable to access websites.

#### Problem Investigation

An incorrect DNS server address was deliberately configured to simulate a network support incident.

Incorrect DNS server:

`192.0.2.1`

Tests performed:

| Test | Result |
|---|---|
| ipconfig /all | Incorrect DNS identified |
| ping 8.8.8.8 | Successful |
| nslookup google.com | DNS request timed out |

#### Root Cause

The Wi-Fi adapter was configured with an incorrect DNS server address.

External IP connectivity was working, but DNS resolution was failing.

#### Corrective Action

Restored automatic DNS configuration using DHCP.

Command:

`netsh interface ipv4 set dnsservers name="Wi-Fi 2" source=dhcp`

#### Verification

After the repair:

- DNS server restored to 192.168.0.1.
- nslookup google.com completed successfully.
- ping 8.8.8.8 returned four successful replies.
- Packet loss: 0%.
- Average ping response time: 11 ms.

**Final outcome: RESOLVED.**

## Technical Skills Demonstrated

| Skill | Practical application |
|---|---|
| Windows troubleshooting | Investigated Windows network configuration |
| TCP/IP fundamentals | Analysed IPv4 settings |
| DHCP | Identified automatic network configuration |
| DNS | Diagnosed and repaired DNS resolution |
| Connectivity testing | Used ping to test network communication |
| Routing | Used tracert to inspect network hops |
| Command Line | Used CMD and netsh |
| Incident management | Investigated and documented Ticket #005 |
| Problem solving | Identified root cause and verified resolution |
| Documentation | Created technical reports and evidence |

## Tools and Technologies

- Windows 11 Pro
- Command Prompt
- PowerShell
- ipconfig
- ping
- nslookup
- tracert
- netsh
- IPv4
- DHCP
- DNS
- TCP/IP

## Project Outcome

Successfully completed six practical network troubleshooting exercises.

The simulated DNS incident demonstrated the ability to:

1. Investigate a reported connectivity problem.
2. Collect technical evidence.
3. Separate internet IP connectivity from DNS resolution.
4. Identify an incorrect DNS configuration.
5. Apply a corrective configuration.
6. Verify that network services were working again.
7. Document the incident professionally.

## Evidence and Screenshots

Screenshots are stored in the `evidence` folder.

| Screenshot | Description |
|---|---|
| 01-network-configuration.png | Initial IP configuration |
| 02-ping-connectivity.png | Router connectivity |
| 03-internet-connectivity.png | External IP connectivity |
| 04-dns-resolution.png | Successful DNS lookup |
| 05-traceroute.png | Network route analysis |
| 06-ticket-network-configuration.png | Simulated incident configuration |
| 07-ticket-ping-test.png | External connectivity during incident |
| 08-ticket-dns-failure.png | DNS failure evidence |
| 09-ticket-dns-repair.png | DNS configuration restored |
| 10-ticket-final-verification.png | Final successful connectivity test |

## Professional Reflection

This project improved my understanding of how to investigate and troubleshoot common network connectivity problems in a Windows environment.

One important lesson was that a computer can have working internet connectivity through an IP address while still being unable to access websites because of DNS problems.

I practised a structured troubleshooting approach: identify the symptoms, collect evidence, test possible causes, implement a fix and verify the result.

These skills are relevant to IT Support, Service Desk, Desktop Support and IT Technician roles.

---

**Project Status:** Completed  
**Project Type:** Personal Practical IT Support Lab  
**Documentation:** Completed
