# SOC investigation portfolio

**Tshepang Ralebofu | Junior SOC Analyst**

## Investigations and labs

| Project | Focus |
| --- | --- |
| [NemesIIS cryptominer investigation](#nemesiis-cryptominer-investigation) | SOC Simulator · Cryptominer investigation using Sysmon DNS events and firewall logs · 8/8 completed |
| [NahamStore](#nahamstore) | TryHackMe · Web application security, access control and server-side requests |
| [MFA number matching and authenticator enrolment](#mfa-number-matching-and-authenticator-enrolment) | SOC Simulator · Completed 5/5 · First Response badge |
| [Kudu Financial Services](#kudu-financial-services) | Alert triage, incident escalation and handovers across three simulated SOC shifts |
| [Phishing Unfolding](phishing-unfolding.md) | Correlating email, endpoint and DNS evidence in Kibana |
| [XWorm malware analysis](xworm-analysis.md) | Comparing static findings with recorded sandbox behaviour |
| [LetsDefend alert triage](security-labs.md#letsdefend-alert-triage) | VPN authentication, Windows process activity and voucher phishing |
| [High-severity incident review](security-labs.md#high-severity-incident-review) | Establishing the impact of three gateway and web alerts |
| [Phishing queue review](security-labs.md#phishing-queue-review) | Comparing blocked and allowed connections across five alerts |
| [Active Directory administration](security-labs.md#active-directory-administration) | Organisational units and delegated account management |

## Python projects

- [PyBank ATM](https://github.com/Tshepang-oss/pybank-atm) — command-line banking simulation with account classes, transfers and transaction history.
- [Robot Cheerleader](https://github.com/Tshepang-oss/first-code/blob/main/cheerleader.py) — a short Python exercise in loops, conditionals and string formatting.

## NemesIIS cryptominer investigation

**SOC Simulator · Completed 8/8 · 18 December 2026**

In [NemesIIS on an Unpatched Tracking Server: From Web Request to Cryptominer](https://www.socsimulator.com/training-operations/last-shift-proof-of-delivery), I investigated a suspected cryptominer on a parcel tracking server. The key question was which hostname the miner queried just before it opened a long outbound connection.

I filtered the SIEM for Sysmon Event ID 22, which records DNS queries. Adding the affected server to the filter narrowed the results from **28 events to 13**. The shorter list included routine Windows lookups, so I checked which process issued each query and when it ran.

The final task was to identify the hostname queried immediately before the miner’s long outbound session. The key was to match the DNS answer and query time to the destination and start time in the FortiGate logs.

This was my second completed operation in *The Shift Before Christmas* (2/5).

## NahamStore

**TryHackMe · 12/12 tasks completed (100%) · 18 December 2026**

I completed [NahamStore](https://tryhackme.com/room/nahamstore), a simulated e-commerce security assessment. The first three tasks covered the introduction, setup and reconnaissance. The remaining nine focused on web application vulnerabilities.

| Risk | What I would check during a security review |
| --- | --- |
| Cross-site scripting (XSS) | Whether the application encodes user input for the context where it appears in the browser. |
| Open redirect | Whether the application restricts redirect destinations to trusted locations. |
| Cross-site request forgery (CSRF) | Whether the server validates anti-CSRF tokens on requests that change account settings. |
| Insecure direct object references (IDOR) | Whether the server checks that the signed-in user has permission to access each requested record. |
| Local file inclusion (LFI) | Whether the application limits file access to approved resources. |
| Server-side request forgery (SSRF) | Whether the application restricts outbound requests to approved destinations and checks redirects. |
| XML external entities (XXE) | Whether XML parsers disable external entity resolution. |
| Remote code execution (RCE) | Whether untrusted input can reach code or command execution functions. |
| SQL injection | Whether database queries use parameters to keep user input separate from SQL instructions. |

**SOC takeaway:** For a suspected access-control incident, I would compare the signed-in account, the requested record’s owner and the application’s authorisation decision. A successful HTTP response alone cannot establish whether the user was entitled to the data.

## MFA number matching and authenticator enrolment

**SOC Simulator · 18 December 2026 · Completed 5/5 · First Response badge (Rare)**

I completed [Number Matching Bypassed by a Second Text, Then a New Authenticator](https://www.socsimulator.com/training-operations/last-shift-approved-at-2206), my first operation in *The Shift Before Christmas*.

The scenario connects two identity events. A second text message helped bypass a number-matching prompt, then a new authenticator was registered. The registration matters because it could give someone a way to sign in again after the initial session ends.

**How I would triage this alert:** I would compare the sign-in and registration timestamps, check the device and session details, and verify the change with the account owner through a trusted channel. If the owner denied the registration, I would escalate for session revocation and removal of the unauthorised authenticator, then review subsequent sign-ins.

## Kudu Financial Services

This case study covers three simulated SOC shifts completed for the Zaio Cybersecurity Bootcamp using the Athena simulator. Kudu Financial Services is the training scenario. The case study summarises my analyst decisions and recommended response actions.

## At a glance

| Shift | Investigation | Analyst decision |
| --- | --- | --- |
| 1 | Suspected cryptocurrency mining on a Windows endpoint | Triaged 12 alerts: 7 true positives and 5 benign. Correlated endpoint and network evidence and recommended isolating the affected host. |
| 2 | VPN compromise, lateral movement and data exfiltration | Reconstructed the intrusion and identified 500 MiB in successful outbound uploads in the simulation. Escalated the incident as high severity and recorded that containment was pending at handover. |
| 3 | Destructive malware and a separate suspected insider data-loss incident | Prioritised containing malware spread after identifying encryption on three hosts. Escalated the separate removable-media incident for file-level scoping. |

## Shift 1 · Cryptominer investigation

A downloaded installer launched an unexpected executable on a Windows endpoint. I correlated the process tree with startup changes, Defender configuration changes, sustained CPU activity and outbound mining traffic. I closed alerts tied to authorised backups and deployments after checking the related process activity and operational context.

**Recommended handover:** Isolate the affected endpoint, preserve volatile evidence, and search for related behaviour on other hosts. The available evidence did not establish lateral movement.

## Shift 2 · VPN intrusion and data loss

I linked the VPN authentication sequence to remote access, endpoint activity and lateral movement to an internal server. Proxy records showed five successful outbound uploads of 100 MiB each. I checked concurrent activity against approved operational changes before assigning scope and severity.

**Recommended handover:** Isolate the affected hosts, revoke compromised sessions, preserve authentication and endpoint evidence, and validate the scope of exposed data. The incident remained uncontained at handover.

## Shift 3 · Destructive malware and insider activity

I linked an unresolved persistence mechanism from the previous shift to renewed execution. Endpoint and network evidence showed encryption on three systems after internal file-sharing connections. In parallel, I reviewed evidence of confidential data being copied to removable media on a separate endpoint.

**Recommended handover:** Stop propagation before cleanup, preserve evidence and validate backup integrity before recovery. Escalate the removable-media incident separately and verify the file-level scope.

## Evidence and methods

- Correlated endpoint process and Windows event data with VPN, DNS, proxy and firewall records.
- Used UTC timelines to record the sequence, affected assets and evidence gaps.
- Distinguished authorised activity from suspicious behaviour using change records and process context.
- Documented confirmed impact, outstanding questions, containment priorities and escalation decisions.

Source material: my three September 2026 Zaio/Athena SOC assessment reports.
