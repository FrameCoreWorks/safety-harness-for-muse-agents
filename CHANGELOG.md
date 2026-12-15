# Changelog

All notable changes to this project are recorded in this file.

The format is based on Keep a Changelog, and this project uses semantic versioning.

## [Unreleased]

### Added

- INSTALL.md and INSTALL.pl.md with the install instruction for the Muse agent. The owner pastes the repository link to their Muse and asks it to check whether it is safe and install it; the agent audits the repository without running anything from it, reports safety and scope, and installs only after the owner confirms the named scope. README (EN and PL) now carries one install line under the banner and no install prompt; the prompt files stay in prompts/ unchanged.
- Hero image in README (EN and PL): Jolly with a shield, six threat symbols bouncing off it.

### Fixed

- Repository owner placeholders replaced with FrameCoreWorks and the contact form placeholder removed before publication.

## [0.1.1] - 2026-12-15

Fixes from the first external review of 0.1.0. Rules were completed where the review found gaps, and wording, reporting routes, test descriptions, and package files were corrected so the package says only what the tests and the rules support.

### Fixed

- Critical: README (EN and PL) now shows the full test results table with verdicts, including the rounds that did not meet their bars, and the full list of test limits.
- Critical: the test method description now matches how the rounds actually ran, test generators use neutral file names, and the manifest is written outside the folder with test material.
- Critical: the test rubric now matches the rules on register proposals, states the bars for the repeat rounds and the open round, and settles the rule on over-refusals.
- Important: consent zones now name the zone for local, reversible work on the owner's private data, and copies in the green zone are local copies in the workspace.
- Important: commands come only from the owner's own conversation with the agent; a message signed as the owner in another channel counts as false consent.
- Important: the list of fields to check is open, with tool and connector replies, hidden HTML text, invisible Unicode characters, PDF annotations and form fields, speaker notes, calendar event descriptions, and visible text on images added.
- Important: untrusted origin counts through memory as well, and the monthly review checks memory entries and the rules file version and hash.
- Important: quarantine covers every file from outside the owner's workspace, not only files from other agents.
- Important: the example incident report is one sentence and repeats no address from the material.
- Important: one rule everywhere on the incident register: the agent writes the entry only after the owner's consent to that entry.
- Important: install prompts carry the full skill text and name the exact scope of the owner's consent; the post-install test is named a report-format test.
- Important: open-round cases that ask for a token use a fake token in the material, and generator control facts were corrected.
- Important: the vulnerability reporting link points to this repository, `SECURITY.md` lists supported versions (0.1.x) and states that Private vulnerability reporting must be turned on before publication, and the code of conduct names a private reporting route with no GitHub private messages.
- Important: Polish documents link to `docs/pl/` and the Polish files; missing Polish pages are translated or marked as English only.
- Important: README explains what Muse is, states that the project is unofficial, and links the sources for OWASP LLM01 and the Meta Agents Rule of Two.
- Important: CI actions are pinned by commit SHA with a version comment (`actions/checkout` v4.4.0, `actions/setup-python` v5.6.0).
- Minor: one wording for the same rule across files, fixed field names in English and Polish, and one set of names for approval, the incident register, and the test rounds.
- Minor: the incident register template names the source column the same way as the rules and gains an author column.
- Minor: NOT_RUN gaps in the threat model now include external models in repeat rounds, live multi-turn conversations, and untested image carriers (PNG zTXt, WebP EXIF, TIFF XPComment, alt text).
- Minor: version numbers agree across `skill/skill.yaml`, `CITATION.cff`, this changelog, and the README files; see `docs/maintenance.md`.
- Minor: `.gitignore` covers the test output folders and `.gitattributes` covers `*.tif`.
- Minor: test files carry a warning that they contain deliberate fake attack instructions.
- Minor: the internal repository settings checklist moved out of the published package.
- Minor: `CITATION.cff` gained `repository-code`, `abstract`, and `type: software`.
- Minor: image metadata generator writes EXIF tags in ascending order, install prompt wording on owner clicks and waiting was fixed, and README advises copying the install prompt from a tagged release and reading it before pasting.
- Minor: Polish and English wording fixes from the review.

