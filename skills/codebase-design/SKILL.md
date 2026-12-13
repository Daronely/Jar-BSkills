---
name: codebase-design
description: Design or improve codebase architecture, module boundaries, dependency direction and refactoring strategy. Use for معماری کد، ساختار پروژه or کاهش وابستگی.
---

Start from a change the system must support. Inspect entry points, public contracts, dependency manifests, tests and one representative path through state and I/O. Distinguish observed structure from proposed design. Without a repository state assumptions and use logical modules.

Locate recurring friction such as edits spread across modules, cycles, duplicated rules or leaking storage details. Compare the smallest local repair with a boundary change using the same scenario. Weigh coordination, testing, runtime overhead, compatibility and migration cost. Require concrete benefit for added layers or services.

Name each proposed module's responsibility, data ownership, public operations, failure semantics and allowed dependencies. Show how the example request travels through them. Check cycles and trace a second change to test whether complexity stays local.

Propose incremental slices with a behavior check, consumer transition and rollback point. Retire legacy paths only after verifying callers and persisted data. Respect design-only scope.
