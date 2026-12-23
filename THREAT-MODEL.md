# Threat model

What this guide tries to protect, from what, and where it stops. **Draft, not yet reviewed by a security professional.** If you review one file, make it this one.

## Who it's for

Someone who builds with an AI assistant on their own computer, without a security background. They use public repos and packages, have a GitHub account and a few API keys, and can't judge a code change by reading it.

It isn't written for companies with their own security team, regulated data, or people who are likely to be targeted personally.

## What's worth protecting

1. Accounts and login sessions: email, GitHub, cloud providers
2. API keys and tokens, and the money behind them
3. Personal files and other projects on the same computer
4. The data of people who use what they build

## What we assume

- The computer and the AI tool aren't already compromised.
- The AI follows instructions most of the time, **not every time**.
- The person reads a short, clear question, but not a long one, and not the twentieth in a row.
- The model provider can see everything the AI reads.

## Threats and coverage

"Rule" means the AI is asked to do it. "Enforced" means something other than the AI's good behaviour holds, once it's set up.

| Threat | What the guide does | Rule or enforced | What's left |
|---|---|---|---|
| Malicious code in a cloned repo | Separate folder, read first, scan, run isolated | Rule. Enforced only if it's run in a VM or cloud environment | New malware that scanners don't know. Many people have no isolation set up |
| A repo's own AI files steer the AI | Check them from outside before starting an AI there | Rule, plus the tool's trust prompt | Some modes skip the prompt |
| Prompt injection in web pages, issues and docs | Treat as data, quote and flag it | Rule. Approvals and sandbox limit the damage | **Can't be fully prevented** |
| Fake, misspelled or poisoned packages | Verify the name, block install scripts, wait a few days, package firewall | Partly enforced by the package manager and firewall | A trusted package that turns bad slowly |
| Leaked API keys | `.gitignore`, secret scan, deny rules, small and limited keys | Partly enforced (push protection, deny rules) | Scripts can still read `.env`. Unknown key formats aren't detected |
| The AI does something destructive | Approvals on, explain first | Enforced by the tool while approvals are on | Click fatigue |
| Common holes in AI-built web apps | `web-app-basics` | Rule, plus tests | Business logic mistakes. It isn't a penetration test |
| Stolen account | 2FA, password manager, browser sign-in | Enforced by the provider | Stolen login sessions, phishing |
| **This guide is tampered with** | Tagged releases, pull requests, skill scan, compare before updating | Partly enforced: `main` only takes pull requests with a passing scan, and its history can't be overwritten. **There is no release yet** | A maintainer can still merge without a second reader. An account is taken over, or a reviewer misses something |

## Not covered

- Phishing and other scams, and browser safety in general
- Backups (still an open question)
- Attacks on the AI provider or the model itself
- Phones, home networks and physical access, apart from disk encryption
- Legal duties such as GDPR breach reporting

## How it can make things worse

A fair question to ask of any security advice:

- **False confidence.** A tidy report can feel like a guarantee. That's why every report says what wasn't checked, and the AI is told never to call something safe.
- **A single point of failure.** Many AIs following one repo makes that repo worth attacking. See the release checklist in [`CONTRIBUTING.md`](CONTRIBUTING.md).
- **Friction.** If it's annoying, people turn it off. If a rule bothers you, [tell us](https://github.com/jbmathisen/theidiotsguidetoreposec/issues/new/choose).
- **Crowding out.** Long rules compete with your own instructions for the AI's attention, and smaller models follow them less reliably.
