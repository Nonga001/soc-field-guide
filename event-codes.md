# Event Code Cheat Sheet

Event codes are numbers that tell you what happened on a Windows machine. Learn the common ones and you can read a log much faster. Always confirm a code against the documentation for your log source.

## Windows Security events

| Event ID | Meaning | Why it matters |
| --- | --- | --- |
| 4624 | Successful logon | Shows who got in, from where, and how |
| 4625 | Failed logon | A burst of these is a sign of guessing or spraying |
| 4672 | Special privileges assigned to a new logon | Flags admin-level sessions |
| 4688 | A new process was created | Process history when Sysmon is not available |
| 4768 / 4769 | Kerberos ticket requests | Useful for tracking authentication in a domain |
| 4776 | NTLM credential validation | Another authentication trail |
| 4720 | A user account was created | Possible persistence |
| 1102 | The audit log was cleared | Strong sign of an attacker covering tracks |

## Logon types (inside 4624 and 4625)

| Type | Name | What it usually means |
| --- | --- | --- |
| 2 | Interactive | Someone at the keyboard |
| 3 | Network | Access to a share or service over the network |
| 4 | Batch | A scheduled task |
| 5 | Service | A service starting |
| 7 | Unlock | A workstation was unlocked |
| 10 | RemoteInteractive | Remote Desktop |

## Impersonation levels

These describe how much a process can act as the user: **Anonymous**, **Identification**, **Impersonation** and **Delegation**. The higher the level, the more the process can do as that user.

## Sysmon events

Sysmon (System Monitor) adds detailed endpoint logging.

| Event ID | Name | Why it matters |
| --- | --- | --- |
| 1 | Process creation | Shows the process, its command line and its parent process |
| 3 | Network connection | Which process talked to which IP |
| 7 | Image loaded | DLLs loaded by a process |
| 11 | File created | New files written to disk |
| 13 | Registry value set | Persistence and configuration changes |
| 15 | File stream created (FileCreateStreamHash) | Records Zone.Identifier streams that show a file came from the internet |
| 22 | DNS query | Which domains a process looked up |

## Reading a process tree

Look at the **parent** and the **child**.

- A print spooler process launching `vssadmin.exe` is unusual and worth checking.
- `wscript.exe` running a `.js` file from a user folder suggests a script launched by a user action.
- Ask whether each parent would normally start that child.

## Spotting a password spray

- Many failed logons (4625) across **many accounts** from one source, using a few passwords.
- A successful logon (4624) that follows from the same source.
- Related MITRE technique: T1110 (Brute Force).

## Quick investigation prompts

1. Which source IP or host is behind these events?
2. Which accounts were targeted, and did any succeed?
3. What did the account do after logging on?
4. Which process started it, and who was its parent?
5. Where did the file or script come from?

## Study tip

The module points to a Splunk blog on threat hunting with Sysmon event codes. Read it and add anything new to this sheet.