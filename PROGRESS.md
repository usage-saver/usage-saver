# Usage Saver: progress

New chat? Read this first. The steady brief comes first; the changing status is at the bottom. Every version's notes are in CHANGELOG.md.

## What it is

A free, shareable Claude plugin that makes people's usage last longer by cutting wasted work, never quality or checks. It's instructions only: the `save-usage` skill (with its coding playbook in `references/`), plus `/handoff` and `/lean`. README.md says what's inside, how to install it and the free cheat sheet.

## Ground rules

- **Free and public domain** (CC0 1.0). No code, no accounts, no tracking: it collects, stores and sends nothing.
- **Nothing personal, and nothing from the owner's other projects.** It's a general version for anyone, so no names, emails, places, other orgs or Claude links anywhere: files, commits, tags or notes. The only public identity is the usage-saver org.
- **Never weaker than it says:** a tip that saves usage must never skip a check or lower quality.
- Plain, warm, short wording.

## Where it lives

- **This repo is the latest source.** Claude's workspace is temporary, so anything worth keeping gets saved here.
- `.claude-plugin/plugin.json` (the plugin's name, version, author, links and license) and `marketplace.json` (so Claude Code can add it as a marketplace).
- `skills/save-usage/SKILL.md` and its `references/`, `skills/handoff/SKILL.md`, `skills/lean/SKILL.md`.
- README.md (the public page), CHANGELOG.md, LICENSE.
- `.github/workflows/tag-new-versions.yml` adds the version tag when a new version reaches main. It reads the version from `plugin.json`.

## How updates work

- **The version is in 7 places** and they must all match: `plugin.json`, `marketplace.json`, the three SKILL.md files, README.md and CHANGELOG.md.
- **Before each release:** every file parses, all 7 versions match, Claude Code's plugin checker passes, a fresh install works, and the privacy scan is clean. A README-only change can lean on the last version's checks, once git diff shows nothing else changed.
- **Every push goes through the toolkit's push-check,** like every other repo. Commits use the account's private GitHub noreply address as the author and keep Claude's default committer, so GitHub shows them as Verified. Check the message (`git log -1 --format=%B`) before pushing.

## Decisions

Why some things are the way they are, so nobody "fixes" them by mistake:
- **Its own GitHub org (usage-saver),** apart from everything else the owner makes, so the plugin stands on its own.
- **The author is the org name** (`usage-saver`, 0.3.5), so the Claude directory lists it as "by usage-saver".
- **No separate download file** (dropped in 0.3.5), so the Claude directory can check every file. A hand upload uses GitHub's zip of the repo. Older versions on GitHub still have the old file.
- **Their own rules win** (0.3.4): someone who already has a usage-saving skill or rules keeps theirs. Usage Saver steps back from anything theirs covers and only fills the gaps, so nothing gets done twice.
- **Reloads after a summary** (0.3.2), since a summary drops the skill's text.
- **Kept in line with the owner's own usage rules, as a general version.** Last brought in line at 0.3.1 (Nov 10, 2026). When those rules change, offer to carry over anything that helps everyone, never anything personal.

## Where things stand (Dec 3, 2026)

- **Live version:** 0.3.6, tagged `v0.3.6`.
- **Tested:** 0.3.5's full checks (CHANGELOG.md), which still stand for 0.3.6 (only the README changed).
- **Claude directory:** submitted in Nov 2026. Whether it's listed isn't confirmed yet.
- The repo is on the monthly app security sweep's list.

## Next up

- Check whether the Claude directory listing went through, and note it here.
