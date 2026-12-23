---
name: secure-setup
description: Use when the user asks to set up, harden, secure or check their computer, GitHub account or development environment, or wants a security check-up before starting to code with AI.
---

# Secure setup

A one-time walkthrough that brings a beginner's laptop and GitHub account to a sensible baseline. Go **one step at a time**: check the current state, explain, ask, then act or hand over to the user.

## Ground rules
- Detect the OS first (Windows Home or Pro, macOS, Linux) and adapt.
- Steps marked **(human-only)** are explained by you and done by the user. Never ask for or see passwords, codes or keys.
- Check before changing. Skip what's already done, and say so.
- Never weaken an existing setting.

## Core: do these first

### 1. System updates
*Why:* most attacks use holes that are already patched.
- Check that automatic OS updates are on, and offer to update Git, Node, Python and the editor (for example `winget upgrade` on Windows, `brew upgrade` on macOS). Ask before upgrading anything.

### 2. Antivirus and firewall on
*Why:* the built-in protection is good and free. The common failure is having it switched off.
- Check status (Windows: Defender and the firewall; macOS: the firewall setting). If either is off, explain and help the user turn it on.

### 3. Disk encryption (human-only to enable)
*Why:* a stolen laptop with an unencrypted disk is a stolen copy of every key and repo on it.
- Check status: BitLocker / *Device encryption* on Windows (Windows Home only has Device encryption, on supported hardware), FileVault on macOS, LUKS on Linux.
- **Before the user enables it:** they must save the recovery key in their password manager or another safe place. **Without it, a hardware change or forgotten password can mean all data is lost.** Don't continue until they confirm it's saved.

### 4. Password manager (human-only)
*Why:* reused passwords are how one breach becomes many.
- Ask whether they use one. If not, explain why it matters and point to a reputable one. They set it up themselves.

### 5. GitHub: two-factor authentication (human-only)
*Why:* your GitHub account can change all your code.
- Check with `gh api user` whether you can, or ask the user. Recommend passkeys or a security key over SMS. Remind them to save the recovery codes.

### 6. GitHub: sign in without tokens
*Why:* personal access tokens are easy to leak and often too powerful.
- Prefer `gh auth login` or Git Credential Manager (browser sign-in). If a token is really needed, it should be fine-grained, one repo, with an expiry date. See `secrets-handling`.

### 7. AI assistant permissions
*Why:* an agent that may run any command without asking can be turned against you by a prompt injection.
- Check that the AI tool asks before running shell commands, installing packages, pushing or deleting. See `agent-safety`.

## Recommended

- **Don't run the terminal as administrator.** Keep UAC on (Windows), and avoid `sudo` for package installs.
- **Secret scanning and push protection** on the user's repos. It's on by default for public repos on personal accounts; check it. Only known key formats are caught.
- **Dependabot alerts** on their repos.
- **Install a package firewall and the basic scanners**, with the user's agreement. See `safe-package-install` and `safe-code-intake`.

## Optional
- SSH keys for Git, with a passphrase (human-only). HTTPS with a browser sign-in is simpler and equally fine.
- Commit signing.
- Keep code folders out of cloud-synced folders (OneDrive, Dropbox, iCloud). That's mainly about reliability; for security, the point is that secrets never go in shared folders.

> ❓ **Expert input needed:** whether backups, browser hygiene and phishing awareness belong in this skill or should be linked out; per-OS details for Linux.

## Report
Start with what the user still has to do, most important first. After that, a checklist of every step: ✅ already done · 🔧 done now · 👤 user must do · ⏭️ skipped (why).
