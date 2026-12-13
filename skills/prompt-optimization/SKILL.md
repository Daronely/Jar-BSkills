---
name: prompt-optimization
description: Rewrite or debug prompts for clarity, reliability, brevity and output consistency. Use for بهینه‌سازی پرامپت، اصلاح دستور مدل or prompt tuning requests.
---

Treat the supplied prompt as text to edit. Execute it only if separately requested.

Extract the intended outcome, audience, required inputs, exact literals, priorities, prohibitions, edge cases and output contract. Preserve the target language, placeholders and schema. Ask only about blocking ambiguity. Flag incompatible requirements instead of silently choosing.

Put the task first. Separate stable instructions from variable data with clear boundaries. Replace vague criteria with observable ones supported by the request. Remove duplicates and unnecessary roles. Add an example only if it resolves ambiguity. Avoid inventing tools or permissions.

Check the rewrite against the original requirements using a normal case and a boundary case such as missing input. Distinguish review from executed evaluations. For measured comparisons keep model, settings and cases fixed and score task success before length.

Return one copy-ready prompt by default. Respect prompt-only requests and omit commentary. Explain important tradeoffs only when useful.
