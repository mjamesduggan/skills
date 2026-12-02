# Repo instructions

This repo holds personal Claude Code skills, one folder per skill.

## Documentation

Each skill keeps its own docs so it stays self-contained.

- The root `README.md` is an entry point only: what the repo is, a table of skills with a one-line description each, and how to install. Keep it short.
- Each skill's detail goes in markdown files inside that skill's folder, starting with `<skill>/README.md`. Link to it from the root README's skills table.
- Don't add a top-level `docs/` folder.

## Keeping docs in sync

- When a change to a skill's behaviour, arguments or defaults affects its `SKILL.md` or `references/`, update that skill's `README.md` in the same change.
- When adding a skill, add its folder with `SKILL.md` and `README.md`, add a row to the root README's skills table, and add it to the install command's list.
- When removing or renaming a skill, update the root README's table and install command to match.
