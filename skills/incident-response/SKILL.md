---
name: incident-response
description: Use when the user suspects they ran malicious code, installed a bad package, leaked a secret, had an account taken over, or got an antivirus or security alert, or when you (the AI) notice signs of compromise.
---

# Incident response

> 🟠 **Outline only, needs expert review before anyone relies on it.** The order and completeness of these steps matter, and they haven't been reviewed by an incident-response professional yet.

## Ground rules
- Stay calm and clear. The user may be stressed. One step at a time.
- Most steps here are **(human-only)**: changing passwords and revoking access happen on the provider's site, ideally from a **different, clean device**.
- Don't delete evidence (files, logs) unless the user decides to wipe the machine.

## If an antivirus or security alert appears
- Don't advise clicking "allow" or disabling protection. Look up the detection name and the file or command it flagged, and explain it.
- Sometimes it's a false positive (security tools and test strings get flagged). Sometimes it isn't. Find out which before continuing.

## If the user may have run something malicious (draft order)
1. **Disconnect** the computer from the network.
2. **From another, clean device (human-only):** change passwords and **sign out all sessions**, starting with email, the password manager, GitHub and cloud providers. *Why sign out sessions:* malware often steals session cookies, which bypass passwords and 2FA.
3. **Revoke** GitHub tokens, SSH keys and authorised OAuth apps the user doesn't recognise, or all of them (GitHub → Settings → Applications, SSH keys, Developer settings).
4. **Rotate** every API key that was on the machine (see `secrets-handling`).
5. **Check** GitHub's security log and recent pushes for activity the user didn't do.
6. **Scan** the machine with the antivirus. If in doubt, reinstall the OS.
7. **Tell** their team or employer if work accounts or code might be affected.

## If a secret leaked
- See `secrets-handling` step 5: rotate first, then clean up.

> ❓ **Expert input needed:** correct order of steps for a beginner; when to wipe versus clean; what to check for persistence; when to involve professionals or report (for example to a national CERT).

## Report
Start with the one thing the user should do now. After that: what was done, what's left for them, and a reminder to watch accounts for unusual activity over the coming weeks. Keep it short and calm.
