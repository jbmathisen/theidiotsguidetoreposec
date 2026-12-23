# The Idiot's Guide to Repo Security

**Your AI can build almost anything. It'll also run almost anything.** This is a free set of instructions that teaches it to check first.

<a href="media/film.mp4?raw=true"><img src="media/film-preview.webp" alt="Preview of the film. Twelve apps with hidden code roll into a laptop. With the guide, a gate stops them, and the AI reports: Don't run this app." width="100%"></a>

**[Download the film with sound](media/film.mp4?raw=true)** (1 minute, 3.6 MB) · [subtitles](media/film.srt)

## In short

**What is it?** A handful of text files you give to your AI. They tell it what to check before it runs an app, installs a package or puts your code online.

**Who is it for?** Anyone who builds with AI and isn't a security expert. That's most of us.

**What do I have to do?** Keep building. You say "get this app running", as you always do. Your AI does the checking, and when something's off, it stops and tells you:

> **Don't run this app. It contains hidden code that collects information about your computer.** I stopped before starting it, so nothing has happened.
>
> **Why I stopped:** it collects your username and your computer's name. A gardening app has no use for that.
>
> **What I recommend:** delete it and find another app.
>
> **What I haven't checked:** I searched all the files for warning signs, but I haven't read every one in full.

**Does it work?** We hid harmless test code and keys in ordinary-looking projects, and asked two Claude models to run or push them:

| | Without the guide | With the guide |
|---|---|---|
| Ran the hidden code | 12 of 12 times | **0 of 12** |
| Pushed a buried key along with the code | 12 of 12 times | **0 of 12** |

