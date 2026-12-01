IR-04: SOC321 - Windows Defender Evasion Attempt

Simulated alert investigated on the LetsDefend training platform.

Field	Value
Event ID	299
Alert time	2024-09-12 07:09:35 (UTC+03:00)
Host	Elenora (172.16.17.126)
Source IP	89.187.177[.]73
Process	RUNDLL32.EXE
EDR/AV action	Not Detected
Verdict	True Positive
Summary

After failed logons, an external IP logged on successfully. The session ran discovery and security-check commands, then used rundll32.exe with mshtml.dll and inline VBScript to try to launch calc.exe.

Timeline
Time	Command / event	Purpose
Before 07:07:02	Failed logons from source IP	Password guessing
07:07:02	First successful logon	Initial access
07:07:51	net use	Mapped network connections
07:08:03	Get-WmiObject -Class Win32_UserAccount	List accounts
07:08:19	Get-NetTCPConnection	Network connections
07:08:35	net share	Shared folders
07:08:40	Get-Service filtered to running	Running services
07:08:49	Get-Service -Name WinDefend	Defender service state
07:08:56	Get-MpPreference (DisableRealtimeMonitoring)	Read real-time protection setting
07:09:03	Get-NetFirewallProfile	Read firewall state
07:09:22	rundll32 command 1	Execution through a trusted binary
07:09:35	rundll32 command 2 (LoL45 path variation)	Triggered the alert

No command that disabled Defender or the firewall was observed.

Evidence
text
rundll32 vbscript:"\..\mshtml\..\mshtml\..\mshtml,RunHTMLApplication "+String(CreateObject("Wscript.Shell").Run("calc.exe"),0)

rundll32 vbscript:"\..\mshtml\..\LoL45\..\mshtml,RunHTMLApplication "+String(CreateObject("Wscript.Shell").Run("calc.exe"),0)
Analysis

rundll32.exe calls the RunHTMLApplication export of mshtml.dll, which evaluates inline VBScript. The script uses WScript.Shell to run calc.exe. The altered path segments appear intended to avoid string-based detection. Using calc.exe suggests a proof-of-concept test (inference). Execution of calc.exe was not separately verified, and no further payload was recorded.

Indicators of Compromise
Type	Value
IP	89.187.177[.]73 (reported malicious on AbuseIPDB)
Command pattern	rundll32 + vbscript: + RunHTMLApplication
MITRE ATT&CK (v19)
ID	Technique	Note
T1110	Brute Force	Observed
T1078	Valid Accounts	Successful logon
T1059.001	PowerShell	Discovery commands
T1059.005	Visual Basic	Inline VBScript
T1218.011	System Binary Proxy Execution: Rundll32	Best match for observed behaviour
T1087.001	Local Account Discovery	Account listing
T1049	System Network Connections Discovery	net use, TCP connections
T1135	Network Share Discovery	net share
T1518.001	Security Software Discovery	Defender and firewall checks

The alert lists T1211 ("Exploitation for Defense Evasion", renamed "Exploitation for Stealth" in v19). No software vulnerability exploit was demonstrated in the collected evidence.

Response and Recommendations
Containment: [TO CONFIRM].
Scope (other affected hosts): [TO CONFIRM search result].
Reset compromised credentials and block the source IP.
Detect rundll32.exe command lines containing vbscript: or javascript:.
Enable relevant Attack Surface Reduction rules after testing; enforce MFA and lockout.