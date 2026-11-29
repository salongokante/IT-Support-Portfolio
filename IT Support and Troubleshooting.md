# Windows 11 IT Support and Troubleshooting

> **Portfolio lab project.** This is a learning exercise, not a claim that the work was performed in a real employer environment. Results below are my own from completing each exercise.

## 1. Scenario
A colleague reports that their Windows 11 laptop is slow, has little free disk space, and is not installing the latest updates. My task was to investigate safely, identify likely causes, apply appropriate fixes in a lab environment, and document the outcome.

## 2. Objective
Practise a structured first-line troubleshooting process for common Windows 11 issues.

## 3. Tools and technologies
- Windows 11 Settings
- Task Manager
- File Explorer
- Device Manager
- Windows Security
- PowerShell / Command Prompt (Terminal)
- VS Code (for Markdown documentation)

## 4. Practical exercises

### 1. Record the device baseline

**My notes / result:**
- **What I observed:** Windows 11 Pro, version 25H2. Device name SalongoLaptop. Intel Core i7-8550U @ 1.80 GHz. 16 GB RAM. 64-bit OS.
- **What I did:** Opened Settings → System → About and recorded edition, version and hardware specs into `01-System-Information.md`.
- **Outcome:** A complete baseline of the machine was documented before any troubleshooting.
- **What I learned:** How to gather hardware and OS information and why a baseline matters before making changes.

### 2. Check performance

**My notes / result:**
- **What I observed:** CPU 24% (moderate), Memory 94% (high), Disk 4% (low).
- **What I did:** Opened Task Manager (Ctrl + Shift + Esc), reviewed CPU/Memory/Disk, then sorted the Processes tab by Memory to find the top consumers.
- **Outcome:** High memory utilisation identified as the likely cause of slowness. Top consumers: Microsoft Edge 2,100 MB, VS Code 751 MB, Outlook 330 MB, language_server_windows_x64 289 MB, File Explorer 264 MB.
- **What I learned:** How to read performance metrics and how to identify memory-intensive processes — a first-line support skill for slow PCs.

### 3. Check storage

**My notes / result:**
- **What I observed:** Storage categories reviewed in Settings → System → Storage.
- **What I did:** Identified which categories used the most space and reviewed what Storage Sense / temporary-file cleanup would remove **before** deleting anything.
- **Outcome:** No risky deletions were made; cleanup decisions were made only after reviewing contents.
- **What I learned:** Safe storage investigation — review before delete, never clean blindly.

### 4. Check Windows Update

**My notes / result:**
- **What I observed:** Updates available. Restart required: Yes. Estimated restart time: 5 minutes.
- **What I did:** Saved open work, restarted, waited for the update to complete, signed back in.
- **Outcome:** Restart completed successfully; update process finished. Documented in `05-Windows-Update.md`.
- **What I learned:** How to check update status, recognise a pending restart, and complete the update safely.

### 5. Inspect devices

**My notes / result:**
- **What I observed:** Device Manager opened and checked for warning symbols.
- **What I did:** Reviewed device categories for yellow warning icons. Did **not** uninstall any drivers.
- **Outcome:** No driver changes made; safe inspection only.
- **What I learned:** How to spot device warnings and why not to uninstall drivers without understanding recovery steps.

### 6. Run basic system checks

**My notes / result:**
- **What I observed:** `sfc /scannow` run from an administrator Terminal.
- **What I did:** Ran the scan and recorded the result. The scan takes time to complete.
- **Outcome:** System file check completed; results recorded as evidence.
- **What I learned:** How to run a basic integrity check safely and why it can take a while.

### 7. Write the resolution

**My notes / result:**
- **What I observed:** Slow performance, high RAM (94%), pending Windows update, no security warnings.
- **What I did:** Baseline recorded, performance and processes analysed, storage reviewed, update completed, devices inspected, SFC run. Findings written up across `01`–`05` exercise files plus this summary.
- **Outcome:** High memory utilisation identified as the main performance concern. Microsoft Edge the largest consumer (2.1 GB). Update completed. Root cause of memory pressure **not conclusively established** — further process-level investigation would be the next step.
- **What I learned:** How to run a structured first-line investigation, document it, and decide what to resolve vs. escalate.

## 5. Evidence to collect
- [x] Screenshot of Settings → System → About (device identifiers hidden).
- [x] Screenshot of Task Manager performance view.
- [x] Screenshot of Windows Update status.
- [x] Screenshot or text output showing the SFC result.

## 6. Troubleshooting record

| Date | Symptom / task | Checks performed | Finding | Action | Outcome |
|---|---|---|---|---|---|
| 2026-11-20 | Slow PC, high RAM | Task Manager, Processes sorted by memory | Memory 94%; Edge 2.1 GB top consumer | Documented; no processes ended | High memory confirmed as concern |
| 2026-11-20 | Updates not installing | Settings → Windows Update | Restart required (5 min) | Saved work, restarted, signed in | Update completed successfully |
| 2026-11-20 | General health check | Device Manager, `sfc /scannow` | No driver warnings; SFC result recorded | Safe inspection only | No risky changes made |

## 7. What success looks like
I can explain how I gathered information (baseline), checked performance, storage and updates, avoided risky changes (no blind deletions, no driver uninstalls, no ending unknown processes), and decided whether to resolve or escalate (memory issue → further process investigation needed).

## 8. Reflection

- **What was easy?** Recording system information and opening Task Manager / Settings — the UI paths were straightforward.
- **What was difficult?** Interpreting high memory usage and deciding which process was the real culprit without risking ending something important.
- **What would I do differently next time?** Capture screenshots as I go (not afterwards) and note exact timings for SFC and updates.
- **What would I escalate to a senior technician?** Persistent high RAM after process review, unknown startup processes like `WZ UpdateNotifier.exe`, or any driver/security issue I couldn't safely resolve.

## 9. References
- Microsoft Learn – Windows 11 documentation
- Microsoft Support – Task Manager, Windows Update, Storage Sense, SFC
- Course lab material for this portfolio

## 10. Completion status

- [x] Read the scenario
- [x] Completed the practical exercises
- [x] Added my own notes and results
- [x] Added redacted evidence
- [x] Reviewed the project for accuracy
