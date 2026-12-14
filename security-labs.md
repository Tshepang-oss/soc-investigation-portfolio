# SOC triage and access management labs

These training exercises cover three decisions an analyst makes during a shift. Did a suspicious event succeed? What evidence supports the scope? Which permissions does a user actually need?

## LetsDefend alert triage

### Suspicious VPN authentication

Three failed second-factor challenges followed a connection from an unexpected country. I classified the activity as suspicious and checked the session history. The available records showed no successful VPN session. My handover would flag the account for owner verification and review of later sign-ins.

### Windows endpoint investigation

A process timeline showed that PowerShell downloaded a suspicious file and launched it. I checked the protection status and found no evidence of quarantine. That made the endpoint a containment priority. The process records established execution, while privilege escalation required separate verification.

### Voucher phishing

I traced a coffee voucher lure from delivery through download to process execution. The endpoint evidence changed the scope of the response. Removing the email alone would leave the affected workstation unresolved.

## High-severity incident review

I compared three web and gateway alerts to distinguish activity confirmed by the simulator from impact that still needed investigation.

| Case | Supported conclusion | Evidence still needed |
| --- | --- | --- |
| Gateway file access | The simulator confirmed successful exploitation of the gateway. | Response data to establish which information was disclosed. |
| SQL injection | A malicious request reached the web server. | Database audit logs to establish whether the query ran and returned records. |
| Firewall command injection | The inbound request contained an attempted exploit. | Device process records and outbound traffic to assess execution and follow-on activity. |

I would prioritise the confirmed gateway compromise while preserving logs from the other two systems. A high severity rating alone cannot establish the impact of a request.

## Phishing queue review

In a separate SOC simulation I reviewed four email alerts and one firewall alert. Two onboarding messages pointed to a clean destination with no matching access in the available logs. I closed those as false positives.

The remaining messages impersonated familiar brands. The firewall blocked one destination and allowed access to the other. I prioritised the user whose connection succeeded and would check sign-in history for misuse. The available evidence did not establish credential theft or malware execution.

## Active Directory administration

In a Windows domain lab I examined the organisational unit structure, reviewed deletion protection and used the Delegation of Control Wizard to scope password resets to a designated user. I also used PowerShell to require a password change at the next sign-in.

The exercise clarified the difference between organising objects and granting access. An organisational unit defines where a delegated task applies. Security group membership can determine who receives permissions. For a help desk role, I would verify that the operator can reset a test account in the assigned unit and that accounts outside it remain protected.

*Source: my LetsDefend triage reports, introductory phishing investigation and Active Directory lab journal. All cases are simulations.*
