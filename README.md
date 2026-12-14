# Sylvia Githendu

**Cybersecurity Analyst | SOC Specialist | Detection Engineering & AI Agent Security**

I build and deploy cloud-native SIEM detection pipelines that transform raw security logs into actionable threat intelligence. My work spans multi-platform log analysis (Splunk/Sentinel), live threat correlation, incident investigation, and visual attack analytics—bridging the gap between detection engineering and SOC operations. I'm now applying the same detection engineering methods to AI agents.

---

## About Me

I am a Cybersecurity Analyst with hands-on experience in:

- **SOC Operations & Incident Response** — Alert triage, investigation, and escalation using Splunk, QRadar, and ELK Stack, plus a simulated senior-level healthcare incident in Microsoft Sentinel and Defender XDR covering triage, identity and malware investigation, ServiceNow incident and change records, and a UK GDPR/ICO breach assessment
- **Multi-Platform SIEM Analysis** — Fluent in Splunk (SPL) and Microsoft Sentinel (KQL); dashboards for brute-force detection, web traffic anomalies, and WAF events; Entra ID sign-in analysis covering MFA-fatigue and impossible-travel patterns
- **Threat Hunting & Detection Engineering** — Reconstructing a six-stage kill chain mapped to MITRE ATT&CK; writing KQL analytics rules (impossible travel, encoded PowerShell, C2 beaconing) and a SOAR playbook with a clinical-safety gate, and checking each rule against the source data before trusting it
- **Malware & Threat Intelligence** — Decoding obfuscated PowerShell (CyberChef), confirming C2 traffic in packet captures (Wireshark) and flow logs, and enriching indicators with VirusTotal, AbuseIPDB, and geo-IP data
- **Cloud-Native Detection Pipelines** — Building ingestion pipelines on Azure with Log Analytics, Data Collection Rules, and the Logs Ingestion API, and validating feeds for duplicates, missing fields, and timestamp errors before analysis
- **AI Agent Security** — Testing AI agents for prompt injection and data exfiltration, and designing telemetry and detection rules for agent behaviour

I focus on closing the gap between logging infrastructure and actionable insight: taking raw endpoint, identity, and network logs, validating them, enriching them with threat context, and turning the patterns they reveal into evidence and detections that hold up under scrutiny.

---

## Featured Projects

### 🛡️ Agent Audit Kit
**Status: In progress** | [GitHub Repository](https://github.com/nyakioGithendu/agent-audit-kit)

A free, open-source audit kit that helps small organisations test AI agents for prompt injection and data exfiltration, with minimal security expertise. Agents that read email, web pages and files can be hijacked by hidden instructions in that content. The kit applies detection engineering to the problem: it scans an agent's setup for risky tool combinations, runs injection attacks in a sandbox with canary tokens to confirm whether data leaked, and logs every agent step with trust labels so detection rules can flag attacks.

**Key Skills:** Python | AI Agent Security | Prompt Injection Testing | Detection Engineering | Telemetry Design | Canary Tokens

---

### 🔴 Azure Honeypot & Microsoft Sentinel Detection Pipeline
**Status: Completed** | [GitHub Repository](https://github.com/nyakioGithendu/azure-honeypot-sentinel)

Deployed an internet-exposed Windows 10 honeypot in Azure and built an end-to-end SIEM detection pipeline using Log Analytics, Microsoft Sentinel, and KQL. Captured genuine external brute-force activity within hours, enriched logs via geo-IP Watchlist lookups, and correlated findings with VirusTotal (5,400+ abuse reports) and AbuseIPDB. Final deliverable: interactive Sentinel Workbook visualizing attack origins on a world map.

**Key Skills:** Azure Cloud | Log Analytics Workspace | KQL | Sentinel Watchlists | Threat Intelligence Correlation | Geo-IP Analysis

---

### 📊 Splunk SSH Brute-Force Detection Dashboard
**Status: Completed** | [GitHub Repository](https://github.com/nyakioGithendu/splunk-ssh-bruteforce-dashboard)

Built an interactive Splunk dashboard to monitor SSH authentication logs in real time. The dashboard includes failed login attempt visualization, brute-force pattern detection, source IP pivoting, and geographic mapping of attack origins using SPL queries and choropleth visualization. Demonstrates cross-platform SIEM proficiency and reinforces detection logic across different query languages and platforms.

**Key Skills:** Splunk | SPL | Log Analysis | Dashboard Design | Threat Visualization

---

## Skills Stack

**SIEM & Threat Detection**  
Splunk | Microsoft Sentinel | Microsoft Defender XDR | Microsoft Entra ID | Splunk Search Processing Language (SPL) | Kusto Query Language (KQL) | KQL Analytics Rules | Log Analytics Workspace | Sentinel Watchlists & Workbooks

**AI Security**  
Prompt Injection Testing | AI Agent Telemetry | LLM Tool-Use Security | OWASP Top 10 for LLM & Agentic Applications

**Cloud & Infrastructure**  
Azure Cloud | Azure Monitor Agent (AMA) | Data Collection Rules (DCR) | Logs Ingestion API | Log Analytics

**Threat Intelligence & Response**  
VirusTotal API | AbuseIPDB API | MITRE ATT&CK Framework | Threat Hunting | Detection Engineering | SOAR Playbook Design | ServiceNow | CyberChef | Wireshark | Geo-IP Analysis | Web Application Firewall (WAF) Monitoring | Cloudflare Log Analysis | Alert Triage | Incident Investigation

**Programming & Automation**  
Python | PowerShell | REST APIs | Git

**Tools & Platforms**  
GitHub | Jupyter | VS Code

---

## Education

**CompTIA Cybersecurity Analyst (CySA+)**  
In Progress

**Masters Degree in Cyber Security**  
University of Birmingham | Sep 2024 - July 2026

**BSc Informatics and Computer Science**  
Strathmore University | July 2018 - Oct 2022

---

## Career Focus

**🎯 SOC Analyst** – Real-time monitoring, alert triage, and incident investigation  
**🎯 Cybersecurity Analyst** – Detection engineering and threat correlation  
**🎯 Detection Engineer / Threat Hunter** – KQL analytics rules, ATT&CK-mapped hunting, and SOAR design  
**🎯 SIEM Engineer** – Pipeline design, query optimization, and dashboard development  
**🎯 AI Security Engineer** – Securing AI agents through testing, telemetry, and detection  

---

## Connect With Me

- **GitHub:** [github.com/nyakioGithendu](https://github.com/nyakioGithendu)
- **LinkedIn:** [linkedin.com/in/sylvia-nellisa-githendu](https://www.linkedin.com/in/sylvia-nellisa-githendu)
- **Email:** nyakiogithendu@gmail.com

---

*Last updated: December 2026*
