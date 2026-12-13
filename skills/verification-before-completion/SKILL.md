---
name: verification-before-completion
description: Tie completion claims to observed evidence. Use before reporting implementation, fixes, builds, tests, deployments or artifacts as complete, or when asked to verify work (تأیید قبل از اتمام).
---

1. List the requested deliverables and acceptance criteria. Pair each material claim with a check that could disprove it. Use the project instructions and normal entry points. Match the scope and cost of verification to the task.
2. Verify the final relevant state. Reuse observed results when their revision, environment and inputs still apply. Rerun affected checks after changes. For bug fixes exercise the original failing behavior. For artifacts inspect content and verify delivery at the requested destination. For delegated work inspect the result directly.
3. Read the exit status, coverage and meaningful output. Check for skipped or zero tests, truncated logs and wrong environments. A focused test supports only its scope. A build does not verify deployment. A dry run supports expected behavior only. Avoid external side effects without authorization.
4. If a check fails, investigate within scope, correct the issue and rerun affected checks. When a check is blocked, record the specific blocker, available evidence and remaining gap.
5. Report verified outcomes with concise evidence. Separate failures, partial coverage and unverified items. Say work is complete only when the evidence covers the requested outcome.
