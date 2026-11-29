# Exercise 5 – Traceroute Analysis

## Status
Completed

## Objective
Identify the network route taken by the laptop to reach an external destination.

## Tools Used
- Windows Command Prompt
- tracert command
- Google domain (google.com)

## Test Details
Command:
`tracert google.com`

Destination IP:
64.233.162.139

## Results

| Hop | Destination | Response Time |
|---|---|---|
| 1 | 192.168.0.1 (Home Router) | 1–2 ms |
| 2 | 100.65.248.123 (ISP Network) | 3 ms |
| 3 | 64.233.162.139 (Google) | 19–21 ms |

## Findings
The traceroute reached Google in three hops.

The first hop was the home router. The second hop was an address in the shared address range 100.64.0.0/10, commonly used by internet providers. The third hop was Google's network.

All three hops returned responses.

## Troubleshooting Assessment
The route to Google was reachable during the test. No timeouts were observed.

The response times increased when traffic travelled beyond the local router, which is expected because packets travel through additional network equipment.

## Conclusion
I learned how to use tracert to identify network hops, inspect response times and investigate the route to an external destination.

## Evidence
Screenshot: evidence/05-traceroute.png
