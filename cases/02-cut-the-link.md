# Case 2: Cut the Link

**Type:** credential compromise and malware
**Data sources:** Windows event logs, firewall logs, network traffic capture

## What happened

An unknown internal IP address was behaving oddly. By the end, I had evidence of stolen credentials and malware on a machine.

## Investigation in short

1. **Where is this IP mentioned?** Counting events by sourcetype showed which data sources had it.
2. **Authentication:** I looked at failed logons followed by a successful one, a pattern that fits a password spray.
3. **Narrowing assets:** I searched successful logons to find the hosts and accounts involved.
4. **The dead end:** the attacker had turned off security software and logging on the compromised machine, so its logs were gone.
5. **The workaround:** I used the Kill Chain and ATT&CK tactics to decide what else the attacker must have done, then looked at network traffic data instead.
6. **Malware:** I checked downloaded binaries with reputation tools and a decoding tool, and suspected a known ransomware family.

## Key clue

Missing logs were themselves a clue. A host that goes quiet at the wrong moment tells you something.

## Five questions

| Question | Answer in this case |
| --- | --- |
| Real account or asset? | Yes, a known internal host |
| Attack successful? | Yes, a successful logon followed the failures |
| Assets compromised? | The initial host and a server reached with stolen credentials |
| Attacker activity? | Credential attack, disabling defences, malware download |
| Response? | Reset credentials, isolate hosts, block the source, alert the team early |

## Frameworks used

- Kill Chain to think about stages before and after what I could see.
- ATT&CK: Brute Force (T1110), Credential Access.

## Lessons

- No data is not the same as no evidence: use another source.
- Frameworks tell you where to look when you are stuck.
- Learn the attacker's tools and the event codes they leave behind.
- Alert the team early so they can cut the link in time.