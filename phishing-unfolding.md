# Phishing Unfolding

**SOC simulation · September 2026 · Elastic Security and Kibana**

I investigated an overdue-payment email with a ZIP attachment. The incident warranted critical escalation because the endpoint logs showed remote access and evidence of data leaving the workstation through DNS.

## From the inbox to the endpoint

The sender’s domain and the threat of account suspension made the message suspicious. To assess impact, I matched the recipient to the workstation and checked what happened after delivery.

| Evidence in Kibana | Finding | Analyst judgement |
| --- | --- | --- |
| Email record at 00:17 UTC | One message matched the reported subject. | Established delivery. I still needed evidence of interaction. |
| Outlook and file activity at 00:27 UTC | Outlook created files on the recipient’s workstation. | Narrowed the search to that host and time window. |
| Process creation at 00:37 UTC | A PowerShell process opened a remote shell. | The incident extended beyond email delivery. |
| File and child-process events | A financial records share was accessed and an archive was staged. | Identified data at risk and checked for outbound transfer. |
| PowerShell pipeline records | 17 events referenced the archive and three referenced a separate text file during encoded DNS activity. | The file references linked the staged data to outbound queries. |

## Handover

I classified the alert as a true positive. My priorities were to isolate the workstation, preserve the process and DNS logs, check other recipients and scope access to the shared folder. The event counts show activity associated with each file. They do not establish how many bytes the remote party received.

Source: my September 2026 Zaio Phishing SOC lab report.
