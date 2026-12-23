# Contributing

Thanks for helping! This guide only works if people who know security shape it. **Beginners are welcome too**: if something confused you, that's a useful report.

## Ways to help

- **Review:** read a skill and tell us what's wrong, missing or impractical. Open an issue, or comment on a PR.
- **Suggest a rule:** use the [suggestion form](https://github.com/jbmathisen/theidiotsguidetoreposec/issues/new/choose). It asks for the same six fields we triage on.
- **Fill a gap:** skills marked 🟡 or 🟠 in the README have sections marked `> ❓ Expert input needed`. Pick one and open a PR.

## What makes a good rule

Every rule is triaged on six questions (details in [`TRIAGE.md`](TRIAGE.md)):

| | Question |
|---|---|
| **Threat** | Does it address a real, common risk for a beginner, not a theoretical one? |
| **Evidence** | Is it backed by authoritative guidance (CISA, NCSC, NIST, OWASP, OpenSSF, official docs) or documented incidents? Link it. |
| **Cost** | How much effort or friction? Will people keep it on, or switch it off? |
| **Break risk** | Can doing it wrong lock someone out, lose data or break their setup? |
| **AI-safe** | Can an AI do it, or must a human (passwords, 2FA, recovery keys, accepting terms)? |
| **Verifiable** | Can you check afterwards that it's done? |

Ground rules:
- **Checkable, not "trust me".** Link the source.
- **Explain the why.** The AI passes the reason on to the user.
- **State the trade-off** if a rule slows people down or can break things.
- **No affiliate links or self-promotion.** If you recommend a tool, say whether free or open-source alternatives exist.
- **Official sources only** for downloads and installers. Remember that people's AIs will follow this.

## Writing for skills

Skills are read by an AI, then explained to a non-expert. So:
- Write instructions **to the AI** ("Check whether…", "Ask the user before…").
- Put the **reason** next to each rule, so the AI can explain it.
- Mark steps only a human may do with **(human-only)**.
- Keep each skill focused on its situation. Cross-reference other skills instead of repeating them.

## Skill scan

Every pull request that touches `skills/` is scanned with NVIDIA's [SkillSpector](https://github.com/NVIDIA/SkillSpector), static analysis only (`--no-llm`). This guide quotes attack text on purpose ("`curl … | sh`", "auto-approve"), so the scanner flags some of its own warnings. Those reviewed false positives are listed in `.skillspector-baseline.json`. Any **new** finding fails the check.

If the check fails on your change:
1. Read the finding in the job summary. If it's a real problem, fix it.
2. If it's the guide warning *against* something, a maintainer regenerates the baseline for that skill and states the reason in the PR. Never regenerate the baseline just to make the check pass without reading the finding.

## License

By contributing, you agree that your contribution is licensed under the [MIT License](LICENSE), like the rest of the project.

## Review and releases

A change here changes what other people's AIs do, so a release is treated like shipping code. **Proposed checklist, still open for expert input:**

- [ ] At least one person with security experience, other than the author, has read every changed skill. Their name (or handle) and the date go in the release notes.
- [ ] No open "Expert input needed" question affects a rule marked Core.
- [ ] The skill scan passes, and every new baseline entry has a stated reason.
- [ ] The scenarios in [`TESTING.md`](TESTING.md) have been run with at least two different AI models, and the results are recorded.
- [ ] Settings and commands have been checked against the tools' current docs.
- [ ] `main` is protected: pull requests and a passing scan are required, and force-pushes are blocked.
- [ ] The release is published with GitHub's immutable releases turned on, so the tag can't be moved afterwards.

- Changes go to `main` through pull requests only.
- Releases (`v1.0`, `v1.1`…) are what people's AIs install. A release needs at least one review from someone with security experience. *The exact rule is still open; see [`TRIAGE.md`](TRIAGE.md).*
