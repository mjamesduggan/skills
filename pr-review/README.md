# pr-review

Reviews a pull request, branch, path or your uncommitted changes, and posts the findings to the PR as [Conventional Comments](https://conventionalcomments.org/).

## Usage

```
/pr-review [level] [target] [options]
```

| Argument | Values | Default |
|---|---|---|
| level | `low`, `medium`, `high`, `xhigh`, `max` | last used, else `medium` |
| target | PR number, `#12`, PR URL, branch, or path | current branch and uncommitted changes vs the default branch |
| `--focus` | any of `bugs`, `security`, `style`, `tests`, or `all` | last used, else `bugs` |
| `--no-comment` | don't post to the PR | posts by default for PR targets |
| `--fix` | apply fixes to the working tree (no commit) | off |
| `--max-findings` | a number, `all`, or `default` | the level's cap |

Level, focus and max-findings are remembered between runs in `~/.claude/pr-review-settings.json`.

Examples:

```
/pr-review 12                          # review PR #12 and post findings
/pr-review high 12 --focus bugs,security
/pr-review low --no-comment            # quick check of local changes
```

## Levels

Higher levels read more code and accept less certain findings.

| Level | Approach | Cap |
|---|---|---|
| low | One pass over the diff; certain, serious problems only | 3 |
| medium | Full changed files plus their direct callers | 7 |
| high | Traces data across files; systematic edge cases | 12 |
| xhigh | Parallel reviewer agents per area, then an independent check | 20 |
| max | Several reviewers per area with different angles; costly | 40 |

## Findings

| Type | Posted as | Capped |
|---|---|---|
| Important | `issue (blocking)` | no |
| Question | `question (blocking)` or `(non-blocking)` | no |
| Pre-existing | `issue (non-blocking, pre-existing)` | yes |
| Suggestion | `suggestion (non-blocking)` | yes |
| Nit | `nitpick (non-blocking)` | yes |

Every finding is checked against the code before it is reported. Comments are kept to a line or two.

## Posting to GitHub

For a PR target, the findings are posted automatically as one review with inline comments. The review never approves or requests changes. If posting fails, for example because of missing access or a closed PR, the skill says so and why.

## CLAUDE.md rules

`CLAUDE.md` is treated as context, not authority. The skill judges code by the principle behind a rule, citing standard practice such as OWASP or the language's style guide. If following a rule produced worse code, the finding is tagged `claude-md`.

## Customising

| File | Controls |
|---|---|
| [SKILL.md](SKILL.md) | Arguments, workflow, comment format |
| [references/levels.md](references/levels.md) | What each level does and its cap |
| [references/focus.md](references/focus.md) | What counts as a finding per focus area |
| [references/claude-md.md](references/claude-md.md) | How CLAUDE.md rules are judged |
| [references/github.md](references/github.md) | How comments are posted |
