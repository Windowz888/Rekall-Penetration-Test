# Rekall-Penetration-Test
Conducted a full-scope penetration test on Rekall’s infrastructure, identifying critical vulnerabilities including SQL Injection, Apache Struts RCE, Shellshock, XSS, and privilege escalation. Documented exploitation steps and delivered a professional report with remediation strategies, following industry-standard methodologies.
# Rekall Penetration Test

## 📌 Project Overview
This project is a penetration test conducted against Rekall Corporation’s simulated IT infrastructure. The objective was to identify, exploit, and document vulnerabilities across web applications, Linux, and Windows systems.

## 🛠️ Technologies & Tools
- Nmap, Burp Suite, OWASP Zap
- Metasploit Framework
- Hashcat, Hydra
- Nessus Vulnerability Scanner

## 🔑 Key Findings
- **SQL Injection** – Extracted database contents from vulnerable login page.  
- **Apache Struts RCE** – Executed remote code due to outdated server.  
- **Shellshock Exploit** – Gained root access on Linux host.  
- **Stored XSS & Local File Inclusion** – Exfiltrated sensitive information.  
- **Privilege Escalation** – Cracked password hashes to escalate rights.  

## 📷 Proof of Concept
- Reverse shell access via Struts exploit  
- SQL Injection dumping user credentials  
- Screenshots included in `/screenshots/`  

## 🎯 Skills Demonstrated
- End-to-end penetration testing methodology  
- Exploitation and privilege escalation  
- Professional vulnerability reporting with remediation advice  

---
