IR-02: SOC195 - Successful Login After Multiple Failed Attempts

Simulated alert investigated on the LetsDefend training platform.

Field	Value
Event ID	145
Alert time	2023-05-10 06:45:26 (UTC+03:00)
Host / user	George (172.16.17.26) / George
Source IP	149.34.244[.]173
Verdict	True Positive
Summary

Multiple failed logons from an external IP were followed by a successful network logon to George's host. whoami was executed through PowerShell 26 seconds later.

Timeline
Time	Event
2023-05-09 11:06:04	George receives a "data leak" email from jessie@leakdomain[.]com (sender IP 172.16.20.3, allowed)
Before 06:45:26	Multiple Event ID 4625 (failed logon) from 149.34.244[.]173
2023-05-10 06:45:26	Event ID 4624 (successful logon), Logon Type 3, same source IP
06:45:52	whoami executed
Analysis
IP reputation: AbuseIPDB showed a data center host (Datacamp Limited, Amsterdam), 60 reports and a 28% confidence score, including brute-force reports. The lookup was done in November 2026, long after the event, so it supports suspicion but does not prove who used the IP in 2023.
Behaviour: failures, then success, then immediate user discovery is the strongest evidence.
Email: it warned of leaked credentials one day earlier. This makes use of leaked or reused credentials a hypothesis. No evidence confirms the breach was real, and the email itself could be a lure.
Log Management: no requests from the source IP to port 22 or 3389 were found.
Host check: no unfamiliar local accounts in net user; no suspicious files dated after the logon were found in the folders checked.
Indicators of Compromise
Type	Value	Confidence
IP	149.34.244[.]173	High (observed in logons)
Email sender	jessie@leakdomain[.]com	Needs further analysis
MITRE ATT&CK
ID	Technique	Note
T1110	Brute Force	Observed
T1078	Valid Accounts	Successful logon (alert lists T1078.002; domain account not verified)
T1033	System Owner/User Discovery	whoami
T1586	Compromise Accounts	Listed on alert; not independently verified
Response and Recommendations
Host contained.
Reset George's password and revoke active sessions.
Enforce MFA, account lockout and unique passwords.
Block the source IP; review the email and sender domain.
Detect repeated 4625 followed by 4624 from one source.