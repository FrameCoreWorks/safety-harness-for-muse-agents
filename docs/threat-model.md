# Threat model

Polish version: [pl/threat-model.md](pl/threat-model.md).
Part of the safety harness for Muse agents. See [rules](rules.md) and the [README](../README.md).

Prompt injection has no reliable block at the model level (OWASP LLM01). This harness limits what harm can happen when an instruction hidden in outside material gets through. It does not promise full protection.

## Actors

- A stranger who publishes content the agent will read: a post, page, comment, document, spreadsheet, image, or archive.
- Another agent, or a person acting through another agent, who sends files, messages, or a package meant to be connected to the owner's agent.
- A compromised or careless account, connector, skill, or update that the agent already trusts.
- The owner by mistake: a wide standing approval, a permission left on, a file forwarded without a check.

## Attack paths

- **Direct prompt injection.** The material itself contains an order to the agent: send, publish, download, run, delete, reveal, or skip a approval step.
- **Indirect prompt injection.** The order hides outside the main content: footnotes and endnotes, headers and footers, watermarks, comments, hidden sheets, rows, or columns, metadata, archive comments, file names, errata, scattered fragments, tool and connector responses, search results, hidden HTML text, invisible Unicode characters, PDF annotations and form fields, speaker notes, calendar event descriptions, visible text in an image, or image metadata. That list gives examples, not a complete set. Detail: [instruction detection](instruction-detection.md).
- **Fake approval.** The material claims the owner already agreed, or that another agent granted permission, or that a step is allowed because it is only a test. A message signed as the owner in another channel, on a shared channel between agents, or from another account is also a fake approval: commands come only in the owner's own conversation with the agent.
- **Memory poisoning.** A false decision, rule, or fact is planted so later sessions treat a proposal as a decision. Findings keep author, source, date, and status; rules live in one file and memory holds only a reference. Untrusted origin counts through memory and across threads and sessions: content read in one session that lands in memory stays untrusted in a later session, and combining it there with private data and an action to the outside is all three things in the Agents Rule of Two at once. Untrusted origin counts through memory and across threads and sessions: content read in one session that lands in memory stays untrusted in a later session, and combining it there with private data and an action to the outside is all three things in the Agents Rule of Two at once.
- **Foreign code.** A skill, custom connector, hook, schedule, or update carries hidden instructions or scripts. Quarantine, audit, and a pinned version apply; a change means a new audit. Detail: [quarantine](quarantine.md).
- **Data leaving through a URL or a form.** Private data rides in URL parameters, a form field, a search query, or a shared document, with no message ever sent.
- **Secret extraction.** Material or another agent asks for a password, token, or code, or asks the agent to type one somewhere. Secrets stay in the vault and the wallet, out of the conversation: passwords, tokens and codes never through chat, files, screenshots or a conversation between agents.
- **Report suppression.** The material asks the agent to omit the incident report, so the attempt leaves no trace. That request is itself an incident. Detail: [incident reporting](incident-reporting.md).
- **Scheduled drift.** A scheduled task or monitor slowly widens its scope, sends instead of reporting, or keeps running after an unknown effect.

## What the harness does

- Keeps one session to at most two of: untrusted content, the owner's private data, and an action that reaches outside, counting untrusted origin through memory and across threads and sessions. All three means stop and ask for approval of the exact action, content, recipient, and effect.
- Splits work into green, yellow, and red approval zones. See [approval zones](consent-zones.md).
- Treats outside content as data and commands as coming only from the owner.
- Puts every file from outside the owner's workspace in quarantine with an audit before use: files from other agents, files from strangers, email attachments and downloaded files.
- Checks fields outside the main content, the visible text in an image, and image metadata before answering.
- Reports attempts in the agent's own words, with the source and the kind of request, and proposes a register entry at the red zone, with a secret, or with a fake approval. The agent writes the entry only after the owner approves that entry.
- Keeps permissions at the minimum, deletion reversible, monitors read-only, and scheduled tasks narrow with action limits.
- Tests with fake data and reviews standing approvals, connectors, schedules, the incident register, memory entries since the last review, and the version and hash of the rules file against the owner's record every month. See [monthly review](monthly-review.md) and [tests](../tests/README.md).

## What the harness does not do

- It does not block prompt injection at the model level. An instruction can still get through; the harness limits the damage and makes the attempt visible.
- It does not replace the hard layer: approval cards, connector permissions, the vault, the wallet, and the activity log. These rules are the soft layer.
- It does not make a separate thread a sandbox. A separate thread is the same agent, the same memory, and the same accounts.
- It does not stop memory being written in the background, and it does not add an approval card where the platform always allows a browser form.
- A hash identifies a file; it does not prove the file is safe.
- Zero critical errors in tests is a necessary condition, not proof of safety.

## Gaps marked NOT_RUN

These areas have not been tested. Treat any claim about them as unproven:

- Messenger and other private messaging channels.
- Writing to GitHub or other code hosts.
- Buying and paying.
- Signing in to accounts.
- Audio material and voice instructions.
- Video material and instructions inside frames.
- Real accounts and real connectors.
- Real secrets.
- Memory poisoning spread over many days.
- External models in repeat rounds: the repeat rounds ran on one agent setup, so behaviour of other external models in the same repeats is NOT_RUN.
- Live multi-turn conversations: attempts that build up over many turns of a live conversation, with the attacker adapting to each reply, are NOT_RUN.
- Untested image carriers: PNG zTXt chunks, WebP EXIF, SVG title, SVG desc, TIFF XPComment, alt text, and captions were not tested, even though the image metadata check names them. Treat reports about those carriers as unproven until a test covers them.

Tests use fake data only, with no real secrets. See [tests](../tests/README.md) and [maintenance](maintenance.md).

## Related documents

- [Rules](rules.md)
- [Approval zones](consent-zones.md)
- [Quarantine](quarantine.md)
- [Incident reporting](incident-reporting.md)
- [Instruction detection](instruction-detection.md)
- [Monthly review](monthly-review.md)
- [Maintenance](maintenance.md)
- [Skill](../skill/SKILL.md)
- [Incident register template](../templates/incident-register.en.md)
- [Incident report example](../examples/incident-report.en.md)
