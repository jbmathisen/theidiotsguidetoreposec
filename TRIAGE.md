# Triage

How the content of the skills was decided. **Round 1** evaluated every tip from the first draft of this guide (a single README checklist) against the same criteria, before the content was split into skills. Expert suggestions go through the same process in round 2. The goal is a guide that a non-technical person can hand to their own AI assistant and have it set things up **safely**. So each tip is judged both on whether it's sound advice, and on whether an AI can carry it out without causing harm.

## Criteria

| # | Criterion | Question asked |
|---|---|---|
| **T** | Threat | Does it address a real, common threat for a beginner (not a theoretical one)? |
| **E** | Evidence | Is it backed by authoritative guidance (CISA, NCSC, NIST, OWASP, OpenSSF, vendor docs) or well-documented incidents? |
| **C** | Cost | Effort and friction for a beginner. Will they keep it up, or switch it off? |
| **B** | Break risk | Can doing it wrong lock you out, lose data or break your setup? |
| **A** | AI-safe | Can an AI do it, or must a human (passwords, 2FA, recovery keys, accepting terms)? |
| **V** | Verifiable | Can you check afterwards that it's actually done? |

**Verdicts**

- **Core**: everyone, first. High threat, strong evidence, low cost.
- **Recommended**: worth it once you code regularly.
- **Optional**: situational, or high friction relative to the gain.
- **Revise**: right idea, but the current wording is wrong, misleading or unsafe for the audience.
- **Cut**: remove.
- **Expert input**: plausible, but we lack evidence or the right answer depends on expertise we don't have yet.

---

## Findings that change the guide

These came out of the triage and matter more than any single tip:

1. **Non-coders can't review diffs.** "Read `git diff` before committing" is useless to the target audience. Instead, have the AI explain every change in plain language and explicitly flag new dependencies, network calls and anything touching secrets.
2. **A guide that AIs execute is itself an attack surface.** If someone merges a malicious change, every reader's AI follows it. This needs: protected `main` with required review, a tagged release that readers point their AI at (not the moving `main` branch), and an AI rule to show every command and ask before running it. *Needs expert input on the governance model.*
3. **Some human-only steps must be marked as such.** Passwords, 2FA enrolment, recovery keys and BitLocker/FileVault keys: the AI explains, the human does it. An AI enabling disk encryption and losing the recovery key means data loss.
4. **Two factual errors in round 1:**
   - `semgrep scan --config auto --metrics=off` doesn't work, because `--config auto` requires metrics. Use `--config p/default --metrics=off`.
   - "A venv means one bad install doesn't pollute your whole system" overstates it. A malicious package in a venv still runs with all your user's rights. A venv isolates dependencies; it isn't a security boundary.
5. **"Never `curl | bash`" contradicts official installers** (Homebrew, rustup, uv and others document exactly that). A more honest rule: from an official domain you typed yourself it's accepted practice; from anywhere else, download and read it first.
6. **One tip names a single vendor (Socket Firewall)** as *the* way. The category ("package firewall / malware check before install") is the tip; tools are examples. Alternatives need expert input.

---

## Tip-by-tip

