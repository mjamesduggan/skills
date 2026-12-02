# Review levels

Each level's cap limits only `pre_existing`, `suggestion`, and `nit` findings;
every verified `important` finding and every `question` is always reported.

Each level is a superset of the one below it. Higher levels widen the context you
read and lower the confidence bar, which surfaces more real problems but also more
borderline ones — that's the trade-off the user is choosing.

## low
- Read the diff only, plus a few lines of surrounding context where needed.
- Report only problems you're certain of and that clearly matter: crashes, wrong
  results, data loss, security holes.
- No suggestions, nits, or questions.
- Cap: 3.

## medium (default)
- Read every changed file in full, not just the hunks — many bugs are a changed
  line interacting with an unchanged one.
- For each changed function, look at its direct callers (grep for the name) to see
  if the change breaks an assumption they rely on.
- Suggestions and nits only if focus includes `style`.
- Questions only for a likely serious problem you couldn't confirm.
- Cap: 7.

## high
- Everything in medium, plus:
- Trace data across file boundaries: where inputs come from, where outputs go.
- Systematically check edge cases for changed logic: empty / null / zero /
  negative / very large, concurrency or re-entrancy, error paths, partial failure.
- Compare against the PR description: does the code do what it claims?
- Questions for any PLAUSIBLE problem or unclear intent that matters.
- Cap: 12.

## xhigh
- Split the change into areas (by directory or feature) and spawn one reviewer
  subagent per area in parallel. Give each: the diff for its area, the PR
  description, the focus categories, the CLAUDE.md rules, and the high-level
  instructions above. Ask each to return candidates with file, line, claim, and
  failure scenario.
- Then run a separate verification pass (yourself, or a fresh subagent per batch)
  following SKILL.md section 4. Reviewers are biased toward their own findings, so
  the verifier should be someone who didn't produce them.
- Deduplicate findings that point at the same root cause.
- Cap: 20.

## max
- Like xhigh, but per area spawn 2–3 reviewers with different lenses, e.g.:
  - *adversary*: how would I make this code misbehave?
  - *maintainer*: what will break when someone changes this next month?
  - *spec-checker*: does this match the PR description, docs, and types?
- Verify every candidate independently. Report confirmed ones as findings; turn
  ones the verifier couldn't settle into questions.
- Cap: 40.
- Only run when the user explicitly asked for max.
