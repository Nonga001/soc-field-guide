# Frameworks One-Pager

When I'm stuck or the logs I want are missing, I fall back on a framework. A framework tells me what an attacker usually does next, so it tells me where else to look.

## Lockheed Martin Cyber Kill Chain

The Kill Chain describes an attack as seven stages in order.

| Stage | What the attacker does | What I might look for |
| --- | --- | --- |
| 1. Reconnaissance | Researches the target | Scanning, username enumeration |
| 2. Weaponization | Prepares the malicious payload | Usually invisible to me |
| 3. Delivery | Sends the payload | Phishing links, downloads |
| 4. Exploitation | Triggers the weakness | Unusual processes, vulnerable services |
| 5. Installation | Establishes a foothold | New files, scripts, scheduled tasks |
| 6. Command and Control | Opens a channel back to the attacker | Odd outbound traffic, DNS, CDN use |
| 7. Actions on Objectives | Does what they came for | Data theft, ransomware, encryption |

**How I use it:** find the stage I can see, then ask what must have happened before it and what will happen after it.

## MITRE ATT&CK

ATT&CK is a knowledge base of attacker behaviour. **Tactics** are the goals (the why). **Techniques** are the methods (the how), each with an ID such as T1110.

### Enterprise tactics

Reconnaissance, Resource Development, Initial Access, Execution, Persistence, Privilege Escalation, Defense Evasion, Credential Access, Discovery, Lateral Movement, Collection, Command and Control, Exfiltration, Impact.

### Techniques from the module

| ID | Technique | Where it showed up |
| --- | --- | --- |
| T1110 | Brute Force (includes password spraying) | Repeated failed logons across accounts |
| T1201 | Password Policy Discovery | Attacker checking password rules before spraying |
| T1003.003 | OS Credential Dumping: NTDS | Shadow copy creation |
| T1021.006 | Remote Services: Windows Remote Management | PowerShell remoting for lateral movement |
| T1090.004 | Proxy: Domain Fronting | Command and control hidden behind a CDN |

### Extra techniques worth knowing (my additions, verify on attack.mitre.org)

| ID | Technique | Link to the cases |
| --- | --- | --- |
| T1486 | Data Encrypted for Impact | Ransomware file extensions |
| T1490 | Inhibit System Recovery | Shadow copies deleted before encryption |
| T1204.001 | User Execution: Malicious Link | The employee who clicked the link |
| T1059.007 | Command and Scripting Interpreter: JavaScript | A script run through the Windows script host |
| T1041 | Exfiltration Over C2 Channel | Outbound traffic larger than inbound |

## Mapping the cases

| Case | Main clue | Kill Chain stage | ATT&CK tactic |
| --- | --- | --- | --- |
| 1. Start on the inside | Odd login locations | Actions on Objectives (possible) | Initial Access |
| 2. Cut the link | Failed then successful logons | Exploitation to Installation | Credential Access |
| 3. Trouble brewing | Shadow copy, script, fronted C2 | Installation to Command and Control | Lateral Movement, Command and Control, Exfiltration |

Edit this table with your own reading of each case.

## Using both together

- **Kill Chain:** simple, good for explaining an attack to others.
- **ATT&CK:** detailed, good for naming exactly what the attacker did and finding detections.
- When a log source is missing, pick the next tactic and ask what data would show it.

## Further reading

- Lockheed Martin Cyber Kill Chain page
- MITRE ATT&CK Enterprise tactics page
- Splunk Security Content: Active Directory lateral movement