# Week 4 Cybersecurity Project: Web Application Penetration Testing – Mediroza General Hospital

I’m excited to share my Week 4 cybersecurity practical project as part of the **Networkwalks Cybersecurity Training Programme (B084)**.

For this project, I conducted a web application security assessment focused on identifying potential weaknesses in a hospital patient portal and reviewing evidence of exposed files and database information.

### 🔍 Areas Covered
- **Reconnaissance:** Reviewed the website's `robots.txt` file and identified paths disclosed through its entries.
- **Authentication Testing:** Examined different login error messages and identified a potential username enumeration issue.
- **SQL Injection Assessment:** Investigated input handling and observed a MySQL syntax error that indicated potentially unsafe database query handling.
- **Access-Control Review:** Reviewed evidence of reported patient-portal access and three downloadable PDF files.
- **Sensitive Data Exposure:** Examined evidence of a legacy database backup containing staff and shareholder information.

### ⚠️ Key Security Observations
The assessment highlighted several security concerns:
- Potential SQL injection and authentication bypass.
- Username enumeration through inconsistent login responses.
- Database error disclosure.
- Exposure of PDF documents and a legacy database backup.

### 🛠️ Recommended Security Improvements
- Use parameterized SQL queries and secure input handling.
- Implement generic authentication error messages.
- Restrict access to sensitive documents and database backups.
- Remove exposed legacy files from publicly accessible directories.
- Review server logs and investigate potential unauthorized access.
- Conduct a controlled security retest after remediation.

### 💡 What I Learned
This project strengthened my understanding of web application security testing, authentication weaknesses, SQL injection indicators, access-control issues, evidence collection and professional penetration-testing documentation.

It also reinforced the importance of handling sensitive information responsibly and distinguishing observed evidence from findings that still require independent verification.

**Tools and Environment:** Kali Linux, terminal, curl, web browser and PDF inspection tools.

This assessment was conducted within the stated training-project authorization. Sensitive records and identifying information have been excluded from the public project documentation.
I’m grateful for the opportunity to keep learning and building practical cybersecurity skills through Networkwalks.

My sanitized penetration-testing report for the Networkwalks B084 cybersecurity training project.

📥 [Click here to view or download the PDF report](https://github.com/Preschy-apk/CHINENYEPRECIOUS-NETWORKWALKS-B084-WEEK4-WEB-APPLICATION-SECURITY-ASSESSMENT/raw/refs/heads/main/Healthcare_Web_App_Security_Assessment_GitHub_Sanitized.pdf)

#Cybersecurity #EthicalHacking #PenetrationTesting #WebApplicationSecurity #SQLInjection #KaliLinux #Networkwalks #CybersecurityPortfolio #B084
