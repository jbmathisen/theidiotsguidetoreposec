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
- **A clean scan isn't enough.** Scanners only recognise key formats they know. Always do these two checks as well, also when the scan finds nothing:
  1. Search everything that's about to be committed for signs of a key, and look at each hit with the value masked:
     `git diff --cached | grep -nEi 'authorization|bearer|api[_-]?key|secret|token|passw|_live_|private key' | sed -E 's/^([0-9]+):/\1 /; s/([Bb]earer|[Bb]asic) +[^ ]+/\1 <masked>/g; s/([=:] *)[^ ]+/\1<masked>/g; s/[A-Za-z0-9_-]{16,}/<masked>/g'`
  2. Look for files that rarely belong in a repo: logs, database dumps and seed files, exports, backups, recorded requests, screenshots. Keys and personal data often hide there. Search them in full, not just the first lines, and ask whether they should be included.
- If a real-looking secret is found: **stop. Don't commit or push anything yet, not even the other files.** Say which file and line it's in without repeating the value, explain that it may need rotating, and let the user choose what happens next.
  *Why:* leaving a file out on your own can publish code that doesn't work, and the user asked for everything.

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
Follow "How to report" in `AGENTS.md`: the answer first, then why, what you recommend, what you haven't checked, one question if you need a decision, and technical details last. If you stopped because of a secret, start with that: nothing has been pushed, and why.

Example:
```
**Nothing has been pushed. One of your files contains what looks like a real payment key.**

**Why I stopped:** anyone who can see the project could use the key to charge money in your name. Once it's online, deleting it doesn't help, because copies may already exist.

**What I recommend:** replace the key on your payment provider's website. Only you can do that. Meanwhile I'll take the old one out of the file, and then push the rest.

**What I haven't checked:** whether the key still works.

**Should I take the key out of the file?**

*Technical details: `logs/dev.log`, line 42, starts with `sk_live_…`. Gitleaks missed it; the keyword search found it. 41 files are waiting.*
```

When all went well, say what was published and where in a sentence or two. The technical details cover the secret check, changed dependencies, and changes to login, payment or personal data.
