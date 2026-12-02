---
name: pr-review
description: Review a GitHub pull request, a branch, a path, or the current uncommitted diff for real bugs at a configurable effort level (low, medium, high, xhigh, max), optionally also checking security, style/cleanup, and test coverage. Posts findings as inline PR comments by default for PR targets (--no-comment to skip), and can apply fixes to the working tree (--fix). Use this whenever the user asks to review a PR, check a pull request, look over a diff or branch before merging, or types /pr-review — even if they just say "can you look at PR 12" or "anything wrong with my changes?".
argument-hint: "[low|medium|high|xhigh|max] [PR#|branch|path] [--focus bugs,security,style,tests] [--no-comment] [--fix] [--max-findings <n|all|default>]"
---

# PR review

A configurable code reviewer. The goal is a short list of findings the author will
actually act on: each one a real problem, located precisely, with a concrete
scenario showing how it goes wrong. A review full of noise trains people to ignore
it, so precision matters more than volume — the level controls how far down the
confidence ladder you're allowed to go.

## 1. Parse the arguments

Arguments arrive in `$ARGUMENTS`, in any order:

| Argument | Meaning | Default |
|---|---|---|
| `low` / `medium` / `high` / `xhigh` / `max` | Effort level (see section 3) | last used, else `medium` |
| a number, `#12`, or a PR URL | GitHub PR target | — |
| a branch name | Review `<default-branch>...<branch>` | — |
| a file or directory path | Review those files' current contents (whole files, not a diff) | — |
| *(no target)* | Review the current branch: uncommitted changes plus commits not on the default branch | — |
| `--focus a,b,...` | Categories: `bugs`, `security`, `style`, `tests`, or `all` | last used, else `bugs` |
| `--comment` / `--no-comment` | Post findings as inline comments on the PR | on for PR targets; ignored for branch, path, and local targets |
| `--fix` | Apply fixes to the working tree after the review | off |
| `--max-findings <n\|all\|default>` | Cap on reported `pre_existing`, `suggestion`, and `nit` findings (`important` findings and `question`s are never capped); `default` resets to the level's cap | last used, else level's cap |

To tell a branch from a path: check `git rev-parse --verify --quiet <arg>` first,
then whether it exists on disk. If it's both or neither, ask.

**Remembered settings.** Level, focus, and max-findings persist between runs in
`~/.claude/pr-review-settings.json` (e.g. `{"level":"high","focus":["bugs","security"],"maxFindings":null}`).
Read it at the start; after parsing, write back any of these the user explicitly
passed. `--max-findings default` stores `null`. This mirrors how people use a
reviewer: they settle on a level and don't want to retype it.

State the resolved settings in one line before starting, e.g.
`Reviewing PR #12 at high · focus: bugs, security · up to 10 findings`.

## 2. Gather the change

PR and comment workflows need the GitHub CLI. If `gh` isn't on PATH, say so and
point to https://cli.github.com/ for installing it, then `gh auth login`; for a branch or local target, carry on with plain git.

- **PR:** `gh pr view <n> --json number,title,body,baseRefName,headRefName,headRefOid,url,files`
  and `gh pr diff <n>`. If the user gave a PR URL, take `owner/repo` from it and
  add `-R owner/repo` to every `gh` command for this PR, including posting;
  otherwise gh uses the current directory's repo and fetches or posts to the
  wrong PR. The PR body tells you intent — a bug relative to what the
  author *meant* to do is the most valuable kind of finding.
- **Branch:** find the default branch (`git symbolic-ref refs/remotes/origin/HEAD`,
  falling back to `main`), then `git diff <default>...<branch>` and
  `git log <default>..<branch> --oneline`.
- **No target:** `git diff <default>...HEAD` plus `git diff HEAD` (uncommitted work).
- **Path:** read the files; there's no diff, so review the code as it stands.

If the diff is empty, say so and stop.

Also read any `CLAUDE.md` files at the repo root and in directories containing
changed files. Treat them as context about what the team intends, not as an
authority: code is never wrong just because it breaks a CLAUDE.md rule, and never
right just because it follows one. Read `references/claude-md.md` for how to
judge code against these rules.

Skip generated and vendored files (lockfiles, `dist/`, minified bundles,
snapshots) unless they're the only thing changed.

## 3. Review at the chosen level

Read `references/levels.md` for what each level does (depth, use of subagents,
confidence bar, default cap). The short version:

| Level | Approach | Default cap (suggestions, nits, pre-existing) |
|---|---|---|
| low | One pass over the diff; only certain, serious problems | 3 |
| medium | Read changed files in full plus direct callers | 7 |
| high | Trace data flow across files; check edge cases systematically | 12 |
| xhigh | Parallel reviewer subagents per area, then a verification pass | 20 |
| max | Several independent reviewers per area with different lenses, then verification | 40 |

Use `max` only when the user explicitly asked for it — it's slow and costly.

For what counts as a finding in each focus category, read `references/focus.md`.

## 4. Verify before reporting

Every candidate finding gets checked once more before it's reported, because a
plausible-sounding false positive costs the author more time than it saves:

1. Re-read the actual code at the cited line (not your memory of the diff).
2. Look for the thing that would make it a non-issue: a guard upstream, a type
   that rules it out, a test that covers it, a comment explaining the choice.
