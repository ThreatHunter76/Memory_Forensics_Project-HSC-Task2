# 🧾 Endpoint Defense & Memory Analysis

## 🧠 Project Overview
This project simulates a real-world SOC Tier 2 investigation of a suspected memory-resident attack detected on a Finance workstation.

The goal was to analyze forensic artifacts and reconstruct the attack chain using process, network, and memory evidence.

---

## 🎯 Objective
To identify:
- Compromised process
- Abnormal Parent–Child relationships
- Suspicious network connections (C2)
- Evidence of memory injection

---

## 🛠 Tools Used
- Volatility Framework (Memory Forensics)
- Notepad++ (Split View Analysis)
- MITRE ATT&CK Framework
- CyberChef (optional analysis)

---

## 📂 Evidence Files Analyzed
- pstree_output.txt → Process Tree Analysis
- netscan_results.txt → Network Connections
- malfind_results.txt → Memory Injection Evidence
- report.pdf → Full SOC investigation report

---

## 🔍 Investigation Methodology

I performed a correlation-based forensic analysis by comparing:

### 1. Process Tree (pstree)
- Identified abnormal Parent–Child relationship
- Detected `notepad.exe → svchost.exe (PID 3880)`

### 2. Network Scan (netscan)
- Identified external communication from svchost.exe
- Detected connection to `185.112.55.20:443`

### 3. Memory Analysis (malfind)
- Found `MZ (PE header)` in memory region
- Detected `PAGE_EXECUTE_READWRITE` memory protection
- Confirmed in-memory code injection

---

## ⚠️ Key Findings

- **Compromised Process:** svchost.exe (PID 3880)
- **Parent Process:** notepad.exe (PID 2550)
- **C2 Server:** 185.112.55.20:443
- **Attack Type:** Process Injection (Process Hollowing)

---

## 🧠 MITRE ATT&CK Mapping
- T1055 → Process Injection
- T1055.012 → Process Hollowing

---

## 📌 Conclusion
The system was compromised through a fileless attack technique where a legitimate Windows process (svchost.exe) was injected with malicious code and used to communicate with an external command-and-control server.

---

## 🚀 Skills Demonstrated
- Memory forensics analysis
- Process correlation (pstree + netscan)
- Detection of fileless malware
- SOC investigation workflow
- MITRE ATT&CK mapping