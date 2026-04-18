# CTF-writeups# Lab Report: Information Disclosure in Version Control History

## Executive Summary
This assessment demonstrates how an exposed Git repository can lead to sensitive information disclosure. By accessing the .git directory, credentials were retrieved from version control history. These credentials were then used to obtain administrative access and complete the required actions within the application.

---

## Objective
- Identify an exposed .git directory  
- Extract sensitive information from Git history  
- Recover administrator credentials  
- Access the administrative interface  
- Delete user carlos  

---

## Methodology

### Reconnaissance
A directory brute-force scan was performed using feroxbuster against the target application to discover hidden resources. This revealed an exposed .git directory.

Command used:
<img width="528" height="71" alt="Capture d&#39;écran 2026-04-18 123032" src="https://github.com/user-attachments/assets/eaa49f0e-ff2f-4f28-841e-748086ab7ffb" />

---

### Repository Extraction
The exposed repository was downloaded locally using git-dumper for offline analysis.

Command used:
<img width="558" height="49" alt="Capture d&#39;écran 2026-04-18 123601" src="https://github.com/user-attachments/assets/dbd4dede-dc43-4a0a-aa59-b3f955ee61d8" />


---

### Version History Analysis
Git history was inspected to identify sensitive changes and removed content.

Commands used:
<img width="262" height="67" alt="Capture d&#39;écran 2026-04-18 123655" src="https://github.com/user-attachments/assets/145e40c4-a55c-409a-b9aa-6da034769aca" />


A commit was found where sensitive information had been removed from a configuration file.

---

## Findings
An earlier commit contained administrator credentials that were later removed.

Username: administrator  
Password: extracted from Git history  

Although removed from the latest version, the credentials remained accessible through commit history.

---

## Exploitation
Using the recovered credentials, authentication to the administrative panel was successful.

Actions performed:
- Logged into admin panel  
- Accessed admin interface  
- Deleted user carlos  

---

## Key Takeaways
- Exposed .git directories can leak full source code history  
- Deleted data still exists in commit history  
- Git repositories are part of the attack surface  
- Credentials must never be committed, even temporarily  
- Proper server configuration is required to prevent exposure  

---

## Conclusion
This lab demonstrates how exposed Git history can lead to full application compromise. Sensitive data stored in version control can be recovered and exploited even after deletion from the latest version.
