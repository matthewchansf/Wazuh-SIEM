# 🛡️ Wazuh SIEM Homelab – SOC Simulation Project

## 📌 Overview
This project showcases a hands-on **SIEM deployment using Wazuh** designed to replicate a real-world Security Operations Center (SOC). The environment is built to practice **threat detection, log analysis, and incident triage** across both Windows and Linux systems.

Unlike a basic lab setup, this project focuses on **practical security workflows**, including alert investigation, rule tuning, and endpoint monitoring.

---

## 🎯 Project Goals
- Build a functional SIEM environment from the ground up  
- Monitor endpoint activity and analyze security logs  
- Detect and investigate suspicious behavior  
- Develop real-world SOC Tier 1 analyst skills  

---

## 🧰 Technology Stack
- **Wazuh Manager** – Centralized detection and correlation engine  
- **Wazuh Agents** – Endpoint telemetry collection (Windows/Linux)  
- **Elastic Stack (Kibana/Elasticsearch)** – Data visualization and analysis  
- **Microsoft Azure (VMs)** – Lab infrastructure  
- **Threat Intelligence Integrations** – VirusTotal, AbuseIPDB  

---

## 🏗️ Lab Architecture
- Central Wazuh server deployed in a virtualized environment  
- Multiple endpoints generating logs and security events  
- Centralized logging pipeline for ingestion and analysis  
- Dashboard-based monitoring for real-time visibility  

---

## 🚨 Detection Scenario: Suspicious Authentication Activity
This lab includes simulated attack behavior such as:
- Repeated failed login attempts (brute force patterns)  
- Unauthorized access attempts  
- Suspicious process execution  

Wazuh is used to detect, alert, and provide visibility into these events, mimicking real SOC alert workflows.

---

## 🔍 Key Capabilities
- Real-time log monitoring and alerting  
- Event correlation across multiple systems  
- File Integrity Monitoring (FIM)  
- Custom rule creation and tuning  
- Vulnerability detection and reporting  

---

## 🧪 Skills Demonstrated
- SIEM deployment and configuration  
- Log analysis and alert triage  
- Basic incident investigation  
- Security monitoring and detection workflows  
- Endpoint visibility and system analysis  

---

## 📸 Dashboard Examples

### Infrastructure Visibility
![Wazuh Agents](Image/Wazuh-Agents.png)  
*Monitoring endpoint status and system health*

### Security Alerts & Detection
![Wazuh Alerts](Image/Wazuh-Security-Alerts.png)  
*Analyzing alerts with MITRE ATT&CK mapping*

---

## 📁 Repository Structure
wazuh-siem-lab/
├── README.md                          #Project overview
├── deployment/
│   ├── install_wazuh.sh              #Automated install script
│   └── agent_setup.md                #Agent installation steps
├── configs/
│   ├── ossec.conf                    #Main Wazuh configuration
│   ├── custom_rules.xml              #Custom detection rules
│   └── decoders/
│       └── custom_decoders.xml       #Custom log parsing (optional)
├── screenshots/
│   ├── dashboard.png                 #Wazuh dashboard
│   ├── alerts_view.png               #Alert details
│   └── agent_status.png              #Agent connection proof
├── detections/
│   └── ssh_bruteforce.md             #Detection breakdown
├── logs/
│   └── ssh_bruteforce_alert.json     #Sample alert log
├── incident-reports/
│   └── INCIDENT-001-ssh-bruteforce.md #Investigation report
├── integrations/
│   └── (optional future scripts)     #Threat intel integrations
└── docs/
    ├── architecture.md               #System design
    ├── troubleshooting.md            #Issues + fixes
    └── detection_guide.md            #How rules were created
    
## 👨‍💻 Author
Matthew Chan  
Aspiring SOC Tier 1 Analyst | IT & Security Enthusiast
