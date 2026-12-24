# Project 07: Corporate VPN & Shared Drive Troubleshooting

## Hands-On IT Support Simulation

**Technician:** Salongo Kante  
**Incident ID:** INC0012847  
**Date:** 24 December 2026  
**Status:** Resolved  
**Environment:** ServiceDesk Simulator  
**Category:** IT Support | Networking | Remote Access

---

## 1. Project Overview

This project demonstrates my ability to investigate,
troubleshoot, and resolve a remote user's network
connectivity issue in a simulated corporate environment.

The user was unable to access a shared network drive
while working remotely.

I investigated the issue, identified a disconnected
corporate VPN, restored connectivity, and verified
access to the shared files.

## 2. Incident Description

**Reported issue:**
Cannot access files on the Marketing shared drive.

**Error message:**
"The network path was not found."

**Symptoms:**
- User working remotely
- Internet connection functioning
- Email functioning normally
- Mapped network drives disconnected
- Restarting the computer did not resolve the issue

**Business impact:**
The user could not access files needed for an
upcoming marketing campaign deadline.

## 3. Troubleshooting Investigation

### Step 1: Incident Assessment

Reviewed the service desk ticket and identified
the reported symptoms and business impact.

### Step 2: Remote Access

Established an authorized remote session to
workstation SD1066.

### Step 3: VPN Investigation

Opened the corporate VPN client and examined
the connection status.

**Findings:**
- VPN Status: Disconnected
- Tunnel Status: Down
- Protocol: IKEv2/IPSec

The disconnected VPN was identified as the
likely cause of the network drive access problem.

## 4. Root Cause

The remote workstation did not have an active
corporate VPN connection.

Without the VPN connection, the workstation
could not access the corporate shared drive.

## 5. Resolution

Performed the following corrective actions:

1. Opened the corporate VPN client.
2. Initiated the VPN connection.
3. Confirmed successful connection.
4. Verified that the VPN tunnel became active.
5. Checked access to the Marketing shared drive.

## 6. Verification

After restoring VPN connectivity:

- VPN status changed to Connected.
- VPN tunnel status changed to Active.
- Corporate VPN IP address was assigned.
- Marketing shared drive became accessible.
- Shared Documents folder opened successfully.
- A PDF document was opened successfully.
- The simulator confirmed the solution was complete.

**Final result: Incident resolved.**

## 7. Technical Skills Demonstrated

- IT incident management
- First-line IT support
- Remote desktop troubleshooting
- VPN connectivity troubleshooting
- Network access investigation
- Shared drive troubleshooting
- Root cause analysis
- Resolution verification
- Technical documentation

## 8. Tools and Technologies

- ServiceDesk Simulator
- Remote Desktop
- Corporate VPN Client
- IKEv2/IPSec
- File Explorer
- Network shared drives

## 9. Lessons Learned

This incident reinforced the importance of
checking VPN connectivity when remote users
cannot access internal company resources.

It also demonstrated why technicians must
verify that the original problem has been
resolved before closing an incident.

## 10. Evidence

Screenshots documenting the investigation,
resolution, and verification will be added
to the evidence folder.

## Disclaimer

This project was completed in a simulated
enterprise IT environment for practical
training and portfolio development.

It does not represent a production incident
at a real employer.

---

## 11. Troubleshooting Evidence

### 1. Initial Incident Report
![Initial Incident](evidence/01-Incident-Overview.png.jpeg)

### 2. Remote Desktop Connection
![Remote Desktop](evidence/RemoteConnectiontoClientMachin.jpeg)

### 3. VPN Disconnected
![VPN Disconnected](evidence/02-VPN-Disconnected.png)

### 4. VPN Connected
![VPN Connected](evidence/03-VPN-Connected.png)

### 5. Shared Drive Verification
![Shared Drive Verification](evidence/04-Shared-Drive-Verification.png)

### 6. Ticket Resolution
![Resolved Ticket](evidence/TicketClose-Resolution.png)
