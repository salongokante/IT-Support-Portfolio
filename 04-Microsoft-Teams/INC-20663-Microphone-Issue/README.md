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
