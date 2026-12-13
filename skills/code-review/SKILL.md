---
name: code-review
description: Review a diff, patch, pull request or named code scope for correctness, regressions and missing tests. Use for بازبینی کد or بررسی تغییرات.
---

Establish the intended behavior, comparison base and review scope. Inspect project conventions, changed code, callers and relevant tests. For a patch compare old and new behavior. Identify pre-existing issues separately only when relevant.

Trace realistic inputs across boundaries. Prioritize incorrect results, state loss, compatibility, retries, concurrent updates, cleanup and measurable performance regressions. Validate each suspected defect against surrounding guards and a concrete triggering case. Run focused checks when feasible. Treat speculative concerns as questions.

Lead with findings ordered by impact. For each give a precise location, triggering condition, observed or inferred behavior, consequence and minimal fix or regression check. Consolidate symptoms with a common cause. Keep preferences out of defect severity. If no actionable issues surface, say so and summarize coverage and gaps.

For review-only tasks leave code untouched. When fixes are requested, verify the revised behavior and report residual findings.
