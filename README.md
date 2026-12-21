# DVWA Web Application Security Assessment

A hands-on penetration test of DVWA (Damn Vulnerable Web App) hosted on Metasploitable 2, performed in an isolated VMware lab.

## What's inside

Full report: [`DVWA_Walkthrough.pdf`](./DVWA_Walkthrough.pdf)

10 vulnerabilities tested, documented, and mapped to OWASP Top 10, each with steps to reproduce, payloads, severity (CVSS), business impact, and remediation.

## Tools used

Kali Linux, Burp Suite, nmap, nikto, gobuster, sqlmap, Metasploit, BeEF, netcat

## Top findings

- **Command Injection → Root** — pipe bypass led to a reverse shell, then full root via a kernel exploit (CVE-2009-1185)
- **SQL Injection (Classic + Blind)** — full database dump, all user password hashes extracted and cracked
- **Stored XSS** — persistent payload auto-compromises every visitor, including a live BeEF browser hook
- **Insecure File Upload** — unrestricted upload led to instant remote code execution

## Deliverables

- OWASP Top 10 risk mapping table
- Full remediation checklist by category

## Author

Shivani Kale
