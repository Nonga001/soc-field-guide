# Case 1: Start on the Inside

**Type:** insider threat and suspicious activity checks
**Data sources:** badge reader logs, VPN logs, a cloud CRM's login events, endpoint file activity

## What happened

This case was three small requests from the company, not one alert: check badge activity at a site, check one user's remote logins, and look at odd file activity on endpoints.

## Investigation in short

1. **Physical access:** I charted successful badge swipes over time, split by person, to see who was on site and when.
2. **Remote access:** I mapped a user's VPN and cloud logins by IP location. The two sources used different field names, so I merged them into one set of fields before comparing.
3. **File activity:** I filtered endpoint activity for a suspicious file extension, then counted the hosts affected.

## Key clue

A login that looked normal on its own looked wrong when I lined it up in time with the badge activity and the other source.

## Five questions

| Question | Answer in this case |
| --- | --- |
| Real account or asset? | Yes, a known employee and known systems |
| Attack successful? | The file activity showed it was |
| Assets compromised? | Counted by hosts with the encrypted extension |
| Attacker activity? | Suspicious logins and file encryption |
| Response? | Isolate affected hosts, review the user's access, research the ransomware variant |

## Lessons

- Zoom out: separate requests can be linked by time.
- Non-technical data such as badge logs is useful, and not everything is in the SIEM.
- When two sources name fields differently, merge them before comparing.
- Research any file extension or keyword you do not recognise.