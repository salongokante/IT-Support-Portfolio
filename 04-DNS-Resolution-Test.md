# Exercise 4 – DNS Resolution Test

## Status
Completed

## Objective
Verify that the computer can resolve a domain name into IP addresses.

## Tools Used
- Windows Command Prompt
- nslookup command
- Google domain (google.com)

## Test Details
Command:
`nslookup google.com`

## Results

| Field | Result |
|---|---|
| DNS Server | comhemmesh.home |
| DNS Server IP | 192.168.0.1 |
| Domain Tested | google.com |
| IPv4 Addresses Returned | 6 |
| IPv6 Addresses Returned | 1 |
| DNS Resolution | Successful |

## Findings
The DNS server at 192.168.0.1 successfully resolved google.com and returned IPv4 and IPv6 addresses.

The response was labelled "Non-authoritative answer", which is normal when a DNS resolver provides an answer from its cache or another DNS source.

## Troubleshooting Assessment
DNS resolution is working during this test. The laptop can use its configured DNS server, which is the home router, to translate domain names into IP addresses.

## Conclusion
I learned how to use nslookup to test DNS resolution, identify the DNS server and inspect the IP addresses returned for a domain.

## Evidence
Screenshot: evidence/04-dns-resolution.png
