# Cybersecurity--Practical-Labs
A professional portfolio documenting my hands-on cybersecurity labs, SIEM monitoring, vulnerability assessment, network security and digital forensic investigations.


# OWASP Juice Shop - Docker & OWASP ZAP Scan Lab

# 1. Objective
Deploy the intentionally vulnerable OWASP Juice Shop web application inside an isolated Docker container and performan automated vulnerability scan using OWASP ZAP to identify, categorize, and document common web application security risks.
The assessment will identify, analyse, categorise and document common web application security vulnerabilities, evaluate their potential impact and recommend appropriate remediation measures.

# 2. Tools and technologies
- OWASP Juice Shop
- Docker
- OWASP ZAP
- Kali Linux

# 3. Methodology
# Practical Activity
- Install and configure Docker.
- Run docker pull bkimminich/juice-shop
- Run docker run --rm -p 127.0.0.1:3000:3000 bkimminich/juice-shop
- Browse the http://localhost:3000
- Deploy OWASP Juice Shop inside a container
- Configure network isolation and verify application accessibility.
- Launch OWASP ZAP
- Configure the Juice Shop URL  http://localhost:3000 as the authorised scan target.
- Perform automated crawling and vulnerability scanning.
- Analyse and categorise the identified vulnerabilities.
- Generate a vulnerability assessment report.
- Recommend remediation measures.

# 4. Vulnerabilities to investigate
- SQL Injection (SQLi)
Content Security Policy (CSP) Header Not Set, 
Cross-Domain Misconfiguration (Systemic),
Missing Anti-clickjacking Header
Session ID in URL Rewrite (Systemic)
