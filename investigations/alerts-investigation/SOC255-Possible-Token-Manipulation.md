IR-03: SOC255 - Possible Token Manipulation

Simulated alert investigated on the LetsDefend training platform.

Field	Value
Event ID	219
Alert time	2024-01-17 12:19:19 (UTC+03:00)
Host	Lark (172.16.17.196)
Source IP	149.40.58[.]149
Verdict	True Positive
Playbook score	93%
Summary

Following unauthorized access linked to an external IP, a PowerShell token-theft script (Empire Get-System.ps1) ran on Lark. A new local account and a startup scheduled task were then created, and further scheduled-task changes affecting security-related tasks were logged.

Timeline
Time	Event
Before 12:19:19	Login attempts from 149.40.58[.]149 (L1 note); Log Management analysis indicated unauthorized access
12:19:19	Function Local:Get-SystemToken executed (alert trigger)
12:19:26	Read-Host -AsSecureString used to set a password variable
12:19:40	New-LocalUser 'Duncan', full name "Duncan Santiago", description "member of finance department"
12:19:41	Events 4720, 4722, 4724, 4728, 4738 for account Duncan
12:20:01	Event 4698: task CheckUserLogTask created under user LetsDefend; script targets Downloads\Script.ps1
12:21:05	Events 4699 and 4698: a Windows Defender task deleted and re-created (SYSTEM)
12:21:37	Event 4701: task "Sentinel Auto Repair" disabled (computer account)
Analysis
Privilege escalation

Event ID 4104 (script block logging) and a PowerShell transcript showed Get-System.ps1. It uses named pipe impersonation through a temporary service to raise the current thread to SYSTEM. This requires existing local administrator rights and does not rely on a CVE.

Persistence script

The script written to C:\Users\LetsDefend\Downloads\Script.ps1 checks the Security log for the last 5 minutes for entries matching LetsDefend. If none are found, it sends one ping to 216.218.206[.]80. The task uses an AtStartup trigger.

The purpose of the ping is not confirmed. It may be a check-in or connectivity test. No C2 traffic was verified.

What is not proven
Group membership: 4728 was logged, but the target group was not recorded. New local accounts on a workgroup host are added to the default None group, so this does not show that Duncan received administrator rights.
Defender tampering: the contents of the re-created task were not reviewed. Windows can re-register its own tasks, so malicious modification is unconfirmed.
Sentinel Auto Repair: disabling is suspicious by timing; the task's function was not verified.
Logon at 12:18:15: a 4624/4672 pair targeting SYSTEM was seen. It was not tied to the external IP.
Indicators of Compromise
Type	Value
IP (source)	149.40.58[.]149
IP (pinged by script)	216.218.206[.]80
Account	Duncan
Scheduled task	CheckUserLogTask
File path	C:\Users\LetsDefend\Downloads\Script.ps1
Script	Get-System.ps1 / Get-SystemToken
MITRE ATT&CK

IDs follow ATT&CK v19. The alert card uses the older T1562.004.

ID	Technique	Status
T1110	Brute Force	Attempts observed
T1078	Valid Accounts	Supported by platform analysis
T1059.001	PowerShell	Confirmed
T1134.001	Token Impersonation/Theft	Confirmed
T1136.001	Create Local Account	Confirmed
T1053.005	Scheduled Task	Confirmed
T1685	Disable or Modify Tools	Suspected

T1562.004 (firewall) maps to T1686 in v19. No firewall change was observed in this investigation.

Response and Recommendations
Host isolation selected in the playbook.
Eradication: suspicious files from the incident window were deleted. Removal of Duncan and CheckUserLogTask, and restoration of security tasks: [TO CONFIRM].
Process error: PowerShell transcript files were deleted during eradication. Evidence should be copied off the host and preserved before any cleanup.
Limit local admin rights; enforce MFA and lockout.
Alert on new local accounts, new scheduled tasks and script block content matching token APIs.