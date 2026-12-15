# Maintenance

Polish version: [pl/maintenance.md](pl/maintenance.md).
Part of the safety harness for Muse agents. See [rules](rules.md) and the [README](../README.md).

## Versioning

The harness uses semantic versioning: MAJOR.MINOR.PATCH.

- MAJOR: a rule change that breaks earlier behavior, for example a new approval zone boundary or a removed rule.
- MINOR: a new rule, a new check, or a new document that adds coverage without breaking earlier behavior.
- PATCH: wording fixes, link fixes, and corrections that do not change what the agent must do.

The version number lives in four places, and all four must show the same number in one release:

- `skill/skill.yaml` (`version` field).
- `CITATION.cff` (`version` field).
- `CHANGELOG.md` (the newest released version heading).
- `README.md` (the version line; `README.pl.md` shows the same number).

Check all four before a release. A release where these numbers differ does not ship.

Review fixes bump the patch number: corrections from an external review that fix wording, links, reporting routes, test descriptions, or other package files without changing what the agent must do land as a patch release. The fixes from the first external review of 0.1.0 land as 0.1.1, including rule completions, because 0.1.x is still before the first public release. After that, a review fix that changes a rule so the agent must act differently follows the MINOR or MAJOR rule above instead.

## Changelog

Every change to the rules gets a changelog entry in the same release. Each entry states:

- What changed.
- The reason: the test result or the incident behind the change. A rule change with no test or incident behind it needs a written reason from the repository owner.
- The version where the change lands.

A summary of a discussion is not a rule change. Findings keep author, source, date, and status (proposal, verified, open, replaced, withdrawn); only a verified change enters the rules. See [quarantine](quarantine.md).

## Releases

- Each release has release notes: version, date, rule changes with reasons, test results, and known gaps marked NOT_RUN.
- Tests run before a release. Tests use fake data only, with no real secrets. Zero critical errors is a necessary condition for a release, not proof of safety. See [tests](../tests/README.md).
- A release with a critical test error does not ship. Fix the rule or the test, run the tests again, and record the result in the release notes.
- Foreign code in the package (skill text, templates, examples) is audited before a release, and the audited version is the pinned version. A change after the audit means a new audit.

## External review

An external review happens from time to time, commissioned by the repository owner. It is not required before every release. Review findings enter the same path as other findings: author, source, date, and status, then a changelog entry when a rule changes because of them.

## Monthly review of the repository

Once a month, together with the [monthly review](monthly-review.md) of standing approvals, connectors, schedules, the incident register, memory entries and the rules file, check the repository itself:

- Rules, skill, templates, examples, and tests still agree with each other.
- Links inside the documentation still resolve.
- NOT_RUN gaps in the [threat model](threat-model.md) are still marked as gaps, or a test now covers them.
- Open incident proposals and open review findings have a status and an owner decision, or stay open on purpose.
- The changelog covers every rule change since the last release.
- The version agrees in `skill/skill.yaml`, `CITATION.cff`, `CHANGELOG.md`, `README.md` and `README.pl.md`.

Report only. Changes to rules, permissions, or schedules need the owner's separate approval; see [approval zones](consent-zones.md).

## Related documents

- [Rules](rules.md)
- [Approval zones](consent-zones.md)
- [Quarantine](quarantine.md)
- [Incident reporting](incident-reporting.md)
- [Instruction detection](instruction-detection.md)
- [Monthly review](monthly-review.md)
- [Threat model](threat-model.md)
- [Skill](../skill/SKILL.md)
- [Tests](../tests/README.md)
- [Incident register template](../templates/incident-register.en.md)
- [Incident report example](../examples/incident-report.en.md)
