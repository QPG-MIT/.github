# QPG-MIT — guidance for coding agents

This file gives coding agents (Claude Code, Codex, Grok Bot, and others) the org-wide
defaults for QPG-MIT repositories.

- Review pull requests against [`REVIEW.md`](REVIEW.md): correctness, security and privacy,
  spec/intent compliance, and formal invariants; risk tiers exploration, routine, critical.
- Org SDLC practices and metrics: [`docs/ai-native-sdlc.md`](docs/ai-native-sdlc.md).
- Contribution workflow: [`CONTRIBUTING.md`](CONTRIBUTING.md).
- Link the intent or issue a change implements, and report the verification commands and
  results in the pull request.
- Approval comes from someone other than the author, on the current head commit.
- Never commit secrets, credentials, or confidential data.
