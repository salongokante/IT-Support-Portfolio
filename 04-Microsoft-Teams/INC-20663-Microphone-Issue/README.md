# Microsoft Teams Microphone Troubleshooting

## IT Support Incident INC-20663

**Environment:** Windows 11, Microsoft Teams, PowerShell  
**Hardware:** Jabra Evolve2 40 USB Headset  
**Priority:** P2  
**Project Type:** Hands-on IT Support Simulation

## 1. Problem Description

A user reported that nobody could hear them during Microsoft Teams meetings.

The user could hear other participants normally, but their microphone audio was not reaching the meeting.

The issue was affecting business communication and scheduled customer calls.

## 2. Investigation

I investigated the incident using PowerShell and Windows audio settings.

First, I listed the available audio devices:

```powershell
Get-AudioDevice -List
```

The investigation revealed that Windows was using the laptop's built-in Realtek microphone instead of the connected Jabra headset microphone.

## 3. Root Cause

The incorrect recording device was configured as the Windows default microphone.

Microsoft Teams was configured to use the default Windows audio device.

## 4. Resolution

I changed the default recording device to the Jabra headset microphone.

```powershell
Set-AudioDevice -Index 4
```

I then verified the configuration:

## 8. Troubleshooting Evidence

The following screenshots document my investigation and resolution of this simulated Microsoft Teams incident.

### 1. Initial Incident
![Initial Incident](01-Initial-Incident.png)


### 2. Audio Device Investigation
![Audio Devices Before Fix](03-Audio-Devices-Before-Fix.png)


### 3. Microphone Configuration
![Jabra Microphone Selected](04-Jabra-Microphone-Selected.png)


### 4. Configuration Verification
![Microphone Verification](05-Microphone-Verification.png)


### 5. Microphone Input Test
![Microphone Input Test](06-Microphone-Input-Test.png)


### 6. Successful Microphone Test
![Microphone Test Success](06-Microphone-Test-Success.png)


### 7. Incident Resolution
![Ticket Resolution](09-Ticket-Resolution-Documentation.png)
