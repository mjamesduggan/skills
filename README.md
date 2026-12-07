# skills

Personal [Claude Code](https://docs.claude.com/en/docs/claude-code) skills, each configurable to taste. Free for anyone to use.

| Skill | What it does |
|---|---|
| [docs-audit](docs-audit/README.md) | Before a PR, fixes docs and comments the branch made stale anywhere in the repo, and cuts work-session details and wordiness from what it adds. |
| [pr-review](pr-review/README.md) | Reviews a PR, branch or local changes at a chosen effort level and posts the findings to the PR as Conventional Comments. |

## Install

From the repo root, link each skill folder into `~/.claude/skills/`.

macOS / Linux:

```bash
mkdir -p ~/.claude/skills
for s in docs-audit pr-review; do ln -s "$PWD/$s" ~/.claude/skills/$s; done
```

Windows (Command Prompt; a directory junction needs no admin rights):

```bat
if not exist "%USERPROFILE%\.claude\skills" mkdir "%USERPROFILE%\.claude\skills"
for %s in (docs-audit pr-review) do mklink /J "%USERPROFILE%\.claude\skills\%s" "%CD%\%s"
```

Then start a new Claude Code session. Edits to the skills take effect in the next session without reinstalling.

`pr-review` needs the [GitHub CLI](https://cli.github.com/), signed in with `gh auth login`.
