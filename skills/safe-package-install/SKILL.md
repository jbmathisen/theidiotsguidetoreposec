---
name: safe-package-install
description: Use whenever adding, installing, updating or removing packages or dependencies (npm, pnpm, yarn, bun, pip, uv, poetry, cargo, go, gem), including when the user or another skill asks to run an install command or when a package name was suggested by an AI.
---

# Safe package install

Installing a package runs code written by strangers, often during the install itself. Most supply-chain attacks on developers arrive this way. Apply these steps every time; keep them quiet unless something is off.

## Ground rules
- Explain and ask before anything risky. Never handle credentials. Stop on surprises.
- If this install is for code you just cloned, also follow `safe-code-intake`.

## 1. Check the package is the real one
*Why:* typosquats (`reqeusts` for `requests`) and *slopsquats* (malicious packages registered under names AI models tend to invent) are real attacks.
- For any package that's new to this project, especially one **you** suggested, confirm it exists on the official registry (npmjs.com, pypi.org, crates.io) and is the intended one: name spelled exactly, plausible download count and age, a linked source repo that matches.
- If you can't verify it, or it's very new, has few downloads or recently changed maintainers, tell the user what you found and ask before installing.

## 2. Install through a malware check, if one is set up
*Why:* a package firewall blocks known-malicious packages before they land on disk.
- If the user has a package firewall installed, use it for every install. Example: Socket Firewall, `sfw npm install`, `sfw pip install -r requirements.txt`.
- If not, mention once that one exists, and continue. Don't install one without asking.
- If the firewall blocks a package: **stop**, show the user why, and don't work around it.

> ❓ **Expert input needed:** which package-firewall tools to list besides Socket, and the privacy trade-off of routing installs through a vendor proxy.

## 3. Control install scripts
*Why:* npm `preinstall`/`postinstall` scripts (and Python build steps) run arbitrary code at install time. It's the most common way malicious packages execute.
- For code you don't trust: `npm install --ignore-scripts` first. Then check which packages actually need scripts, and allow only those.
- pnpm v10+ blocks dependency install scripts by default and asks which to allow (`pnpm approve-builds`). Don't approve blindly; check what each one is first.
- *Trade-off:* some legitimate packages (native modules, bundlers) need their scripts. If something breaks after `--ignore-scripts`, say so rather than silently re-enabling them.

## 4. Pin versions with lockfiles
*Why:* lockfiles stop a compromised new release from slipping in on the next install.
- Keep and commit the lockfile (`package-lock.json`, `pnpm-lock.yaml`, `yarn.lock`, `uv.lock`, `poetry.lock`, `Cargo.lock`).
- For an existing project, use `npm ci` (or the equivalent), which installs exactly what the lockfile says.
- **Note:** `npm ci` still runs install scripts. It enforces versions; it isn't a safety mode.

## 5. Don't rush brand-new versions
*Why:* many malicious releases are caught and pulled within hours to days.
- When updating, prefer versions that have been out for a few days unless it's a security fix.

> ❓ **Expert input needed:** which package managers support a minimum release age setting, and the exact setting names.

## 6. Python: use a virtual environment
*Why:* it keeps each project's dependencies apart and makes installs reproducible.
- Use `python -m venv .venv` (or `uv venv`) and make sure `.venv/` is in `.gitignore`.
- **Be accurate with the user:** a venv is **not** a security boundary. A malicious package inside it still runs with all their rights.

## 7. Never run installers piped from the internet without reading them
- `curl … | sh` or `irm … | iex` is acceptable **only** for official installers, from a domain the user can confirm is the project's real site. Anything else: download to a file, show the user what it does, and ask.

## Stop and ask if
- the firewall blocks a package, or a scanner reports a critical or high vulnerability in a direct dependency
- an install script downloads or runs something from the internet
- you can't confirm the package is the intended one

## Report
End with one line per install: `package@version: verified / firewall ok / scripts: none | allowed X`.
