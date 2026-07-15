# The interview track

Use the same track for every 45-minute system design interview.
The timings are guideposts, not rigid rules.

## 1. Requirements: about 5 minutes

Choose roughly three functional requirements and three to five meaningful non-functional requirements.
Quantify scale, latency, availability, durability, ordering, or consistency only where they change the design.

Say what is out of scope.

## 2. Estimates: only when useful

Estimate a quantity when it will drive storage, bandwidth, partitioning, or another decision.
Do not perform arithmetic as a ritual.

## 3. Core entities: about 2 minutes

Name the small set of actors and resources exchanged or persisted by the system.
Avoid designing every field before the data flow is understood.

## 4. API or system interface: about 5 minutes

Define the contract that satisfies the functional requirements.
Default to a simple interface unless a requirement demands something different.

## 5. Optional data flow: up to 5 minutes

Use this for pipelines, crawlers, schedulers, or other systems whose sequence is central.
Skip it when the request path is already obvious.

## 6. High-level design: about 10-15 minutes

Build the simplest complete design one requirement at a time.
Narrate the main read and write paths.
Explain what state changes and where it is stored.

Mark future deep dives without prematurely adding components.

## 7. Deep dives: remaining time

Use the non-functional requirements to choose the highest-value topics.
Common deep dives include contention, cache policy, partitioning, replication, async processing, failure recovery, hot keys, ordering, and observability.

For each important choice, say:

> I choose **decision** because of **requirement**.
> It gives us **benefit**, costs **tradeoff**, and I would revisit it if **condition** changes.

## 8. Final summary: last 2-3 minutes

Summarize:

1. the primary request path;
2. the most important decision;
3. the first likely bottleneck;
4. the largest unresolved risk.

## Recovery phrase

If you get lost, say:

> Let me return to the requirements and check which one the current design has not satisfied yet.

This restores the structure without pretending that you were not stuck.

## Source

This track is adapted into original study notes from the public [Hello Interview Delivery Framework](https://www.hellointerview.com/learn/system-design/in-a-hurry/delivery).
Use the source for the full explanation and current guidance.
