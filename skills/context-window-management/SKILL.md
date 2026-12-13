---
name: context-window-management
description: Manage context capacity across long tasks, oversized documents and multi-stage coding. Use for context overflow, chunk planning or مدیریت پنجره کانتکست.
---

Plan around the next bounded unit of work. Use actual capacity and usage only when available. Reserve room for instructions, next tool results, synthesis and the requested output. Otherwise use conservative batches and label estimates. Never invent remaining capacity.

Split by semantic boundaries such as sections, functions or records. Carry shared definitions and stable IDs across batches. Track covered ranges, pending items, cross-references and unresolved conflicts. Deduplicate overlaps by source ID, not identical content.

At phase boundaries or before a large read, retain a compact checkpoint of goal, constraints, completed actions, verification, source pointers and next range. Keep it internal unless a handoff is needed. Shrink batches after truncation and resume from the last confirmed boundary. Recheck mutable state before repeating side effects.

Reconcile coverage and dependencies before final synthesis. Continue while feasible. Never claim to resize, clear or persist the window without a confirmed capability.
