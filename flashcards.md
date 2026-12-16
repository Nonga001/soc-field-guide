# Flashcards

Click a question to reveal the answer. Cover the answer first and try to say it out loud.

## Method

<details><summary>1. What are the five triage questions?</summary>

Was it a real account or asset? Was the attack successful? What assets were compromised? What activities did the attacker carry out? How do we respond?
</details>

<details><summary>2. What is triage?</summary>

Going through all your findings and deciding which need attention first, investigating them one by one.
</details>

<details><summary>3. What is the difference between a true positive and a false positive?</summary>

A true positive is an alert that correctly flags a real problem. A false positive looks bad but turns out to be harmless.
</details>

<details><summary>4. Why do asset lists and collaboration reduce false positives?</summary>

An asset list tells you what a system is and should do, and talking to users and other teams explains activity that looks suspicious but is not.
</details>

<details><summary>5. What habits make up the "critical thinking cap"?</summary>

Observe, question and analyse, consider connections and consequences, set aside bias, keep an open mind, interpret findings to choose which paths to follow, and know when to ask for help.
</details>

<details><summary>6. What should a good investigation note contain?</summary>

Finding title, description, ATT&CK technique, systems, time seen, process information and user.
</details>

<details><summary>7. What does "prove yourself wrong" mean?</summary>

Look for harmless explanations before calling something an incident.
</details>

## Splunk and SPL

<details><summary>8. What does `stats values()` do?</summary>

Lists every distinct value of a field on one page.
</details>

<details><summary>9. What does `timechart count by` do?</summary>

Counts events in time buckets, split by a field.
</details>

<details><summary>10. What does `iplocation` add to results?</summary>

City, region, country and coordinates for an IP address field.
</details>

<details><summary>11. Why use `coalesce()`?</summary>

To merge fields that have different names in two data sources into one field.
</details>

<details><summary>12. What is `tstats` used for?</summary>

Fast statistics from accelerated data models.
</details>

<details><summary>13. When does a log join a Splunk data model?</summary>

When it follows CIM and carries the correct tag.
</details>

<details><summary>14. Why shorten the time range or target one index on a large environment?</summary>

Searching everything is resource intensive.
</details>

## Event codes

<details><summary>15. What are events 4624 and 4625?</summary>

4624 is a successful logon. 4625 is a failed logon.
</details>

<details><summary>16. What does a run of 4625 followed by 4624 suggest?</summary>

A guessing or password spray attack that eventually succeeded.
</details>

<details><summary>17. What does Sysmon event 1 record?</summary>

A new process being created, including its parent process.
</details>

<details><summary>18. What does Sysmon event 15 help show?</summary>

A file stream such as Zone.Identifier, which can reveal that a file was downloaded from the web.
</details>

<details><summary>19. Name the four impersonation levels.</summary>

Anonymous, Identification, Impersonation and Delegation.
</details>

## Attacks and techniques

<details><summary>20. What is a password spray?</summary>

Trying a few common passwords against many accounts to avoid lockouts. ATT&CK: T1110.
</details>

<details><summary>21. What is a shadow copy, and why can it be suspicious?</summary>

A point-in-time snapshot of a volume. It can be routine backup, or a step towards stealing credentials (T1003.003).
</details>

<details><summary>22. What is domain fronting?</summary>

Hiding the real destination of command and control traffic behind a trusted CDN domain (T1090.004).
</details>

<details><summary>23. What is a CDN?</summary>

A geographically distributed group of servers that caches content close to users.
</details>

<details><summary>24. Which technique covers PowerShell remoting for lateral movement?</summary>

Remote Services: Windows Remote Management, T1021.006.
</details>

<details><summary>25. What did the outgoing data being higher than incoming data suggest?</summary>

Possible data exfiltration.
</details>

<details><summary>26. What does the HTTP referer header tell you?</summary>

The page from which the current request came, which can show where a user clicked from.
</details>

## Frameworks and people

<details><summary>27. What is the Lockheed Martin Kill Chain?</summary>

A seven-stage model of an attack: reconnaissance, weaponization, delivery, exploitation, installation, command and control, actions on objectives.
</details>

<details><summary>28. What is the difference between an ATT&CK tactic and technique?</summary>

A tactic is the attacker's goal. A technique is the method used to reach it.
</details>

<details><summary>29. What do you do when the logs you need are missing?</summary>

Use frameworks to decide what else the attacker must have done, then look at other data sources such as network traffic.
</details>

<details><summary>30. Why should investigators avoid blaming a user who clicked a bad link?</summary>

A user who feels safe shares what happened, which speeds up the investigation and helps improve policy.
</details>