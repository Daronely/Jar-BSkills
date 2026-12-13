---
name: writing-plans
description: Turn a specification or agreed design into a software implementation plan. Use for execution checklists, technical roadmaps, برنامه پیاده‌سازی or تقسیم کار فنی.
---

Write for an engineer joining the project. Match the user's language and format.

1. Define the observable outcome, scope, exclusions and acceptance criteria. Separate decisions from assumptions. Resolve questions from the spec, project instructions and relevant code first. Flag only decisions that affect execution.
2. Identify affected interfaces, consumers, tests and existing conventions. Verify paths and commands against the project. Label proposed paths explicitly. Without a repository, use logical components and behavioral checks.
3. Order small independently verifiable changes by dependency. Start with a thin end-to-end behavior or an experiment resolving the biggest uncertainty. For each checklist item give prerequisites, location, concrete change and verification with expected result. For a bug include a reproducer before the fix. Mark parallel work only if dependencies and edits permit it.
4. Address compatibility, migration order and recovery when state or shared contracts change. Flag irreversible steps. Include final integration checks.
5. Trace each acceptance criterion to a task and check. Remove unrelated work, vague placeholders and dependency cycles. Distinguish expected outcomes from executed tests.

For a plan-only request, deliver the plan without changing product code. If execution was also requested, continue within the authorized scope.
