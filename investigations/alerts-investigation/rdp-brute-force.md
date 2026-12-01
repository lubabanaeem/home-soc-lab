IR-05: RDP Brute Force with Successful Logon

Simulated alert investigated on the LetsDefend training platform.

Field	Value
Rule name / Event ID	[TO CONFIRM]
Alert time	2024-03-07 11:44:00
Destination	172.16.17.148, port 3389
Host name	[TO CONFIRM]
Source IP	218.92.0[.]56
Firewall action	Allowed
Verdict	True Positive
Summary

Several failed remote interactive logons from an external IP were followed by a successful logon. Account and privilege discovery commands ran afterwards.

Timeline
Time	Event
11:44:00	Alert created; firewall allowed the connection
Before 11:44:59	Several failed RDP logons from the source IP
11:44:59	Successful logon
After logon	RDP session processes (smss.exe, winlogon.exe, LogonUI.exe)
After logon	whoami, net user, local administrators group lookup
Analysis
AbuseIPDB reports marked the IP as malicious, including SSH brute-force activity.
The session processes are normal Windows behaviour and are not malicious on their own.
The discovery commands are also legitimate tools. Their timing, directly after a successful logon from a reported IP that had just failed repeatedly, makes unauthorized access highly likely.
Indicators of Compromise
Type	Value
IP	218.92.0[.]56
MITRE ATT&CK
ID	Technique
T1110	Brute Force
T1133	External Remote Services
T1021.001	Remote Desktop Protocol
T1078	Valid Accounts
T1033	System Owner/User Discovery
T1087.001	Local Account Discovery
T1069.001	Local Groups Discovery
To Confirm
Logon Type and account name in Event ID 4624.
Whether the host was contained.
Any persistence or further activity.
Recommendations
Do not expose RDP to the internet; require VPN or an RD Gateway with MFA.
Enforce Network Level Authentication and account lockout.
Reset the compromised account and block the source IP.
Alert on repeated 4625 followed by 4624 from one external source.