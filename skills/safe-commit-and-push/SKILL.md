---
name: safe-commit-and-push
description: Use before committing, pushing, opening a pull request, publishing a package or changing a repository's visibility to public, especially for code written or changed by an AI.
---

# Safe commit and push

Pushing to GitHub publishes. Anything leaked there (keys, private data, broken security) is hard to take back. And when an AI wrote the code, the user may not know what's in it.

## Ground rules
- Explain and ask before pushing or changing visibility. Never handle credentials.

## 1. Explain the change in plain language
*Why:* many users can't read a diff, so "review the diff" is meaningless to them. You have to be their reviewer.
- Before committing, summarise what changed in words a non-coder understands. Explicitly flag:
  - **new dependencies** (and that they went through `safe-package-install`)
  - **new network calls** or external services
  - anything touching **login, permissions, payment or personal data**
  - **removed or weakened checks** (validation, auth, tests)

## 2. Check for secrets
- Run `gitleaks git --staged -v` (or `gitleaks dir -v`) if available, and check that `.gitignore` covers `.env*` and key files. See `secrets-handling`.
- If a real-looking secret is found: **don't commit**, and tell the user it may need rotating.

## 3. Check dependencies when they changed
- If the lockfile changed, run `osv-scanner scan source -r .` if available and summarise the results.

## 4. Before making a repo public
- Scan the **whole history**, not only the latest files (`gitleaks git -v`). Old commits can contain old secrets.
- Check for personal data, internal URLs and customer information.
- Confirm secret scanning and push protection are on.

## 5. Protect the main branch (recommended)
- For repos others contribute to: suggest a rule that requires pull requests and blocks force-pushes. Note that on personal accounts, branch rules for *private* repos need a paid plan.

> ❓ **Expert input needed:** whether to recommend a pre-commit setup (for example pre-commit with gitleaks) for beginners, or whether that's too much friction.

## Report
`Commit check: secrets <clean/found> · deps <unchanged/scanned> · flagged changes <none/list>`
