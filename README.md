# SOC Field Guide

A plain-language guide to how a SOC analyst investigates alerts, written from my notes on the "Art of Investigation" Splunk-based SOC training module. No screenshots, no lab answers, just the ideas, in my own words.

## Who this is for

Beginners learning SIEM and SOC work who want the method before the tools: how to triage, what to ask, and what clues to look for.

## The core idea

Before you write a query, ask five questions:

1. Was it a real account or asset?
2. Was the attack successful?
3. What assets were compromised?
4. What activities did the attacker carry out?
5. How do we respond?

## What is inside

| File | What it covers |
| --- | --- |
| `five-questions.md` | The triage playbook with a worked example for each question |
| `critical-thinking.md` | Habits of a good investigator |
| `note-template.md` | A template for taking investigation notes |
| `spl-cheatsheet.md` | What the key Splunk SPL commands are for |
| `event-codes.md` | Windows and Sysmon events and what they tell you |
| `frameworks.md` | Lockheed Martin Kill Chain and MITRE ATT&CK techniques |
| `glossary.md` | Plain-language definitions of the terms I met |
| `cases/` | Three one-page case stories |
| `flashcards.md` | Revision questions and answers |

## The three cases

1. **Start on the inside:** insider-threat checks using badge activity and login locations.
2. **Cut the link:** an unknown IP address that led to credential compromise and ransomware, and what to do when logging is disabled.
3. **Trouble brewing:** a shadow copy finding that led to lateral movement and command-and-control traffic hidden with domain fronting.

## Status

- [ ] Five-question playbook
- [ ] Note template
- [ ] SPL cheat sheet
- [ ] Event-code cheat sheet
- [ ] Frameworks one-pager
- [ ] Glossary
- [ ] Case stories
- [ ] Flashcards

## Related

- Article: [I Investigated Three Cyberattacks as a Beginner. Here's What I Learned](https://medium.com/@nongasheldon/i-investigated-three-cyberattacks-as-a-beginner-heres-what-i-learned-b5831bb5aa45)

## Notes

These are my own study notes, not official course material, and they may contain mistakes. Corrections and suggestions are welcome through issues.

## Author

Shaldon Omondi Nonga, Computer Science graduate, Nairobi, Kenya
LinkedIn: [linkedin.com/in/nonga](https://www.linkedin.com/in/nonga)