---
name: uberrca
description: Root-cause analysis for incidents and repeat failures. Use when asked why something happened, for a post-mortem, when the same kind of failure has come back, or when someone doubts that a patch fixes the underlying problem.
---

# Root cause

An incident is explained when you can say what allowed it, not only what
triggered it. Answer three questions, with evidence from logs, state, code, or
tool output rather than inference:

1. What made this failure possible?
2. Why could it happen again?
3. Why did nothing catch it before a person did?

Keep going past the first plausible cause until the answer names something
missing (a rule, a check, a state the system should refuse, a monitor) whose
presence would have prevented every failure of this kind, not only this one.
Stop at the deepest cause you can still act on. "We should not have built it
this way" is too deep; go back up one level and say that a deeper cause exists.

"The model made a bad call" is not a root cause. Name what the agent could not
see, check, or do: the missing context, source, tool, or feedback.

A restart, retry, timeout change, config flip, manual unblock, or green health
check is a mitigation, not a fix. Until the cause is fixed, report the status
as "mitigated, cause not yet fixed".

Choose the fix that removes the whole kind of failure, at the lowest layer that
can enforce it. State, permissions, and side effects belong in code. An agent's
judgment improves through better tools, context, and feedback, not through a
new gate. Avoid one-off special cases, longer timeouts, and sterner prompts
unless you label them temporary.

## Report

- Current status, and any mitigation in place.
- The evidence: times, IDs, commands, files, log lines.
- The trigger, the cause that allowed it, and why it went unnoticed.
- One observation that would prove this explanation wrong, and the result if
  you checked it.
- The fix, and why a patch for this one case would not be enough.
- The test or monitor that would have caught it first.
- Your confidence, and what is still unknown.
- If the project keeps a failure-case registry, exactly one of
  `failure_case_id`, `case_updated`, or `not_applicable_with_reason`.
