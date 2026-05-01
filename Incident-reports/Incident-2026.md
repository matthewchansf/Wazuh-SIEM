# 🚨 Incident Report: File Integrity Monitoring Alert & Privilege Activity

## 📋 Executive Summary
- **Date:** 2026-05-01  
- **Severity:** High  
- **Status:** Investigated – No Confirmed Malicious Activity  
- **System:** wazuh-server (Agent 000)  
- **Primary Techniques:**  
  - T1565.001 – Stored Data Manipulation (File Integrity Changes)  
  - T1548.003 – Abuse of Elevation Control Mechanism (sudo)  
  - T1078 – Valid Accounts  

This incident was triggered by multiple **file integrity checksum changes** detected within a short time window, combined with **privileged command execution (sudo)** and **user login activity**. The pattern initially suggested possible system tampering or unauthorized changes.

---

## 🕒 Timeline of Activity
| Time (UTC) | Event | MITRE ATT&CK |
|-----------|------|-------------|
| 03:48:24 | Multiple file integrity changes detected | T1565.001 |
| 03:48:27 | Continued checksum modification alerts | T1565.001 |
| 09:11:49 | User login session opened | T1078 |
| 10:54:21 | User login session opened | T1078 |
| 10:54:21 | First-time sudo execution detected | T1548.003 |

---

## 🔍 Detection Details
- **Wazuh Rule ID:** 550 – Integrity checksum changed  
- **Wazuh Rule ID:** 5403 – First time user executed sudo  
- **Wazuh Rule ID:** 5501 – Login session opened  
- **Alert Levels:**  
  - Integrity Changes: Level 7 (High)  
  - Sudo Execution: Level 4  
  - Login Events: Level 3

- **Log Sources:**  
  - File Integrity Monitoring (FIM)  
  - Linux Authentication Logs  

![Wazuh Dashboard](../Image/Wazuh-Security-Alerts.png)

---

## 🧠 Analysis
The primary concern was the **burst of file integrity alerts** occurring within seconds, which could indicate:

- Unauthorized file modification  
- Malware activity or persistence mechanism  
- System-level configuration changes  

However, further investigation revealed:

- File changes occurred within a very tight time window (likely automated or batch process)  
- No suspicious binaries or unknown processes were identified  
- Subsequent login and sudo activity aligned with normal administrative access  
- No indicators of compromise (IOC) such as persistence, lateral movement, or exfiltration  

This pattern is most consistent with:
➡️ **Legitimate system updates, configuration changes, or administrative activity**

---

## ⚠️ Impact Assessment
- No evidence of malicious file tampering  
- No unauthorized privilege escalation observed  
- No system compromise detected  

Risk classified as **low after validation**, but initially flagged as high due to FIM alerts.

---

## 🛠️ Response Actions
- Correlated FIM alerts with authentication logs  
- Reviewed affected files and change patterns  
- Verified user activity and sudo access legitimacy  
- Confirmed no abnormal processes or persistence mechanisms  
- Documented activity for baseline comparison  

---

## 🧬 MITRE ATT&CK Mapping
| Tactic | Technique | ID |
|-------|----------|----|
| Impact | Stored Data Manipulation | T1565.001 |
| Privilege Escalation | Abuse Elevation Control Mechanism | T1548.003 |
| Persistence | Valid Accounts | T1078 |

---

## 📚 Key Takeaways
- High-volume FIM alerts can indicate both **malicious activity or routine system changes**  
- Context (timing, user activity) is critical for accurate triage  
- Combining **FIM + authentication logs** improves detection accuracy  
- Not all high-severity alerts result in true positives  

---

## 📈 Recommendations
- Establish baseline for normal file modification behavior  
- Tune FIM rules to reduce noise from expected system changes  
- Implement alert correlation for FIM + sudo activity  
- Monitor for repeated off-hours integrity changes  
- Enable additional logging for sensitive directories  

---

## 📎 Conclusion
This investigation demonstrates how multiple alert types (FIM, authentication, privilege escalation) can initially resemble malicious activity. Through correlation and analysis, the activity was determined to be **legitimate administrative behavior**, highlighting the importance of context-driven SOC analysis.

---

## 👨‍💻 Author
Matthew Chan  
Aspiring SOC Tier 1 Analyst  
Tools: Wazuh SIEM, Linux Logs, MITRE ATT&CK Framework
