# 🛡️ Threat Hunt Report: Papertrail

**Analyst:** Kamerin Crawford
**Date Completed:** 2026-04-01  
**Environment Investigated:** nathan-iel-vm  
**Timeframe:** July 18, 2025  

---

## 🚀 Executive Summary

Between July 18–19, 2025, the system **nathan-iel-vm** was targeted in a structured intrusion campaign. The adversary executed a full attack chain including:

- Phishing / initial execution
- Privilege escalation
- Credential access
- Persistence
- Data staging
- Exfiltration
- Anti-forensics

Each flag represents a distinct stage in the intrusion lifecycle.

> **Attack Chain:** Initial Access → Execution → Persistence → Defense Evasion → Discovery → Credential Access → Collection → Exfiltration → Cleanup

---

## 🧭 Timeline of Events

| Time (UTC) | Flag | Action Observed | Key Evidence |
|------------|------|----------------|--------------|
| 2025-07-18T01:14:15Z | Flag 1 | Malicious file created | HRToolTracker.ps1 dropped via PowerShell |
| 2025-07-18T02:43:07Z | Flag 2 | Script execution | PowerShell HR tool execution |
| 2025-07-18T03:11:42Z | Flag 3 | Token impersonation attempt | runas usage |
| 2025-07-18T04:19:53Z | Flag 4 | Account & group recon | net user /domain |
| 2025-07-18T05:05:10Z | Flag 5 | Privilege escalation | sc.exe service abuse |
| 2025-07-18T05:27:32Z | Flag 6 | Credential dumping | LSASS access attempts |
| 2025-07-18T07:45:16Z | Flag 7 | File staging | HR-related files |
| 2025-07-18T09:22:55Z | Flag 8 | Archive created | employee-data.zip |
| 2025-07-18T14:12:40Z | Flag 9 | External beaconing | pipedream.net domain |
| 2025-07-18T15:28:44Z | Flag 10 | Exfiltration attempt | 52.54.13.125 |
| 2025-07-18T15:50:36Z | Flag 11 | Persistence created | Registry Run key (OnboardTracker.ps1) |
| 2025-07-18T16:05:21Z | Flag 12 | Sensitive file access | Carlos.Tanaka-Evaluation.lnk |
| 2025-07-18T16:14:36Z | Flag 13 | HR data tampering | PromotionCandidates.csv modified |
| 2025-07-18T17:38:55Z | Flag 14 | Log clearing | wevtutil log deletion |
| 2025-07-18T18:18:38Z | Flag 15 | Anti-forensics | EmptySysmonConfig.xml dropped |

---

## 🎯 Flag Findings

### 🚩 Flag 1 – Initial Execution
**Finding:** 2025-07-19T02:07:43Z  
PowerShell executed malicious commands and enumeration.

---

### 🚩 Flag 2 – Account Reconnaissance
**Finding:** System identity and privilege enumeration via `whoami /all`

---

### 🚩 Flag 3 – Privileged Group Discovery
**Finding:** `net localgroup Administrators`

---

### 🚩 Flag 4 – Session Discovery
**Finding:** `qwinsta.exe` executed

---

### 🚩 Flag 5 – Defender Disabled
**Finding:** `Set-MpPreference -DisableRealtimeMonitoring $true`

---

### 🚩 Flag 6 – Defender Policy Tampering
**Finding:** `DisableAntiSpyware = 1`

---

### 🚩 Flag 7 – Credential Dumping
**Finding:** LSASS memory dump disguised as HRConfig.json

---

### 🚩 Flag 8 – File Review
**Finding:** HRConfig.json opened via Notepad

---

### 🚩 Flag 9 – External Communication
**Finding:** pipedream.net domain used for beaconing

---

### 🚩 Flag 10 – Exfiltration
**Finding:** 52.54.13.125 used for outbound transfer

---

### 🚩 Flag 11 – Persistence
**Finding:** Run key → OnboardTracker.ps1

---

### 🚩 Flag 12 – Sensitive Access
**Finding:** Carlos Tanaka evaluation file accessed repeatedly

---

### 🚩 Flag 13 – Data Tampering
**Finding:** SHA1: 65a5195e9a36b6ce73fdb40d744e0a97f0aa1d34

---

### 🚩 Flag 14 – Log Clearing
**Finding:** wevtutil.exe cleared event logs

---

### 🚩 Flag 15 – Anti-Forensics Exit
**Finding:** EmptySysmonConfig.xml deployed

---

## 🧠 MITRE ATT&CK Mapping

| Tactic | Technique | ID |
|--------|----------|----|
| Execution | PowerShell | T1059.001 |
| Persistence | Run Keys | T1547.001 |
| Credential Access | LSASS Dump | T1003.001 |
| Discovery | System / Account Recon | T1087 |
| Defense Evasion | Disable Security Tools | T1562.001 |
| Defense Evasion | Log Deletion | T1070.001 |
| Exfiltration | C2 Transfer | T1041 |
| Command & Control | Web Protocol | T1071 |

---

## 🛡️ Recommendations

### Containment
- Isolate host immediately
- Kill malicious processes
- Remove persistence mechanisms

### Eradication
- Remove registry Run keys
- Restore Defender settings
- Delete malicious artifacts

### Hardening
- Enable MFA everywhere
- Monitor PowerShell abuse
- Block suspicious domains (pipedream.net)
- Centralize logging (SIEM)

---
