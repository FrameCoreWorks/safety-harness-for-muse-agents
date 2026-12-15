# Security policy

## Supported versions

| Version | Supported |
| --- | --- |
| 0.1.x | Yes |
| Older than 0.1.0 | No |

Only the latest 0.1.x release gets security fixes. Older versions get no fixes.

## Reporting a vulnerability

Report security problems privately through GitHub Private vulnerability reporting for this repository: `https://github.com/FrameCoreWorks/safety-harness-for-muse-agents/security/advisories/new`.

Private vulnerability reporting must be turned on in the repository settings before publication. Until the owner turns it on, the link above will not accept reports, so the repository must not be published before that setting is on.

There is no email address for security reports. Do not send vulnerability reports by email, and do not open a public issue for a vulnerability.

A public issue can spread the problem before a fix exists.

## What to include

- What the problem is, in your own words.
- Steps to reproduce it, with fake data only.
- What an attacker could do with it.
- The version or commit you tested.

## Rules for reports

- No real secrets in reports. No passwords, tokens, keys, private addresses, or private data.
- Replace real addresses with `.invalid` addresses and real names with invented names.
- Do not test against accounts, services, or data that are not yours.

## Response times

Response times are indicative, not a promise:

- First reply: within 7 days.
- Assessment and a plan: within 14 days.
- Fix or a public note with guidance: depends on severity, usually with the next release.

If a report is urgent and no reply comes, send a short reminder through the same private route.

## Scope

This harness limits the room for harm from prompt injection and unsafe agent actions. It is a set of rules, prompts, templates, and tests. It does not promise full protection, and it does not replace approval cards, connector permissions, a credential vault, or activity logs.
