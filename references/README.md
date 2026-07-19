# Bounded reference library

References are opened to answer a written question, not to fill study time.
Write the gap first, open the smallest relevant section, close it, explain the answer from memory, and apply it immediately.

## Foundation

- [Hello Interview delivery framework](https://www.hellointerview.com/learn/system-design/in-a-hurry/delivery): the interview sequence used by this repo.
- [Hello Interview core concepts](https://www.hellointerview.com/learn/system-design/in-a-hurry/core-concepts/quick-reference): concise repair material after a gap is known.
- [System Design Primer topic index](https://github.com/donnemartin/system-design-primer#index-of-system-design-topics): broad coverage of common components and tradeoffs.
- [System Design Primer interview approach](https://github.com/donnemartin/system-design-primer#how-to-approach-a-system-design-interview-question): an alternate framing of requirements, high-level design, core components, and scaling.

## Worked examples

- [Hello Interview guided practice](https://www.hellointerview.com/practice/overview): use in `foundation` or `guided` mode.
- [System Design Primer sample designs](https://github.com/donnemartin/system-design-primer#system-design-interview-questions-with-solutions): open only after an attempt or as a worked example before a comparable transfer problem.

Do not copy a solution into `sessions/`.
Record only the gap it exposed, the corrected reasoning in your own words, and the redesign.

## Deep technical repair

Use these when feedback exposes a guarantee or implementation question that a quick reference cannot settle:

- [Amazon Dynamo paper](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf): partitioning, replication, versioning, and availability tradeoffs.
- [Google Bigtable paper](https://research.google/pubs/bigtable-a-distributed-storage-system-for-structured-data/): distributed structured storage and tablet organization.
- [Raft paper and visualization](https://raft.github.io/): replicated state machines and consensus.
- [Google Spanner paper](https://research.google/pubs/spanner-googles-globally-distributed-database/): global transactions and time assumptions.
- [Apache Kafka design documentation](https://kafka.apache.org/documentation/#design): logs, consumers, delivery, replication, and compaction.
- [Redis documentation](https://redis.io/docs/latest/): cache and data-structure behavior; verify exact command semantics here.
- [Google SRE books](https://sre.google/books/): reliability, monitoring, overload, and incident practices.

Read only the section needed for the current decision.
Primary sources can be technically dense; they are repair tools rather than a linear curriculum.

## Source check

Before opening anything, write:

```text
I need to determine ______ because my design currently cannot explain ______.
```

After closing it, answer:

```text
The requirement is ______.
My default is ______ because ______.
It costs ______.
I would choose differently if ______.
```
