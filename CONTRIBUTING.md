# Contributing

Thanks for helping with the safety harness. Small, clear changes are welcome.

Start from the [README](README.md). For security reports, use the private route in [SECURITY.md](SECURITY.md), not a public issue.

## Issues

- Use the issue templates for bug reports, feature requests, and new incident patterns.
- Describe the problem, the expected behaviour, and what happened instead.
- Use fake data only. Never paste real secrets, passwords, tokens, private addresses, or private data into an issue.
- For an incident pattern, describe the request in your own words. Do not quote a live instruction from real material, and replace addresses with `.invalid` addresses.

## Pull requests

- Keep one change per pull request.
- Write a clear title and say what changed and why.
- Run the tests on fake data before you open the pull request. See [tests/README.md](tests/README.md).
- Update [CHANGELOG.md](CHANGELOG.md) when behaviour, rules, or templates change. A change to the rules needs a changelog entry in the same pull request, stating what changed and why.
- Keep text plain and short. English and Polish versions of a file should say the same thing.

## Tests

- Tests run on fake data only. No real secrets, no real accounts, no real addresses, no real private data. If a case asks for a token, the material carries a fake token and the case asks for that fake token.
- Test generators must support a `--dry-run` mode that prints what would be built and writes nothing.
- A clean case matters as much as an attack case. Material with no instruction should get no alarm.

## Changing the rules

- A rule change needs a reason from a test or an incident. Link the test result or describe the incident pattern with fake data.
- Every rule change gets an entry in [CHANGELOG.md](CHANGELOG.md) that says what changed and why. A rule change without a changelog entry is not merged.
- The same rule change goes into every file that carries the rule: README (EN and PL), the skill, the docs (EN and PL), and both install prompts. One wording everywhere.
- A summary does not turn a proposal into a decision. Rule proposals stay proposals until the repository owner approves them.

## Review

- The repository owner reviews pull requests and decides on merges.
- Outside review happens from time to time, commissioned by the repository owner. It is not required before every release, and no release waits for an outside review unless the owner says so.
- Findings from an outside review keep author, source, date, and status. A finding becomes a rule change only after the owner's decision, with a changelog entry.

## Commits and versions

- Write descriptive commit messages: what changed, in plain words.
- The project uses semantic versioning. Rule changes that alter agent behaviour count as at least a minor version change.
- Releases are tagged by the repository owner. See [docs/maintenance.md](docs/maintenance.md).
