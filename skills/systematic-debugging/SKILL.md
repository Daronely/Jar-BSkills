---
name: systematic-debugging
description: Diagnose bugs, failing tests, regressions and intermittent failures. Use for ریشه‌یابی باگ، خطای تست or unexpected software behavior.
---

1. Establish expected versus observed behavior. Capture the smallest failing case, exact error, relevant versions and last known good state. Preserve unrelated changes. For intermittent failures record frequency, timing and seed when available.
2. Read the first meaningful failure and trace the bad value upstream. Compare a working path with the failing path. At component boundaries check inputs and outputs with minimal, redacted diagnostics.
3. Rank plausible causes by evidence. Pick a test whose outcomes distinguish them. State the prediction, change one variable, inspect the result and revise. If repeated fixes fail, revisit the shared assumption or contract before patching again.
4. For diagnosis-only requests leave files unchanged. When fixing, establish a failing regression check where feasible, make the smallest causal change, then rerun the original case and related checks. Preserve assertions. Remove temporary diagnostics. Repeat flaky cases under comparable conditions.
5. Report evidence, cause or remaining uncertainty, changes and actual test results. Distinguish mitigation from resolution. If reproduction is blocked, give the most informative next check and identify missing evidence.