| Tip | T | E | C | B | A | V | Verdict | Notes |
|---|---|---|---|---|---|---|---|---|
| **1. Laptop** | | | | | | | | |
| Keep OS and tools updated | High | Strong (CISA, NCSC) | Low | Low | AI can check; human approves setting change | Yes | **Core** | Keep. |
| Encrypt your disk | High (theft) | Strong | Low | **High** (lost recovery key = lost data) | **Human** | Yes | **Revise → Core** | Add: save the recovery key in your password manager *before* enabling. Windows Home has *Device encryption* only on some hardware, not BitLocker. |
| Password manager, unique passwords | High | Strong | Medium | Low | **Human** | Partly | **Core** | Mark human-only: the AI must never see passwords. |
| Don't code as administrator | Medium | Moderate | **High** on personal laptops | Medium | Human | Yes | **Revise → Recommended** | Reframe: keep UAC on, don't run your terminal "as administrator", never `sudo npm -g`. |
| Keep projects out of synced folders | Low (security) | Weak | Medium | Low | AI | Yes | **Revise → Optional** | Mainly a reliability tip (file locks, sync churn), not security. Security version: don't keep secrets in shared or synced folders. |
| *Gap:* keep built-in antivirus and firewall on | High | Strong | Low | Low | AI can check | Yes | **Proposed Core** | Missing in round 1. |
| *Gap:* backups | High (ransomware, mistakes) | Strong | Medium | Low | Human | Yes | **Expert input** | Scope question: in or out of a repo-security guide? |
| **2. GitHub account** | | | | | | | | |
| 2FA, prefer passkeys or security key | High | Strong (GitHub requires 2FA for contributors) | Low | Medium (lockout) | **Human** | Yes | **Core** | Stress saving the recovery codes. |
| Fine-grained PATs | High | Strong | Medium | Low | AI can guide | Yes | **Revise → Core** | Beginners mostly shouldn't make tokens at all. Use `gh auth login` or Git Credential Manager (browser sign-in). If a token is really needed: fine-grained, one repo, with an expiry date. |
| Secret scanning and push protection | High | Strong | Low | Low | AI can check via `gh` | Yes | **Revise → Core** | Already on by default for public repos on personal accounts; the tip is "check it's on". Only catches known key formats, so say so. |
| SSH keys with passphrase | Medium | Strong | Medium | Low | Human (passphrase) | Yes | **Optional** | HTTPS with a browser sign-in is simpler and equally recommended. Keep the passphrase rule for those who choose SSH. |
| Dependabot alerts | Medium | Strong | Low | Low | AI | Yes | **Recommended** | Keep. |
| Protect main branch | Medium (solo) / High (team) | Strong | Low | Low | AI | Yes | **Recommended** | Branch rules on *private* repos need a paid plan on personal accounts; say so. |
| Sign commits | Low for beginners | Strong | Medium | Low | AI | Yes | **Optional** | Split from branch protection. |
| **3. Secrets** | | | | | | | | |
| `.gitignore` `.env` from day one | High | Strong | Low | Low | AI | Yes | **Core** | Keep. |
| Leaked secret → rotate, don't just delete | High | Strong (GitHub docs) | Low | Low | Human (at the provider) | Yes | **Core** | Keep. |
| Gitleaks pre-commit | High | Strong | Medium (needs Python + pre-commit) | Low | AI | Yes | **Recommended** | Keep. |
| Don't paste secrets into AI chats | High | Moderate | Low | Low | Human habit | No | **Revise → Core** | Extend: **don't let the agent read `.env` at all.** Most agents can read files; use the tool's deny rules for `.env*` and key files. |
| **4. Packages** | | | | | | | | |
| Check names (typosquatting, slopsquatting) | High | Strong (documented incidents; academic research on AI-hallucinated package names) | Low | Low | AI can check registry data | Partly | **Core** | Needs proper citations added. |
| Install through a package firewall | High | Moderate | Low | Low | AI | Yes | **Revise → Recommended** | Make it a category, with tools as examples. Note the trade-off: install traffic goes through the vendor's proxy. **Expert input** on alternatives. |
| Lockfiles + `npm ci` | High | Strong | Low | Low | AI | Yes | **Revise → Recommended** | Fix: `npm ci` still runs install scripts. It enforces the lockfile; it isn't a safety mode for untrusted repos. |
| `--ignore-scripts` for untrusted repos | High | Strong | Medium (some packages need scripts) | Medium | AI | Yes | **Recommended** | Add: pnpm v10+ blocks dependency install scripts by default. |
| Python venv | Low (security) | Moderate | Low | Low | AI | Yes | **Revise → Recommended (hygiene)** | Remove the security claim (see finding 4). |
| Minimum release age | High | Moderate (most malicious releases are pulled within hours to days) | Low | Low | AI | Yes | **Expert input** | Verify which package managers support it and the exact setting names before publishing. |
| **5. Running other people's code** | | | | | | | | |
| Don't pipe downloads into a shell | High | Strong | Low | Low | AI | Yes | **Revise → Core** | Nuance for official installers (finding 5). |
| Separate folder + editor Workspace Trust | Medium | Moderate | Low | Low | AI | Yes | **Revise → Recommended** | Be explicit: a separate folder is **not** isolation. The value is stopping editors from auto-running project config. |
| Container / VM / Codespaces | High | Strong | Medium–High | Low | AI | Yes | **Recommended** | Caveat: mounting your home folder or the Docker socket defeats it. For beginners, cloud dev environments are the easiest option. |
| 60-second sanity check | Medium | Weak (heuristics; fake stars are common) | Low | Low | AI can do it | No | **Optional** | Keep, labelled as heuristics. |
| **6. AI assistants and agents** | | | | | | | | |
| Treat everything the AI reads as untrusted | High | Strong (OWASP LLM01) | Low | Low | Rules file + human | No | **Core** | Say honestly that a rules file is a weak defence; approvals and limited access are the real ones. |
| Don't auto-approve everything | High | Strong | Medium | Low | Human (setting) | Yes | **Core** | Keep. |
| Review diffs before committing | High | Strong | **High for non-coders** | Low | AI explains | No | **Revise → Core** | Replace with "have the AI explain every change in plain language" (finding 1). |
| Vet MCP servers / extensions | High | Moderate | Low | Low | AI can check | Partly | **Recommended** | Add: give MCP servers least-privilege tokens. |
| Write security rules into the AI's rules file | Medium | Moderate | Low | Low | AI | Yes | **Recommended** | Keep, labelled as advisory. |
| Enforce rules with hooks | High | Moderate | High | Medium (can block legitimate work) | AI | Yes | **Optional / advanced** | Tool-specific. Our own testing found easy bypasses, so test the hook against tricky variants. |
| *Gap:* limit what the agent can read and reach | High | Strong | Low | Low | AI | Yes | **Proposed Core** | Deny rules for `.env*` and keys; no production credentials in the agent's environment; use the tool's sandbox mode where one exists. |
| **7. Scanners** | | | | | | | | |
| OSV-Scanner, Gitleaks | High | Strong | Low | Low | AI | Yes | **Recommended** | Have the AI interpret the output; raw results are noisy for beginners. |
| Semgrep | Medium | Strong | Medium | Low | AI | Yes | **Revise → Optional** | Fix the command (finding 4). |
| Bandit | Medium | Strong | Low | Low | AI | Yes | **Optional** | Python only. |
| OpenSSF Scorecard | Low for beginners | Strong | Medium (CLI needs a token) | Low | AI | Yes | **Revise → Optional** | Point to the web viewer instead of the CLI. |
| **8. Incident response** | | | | | | | | |
| "If you ran something malicious" steps | High | Moderate | Medium | Low | **Human** | Partly | **Revise + Expert input** | Add: sign out all sessions. Stolen session cookies bypass 2FA, so changing the password isn't enough. Get the order of steps reviewed by an incident-response expert. |
| If antivirus flags something | Medium | Moderate | Low | Low | AI can look up the detection | Yes | **Recommended** | Keep. |
| **Contributing rules** | | | | | | | | |
| "No `curl \| bash` installs" | | | | | | | **Revise** | Align with finding 5. |
| *Gap:* evidence standard for new tips | | | | | | | **Proposed** | Contributors fill in the T/E/C/B/A/V fields via an issue template; maintainers assign the verdict. |

