# Case 3: Trouble Brewing

**Type:** compromise, lateral movement and data exfiltration
**Data sources:** endpoint process logs, file system events, web and DNS traffic, SIEM findings

## What happened

A finding flagged the creation of a shadow copy. Following it led to a user's mistake, a malicious script, lateral movement and hidden command and control traffic.

## Investigation in short

1. **The finding:** a shadow copy was created. That can be a normal backup or credential theft, so I checked the process behind it.
2. **Process tree:** a print spooler process started the tool that makes shadow copies. That parent and child pairing was not normal.
3. **Prove yourself wrong:** I looked for innocent explanations before treating it as an incident.
4. **The script:** a script host was running a downloaded JavaScript file. A file stream record showed it came from the internet.
5. **Where it came from:** web traffic and the referer header pointed to the link the user clicked.
6. **Lateral movement:** I looked for remote PowerShell sessions to other hosts.
7. **Command and control:** DNS and traffic data showed communication hidden behind a trusted CDN, using domain fronting.
8. **Exfiltration:** outbound data was larger than inbound data.

## Key clue

Normal system tools were being used for abnormal purposes.

## Five questions

| Question | Answer in this case |
| --- | --- |
| Real account or asset? | Yes, a known user and workstation |
| Attack successful? | Yes, the malicious script ran |
| Assets compromised? | The workstation, a second user and a second host |
| Attacker activity? | Script execution, credential access, lateral movement, hidden C2, data leaving |
| Response? | Isolate hosts, block the domain and IP, reset credentials, update policy |

## Frameworks used

- ATT&CK: Credential Dumping (T1003.003), Remote Services via WinRM (T1021.006), Domain Fronting (T1090.004).

## The human side

The employee who clicked the link told the response team what happened. That honesty sped up the investigation and led to a better security policy. Work with users, do not blame them.

## Lessons

- A simple user mistake can start a serious compromise.
- Learn the processes in your findings: parent, child and purpose.
- Ask for help when you do not understand something.
- Hiding behind trusted services is a real technique, so check the destination as well as the domain name.