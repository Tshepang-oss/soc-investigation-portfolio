# Kudu Financial Services SOC investigation portfolio

**Tshepang Ralebofu | Junior SOC Analyst portfolio**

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
