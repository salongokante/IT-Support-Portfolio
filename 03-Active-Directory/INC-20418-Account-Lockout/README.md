# Active Directory Account Lockout Investigation

## IT Support Troubleshooting Case Study

**Project:** INC-20418 - Recurring Account Lockout  
**Category:** Active Directory / Identity Management  
**Priority:** P2  
**Environment:** SysAdmin Desks IT Support Simulation  
**Technician:** Salongo Kante  
**Status:** Resolved

---

## 1. Project Overview

This project demonstrates my ability to investigate and resolve
recurring Active Directory account lockouts using PowerShell,
Windows Security Event Logs, and scheduled task management.

The incident was completed in a simulated enterprise IT
support environment.

## 2. Problem Description


### Screenshot: Original IT Support Ticket

The following screenshot shows the original support ticket used in this Active Directory troubleshooting simulation.
![Active Directory ticket overview](AD201-Ticket-Overview.png)

A finance department user reported that their Active Directory
account was being locked several times per day following
a password change.

Previous attempts to unlock the account had not resolved
the recurring issue.

**Affected user:** mgarcia  
**Workstation:** PC-FIN-021  
**Account status:** Locked  
**Failed password count:** 5

## 3. Investigation

### Step 1: Check Active Directory Account

Executed the following PowerShell command:

    Get-ADUser -Identity mgarcia -Properties LockedOut,badPwdCount,LastBadPasswordAttempt

Results:

- Account enabled: True
- Account locked: True
- Failed password count: 5
- Password expired: False
- #### Evidence: Active Directory Account Status

The PowerShell investigation confirmed that the user account was enabled but locked, with five failed password attempts.

![Active Directory account locked investigation](02-AD-Account-Locked.png)

### Step 2: Investigate Security Events

Executed:

    Get-WinEvent -ComputerName DC01 -FilterHashtable @{LogName='Security';Id=4740}

The Windows Security Event Log identified FS-SCAN01
as the source of repeated account lockouts.

### Step 3: Investigate Scheduled Tasks

Executed:

    Get-ScheduledTask -TaskName "ScanToFinance" -CimSession FS-SCAN01

The investigation revealed that ScanToFinance:

- Ran every five minutes.
- Used the affected user's account.
- Had outdated saved credentials.
- Continued attempting authentication after the password change.

## 4. Root Cause

The recurring account lockouts were caused by an automated
scheduled task using outdated stored credentials.

The task repeatedly attempted authentication with the
user's previous password.

## 5. Resolution

### Step 1: Disable the Problematic Task

Executed:

    Disable-ScheduledTask -TaskName "ScanToFinance" -TaskPath "\Contoso\" -CimSession FS-SCAN01

Result:

ScanToFinance was successfully disabled.

### Step 2: Unlock the User Account

Executed:

    Unlock-ADAccount -Identity mgarcia

Result:

The account was successfully unlocked.

## 6. Verification

Executed:

    Get-ADUser -Identity mgarcia -Properties LockedOut,badPwdCount

Results:

- Enabled: True
- LockedOut: False
- badPwdCount: 0

The simulator confirmed that the account remained unlocked.

## 7. Follow-Up Actions

The scheduled task was disabled to prevent further
authentication failures.

The server owner must:

1. Configure the task with an approved service account.
2. Verify the required permissions.
3. Test the updated configuration.
4. Re-enable the scheduled task.

The scanning service was not restored during this exercise.

## 8. Technologies Used

- Microsoft Active Directory
- Windows PowerShell
- Windows Server
- Windows Security Event Logs
- Windows Event ID 4740
- Windows Task Scheduler
- IT Incident Management

## 9. Skills Demonstrated

- Active Directory troubleshooting
- Identity and access management
- PowerShell administration
- Windows event log analysis
- Root cause analysis
- Incident resolution
- Technical documentation
- Problem-solving

## 10. Lessons Learned

This investigation demonstrated the importance of
identifying the underlying cause of recurring incidents
rather than repeatedly applying temporary solutions.

I learned how to correlate Active Directory account
lockouts with Windows security events and scheduled tasks.

I also reinforced the importance of using properly
managed service accounts for automated processes.

## Disclaimer

This project was completed in a simulated IT support
environment using fictional users, systems, and
infrastructure.

It demonstrates practical troubleshooting skills
and technical knowledge.

---

**Author:** Salongo Kante

**Focus:** IT Support | Active Directory | Networking | Cybersecurity