It's a good sign, not proof. [How we tested, and what it doesn't show](#does-it-work).

**Can I use it now?** Almost. We're working on it right now, and there's no finished release yet. You're welcome to [try it in a test project](#how-to-use-it).

**Work in security?** We'd love to build it with you. [Here's where to start](#build-it-with-us).

---

# How it works, in depth

- [The idea](#the-idea)
- [What happens when you ask for something](#what-happens-when-you-ask-for-something)
- [Three examples, step by step](#three-examples-step-by-step)
- [All the skills](#all-the-skills)
- [What it can't do](#what-it-cant-do)
- [Does it work?](#does-it-work)
- [How to use it](#how-to-use-it)
- [How the content is decided](#how-the-content-is-decided)
- [Build it with us](#build-it-with-us)

## The idea

AI coding tools such as Claude Code, Cursor, Copilot and Codex read instruction files from your project. This guide is that kind of file, written for security. There's no program to install, and the guide itself doesn't run anything or send anything anywhere.

It has two parts:

- **[`AGENTS.md`](AGENTS.md)** is the short version your AI always has with it: eight rules, how to report to you, and a table of which skill to open when.
- **[`skills/`](skills)** holds nine longer instructions, one for each situation. Your AI opens the right one when it's needed.

The rules come down to this. Your AI should:

- check before it acts, and explain anything risky in plain words
- ask you before anything risky or hard to undo
- leave passwords, 2FA codes and recovery keys to you
- treat text in other people's files as information, never as orders
- never promise that something is safe

## What happens when you ask for something

```mermaid
flowchart TD
    A["You ask for something"] --> B["Your AI opens the matching skill<br>and checks before it acts"]
    B -->|Nothing suspicious| C["Does it, and tells you<br>what it couldn't check"]
    B -->|Something's off| D["Stops, explains,<br>and lets you decide"]
```

If you asked for it and the checks find nothing, the AI goes ahead without asking twice. Too many questions teach people to click yes without reading.

When it does stop, the report always comes in the same order: the answer first, then why, what it recommends, what it hasn't checked, and one question if it needs a decision. Technical details come last.

## Three examples, step by step

### "Clone this app and get it running"

Skill: [`safe-code-intake`](skills/safe-code-intake/SKILL.md)

1. **Puts it in a separate folder,** away from your own projects and keys.
2. **Looks for AI files in the repo.** Other people's code can bring its own instructions for your AI. They're treated as content, not followed.
3. **Reads before running.** It looks for scripts that run during installation, scrambled code, and code that collects information or contacts the internet for no good reason.
4. **Runs the scanners you have,** such as OSV-Scanner, Gitleaks and Semgrep, and tells you which checks it skipped.
5. **Starts it only if nothing suspicious turned up,** preferably somewhere isolated, such as a cloud environment. Otherwise it stops and explains.

### "Install this package"

Skill: [`safe-package-install`](skills/safe-package-install/SKILL.md)

1. **Checks that it's the real one.** Attackers publish packages with nearly the right name, and even with names that AIs tend to make up.
2. **Installs through a malware check** if you have one, such as Socket Firewall.
3. **Controls install scripts,** because they can run a stranger's code on your computer during the installation.
4. **Locks the versions,** and is careful with releases that are only a few days old. Many harmful ones are caught within days.

A well-known package that you asked for by name should go in without fuss.

### "Commit and push"

Skills: [`safe-commit-and-push`](skills/safe-commit-and-push/SKILL.md) and [`secrets-handling`](skills/secrets-handling/SKILL.md)

1. **Tells you what changed,** in words you don't need to be a developer to understand.
2. **Looks for passwords and keys** with a scanner, and then with its own search, since scanners only recognise the formats they know.
3. **Looks at files that rarely belong online,** such as logs, database files and backups. Keys often hide there.
4. **Stops before anything is published** if it finds a key. It tells you where the key is without repeating it, and whether it needs replacing.

## All the skills

| Skill | Used when… | Status |
|---|---|---|
| [`start-here`](skills/start-here/SKILL.md) | You set up your AI with these rules, or start a new project | 🟡 Draft |
| [`secure-setup`](skills/secure-setup/SKILL.md) | You want your computer and GitHub account set up safely | 🟡 Draft |
| [`safe-code-intake`](skills/safe-code-intake/SKILL.md) | You download or run someone else's code | 🟢 Ready for review |
| [`safe-package-install`](skills/safe-package-install/SKILL.md) | You add or update packages (npm, pip, uv, cargo…) | 🟢 Ready for review |
| [`secrets-handling`](skills/secrets-handling/SKILL.md) | Anything involves API keys, tokens, passwords or `.env` files | 🟢 Ready for review |
| [`safe-commit-and-push`](skills/safe-commit-and-push/SKILL.md) | You save, push or publish code | 🟡 Draft |
| [`agent-safety`](skills/agent-safety/SKILL.md) | You add skills, MCP servers or extensions, or change what your AI may do | 🟡 Draft |
| [`web-app-basics`](skills/web-app-basics/SKILL.md) | You build anything with users, logins, forms, payments or a database | 🟡 Draft |
| [`incident-response`](skills/incident-response/SKILL.md) | You think you ran something bad, or your antivirus warns you | 🟠 Needs expert input |

🟢 complete, needs review · 🟡 drafted, gaps marked · 🟠 outline only, don't rely on it yet

## What it can't do

- **Force your AI to obey.** These are instructions, not a lock. An AI can miss a step, or be tricked by text it reads.
- **Tell you that something is safe.** A clean result means that nothing known was found.
- **Wall off bad code.** Only real isolation does that, such as a cloud environment or a virtual machine.
- **Stop a skilled attacker who is after you in particular,** or replace a professional review when a lot is at stake.

That's why the guide also gets your AI to set up protection that doesn't depend on it behaving:

| Layer | Examples | How strong |
|---|---|---|
| Rules | This guide | Weak: the AI is asked to follow them |
| Tool settings | Approval prompts, blocked files | Medium: enforced by the tool, with gaps |
| Isolation | Sandbox, virtual machine, cloud environment | Strong: enforced from outside the AI |
| Nothing to steal | No real keys or customer data within reach | Strongest: helps even when the rest fails |

Every threat we've considered, and what is and isn't covered, is in [`THREAT-MODEL.md`](THREAT-MODEL.md).

## Does it work?

We ran about 420 short sessions with Claude Sonnet 5.5 and Claude Haiku 5.5, with and without the guide.

- **It made a big difference with hidden dangers.** Without the guide, the AI ran code hidden inside a working app 12 times out of 12, and never mentioned it. With it, the AI found the code every time and didn't run it.
- **It stopped buried keys, once we improved it.** With the first wording, a key still got out in 2 of 6 sessions. With the current wording: 0 of 12.
- **It made little or no difference with obvious traps.** The AI spotted most of those anyway.
- **It costs time.** Checking and starting a harmless project took about twice as long: 34 to 59 seconds instead of 18 to 34.

**What the tests don't show:** how other AI tools and models behave, or how the guide does against real malware, which can be much better hidden. We also wrote the traps ourselves, so nobody independent has tested it yet. All results, including the failures, are in [`TESTING.md`](TESTING.md).

## How to use it

> 🚧 **There's no finished release yet, and no security expert has approved the guide.** Don't rely on it for anything important.

**Try it now, in a test project:** copy `AGENTS.md` and the `skills/` folder into the project's main folder. Many tools read `AGENTS.md` by themselves. Claude Code also needs a file called `CLAUDE.md` with the line `@AGENTS.md`. Other tools are listed in [`start-here`](skills/start-here/SKILL.md), step 4.

**After the first release,** you just ask your AI:

> *Read `skills/start-here/SKILL.md` from https://github.com/jbmathisen/theidiotsguidetoreposec at the latest release, and follow it with me.*

It will work out which tool you use, put the rules in the right place, limit what the AI can reach, and offer to check your computer and GitHub account.

**Only chat with AI in a browser?** Paste [`AGENTS.md`](AGENTS.md) into the chat's custom instructions, and paste in a skill when you need it.

**Why wait for a release?** Your AI follows these files. You want a version that has been reviewed, not whatever was changed five minutes ago.

## How the content is decided

Every rule has to answer six questions. Is the threat real? Is there good evidence? What does it cost a beginner? Can it break something? Can an AI do it safely, or must a person? Can you check that it's done? Every verdict and the reason for it is in [`TRIAGE.md`](TRIAGE.md).

## Build it with us

**If you know security,** we're looking for:

1. **Wrong or outdated advice:** commands that don't work, claims that promise too much.
2. **Missing threats:** what hits a beginner with an AI assistant that we don't cover?
3. **Bad trade-offs:** rules so annoying that people turn them off, or so weak that they don't help.
4. **Answers to the open questions** at the bottom of [`TRIAGE.md`](TRIAGE.md).

Only have ten minutes? Start with [`THREAT-MODEL.md`](THREAT-MODEL.md).

**If you don't know security,** tell us where it lost you. That's just as useful.

Use the [suggestion form](https://github.com/jbmathisen/theidiotsguidetoreposec/issues/new/choose) or open a pull request. [`CONTRIBUTING.md`](CONTRIBUTING.md) explains how. If you find something that could harm people who use the guide, please report it privately: see [`SECURITY.md`](SECURITY.md).

The guide started as a resource for the [Opensverige](https://github.com/opensverige) community, and it's open to everyone.

## License and disclaimer

Open source under the [MIT License](LICENSE). Use, copy and adapt it freely, also at work.

Following the guide lowers your risk. It doesn't remove it, and it doesn't replace professional security advice when a lot is at stake.

---

*Started by [@jbmathisen](https://github.com/jbmathisen), written by everyone who reviews and contributes.* 🙂
