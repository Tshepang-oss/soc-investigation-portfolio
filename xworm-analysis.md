# XWorm malware analysis

**Static analysis and sandbox review · September 2026**

I assessed a Windows executable to determine whether it was malicious and which behaviours an incident responder could verify on an affected host.

## Static findings

The file was a 32-bit .NET executable. Its structure, strings and reputation pointed to the XWorm remote-access trojan family. The static findings suggested several capabilities, including keystroke capture and remote access. I checked which behaviours appeared in the sandbox records before drawing conclusions about impact.

## Behavioural evidence

I matched the sample’s SHA-256 to existing Windows 10 and Windows 11 sandbox records. Each observation window lasted roughly 150 seconds.

| Observation | Assessment |
| --- | --- |
| A second executable appeared under an updater-style name and matched the original file hash. | The renamed copy contained the same sample. |
| Startup, registry and scheduled task records pointed to the copy. | Three persistence mechanisms could restart the same program. |
| The copy launched repeatedly and the sandbox flagged keyboard-hook activity. | Execution was confirmed. The evidence alone could not establish credential theft. |

## Incident response priorities

I classified the sample as malicious. I recommended isolating affected hosts, preserving the execution timeline and checking for the same file hash across endpoints. During recovery, responders should verify that the executable and associated persistence entries have been removed and check for recurrence.

Source: my two Zaio malware analysis reports from September 2026. This review uses recorded sandbox evidence.
