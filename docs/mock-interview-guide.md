# Guide for a practice interviewer

Thank you for running a 45-minute system design mock.

The candidate is practicing structure, tradeoff reasoning, and communication.
Please do not teach during the design.

## Before the timer

- Choose a prompt the candidate has not practiced recently.
- Decide on the expected scope, scale, and two important challenges.
- Keep the reference answer private.

## During the interview

- Let the candidate drive.
- Answer clarification questions briefly and consistently.
- Interrupt if an explanation is unclear.
- Challenge at least two decisions, even if they are reasonable.
- Introduce one changed requirement after a complete high-level design exists.
- Do not rescue silence immediately.
- Do not require your preferred architecture if the candidate's design satisfies the requirements.

Useful prompts:

- "Which requirement drove that decision?"
- "What does that choice cost us?"
- "What happens when this dependency is unavailable?"
- "Walk me through the write path one more time."
- "What breaks first at ten times the traffic?"
- "How would this change if we required stronger consistency?"

## After 45 minutes

Give feedback in four buckets:

1. Structure and time management.
2. Unsupported assumptions or decisions.
3. Technical correctness and missed failure modes.
4. Communication clarity.

Apply [the rubric](rubric.md), then identify only the two highest-impact improvements.
Ask the candidate to redo the weakest 10-15 minutes before discussing a polished alternative.

Do not spend the feedback period walking through an entire model solution.
