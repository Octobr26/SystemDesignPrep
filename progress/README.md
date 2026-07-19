# Progress

Add one row to `scorecard.csv` after every timed attempt.
Use the numbers from the rubric and recording rather than confidence alone.
Set `next_retry` to the next actual retry date in `YYYY-MM-DD` format.

Also add foundation and guided sessions, but leave their rubric fields blank because assisted work is not readiness evidence.
Set `next_retry` to the comparable independent attempt.
The daily planner uses these rows for scheduling while excluding blank scores from performance averages.

Append scorecard rows in completion order.
The daily planner treats the last row for each problem as its current attempt and retry schedule.

`recall-log.csv` is append-only and records closed-source concept retrieval.
Use the helper so the next date is calculated consistently:

```sh
./scripts/log-recall cache-aside good 2026-07-19-yelp-attempt-1
```

The result controls the starting interval:

| Result | Meaning | Next recall |
| --- | --- | ---: |
| `miss` | Could not produce a usable answer | 1 day |
| `hard` | Answer required effort and had an important gap | 3 days |
| `good` | Correct explanation with a minor omission | 7 days |
| `easy` | Correct explanation and transfer to the current design | 14 days |

These intervals are adjustable heuristics.
Move a concept sooner when recall fails and farther away when it remains usable in different systems.

At the end of each week, copy `templates/weekly-review.md` into this directory as `week-N.md`.

The useful trend is not the number of articles read.
Track completed designs, due retries, human mocks, rubric scores, and communication misses.

Run `./scripts/today` at the beginning of a session to see due recall, due problem retries, the weakest recent rubric category, and the next unseen prompt.
