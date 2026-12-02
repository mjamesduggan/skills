# Focus categories

Only report findings in the categories the user selected. A finding that involves
a CLAUDE.md rule (see `claude-md.md`) belongs to the category of its underlying
principle, and is reported only if that category is selected, except that a
CLAUDE.md rule leading to a security or correctness problem is always reported.

## bugs (default)
Code that does the wrong thing: logic errors, off-by-one, wrong conditions,
unhandled null/undefined, missing error handling that leads to a crash or silent
data loss, race conditions, resource leaks, broken API contracts, changed
behaviour that callers depend on, mismatches between the code and the PR's stated
intent.

Not bugs: style, naming, "could be cleaner", hypothetical issues with no
realistic trigger.

## security
Injection (SQL, shell, path, template), missing authn/authz checks, secrets or
tokens committed or logged, unsafe deserialization, SSRF, XSS, insecure defaults
(disabled TLS verification, permissive CORS), weak crypto, trusting client input
for security decisions, unsafe file permissions.

Each one needs a realistic attacker path: who controls the input, and how it
reaches the sink. "This could be dangerous" without a path is not a finding.

## style
Simplification and readability: duplicated logic that already exists elsewhere in
the codebase (name the existing helper), dead code, needlessly complex control
flow, misleading names, inconsistency with the surrounding code's conventions.
These are `suggestion` when there's a concrete improvement to make (e.g. reuse
an existing helper), otherwise `nit`. Don't flag pure formatting a formatter would fix.

## tests
Changed or added logic with no test exercising it, especially branches and error
paths; tests that were weakened or deleted; tests that can't fail (asserting on a
mock's own return value, missing awaits). Name the specific case that's untested
and suggest the test briefly. Severity `important` if the untested logic is risky,
otherwise `suggestion`.
