# docs-audit

Audits docs and code comments before a pull request, in three passes:

1. **Stale pass:** fixes anything the branch made wrong, anywhere in the repo.
2. **Leaks pass:** cuts details of the work session from the docs and comments the branch adds.
3. **Wording pass:** simplifies what the branch adds.

## Usage

```
/docs-audit [base-branch] [--only stale,leaks,wording] [--check]
```

| Argument | Values | Default |
|---|---|---|
| base-branch | the branch to compare against | the repo's default branch |
| `--only` | any of `stale`, `leaks`, `wording` | all three passes |
| `--check` | report proposed changes without editing | edits in place |

## How it works

- **Follows each repo's own rules.** It reads `CLAUDE.md`, `AGENTS.md`, `CONTRIBUTING.md` and any linked style guide to learn where docs live, the writing style, and which checks to run.
- **Stale pass:** works out what the branch changed (renamed files, commands, flags, versions, status), then searches the whole repo for docs and comments that now say the wrong thing. Historical records such as changelogs are left alone.
- **Leaks pass:** removes incident details, stories of what was tried, one-off values, names, and comments on code that's already clear. The reasons behind workarounds and non-obvious requirements stay, rewritten as the general rule where needed.
- **Wording pass:** tightens what's left.
- **Leaks and wording passes** only touch lines the branch adds. Text copied from upstream and generated files are left alone.
- **Text that is really code** is treated with care: comments in templates that substitute variables, and file content embedded in manifests or configs.
- **Verifies:** reruns the repo's local, read-only checks after editing. It never deploys or applies anything.
- **Reports** what changed in each pass, plus anything it wasn't sure about. It doesn't commit or open a PR.

## Customising

Everything is in [SKILL.md](SKILL.md):

| Section | Controls |
|---|---|
| 2 | Default doc locations and where rules are read from |
| 3–4 | What counts as a changed fact and where stale text is searched for |
| 5 | What counts as a leak, and what's kept |
| 6 | Wording rules applied when the repo has none |
| 7–8 | What the passes leave alone, and text treated as code |
| 10 | Report format |
