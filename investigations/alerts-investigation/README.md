Home SOC Lab - Incident Reports

Investigations of simulated alerts on the LetsDefend training platform. These are not real-world incidents.

#	Report	Main topic	Verdict
01	CVE-2024-49138 Privilege Escalation	PowerShell delivery, kernel exploit	True Positive
02	Login After Failed Attempts	Windows logon analysis, IP reputation	True Positive
03	Token Manipulation	Token theft, persistence	True Positive
04	Defender Evasion Attempt	Rundll32 and VBScript abuse	True Positive
05	RDP Brute Force	RDP access, discovery	True Positive
Approach
Review the alert and L1 note.
Check source IP reputation.
Correlate firewall, authentication and endpoint logs.
Build a timeline and separate confirmed facts from assumptions.
Map to MITRE ATT&CK, then recommend containment and prevention.
Skills Practised

Windows Event ID analysis, process parent-child analysis, PowerShell command reading, IOC extraction, incident reporting.

Note

Reports were drafted with AI assistance from my investigation notes. IP addresses and URLs are defanged.