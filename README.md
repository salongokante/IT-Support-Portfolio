# Project 5 – Network Troubleshooting Fundamentals

> **Portfolio lab project.** This is a learning exercise, not a claim that the work was performed in a real employer environment. Update this document with your own results after completing each exercise.

## 1. Scenario
A user says they are connected to Wi-Fi but cannot open websites. You must determine whether the issue is local connectivity, IP configuration, DNS, gateway access or a wider service problem.

## 2. Objective
Practise a repeatable network troubleshooting sequence using built-in Windows tools.

## 3. Tools and technologies
- Windows 11
- Command Prompt or Windows Terminal
- PowerShell
- A home/lab network you are authorized to test

## 4. Practical exercises
### 1. Inspect IP configuration
Run `ipconfig /all`. Identify IPv4 address, subnet mask, default gateway and DNS servers. Do not publish your public IP or sensitive network details.

**My notes / result:**

- What I observed:
- What I did:
- Outcome:
- What I learned:

### 2. Test the local network stack
Run `ping 127.0.0.1`. Explain what this loopback test checks.

**My notes / result:**

- What I observed:
- What I did:
- Outcome:
- What I learned:

### 3. Test the default gateway
Ping your default gateway from the `ipconfig` output, if permitted. Record whether replies are received.

**My notes / result:**

- What I observed:
- What I did:
- Outcome:
- What I learned:

### 4. Test internet reachability
Run `ping 1.1.1.1` if your network permits ICMP. Explain that a failed ping alone does not prove the internet is down.

**My notes / result:**

- What I observed:
- What I did:
- Outcome:
- What I learned:

### 5. Test DNS
Run `nslookup example.com`. Record the DNS server used and whether a name resolves.

**My notes / result:**

- What I observed:
- What I did:
- Outcome:
- What I learned:

### 6. Trace a route
Run `tracert example.com`. Explain that some hops may not reply because routers can filter traceroute traffic.

**My notes / result:**

- What I observed:
- What I did:
- Outcome:
- What I learned:

### 7. Build a decision tree
Create a flow: check Wi-Fi/cable → IP address → gateway → external IP → DNS → browser/proxy/VPN → escalate.

**My notes / result:**

- What I observed:
- What I did:
- Outcome:
- What I learned:
## 5. Evidence to collect
- [ ] Redacted `ipconfig /all` notes (do not publish full MAC or private network details).
- [ ] Command outputs for ping and nslookup with sensitive details removed.
- [ ] A network troubleshooting flowchart.
- [ ] A short explanation of what each test proves and does not prove.

## 6. Troubleshooting record

| Date | Symptom / task | Checks performed | Finding | Action | Outcome |
|---|---|---|---|---|---|
| YYYY-MM-DD | | | | | |

## 7. What success looks like
You can distinguish common connectivity and DNS symptoms, run basic commands and avoid drawing conclusions from one test alone.

## 8. Reflection

- What was easy?
- What was difficult?
- What would I do differently next time?
- What would I escalate to a senior technician?

## 9. References

- Add the official documentation and learning resources you actually used.

## 10. Completion status

- [ ] Read the scenario
- [ ] Completed the practical exercises
- [ ] Added my own notes and results
- [ ] Added redacted evidence
- [ ] Reviewed the project for accuracy
