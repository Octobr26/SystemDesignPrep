# Practice rubric

Score each category from 0 to 3 after the timer ends.
Use evidence from the diagram and recording, not how the attempt felt.
This is a practice rubric created for consistent self-review.
It is not a validated company hiring rubric and its score is not an offer probability.

| Category | 0 | 1 | 2 | 3 |
| --- | --- | --- | --- | --- |
| Requirements | No usable scope | Generic or incomplete scope | Prioritized functional and specific non-functional requirements | Requirements actively drive later choices |
| End-to-end design | No complete path | Major path is incomplete | Core read/write paths work | Complete, simple design with clear state changes |
| Decisions and tradeoffs | Components are named without reasoning | Some unsupported choices | Major choices have reasons and costs | Alternatives and revisit conditions are handled clearly |
| Scale, reliability, and correctness | Important constraints ignored | Buzzwords without failure reasoning | Main bottlenecks and failures addressed | Guarantees, recovery, and operational limits are precise |
| Communication | Cannot follow the explanation | Frequent ambiguity or unexplained boxes | Structured and mostly clear | Concise, collaborative, and resilient under challenge |
| Time management | No complete system | Completion is rushed or key stage skipped | Complete within 45 minutes | End-to-end design by minute 25 with focused deep dives |

Maximum score: 18.

## Readiness benchmark

A single high score is not enough.
The target is at least 14/18, with no category below 2, in three consecutive human or realistic mocks.

## Communication counters

Count these during playback:

- abandoned sentences;
- unexplained components or arrows;
- decisions with no stated requirement;
- decisions with no cost;
- "maybe" statements that never become a choice;
- long silent stalls;
- framework stages skipped without explanation.

The goal is a downward trend, not a perfect recording.

## Feedback priority

Fix feedback in this order:

1. incomplete end-to-end system;
2. incorrect guarantee or failure behavior;
3. unsupported major decision;
4. missing scale constraint;
5. unclear communication;
6. optional sophistication.

Do not add complexity while a higher-priority failure remains.
