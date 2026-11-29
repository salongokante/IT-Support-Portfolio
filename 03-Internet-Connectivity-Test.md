# Exercise 3 – Internet Connectivity Test

## Status
Completed

## Objective
Test whether the laptop can reach an external internet address.

## Tools Used
- Windows Command Prompt
- Ping command
- Google Public DNS IP address (8.8.8.8)

## Test Details
Target IP address: 8.8.8.8

Command:
`ping 8.8.8.8`

## Results

| Metric | Result |
|---|---:|
| Packets Sent | 4 |
| Packets Received | 4 |
| Packets Lost | 0 |
| Packet Loss | 0% |
| Minimum Response Time | 11 ms |
| Maximum Response Time | 12 ms |
| Average Response Time | 11 ms |

## Findings
The laptop successfully received replies from the external IP address 8.8.8.8. All four packets were received, with no packet loss.

## Troubleshooting Assessment
The results indicate that the laptop had working connectivity to an external internet IP address during the test.

Together with Exercise 2, this confirms successful communication with both the local router and an external internet destination.

DNS resolution has not yet been tested.

## Conclusion
I learned how to use ping to test internet connectivity using an external IP address and how to interpret packet loss and response times.

## Evidence
Screenshot: evidence/03-internet-connectivity.png
