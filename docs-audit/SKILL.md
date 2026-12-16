---
name: docs-audit
description: Audit a repo's documentation and code comments before a pull request, in three passes - fix anything the branch's changes made stale anywhere in the repo (README, docs, plans, CLAUDE.md, code comments), cut details from the work session that leaked into the branch's added docs and comments and comments that only restate the code, then tighten wordy or dense text in those additions, following the repo's own writing style. Use this before opening or updating a PR, when the user asks to check, audit, tidy or update the docs, asks "are the docs still right?", or types /docs-audit.
argument-hint: "[base-branch] [--only stale,leaks,wording] [--check]"
---

# Docs audit

Docs rot one PR at a time: a file is renamed, a flag changes, a phase finishes, and
the README still says otherwise. And new docs and comments pick up the story of how
the code was written, which means nothing to the next reader. This skill catches
both before the PR goes up, in three passes:

1. **Stale pass, across the whole repo.** Anything the branch made wrong gets
   fixed, wherever it lives, not just in files the branch touched.
2. **Leaks pass, on the branch's own additions.** Docs and comments describe the
   code, not how it got written; anything that leaked in from the work session is
   cut, and so is any comment that only restates what the code already shows.
3. **Wording pass, on the branch's own additions.** What's left is simplified to
   match the repo's writing style.

The leaks pass runs before the wording pass so that text about to be cut isn't
polished first.

## 1. Parse the arguments

| Argument | Meaning | Default |
|---|---|---|
| a branch name | Base to compare against | the default branch (`git symbolic-ref refs/remotes/origin/HEAD`, falling back to `main`) |
| `--only a,b` | Run only these passes: `stale`, `leaks`, `wording` | all three |
| `--check` | Report only; change no files | fixes in place |

## 2. Learn the repo's rules

Read the repo's own instructions before changing anything: `CLAUDE.md` files
(root and nested), `AGENTS.md`, `CONTRIBUTING.md`, and any style guide they point
to. From them, note:

- **Where docs live.** Default set: `README*`, `docs/`, `plans/`, `CLAUDE.md` /
  `AGENTS.md`, `CONTRIBUTING*`, and code comments. Add any other locations the
  repo names.
- **The writing style.** Tone, capitalisation, sentence length, line wrapping,
  what comments should explain. The repo's rules win over general taste. If it has
  none, match the surrounding text and aim for plain, short sentences.
- **The repo's checks.** Lint, syntax checks, dry-run diffs, doc builds. Look in
  the instructions, then `Makefile`, `package.json` scripts, `pyproject.toml`,
  pre-commit config, and CI workflows.

## 3. Work out what the branch changed

Gather the full change: `git diff <base>...HEAD` plus uncommitted changes to
tracked files (`git diff HEAD`). Untracked files aren't part of the branch, so
leave them out, even if they look related.
Use `git diff --name-status -M <base>...HEAD` to see renames and deletions.

The **branch's additions** are the added lines in that diff plus the whole of each
file the branch adds. The leaks and wording passes work only on the docs and comments among
them.

From the diff, list the **facts that changed**, since these are what docs go stale
on:

- files or directories renamed, moved or removed
- commands, scripts, flags, environment variables, config keys or ports added,
  renamed or removed
- version numbers and pinned dependencies
- status: phases or tasks the branch completes, bugs it fixes, features it adds or
  removes, workarounds it makes unnecessary
- names of functions, resources, services or hosts that changed

## 4. Stale pass (whole repo)

For each changed fact, search the whole repo (`git grep` or ripgrep) for the old
value and for prose that describes it. Also look for:

- status markers that are now wrong: "done", "not checked yet", "in progress",
  "broken", phase or milestone headings, checklists
- TODOs and FIXMEs the branch has resolved
- references to things that no longer exist
- version tables, compatibility lists, and example commands or output

Fix each one where it is, even outside the files the branch touched. Keep the
fix minimal: correct the fact and leave the surrounding wording alone.

Leave historical records as they are: changelog entries, release notes,
decision records, dated meeting notes or retrospectives. They describe what was
true at the time. Add to them only if the repo's rules say to.

If you can't tell whether something is stale (for example, a version that might be
deliberate), don't change it; list it in the report as a question.

## 5. Leaks pass (branch additions only)

