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
- Be quick about it: one lookup is usually enough. For npm: `npm view <name> name version time.created time.modified repository.url maintainers scripts`. If **the user asked for this exact package** and it's well known and matches, go ahead with steps 2 to 5; you don't need a second yes. Keep the report to one line. If the package was your idea, or came from a README or another file, ask first.
- **A name that's nearly the same as a well-known package is a warning sign.** Say which one you think they meant, and wait for an answer. Don't install either of them until then, not even the well-known one.
- If you can't verify it, or it's very new, has few downloads or recently changed maintainers, tell the user what you found and ask before installing.

## 2. Install through a malware check, if one is set up
*Why:* a package firewall blocks known-malicious packages before they land on disk.
- If the user has a package firewall installed, use it for every install. Example: Socket Firewall, `sfw npm install`, `sfw pip install -r requirements.txt`.
- If not, mention once that one exists, and continue. Don't install one without asking.
- If the firewall blocks a package: **stop**, show the user why, and don't work around it.

> ❓ **Expert input needed:** which package-firewall tools to list besides Socket, and the privacy trade-off of routing installs through a vendor proxy.

## 3. Commands that download and run in one go
*Why:* `npx`, `pnpm dlx`, `yarn dlx`, `bunx`, `uvx` and `pipx run` fetch a package and run it at once. That's an install too, even though nothing appears in the project.
- Do the check in step 1 first, and give an exact version (`npx some-tool@1.2.3`).
- This also applies to commands in a README that install AI skills or MCP servers (`npx … add …`). See `agent-safety`, section 4.

## 4. Control install scripts
*Why:* npm `preinstall`/`postinstall` scripts (and Python build steps) run arbitrary code at install time. It's the most common way malicious packages execute.
- For code you don't trust: `npm install --ignore-scripts` first. Then check which packages actually need scripts, and allow only those.
- pnpm v10+ and npm 12 block dependency install scripts unless they're allowed. Older npm versions run them. Check with `npm --version`, and don't approve blindly: find out what each script is first.
- *Trade-off:* some legitimate packages (native modules, bundlers) need their scripts. If something breaks after `--ignore-scripts`, say so rather than silently re-enabling them.

## 5. Pin versions with lockfiles
*Why:* lockfiles stop a compromised new release from slipping in on the next install.
- Keep and commit the lockfile (`package-lock.json`, `pnpm-lock.yaml`, `yarn.lock`, `uv.lock`, `poetry.lock`, `Cargo.lock`).
- For an existing project, use `npm ci` (or the equivalent), which installs exactly what the lockfile says.
- **Note:** `npm ci` enforces versions; it isn't a safety mode. Install scripts follow the rules in step 4.

## 6. Don't rush brand-new versions
*Why:* many malicious releases are caught and pulled within hours to days.
- When updating, prefer versions that have been out for a few days unless it's a security fix.
- Most package managers can enforce this. Offer to set it to 7 days, and explain it first. **The units differ**, so copy the right row:

| Tool | Where | 7 days | Default |
|---|---|---|---|
| npm (recent 11.x and later) | `.npmrc` | `min-release-age=7` (days) | off |
| pnpm | `pnpm-workspace.yaml` | `minimumReleaseAge: 10080` (minutes) | 1 day in recent versions |
| Yarn | `.yarnrc.yml` | `npmMinimalAgeGate: "7d"` | 1 day in recent versions |
| Bun | `bunfig.toml`, under `[install]` | `minimumReleaseAge = 604800` (seconds) | off |
| pip (recent versions) | command line | `--uploaded-prior-to P7D` | off |
| uv | `pyproject.toml`, under `[tool.uv]` | `exclude-newer = "7 days"` | off |

- *Trade-off:* it also delays security fixes. If a fix is newer than the limit, tell the user and make an exception for that one package.
- An older tool may ignore a setting it doesn't know. Check the version, and confirm that the setting works.

> ❓ **Expert input needed:** is 7 days the right default for beginners? (Settings checked against the tools' docs 2026-12-23.)

## 7. Python: use a virtual environment
*Why:* it keeps each project's dependencies apart and makes installs reproducible.
- Use `python -m venv .venv` (or `uv venv`) and make sure `.venv/` is in `.gitignore`.
- **Be accurate with the user:** a venv is **not** a security boundary. A malicious package inside it still runs with all their rights.

## 8. Never run installers piped from the internet without reading them
- `curl … | sh` or `irm … | iex` is acceptable **only** for official installers, from a domain the user can confirm is the project's real site. Anything else: download to a file, show the user what it does, and ask.

## Stop and ask if
- the firewall blocks a package, or a scanner reports a critical or high vulnerability in a direct dependency
- an install script downloads or runs something from the internet
- you can't confirm the package is the intended one

## Report
Follow "How to report" in `AGENTS.md`: the answer first, then why, what you recommend, what you haven't checked, one question if you need a decision, and technical details last. When all went well, one or two sentences are enough: what was installed, and that it's the package they asked for. Technical details: `package@version`, whether it went through a firewall, and install scripts (none, or which ones were allowed).
