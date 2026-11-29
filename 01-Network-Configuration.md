# Exercise 1 – Network Configuration Investigation

## Status
Completed

## Objective
Identify the computer's network configuration
using Windows Command Prompt.

## Tools Used
- Windows 11
- Command Prompt
- ipconfig /all

## Active Network Adapter
- Adapter: Wi-Fi 2
- Network card: Intel Dual Band Wireless-AC 8265
- Connection status: Connected

## Network Configuration

| Field | Result |
|---|---|
| IPv4 Address | 192.168.0.16 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 192.168.0.1 |
| DNS Server | 192.168.0.1 |
| DHCP Enabled | Yes |
| DHCP Server | 192.168.0.1 |
| Connection Suffix | home |

## Additional Findings

The computer also has virtual network adapters
installed for:
- VMware
- VirtualBox
- Hyper-V

These adapters are used for virtual networking
and laboratory environments.

The physical Ethernet adapter was disconnected
during the investigation.

## Troubleshooting Assessment

The active Wi-Fi adapter has a private IPv4 address,
a default gateway and a DNS server configured.

DHCP is enabled, indicating that network settings
are assigned automatically.

The configuration appears consistent with a
computer connected to a home network.

Further connectivity tests are required to verify
communication with the router and the internet.

## Conclusion

I learned how to use ipconfig /all to identify
network adapters, IPv4 addresses, subnet masks,
default gateways, DNS servers and DHCP settings.

These are essential skills for first-line
network troubleshooting.

## Evidence
Screenshot: evidence/01-network-configuration.png
