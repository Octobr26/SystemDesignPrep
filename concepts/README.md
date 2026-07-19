# Concept notes

Create a note only after a practice attempt exposes a gap.

One note should answer one decision-sized question, such as:

- When is a cache worth its invalidation cost?
- Which key should partition this workload?
- What delivery guarantee does this queue actually provide?
- Where can this operation become non-idempotent?

Copy [_template.md](_template.md) and keep the result concise.
Do not build an encyclopedia before practicing.

After explaining the concept with the note closed, record the result with `scripts/log-recall`.
Run `scripts/today` to see which concepts are due.

A concept is usable when you can explain its trigger, default, tradeoff, and failure mode from memory and apply it in two different systems.
