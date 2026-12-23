# The Idiot's Guide to Repo Security

**Security skills for your AI assistant, so you don't have to be a security expert to work safely with code, GitHub and AI.** Works with any AI model (Claude, GPT, DeepSeek, Gemini, local models…) and any coding tool.

> 🚧 **Status: draft, looking for expert reviewers.** Don't rely on this yet. If you know security, we'd love your eyes on it: see [Reviewing](#reviewing-this-draft).

---

## What this is

Lots of people now build things with AI coding tools (Claude Code, Cursor, Copilot, Codex and others) without a security background. That's great, but it means installing unknown packages, leaking API keys, or letting an agent run whatever it wants, often without knowing it's risky.

It's built as a starting point for the [Opensverige](https://github.com/opensverige) community, whatever you're building (apps, games, websites, tools), and it's open to anyone.

This repo is a set of **skills**: short instruction files your AI loads automatically when a situation calls for it. You don't need to remember any of it. When you say *"clone this repo"* or *"add this API key"*, the matching skill kicks in and tells your AI to:

- check before it acts,
- explain what's risky in plain language,
- ask you before anything risky or hard to undo,
- leave passwords, 2FA and recovery keys to you.

## What it can and can't do

**It helps with** the everyday mistakes: running a repo nobody looked at, installing a misspelled or poisoned package, pushing an API key, switching off the approval prompts, leaving a database open.

**It can't:**

- **Force your AI to obey.** These are instructions, not a lock. An AI can miss a step or be tricked by text it reads.
- **Tell you that something is safe.** Scanners find known problems. A clean result means nothing known was found.
- **Wall off bad code.** Only real isolation does that, such as a cloud environment or a virtual machine.
- **Stop a skilled attacker who is after you in particular,** or replace a professional review where the stakes are high.

So the guide also gets your AI to set up things that don't depend on it behaving: approval prompts, blocked files, a sandbox, and keys that can't do much damage. The full list of threats, and what is and isn't covered, is in [`THREAT-MODEL.md`](THREAT-MODEL.md).

**Does it work?** We tested two AI models with and without the guide. When we hid snooping code inside an ordinary-looking app, they ran it every time without the guide, and found it every time with it. Obvious traps they spotted anyway. The price is time: checks take longer. It's a good sign, not proof. Results and limits: [`TESTING.md`](TESTING.md).

## The skills

| Skill | Kicks in when… | Status |
|---|---|---|
| [`start-here`](skills/start-here/SKILL.md) | You want to set up your AI (any model, any tool) with these rules and start building | 🟡 Draft |
| [`secure-setup`](skills/secure-setup/SKILL.md) | You ask to set up your laptop or GitHub account safely | 🟡 Draft |
| [`safe-code-intake`](skills/safe-code-intake/SKILL.md) | Cloning, downloading or running someone else's code | 🟢 Ready for review |
| [`safe-package-install`](skills/safe-package-install/SKILL.md) | Adding or updating packages (npm, pip, uv, cargo…) | 🟢 Ready for review |
| [`secrets-handling`](skills/secrets-handling/SKILL.md) | API keys, tokens, `.env` files, anything credential-shaped | 🟢 Ready for review |
| [`safe-commit-and-push`](skills/safe-commit-and-push/SKILL.md) | Committing, pushing, making a repo public | 🟡 Draft |
| [`agent-safety`](skills/agent-safety/SKILL.md) | Adding MCP servers or extensions, changing AI permissions, reading untrusted content | 🟡 Draft |
| [`web-app-basics`](skills/web-app-basics/SKILL.md) | Building anything with users, logins, forms, payments or a database | 🟡 Draft |
| [`incident-response`](skills/incident-response/SKILL.md) | "I think I ran something bad", or an antivirus alert | 🟠 Needs expert input |

🟢 complete, needs review · 🟡 drafted, gaps marked · 🟠 outline only, needs an expert

## How to use it (once it's out of draft)

You won't have to do this by hand. It doesn't matter which AI you use. Ask it:

> *Read `skills/start-here/SKILL.md` from https://github.com/jbmathisen/theidiotsguidetoreposec at release `v1.0`, and follow it with me.*

It will find out which tool and model you use, put the rules where your tool reads them, lock down what the AI can reach, and offer a security check-up of your computer and GitHub account.

- **Coding tools** (terminal agents, AI editors): the rules go into your project as `AGENTS.md` plus the `skills/` folder. Most tools read `AGENTS.md` directly; `start-here` covers the ones that need a pointer.
- **Chat in a browser:** paste [`AGENTS.md`](AGENTS.md) into the chat's custom instructions, and paste a skill into the chat when its situation comes up.

**Always point your AI at a tagged release, not the `main` branch.** Your AI follows these files, so you want a version that has been reviewed, not whatever was merged five minutes ago.

## How the content is decided

Every rule in a skill has been triaged against the same six questions: real threat? good evidence? cost to a beginner? risk of breaking things? can an AI do it safely, or must a human? can you check it's done? See [`TRIAGE.md`](TRIAGE.md) for every verdict and the reasons behind it.

## Reviewing this draft

If you work in security (or have strong opinions about developer safety), we're looking for:

1. **Wrong or outdated advice:** commands that don't work, claims that overstate protection.
2. **Missing threats:** what does a beginner with an AI assistant get hit by that we don't cover?
3. **Bad trade-offs:** rules so annoying people will turn them off, or so weak they're theatre.
4. **The open questions** at the bottom of [`TRIAGE.md`](TRIAGE.md).

Start with [`THREAT-MODEL.md`](THREAT-MODEL.md) if you only have ten minutes. Found something that could harm people who use the guide? Report it privately, see [`SECURITY.md`](SECURITY.md).

How: comment on the files in an issue, open a PR, or use the [suggestion form](https://github.com/jbmathisen/theidiotsguidetoreposec/issues/new/choose). See [`CONTRIBUTING.md`](CONTRIBUTING.md).

## License

Open source under the [MIT License](LICENSE). Use, copy and adapt the skills freely, including in your own or your company's AI setup. Contributions are accepted under the same license.

## Disclaimer

Following these skills lowers your risk. It doesn't remove it, and it isn't a substitute for professional security advice where the stakes are high.

---

*Started by [@jbmathisen](https://github.com/jbmathisen), written by everyone who reviews and contributes.* 🙂
