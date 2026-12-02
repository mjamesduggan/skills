# Posting findings to a GitHub PR

Post all findings as a single review with inline comments, so the author gets one
notification, not one per finding.

1. Build the review JSON in a temp file (scratchpad if available):

```json
{
  "commit_id": "<headRefOid from gh pr view>",
  "event": "COMMENT",
  "body": "Automated review (pr-review, <level>, focus: <categories>): <N> findings.",
  "comments": [
    {
      "path": "src/app.ts",
      "line": 42,
      "side": "RIGHT",
      "body": "**issue (blocking):** `total` is set before the discount is applied, so discounted orders charge full price. Compute it after line 48."
    }
  ]
}
```

   Each comment body is exactly the comment from the printed report (SKILL.md
   section 5): the bold label and decorations, then the short text. Don't expand
   it for GitHub.
   For a multi-line finding add `"start_line"` and `"start_side": "RIGHT"`.
   Use `event: "COMMENT"` — never `APPROVE` or `REQUEST_CHANGES`; that judgement
   belongs to a human.

2. Inline comments only work on lines that appear in the PR diff. For any finding
   whose line isn't in the diff (e.g. a pre-existing issue in an unchanged line, or
   a caller in another file), put it in the review `body` instead, with its
   `file:line`.

3. Send it:

```bash
gh api repos/{owner}/{repo}/pulls/<n>/reviews --method POST --input <file>
```

   (`gh api` fills `{owner}` and `{repo}` from the current repo.)

4. If GitHub rejects it with a 422 about a line, move that comment into the body
   and retry once. Report the review URL from the response (`html_url`).

5. Any other failure (401/403 for missing access, 404, a locked PR, gh missing or
   not signed in) is final: report that the comments could not be posted and why,
   as described in SKILL.md section 6.
