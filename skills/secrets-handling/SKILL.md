---
name: secrets-handling
description: Use whenever a task involves API keys, tokens, passwords, private keys, connection strings, .env files or other credentials, including adding a new service or integration, configuring deployment, or when something that looks like a secret appears in code, chat or output.
---

# Secrets handling

A leaked key can cost money (cloud bills), data or accounts. Bots scan public GitHub for keys within minutes of a push. The user may not recognise a secret when they see one, so you have to.

## Ground rules
- **You never see the secret's value.** Don't ask the user to paste a key into the chat. Don't read, print, `cat` or summarise `.env` files, key files or credential stores.
- If you need to know whether a variable is set, check that it **exists**, not what it contains.

## 1. Set up the project so secrets can't be committed
*Why:* once pushed, a secret stays in Git history forever.
- Before the first commit, make sure `.gitignore` contains at least:
  ```gitignore
  .env
  .env.*
  !.env.example
  *.pem
  *.key
  ```
- Create a `.env.example` with **fake** placeholder values, so the user (and collaborators) know which variables exist.

## 2. Put secrets in the right place
- Code reads secrets from environment variables or a secrets manager, never from hard-coded strings.
- Tell the user how to add the real value **themselves (human-only)**: open `.env` in their editor and paste it there, or use the hosting platform's secrets settings for deployments.
- **Never** put a secret in a command-line argument, URL or query string. Those end up in shell history and logs.

## 3. Keep secrets out of reach of the AI
*Why:* agents read files, and anything an agent reads can leak through prompt injection or logs.
- Suggest the user configure their AI tool to deny reading `.env*`, `*.pem`, `*.key` and similar files, if the tool supports deny rules. Explain why before changing any settings, and ask first.
- Don't give the agent production credentials. Use separate development keys with limited permissions.

## 4. Use the least powerful key that works
- Prefer keys scoped to one project, with only the permissions needed, and an expiry date where possible (for example GitHub fine-grained tokens limited to one repo).
- For GitHub itself, prefer `gh auth login` or Git Credential Manager (browser sign-in) over personal access tokens.

## 5. If you spot a secret
- **In code you're about to commit:** stop, don't commit, tell the user, and move it to `.env`.
- **Already committed or pushed:** tell the user plainly that it must be **rotated** (revoked and regenerated at the provider, human-only), not just deleted. Deleting the file doesn't remove it from history, forks or caches. Rotate first, then clean up.
- **Pasted into the chat:** tell the user it should be treated as exposed and rotated.

## Stop and ask if
- you find a real-looking secret anywhere in code, history, logs or chat
- a task seems to require you to see or handle a secret's value

## Report
Say which secrets the project uses (by variable **name** only), where they're stored, and anything the user must rotate.

> ❓ **Expert input needed:** a beginner-friendly recommendation for secrets managers, and when `.env` stops being good enough.
