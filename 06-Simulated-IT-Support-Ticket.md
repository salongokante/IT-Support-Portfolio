# Exercise 6 – IT Support Ticket Resolution

## Ticket Information

| Field | Details |
|---|---|
| Ticket ID | 005 |
| Category | Network Connectivity / DNS |
| Priority | Medium |
| Device | SalongoLaptop |
| Operating System | Windows 11 Pro |
| Status | Resolved – Final ping verification pending |
| Assigned To | IT Support Technician |
| Issue | User unable to access websites |

## 1. User Report

The user reported that the computer was connected to Wi-Fi but could not access websites.

## 2. Initial Investigation

The network configuration was checked using:

`ipconfig /all`

Findings:
- IPv4 address: 192.168.0.16
- Subnet mask: 255.255.255.0
- Default gateway: 192.168.0.1
- DHCP server: 192.168.0.1
- Incorrect DNS server: 192.0.2.1

The laptop had a valid IP address and default gateway.

## 3. Troubleshooting Performed

### Test 1 – External IP Connectivity

Command:

`ping 8.8.8.8`

Result:
- 4 packets sent
- 4 packets received
- 0% packet loss

Assessment:
External IP connectivity was working.

### Test 2 – DNS Resolution

Command:

`nslookup google.com`

Result:
DNS requests timed out.

Assessment:
The configured DNS server (192.0.2.1) did not respond.

### Root Cause

The Wi-Fi adapter was configured with an incorrect DNS server address.

This prevented the computer from resolving domain names into IP addresses.

## 4. Resolution Applied

The DNS configuration was restored to automatic using DHCP.

Command:

`netsh interface ipv4 set dnsservers name="Wi-Fi 2" source=dhcp`

The computer then obtained its original DNS server:

192.168.0.1

## 5. Verification After Repair

Command:

`ipconfig /all`

Result:
DNS server restored to 192.168.0.1.

Command:

`nslookup google.com`

Result:
Successful DNS resolution.

Google returned IPv4 and IPv6 addresses.

Final external ping verification: Pending.

## 6. Final Assessment

The DNS configuration problem was identified and corrected.

DNS resolution is working again. Final internet connectivity verification should be completed with another ping test.

## 7. Skills Demonstrated

- Windows network configuration investigation
- IPv4 and DHCP troubleshooting
- Default gateway identification
- Ping connectivity testing
- DNS troubleshooting using nslookup
- Route investigation using tracert
- DNS configuration repair using netsh
- Technical incident documentation

## 8. Evidence

- evidence/06-ticket-network-configuration.png
- evidence/07-ticket-ping-test.png
- evidence/08-ticket-dns-failure.png
- evidence/09-ticket-dns-repair.png
- evidence/10-ticket-final-verification.png
