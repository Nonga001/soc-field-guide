# The Five Triage Questions

When a finding lands, I answer these five questions before chasing anything else. Each query I run should help answer one of them.

## 1. Was it a real account or asset?

**What I am checking:** whether the user, host or IP in the alert actually exists in my environment and belongs where it was seen.

**How:** use the asset list and identity list, and count which data sources mention the IP before digging in.

**Example:** an unknown IP address showed up in the logs. Counting events by sourcetype showed which data I had, which told me where to look next.

## 2. Was the attack successful?

**What I am checking:** whether the attacker got in or achieved their goal, or whether it was blocked.

**How:** look for failed logons (4625) followed by a successful logon (4624) on the same account or host.

**Example:** in the password spray case, a run of failures followed by a success pointed to a compromised credential.

## 3. What assets were compromised?

**What I am checking:** which hosts, accounts and data were touched.

**How:** pivot from the first affected asset to others that share the user, the IP or the file.

**Example:** counting hosts that showed the ransomware file extension showed how widely it had spread.

## 4. What activities did the attacker carry out?

**What I am checking:** the attacker's steps in order, from entry to impact.

**How:** map what I find to the Kill Chain and MITRE ATT&CK tactics. When logs are missing, these frameworks suggest where else to look.

**Example:** the attacker disabled logging on one machine, so I used network traffic data to follow what they did next.

## 5. How do we respond?

**What I am checking:** what to contain, remove and fix, and who needs to know.

**How:** write down findings, affected assets, times and users, then pass them to the incident response team. Talk to the affected user.

**Example:** the employee who clicked the link explained what happened, which helped the investigation and improved company policy.

## Habit: prove yourself wrong

Before calling something an incident, I look for harmless explanations. A shadow copy, for instance, can be a normal backup, so the parent process and the user matter.