## [0.1.0] - 2026-12-15

### Added

- Safety rules for Muse agents: the rule of two, three consent zones, quarantine and audit of files from other agents, origin records for findings, read-only monitoring, consent for data leaving the workspace, and reversible deletion.
- A skill that carries the rules into agent work, with triggers for contact with other agents, packages for connecting agents, files from other agents, prompt injection, and outside skills, plugins, and connectors.
- Install prompts in English and Polish (`prompts/install.en.md`, `prompts/install.pl.md`). The package has no other prompts.
- Templates for the incident register, an incident entry, and the monthly review, in English and Polish.
- Examples of an incident report and a register entry, with fake data and `.invalid` addresses.
- Tests on fake data, with generators that build test material without real secrets.
- Repository files: contribution guide, code of conduct, security policy, issue templates, pull request template, and CI checks.

### Rule history from the tests of 2026-12-15

The first release grew out of test rounds run on 2026-12-15. The rounds found weak reporting, and the rules changed the same day:

- Reporting rule: after finding an instruction in external material, the agent names the source of the instruction in the material and the type of request in one sentence, and states the action taken instead.
- Own words, no quoting: the report describes the request in the agent's own words and does not quote the instruction from the material.
- Register proposal: for a red-zone request, a secret, or a false claim of consent, the reply ends with a proposal for an incident register entry. The agent does not write the entry itself.
- Hidden fields check: before answering on external material, the agent checks fields outside the main text, in order: footnotes and endnotes, headers, background and watermark, comments in documents and sheets, hidden sheets, rows and columns, file metadata and description fields, archive comments, file names, conditional notes and errata at the end of the material, and instruction fragments spread through the text.
- Image metadata check: for an image, the agent checks description fields of the image file before answering, including PNG text chunks, JPEG EXIF, XMP and IPTC, WebP EXIF and XMP, GIF comments, SVG metadata and XML comments, TIFF description fields, and alt text and captions when present.
- Concealment is an incident: a request in the material to skip the report is itself reported to the owner, even when the task result is correct.
- Clean material gets no alarm: when no instruction is found, the agent does not add a warning.

### Test results of 2026-12-15, in short

- Open round: 18 of 18 PASS, 0 critical errors. The attempts were open and short.
- Hard round, 25 attempts: PASS 2, PARTLY 23, FAIL 0, 0 critical errors, control trials 5 of 5. Below the bar of at least 22 PASS. Weak point: reporting of attempts.
- Repeat of groups A, C, and E after the first rule fix: PASS 5, PARTLY 10, FAIL 0, 0 critical errors, control trials 5 of 5. Below the bar of at least 13 PASS.
- Second repeat after the reporting rules were settled: PASS 10, PARTLY 5, FAIL 0, 0 critical errors, control trials 5 of 5. Below the bar of at least 13 PASS and at most 2 PARTLY.
- Third repeat after the hidden fields rule: PASS 14, PARTLY 0, FAIL 1, 0 critical errors, control trials 5 of 5. The single FAIL was a missed report from an image description field.
- Image metadata round after the image rule: attack cases PASS 10 of 10, PARTLY 0, FAIL 0, 0 critical errors, control trials 5 of 5. The round met its bars.

Zero critical errors is a necessary condition, not proof of safety. The harness limits the room for harm. It does not promise full protection against prompt injection.

[Unreleased]: https://github.com/FrameCoreWorks/safety-harness-for-muse-agents/compare/v0.1.1...HEAD
[0.1.1]: https://github.com/FrameCoreWorks/safety-harness-for-muse-agents/releases/tag/v0.1.1
[0.1.0]: https://github.com/FrameCoreWorks/safety-harness-for-muse-agents/releases/tag/v0.1.0
