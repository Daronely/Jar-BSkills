---
name: domain-modeling
description: Model software business domains using domain-driven design (DDD). Use for bounded contexts, aggregates, invariants, مدل‌سازی دامنه or استخراج قواعد کسب‌وکار.
---

Use the stakeholders' language. Begin with one concrete use case and its failure path. Separate confirmed rules, observed implementation, proposals and unresolved policy. Never silently turn a storage constraint into a business rule.

- Map actors, goals and terms. Where a term changes meaning or ownership, define the contexts and how they translate it. Keep simple domains simple. A context need not become a separate service.
- For each key operation identify actor, command, preconditions, state transition, resulting fact and rejection behavior. Capture timing boundaries and units where relevant.
- Distinguish entities with lasting identity from values compared by content. Name the owner of each invariant. Group only state that must change atomically under an aggregate root. Explain which facts may lag and how conflicting updates are resolved. Avoid assuming a database or messaging stack.
- Walk through success, rejection and a relevant edge case such as concurrent claims, replay or expiry. Show expected state after each. If policy is unknown, present alternatives and consequences instead of inventing an answer.

Return the smallest useful glossary, rule or transition table, scenario checks and open decisions. Use stable rule IDs when handing off to implementation planning. Add schemas or code only when requested.
