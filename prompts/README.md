# Practice prompt catalog

`catalog.csv` is a solution-free prompt bank ordered from foundation work through transfer and mock practice.
It exists to vary the systems while keeping the underlying decision patterns visible.

## Columns

- `slug`: value passed to `scripts/new-session`;
- `title`: human-readable prompt;
- `level`: `foundation`, `core`, `transfer`, or `mock`;
- `primary_pattern` and `secondary_pattern`: the decisions the prompt is likely to expose;
- `foundation_topic`: the minimum topic to learn before a blind attempt;
- `challenge`: one changed requirement for a retry or interviewer follow-up.

The pattern labels guide selection after the attempt.
They are not hints to reveal during a mock.

## Selection order

Run `./scripts/today` and use this priority:

1. overdue concept recall;
2. overdue problem retry;
3. the planned weekly problem;
4. an unseen prompt that targets the weakest rubric category;
5. a random unseen prompt for transfer or mock practice.

Complete systems beat catalog coverage.
Do not rush through prompts to mark them attempted.

## Retry rule

On retries, change at least one meaningful constraint.
Use the catalog challenge or let the interviewer choose a different one.
Do not reproduce a memorized diagram.

## Adding prompts

Add a prompt only when it introduces a useful pattern, transfer context, or interview target.
Do not add a model architecture or component list to this directory.