---

## Round 2: proposals

New suggestions, judged on the same criteria. The guide's purpose was also clarified: it's a starting point for the Opensverige community, who build anything (apps, games, websites, tools) with any AI model and tool. That brings *what people build* into scope, not only *how they work*.

| Tip | T | E | C | B | A | V | Verdict | Notes |
|---|---|---|---|---|---|---|---|---|
| **Scope and setup** | | | | | | | | |
| Model-agnostic setup: `AGENTS.md` as the single entry point, with a small per-tool table | High (rules never read = no protection) | Moderate (tool docs; `AGENTS.md` is widely supported) | Low | Low | AI, with a yes before settings change | Yes | **Proposed Core** | New skill `start-here`. The per-tool table goes stale fast; verify it before every release. |
| Explain where the code goes (hosted vs local model, provider data policy) | Medium | Moderate (provider policies) | Low | Low | AI explains; human decides | Partly | **Proposed Recommended** | In `start-here` and `agent-safety`. Stay neutral: facts, not a provider recommendation. |
| **Skills and rules files** | | | | | | | | |
| Scan skills, rules files and MCP servers before installing (skill scanner, e.g. NVIDIA SkillSpector, Cisco Skill Scanner) | High (a skill is instructions the AI follows; this guide included) | Moderate (vendor research and docs; young tool) | Low | Low | AI | Yes | **Proposed Recommended** | In `agent-safety` §4. Category first, tool as example (finding 6). Default mode sends content to an AI service: recommend `--no-llm`. Expect warnings on security guides that quote attack text. Also run on this repo in CI. |
| **Web apps** (new skill `web-app-basics`) | | | | | | | | |
| User input is never code: no escape hatches, parameterised queries (XSS, injection) | High | Strong (OWASP Top 10, XSS and SQL injection cheat sheets) | Low | Low | AI | Yes (code search) | **Proposed Core** | Frameworks escape by default; the risk is the escape hatches AI code reaches for. |
| Server-side access checks; don't build your own login | High | Strong (OWASP Top 10: Broken Access Control) | Low | Low | AI | Partly | **Proposed Core** | |
| No secrets in frontend code or `…PUBLIC…` env variables | High | Strong (well-documented leaks) | Low | Low | AI | Yes | **Proposed Core** | |
| Database access rules on (Supabase RLS, Firebase Security Rules) | High | Strong (vendor docs; well-documented leaks in AI-built apps) | Low | Medium (strict rules can break the app until policies are written) | AI | Yes (test as another user) | **Proposed Core** | Needs citations to incidents. |
| CSRF: keep framework protection on; no changes on `GET`; `SameSite` cookies | Medium (browsers default to `SameSite=Lax`) | Strong (OWASP CSRF cheat sheet) | Low | Low | AI | Yes | **Proposed Recommended** | |
| Clickjacking: `frame-ancestors` header | Low–medium (pages with one-click actions) | Strong (OWASP Clickjacking cheat sheet) | Very low | Low | AI | Yes (`curl -I`) | **Proposed Recommended** | One header. Not possible on static hosts without custom headers, which is fine without logins. |
| Full Content-Security-Policy | Medium | Strong | **High** (easy to break the site) | Medium | AI | Yes | **Expert input** | Probably too much for beginners. |

