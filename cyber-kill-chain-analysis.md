# Microsoft 365 Phishing: Cyber Kill Chain Analysis

Academic scenario analysis by Jack Danford | Lab 9 | 100/100

I mapped a fictional Microsoft 365 account compromise to the Cyber Kill Chain and identified where defenders could interrupt it. I separated what the scenario established from what a defender would still need to verify.

| What the scenario describes | What I would check |
| --- | --- |
| A phishing report followed by an unfamiliar sign-in | Compare the email report with identity logs and check for travel, VPN use, or a known device. |
| An inbox rule that hides security alerts | Review mailbox audit events and compare the rule change with sign-in activity. |
| Sensitive-file downloads after the account compromise | Correlate file activity with the sign-in and mailbox timeline to assess exposure. |

The scenario describes cloud-account misuse. It provides no evidence of malware installation or a conventional command-and-control channel. A successful sign-in alone does not establish who was behind it.

My first prevention priority would be phishing-resistant MFA. For a confirmed compromise, I would preserve relevant records, revoke affected sessions, remove malicious rules, and assess which files were accessed.

This is a condensed portfolio write-up of a classroom scenario. The proposed detections and controls were not tested in a live tenant.
