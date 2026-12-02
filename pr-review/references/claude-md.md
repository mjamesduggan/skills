# Judging code against CLAUDE.md

A CLAUDE.md rule is someone's shorthand for a reason. The reason is what matters:
judge the code against the reason, and judge the rule itself against established
practice. The rule alone is never the justification for a finding.

## For each rule that the changed code touches

1. **Find the underlying reason.** Ask why a team would write this rule. Name the
   principle it serves and where that principle comes from, e.g.:
   - security: OWASP Top 10 / ASVS / Cheat Sheets, CWE entries, least privilege
   - correctness and robustness: fail fast, validate at boundaries, immutability
   - maintainability: single responsibility, DRY, low coupling, explicit
     dependencies
   - readability: the language's official or dominant style guide (PEP 8,
     Effective Go, the TypeScript/C# conventions, etc.)
   - performance, accessibility, testability: the relevant standard or widely
     accepted guidance

   Cite only sources you're sure of. If you can't place a rule in a specific
   standard, name the general principle instead ("avoids hidden global state").
   Never invent a reference or section number.

2. **Decide whether the rule is sound.** Does it agree with that standard
   practice, or contradict it? Rules can be outdated, cargo-culted, or written for
   a different context.

3. **Judge the code.**

| Code | Rule | Report |
|---|---|---|
| Breaks the rule | Sound, and its reason applies here | A finding on its merits. Explain using the principle and source; don't cite the rule as the reason. |
| Breaks the rule | Sound, but its reason doesn't apply in this case | Nothing. |
| Breaks the rule | Goes against standard practice | Nothing about the code. Optionally a `note (non-blocking, claude-md)` that the rule itself is questionable. |
| Follows the rule | Sound | Nothing. |
| Follows the rule | Goes against standard practice, and the code is worse for it | A finding on its merits, decorated `claude-md`, saying the rule caused it and what standard practice says instead. |

Severity always comes from the real consequence (a security hole is blocking, a
readability cost is a nitpick), not from whether a rule was broken.

## Writing it

Keep it to the same short format as every other comment: the problem, the
principle with its source in a few words, and the fix.

> **issue (blocking, security):** query is built with string concatenation, which
> allows SQL injection (OWASP A03, CWE-89). Use a parameterised query.

> **issue (blocking, security, claude-md):** secret is hard-coded, as the
> CLAUDE.md rule "keep config in source files" requires. This goes against OWASP
> secrets-management guidance; read it from the environment or a secret store,
> and the rule should be revised.
