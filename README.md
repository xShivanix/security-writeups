# Security Writeups

Hands-on penetration testing and security assessment writeups, covering lab environments and TryHackMe rooms.

## Projects

### DVWA Web Application Security Assessment
📄 [Full report](./DVWA_Walkthrough.pdf)

• 10-finding penetration test of DVWA (Damn Vulnerable Web App) on Metasploitable 2, isolated VMware lab
• Covers SQL Injection, Command Injection → Root (CVE-2009-1185), Stored/Reflected XSS with BeEF, CSRF, LFI, Insecure File Upload
• Each finding mapped to OWASP Top 10 with CVSS severity, business impact, and remediation

### TryHackMe: SQL Injection
📄 [Full writeup](./SQLi_Walkthrough.pdf)

• Error-Based SQL Injection
• Authentication Bypass
• Boolean-Based Blind SQL Injection
• Time-Based Blind SQL Injection

### TryHackMe: Oh My WebServer
📄 [Full writeup](./OhMyWebServer_Walkthrough.pdf)

• Apache Path Traversal & RCE (CVE-2021-41773) for initial foothold
• Privilege escalation via Linux capabilities
• Pivoted to Docker host via a full port scan, found OMIGOD RCE (CVE-2021-38647)
• Chained three vulnerabilities across two hosts to full root compromise

### TryHackMe: Guided Pentest - Web
📄 [Full writeup](./GuidedPentestWeb_Walkthrough.pdf)

• IDOR exposing every user's profile, including an administrator account, via sequential ID enumeration
• Weak password reset flow (token disclosed in response, 6-digit keyspace, no rate limiting) used for account takeover
• Client-side upload restriction bypassed via DevTools; server-side extension filter bypassed using `.phtml`
• Unrestricted file upload chained into a reverse shell and remote code execution

### TryHackMe: Guided Pentest - Infrastructure
📄 [Full writeup](./GuidedPentestInfrastructure_Walkthrough.pdf)

• Identified UnrealIRCd 3.2.8.1, a build with a known backdoor planted in its official distribution archive
• Exploited via Metasploit's `unreal_ircd_3281_backdoor` module for initial shell access
• Discovered plaintext root credentials left in a non-standard file during post-exploitation enumeration
• Escalated to full root access via SSH using the discovered credentials

## Tools used across these projects

Kali Linux, Burp Suite, nmap, nikto, gobuster, sqlmap, Metasploit, BeEF, netcat

## Author

Shivani Kale