3. Write the concrete failure scenario: specific input or state → wrong result,
   crash, leak, etc. If you can't write one, it isn't a bug — at most a suggestion or nit.
4. Mark it `CONFIRMED` (you traced it end to end) or `PLAUSIBLE` (real-looking
   but depends on something you couldn't verify). A PLAUSIBLE problem becomes a
   `question` (below) rather than an assertion. At `low`, drop PLAUSIBLE
   findings entirely.

Classify each finding:
- `important` — a confirmed problem this change introduces or makes worse
- `question` — something the author needs to answer: a likely problem you
  couldn't confirm, or code whose intent is unclear and matters for correctness
- `pre_existing` — a real problem in touched code that predates this change
- `suggestion` — not a defect, but a concrete change that would clearly improve
  the code
- `nit` — minor and cosmetic: naming, small cleanups

Rank in that order, then by confidence. `important` findings and `question`s are
never capped: report every one that survived verification. The cap applies to
everything else (`pre_existing`, `suggestion`, `nit`), which fills the remaining
slots up to the cap.

## 5. Report

Write every finding as a [Conventional Comment](https://conventionalcomments.org/):

```
<label> [(decorations)]: <subject>

[discussion]
```

The label says what kind of comment it is and the decorations say whether it
blocks merging, so the author can triage at a glance. Map findings like this:

| Finding | Label and decorations |
|---|---|
| `important` | `issue (blocking)` |
| `question` | `question`, decorated `(blocking)` if the answer could reveal a real bug, else `(non-blocking)`; phrase the subject as a direct question |
| `pre_existing` | `issue (non-blocking, pre-existing)` |
| `suggestion` | `suggestion (non-blocking)` |
| `nit` | `nitpick (non-blocking)` |
| Missing test (focus `tests`) | `todo`, decorated `(blocking)` if the untested logic is risky, else `(non-blocking)` |
| Code breaks a CLAUDE.md rule, and the principle behind the rule applies | Label it by the real consequence, as for any other finding; cite the principle, not the rule |
| Code follows a CLAUDE.md rule that goes against standard practice | Label it by the real consequence, add the `claude-md` decoration, and say the rule caused it |

Add the focus area as an extra decoration when it isn't `bugs`, e.g.
`issue (blocking, security)` or `suggestion (non-blocking, style)`.

### Writing the comments

Write each comment the way an experienced colleague would in a quick review: short,
direct, and only what the author needs to act on it.

- **Subject:** one short line naming the problem.
- **Discussion:** one or two sentences at most: why it's wrong (the failure case,
  if it isn't obvious) and the fix, if it isn't obvious. Leave it out entirely
  when the subject says it all.
- State things plainly. No hedging ("it appears that", "this may potentially"),
  no preamble, no praise, no summary of what the code does, no restating the
  line the comment sits on, and no closing offers.
- No labelled sub-sections ("Fails when:", "Suggestion:", "Impact:"). Write it as
  a sentence.
- Use code formatting only for identifiers and short snippets. Include a
  suggested code change only when it's a line or two and clearer than prose.

The verification work in section 4 stays internal. Its result shows up as the
label and decorations, not as explanation in the comment.

Too much:
> **issue (blocking):** Potential issue with total calculation ordering
>
> It appears that the `total` variable is being computed prior to the
> application of the discount. This could potentially lead to a scenario where
> customers are charged the full price. *Fails when:* any order with a discount
> code. *Suggestion:* consider moving the computation after line 48.

About right:
> **issue (blocking):** `total` is set before the discount is applied, so
> discounted orders charge full price. Compute it after line 48.

Always print the findings as text in this format (don't use a `ReportFindings`
tool, since it would replace this format with its own):

```
## PR review: <target> (<level>, focus: <categories>)

1. `src/cart.ts:42`: **issue (blocking):** `total` is set before the discount
   is applied, so discounted orders charge full price. Compute it after line 48.
2. `src/cart.ts:77`: **nitpick (non-blocking):** `tmp` → `lineTotal`.
3. ...

<N> findings reported (<I> important, <Q> questions); <M> more suggestions/nits below the cap (rerun with --max-findings all to see them).
```

If nothing survived verification, say so plainly — "No issues found at medium" is
a useful result, not a failure.

## 6. Optional actions

### Commenting (default for PR targets)
For a PR target, post the findings to the PR unless the user passed
`--no-comment`. Skip posting if there are no findings. The user has chosen to
have findings posted automatically, so post them straight after printing the
report, without asking first. Follow `references/github.md`.

If posting fails for any reason (gh not installed or not signed in, no write
access to the repo, the PR is closed or locked, an API error), don't retry in
other ways or ask the user what to do. The only retries are the two in
`references/github.md`: a comment on a line outside the diff, and a malformed
payload. Say plainly that the findings could not be
posted and why, quoting the key part of the error, and note that the printed
report above has everything. On success, give the review's URL.

### --fix
Apply fixes for the reported findings to the working tree; don't commit or push.
For a PR target, first check the current branch is the PR's head branch
(`git branch --show-current` vs `headRefName`); if not, tell the user to run
`gh pr checkout <n>` and stop rather than editing the wrong branch. Skip any fix
you're unsure about and say which ones you skipped. Finish with `git diff --stat`.