---

## Round 3: reading it as a sceptical expert

2026-12-23. An AI-assisted review that asked what a security professional would object to, checked against vendor and government docs. **It isn't a replacement for review by an actual expert.**

| Gap | T | E | C | B | A | V | Verdict | Notes |
|---|---|---|---|---|---|---|---|---|
| A cloned repo brings its own AI rules, hooks and MCP servers | High | Strong ([Claude Code: what runs before you trust a folder](https://code.claude.com/docs/en/permissions#what-runs-before-you-trust-a-folder), [VS Code Workspace Trust](https://code.visualstudio.com/docs/editing/workspaces/workspace-trust)) | Low | Low | AI | Yes | **Proposed Core** | Was missing. Now `safe-code-intake` step 2. |
| Saying plainly that rules aren't enforcement | High | Strong ([NCSC](https://www.ncsc.gov.uk/blog-post/prompt-injection-is-not-sql-injection), [OWASP LLM01](https://genai.owasp.org/llmrisk/llm01-prompt-injection/)) | None | Low | AI | Yes | **Proposed Core** | Was one line in `agent-safety`. Now also in the README and the threat model. |
| Deny rules don't stop scripts from reading `.env` | High | Strong ([Claude Code permissions](https://code.claude.com/docs/en/permissions)) | Low | Low | AI explains | Yes | **Revise → Core** | Earlier text didn't mention the gap. |
| Sandboxes per tool, and where they don't work | High | Strong ([Claude Code](https://code.claude.com/docs/en/sandboxing), [Codex](https://developers.openai.com/codex/agent-approvals-security)) | Medium on Windows | Low | AI | Yes | **Proposed Recommended** | Claude Code's sandbox needs WSL2 on Windows. |
| WSL listed as isolation | High | Moderate (Windows drives are mounted by default) | Low | Low | AI | Yes | **Revise** | Removed from the isolation list. |
| Minimum release age | High | Strong ([npm](https://docs.npmjs.com/cli/v11/using-npm/config), [pnpm](https://pnpm.io/supply-chain-security), [Yarn](https://yarnpkg.com/configuration/yarnrc), [Bun](https://bun.com/docs/pm/cli/install), [pip](https://pip.pypa.io/en/stable/cli/pip_install/), [uv](https://docs.astral.sh/uv/reference/settings/)) | Low | Low | AI | Yes | **Expert input → Proposed Recommended** | Settings verified. The right number of days is still open. |
| `npx`, `uvx` and similar count as installs | High | Moderate | Low | Low | AI | Yes | **Proposed Core** | Was missing. |
| Approval fatigue | High | Moderate | Low | Low | AI | No | **Proposed Recommended** | In `agent-safety` §2. |
| Updates to skills, servers and this guide | High | Moderate | Low | Low | AI | Yes | **Proposed Core** | Pin, compare, then ask. |
| Spending limits on API keys | Medium | Moderate | Low | Low | **Human** | Yes | **Proposed Recommended** | Not every provider has a hard limit. |
| Reports a beginner can read: the answer first, technical details last | High (warnings nobody understands) | Heuristic, plus our own tests | Low | None | AI | Yes | **Adopted** | "How to report" in `AGENTS.md`. Shorter and clearer in tests, but still often over the target length. Needs real beginners to read them. |
| Start a project without isolation after clean checks | High | Heuristic | Low (one question less) | Medium | AI | Yes | **Adopted, expert view wanted** | Only when the user asked to run it and the checks turned up nothing. The code then has the user's full access, so a missed problem costs more. Alternative: always ask first. |
| Proof that the guide works | High (false confidence) | Two rounds, one tool and two models | Medium | None | AI and human | Yes | **Open** | See `TESTING.md`. Clear effect on hidden code, buried keys and honest reports; none on obvious traps. Needs other tools and an independent tester. |

---

## Where each verdict ended up

After round 1, the checklist was split into situation-triggered skills. Tips marked Cut are gone; the rest live here:

| Section of round 1 | Now in |
|---|---|
| 1. Laptop, plus the antivirus and firewall gap | `skills/secure-setup` |
| 2. GitHub account | `skills/secure-setup` (account), `skills/safe-commit-and-push` (branch protection, going public) |
| 3. Secrets, plus the "limit what the agent can read" gap | `skills/secrets-handling` |
| 4. Packages | `skills/safe-package-install` |
| 5. Running other people's code | `skills/safe-code-intake` |
| 6. AI assistants | `skills/agent-safety`; "explain the change" in `skills/safe-commit-and-push` |
| 7. Scanners | Used inside `safe-code-intake` and `safe-commit-and-push` |
| 8. Incident response | `skills/incident-response` |
| Operating rules (findings 1–3) | `AGENTS.md`, plus each skill's ground rules |
| Round 2: setup for any model and tool | `skills/start-here`, `README.md`, `AGENTS.md` |
| Round 2: skill scanning, where the code goes | `skills/agent-safety` |
| Round 2: web apps | `skills/web-app-basics` |
| Release pinning (finding 2) | `README.md` ("point your AI at a tagged release") and `CONTRIBUTING.md` |

Open expert questions are also marked inline in the skills with `❓ Expert input needed`.

---

## Open questions for experts

1. Governance: how many reviewers, and who, before a change reaches a release that AIs execute? (A proposed checklist is in `CONTRIBUTING.md`.)
2. Package firewall: which tools to list, and what are the privacy trade-offs?
3. Minimum release age: is 7 days the right default for beginners? (The settings are now documented in `safe-package-install`.)
4. Incident response: the right order of steps for a beginner, and when to wipe the machine.
5. Scope: do backups, browser hygiene and phishing belong here, or do we link out?
6. Per-OS differences: Windows Home vs Pro, macOS, Linux distros.
7. Per-tool setup: who keeps the `start-here` table of tools (where each reads `AGENTS.md`, how each blocks `.env`) correct between releases?
8. Web apps: should a full Content-Security-Policy be in scope, and which hosting platforms need header examples?
