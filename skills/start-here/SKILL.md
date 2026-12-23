---
name: start-here
description: Use when the user wants to start building with AI, set up their AI assistant or coding tool with these security rules, install or update this guide's skills, or start a new project from this guide. Works with any AI model (Claude, GPT, DeepSeek, Gemini, Qwen, Llama, local models) and any coding tool.
---

# Start here

The fast track: get the user's AI set up with these rules, then into building. Works with any model and any tool. Go **one step at a time**: check, explain, ask, then act.

## Ground rules
- Explain and ask before anything risky. Never handle credentials. Stop on surprises.
- Don't push the user towards a particular AI provider or tool. The rules work with whichever one they use.

## 1. Model and tool are two different things
*Why:* the rules are loaded by the **tool**, not the model. Getting this wrong means the rules are never read.
- The **model** is the AI that writes the answers: Claude, GPT, DeepSeek, Gemini, Qwen, Llama, or a local model.
- The **tool** is the program that reads files and runs commands: a coding agent in the terminal, an editor with AI built in, or a chat window in the browser. Many tools can run many models.
- Ask the user which tool and which model they use, if you can't tell. Explain the difference in one sentence if they're unsure.
- Be honest: these rules are written in plain English and any capable model can follow them, but smaller and local models follow long instructions less reliably. The settings in step 5 (approvals, deny rules) protect them whatever the model does.

## 2. Know where the code goes
*Why:* everything the AI reads (code, files, error messages) is sent to whoever runs the model.
- **Hosted model** (a provider's website, app or API): the provider receives what the AI reads. Help the user check the provider's data policy: is data kept, used for training, and in which country is it stored? Settings to opt out of training often exist but are off by default.
- **Local model** (for example through Ollama or LM Studio): the code stays on the user's computer, at the cost of a weaker model.
- Whatever the choice: secrets never go to any model. See `secrets-handling`.
- This is the user's decision. Give them the facts; don't decide for them.

## 3. Get the rules from the right place
*Why:* your AI follows these files. A tampered copy is an attack on the user.
- The only official source is `https://github.com/jbmathisen/theidiotsguidetoreposec`. Look-alike copies and forks exist for popular repos. Check the owner and name letter by letter.
- Use a **tagged release**, not `main`:
  ```
  git clone --depth 1 --branch <release-tag> https://github.com/jbmathisen/theidiotsguidetoreposec.git
  ```
  Ask the user which release, or look up the latest one on the repo's Releases page.
- **If there is no release yet, stop.** Tell the user the guide is still a draft and hasn't been approved for use. Offer to read it with them instead.
- **Recommended:** scan the skills before trusting them, as you would any skill (see `agent-safety`, section 4).

## 4. Put the rules where the tool reads them
For a project: copy `AGENTS.md` and the `skills/` folder into the project's root folder. `AGENTS.md` tells the AI which skill to read in which situation, so it works even in tools that don't load skills automatically. Then connect it to the tool:

| Tool | How it picks up `AGENTS.md` | Block reading of `.env` and keys |
|---|---|---|
| OpenAI Codex CLI | Reads `AGENTS.md` automatically | Keep the default sandbox and approval mode |
| Cursor | Reads `AGENTS.md`; also `.cursor/rules/` | `.cursorignore` |
| Claude Code | Add a `CLAUDE.md` containing the line `@AGENTS.md`; skills can also go in `.claude/skills/` | `permissions.deny` in `.claude/settings.json`, for example `Read(./.env)` and `Read(./.env.*)` |
| GitHub Copilot | Add `.github/copilot-instructions.md` saying "Follow the rules in AGENTS.md" | Content exclusion (paid plans only) |
| Gemini CLI | Set the context file name to `AGENTS.md` in its settings, or add a `GEMINI.md` that points to it | Check the tool's docs |
| Aider | `read: AGENTS.md` in `.aider.conf.yml` | `.aiderignore` |
| OpenCode | Reads `AGENTS.md` automatically | Check the tool's docs |
| Any other tool | Check its docs for "rules", "instructions" or `AGENTS.md` support | Check its docs for "ignore" or "deny" |
| Chat in a browser | Paste `AGENTS.md` into the custom instructions, project instructions or system prompt. Paste a skill file into the chat when its situation comes up. | The chat can't read files. Only paste in what you would be fine with the provider keeping |

- Don't change the user's tool settings without explaining what the setting does and getting a yes.
- **Chat-only users:** the AI can't run anything, so the risk moves to the user copying commands into a terminal. Tell them to paste commands back into the chat and ask "what does this do?" before running any they don't understand.

> ❓ **Expert input needed:** verify each row against the tool's current docs before every release. File names and settings change often.

## 5. Keep the AI on a short leash
*Why:* this protects the user even when the model ignores the rules.
- Approvals stay on: the tool asks before running commands, installing, pushing or deleting. See `agent-safety`.
- The AI can't read `.env` files or keys (the right-hand column above). See `secrets-handling`.
- If the tool has a sandbox mode, use it. `agent-safety`, section 3, says where it works. On Windows, check this first: some sandboxes need WSL2.
- Tell the user the honest version: the rules make mistakes less likely, the settings stop some of them, and only isolation and keeping real keys away limit the damage when both fail.
- **Guard the rules themselves.** Commit `AGENTS.md` and `skills/` to Git, and tell the user whenever something changes them. A rules file that changes by itself is a warning sign.

## 6. Updating the rules
*Why:* an update replaces the instructions the AI follows, so it deserves the same care as the first install.
- Only move from one tagged release to another. Never update automatically.
- Before switching, compare the two versions and explain in plain language what the AI will now do differently. Wait for a yes.

## 7. New project: start safe
- Before the first commit, create the `.gitignore` and `.env.example` from `secrets-handling`, section 1.
- If the project will have users, logins, forms or a database, `web-app-basics` applies from the first line of code.

## 8. Check the computer and accounts
- Offer to run `secure-setup` now. It takes the longest, but it covers what the rules can't (updates, disk encryption, 2FA).

## Stop and ask if
- the rules come from anywhere other than the official repo, or from `main` instead of a release
- a scan of the skills reports findings you can't explain
- the user wants approvals off on their main computer

## Report
Follow "How to report" in `AGENTS.md`: the answer first, then why, what you recommend, what you haven't checked, one question if you need a decision, and technical details last. Start with whether the rules are in place, then what the user still has to do.

Technical details:
```
Setup: <tool> with <model> (hosted by <provider> / local)
- Rules: <release tag>, from <source>, scanned: <yes/no, result>
- Loaded via: <file or setting>
- Approvals: <on/off> · .env and keys blocked: <yes/no, how>
```