Docs and comments should describe the code as it is, for someone reading it later
with no knowledge of the session that produced it. The code should speak for
itself: a comment earns its place only where the code is confusing or is a
workaround, and then it explains just that.

Cut anything that leaked in from the work session:

- references to a specific incident, test run or environment ("when the rollout
  hung", "the VM at .201", "on my machine")
- the story of what was tried ("we tried X first", "after debugging this for a
  while", "turns out")
- dates, run IDs, ticket numbers or values that only mattered in one session
- people's names

Then check every added comment for restating the code. Cover the comment and
read what's around it: the file's name and location, the names of the
resources, tasks or variables nearby, and the code itself. If the reader would
learn the same thing without the comment, cut it. Common cases:

- header comments that summarise the file: "checks the kind cluster's
  settings" at the top of `kind.tftest.hcl`, or "a kind cluster for the checks
  that need one" at the top of a scenario's `create.yml`
- restating what's visible: "the provider is mocked" above a `mock_provider`
  block, "stand-ins, never a real token" beside obviously fake values, "how the
  provider finds the API" above a variable whose keys are the endpoint and
  token
- repeating the task name, the variable name or the next line in prose
- repeating what the repo's docs already say, such as a summary of a test
  scenario that `docs/` describes

Header comments are the most common miss, because a one-line summary feels
like helpful orientation. A file's name, location and first lines usually
already say what it is. Keep a header only when it states something the code
can't show: the inputs a shared file expects or the facts it sets, a safety
constraint, or a non-obvious why.

Keep:

- the why behind a non-obvious requirement or constraint
- an upstream quirk or bug the code works around, ideally with a link to the
  upstream issue
- docs whose purpose is tracking state, such as a known-issues file with status
  lines and links. Judge the content, not the presence of a date or link.

Fix by deleting the text, or by rewriting it as the general rule the incident
taught ("retries because the API returns 503 during failover", not "retries
because the API 503'd during Tuesday's failover test"). Don't just soften the
wording.

## 6. Wording pass (branch additions only)

Reread every doc and comment line in the branch's additions that survived the
leaks pass. Simplify anything verbose, dense or repetitive, following the style
from step 2:

- cut filler, hedging and restated context
- split long sentences; prefer the plain word
- comments explain *why*, not what the next line does
- keep the meaning and every fact intact

## 7. What the leaks and wording passes don't touch

- lines the branch didn't add, even if they have the same problems (that's a
  different change)
- text copied from upstream: vendored files, quoted output, licence text, excerpts
  from other projects' docs
- generated files

## 8. Text that is really code

Some text looks like a comment or prose but is processed or shipped, so editing it
changes behaviour. Treat it as code in every pass: change it only when it's
actually wrong, and say so in the report.

- **Templates that substitute inside comments.** For example, envsubst-style
  templates (clusterctl, `envsubst`) replace `${VAR}` everywhere, comments
  included, and Helm or Jinja render `{{ }}` and `{% %}` in comments too. Never add
  a variable reference to a comment in such a file.
- **Embedded file content.** Text inside a manifest or config that becomes a file
  on the target, such as YAML `content: |` blocks, cloud-init `write_files`,
  ConfigMap data, or heredocs in scripts. Editing it changes what's deployed and
  can trigger a rollout or rebuild.
- **Strings the program reads or prints**: help text, error messages, log formats
  that something parses, docstrings used by doc tooling or doctests.

## 9. Verify

After making changes, run the repo's checks from step 2 that are local and
read-only: syntax checks, linters, doc builds, dry-run or diff commands. Never run
anything that applies, deploys or publishes. If a check fails because of an edit,
fix or revert that edit.

## 10. Report

Keep it short. Group by pass:

```
## Docs audit: <branch> vs <base>

### Stale pass
- README.md:42: `make deploy` → `make apply` (target renamed in Makefile)
- docs/setup.md:17: phase 2 marked done (finished in this branch)
- src/net.py:88: removed TODO about retry; retries added in this branch

### Leaks pass
- src/net.py:91: cut the story of the failed first attempt; kept why retries are needed
- docs/backup.md:30: removed the IP and date from one test run

### Wording pass
- docs/backup.md: tightened 6 added lines

### Questions
- deploy/values.yaml:9: image tag is still 1.4; intentional?

### Checks
- ansible-playbook --syntax-check: passed
```

With `--check`, list the same items as proposed changes and edit nothing.

Don't commit, push or open a PR unless the user asks.
