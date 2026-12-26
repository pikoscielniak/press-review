## In one sentence

AI makes code cheap to produce but not cheap to own, so a team can feel faster while its software becomes harder to understand and change.

## The five signs

| Warning sign | Question to ask |
|---|---|
| Architecture outgrows the problem | What is needed today? |
| The same fix keeps returning | What is the shared cause? |
| More tests, no more confidence | Would they catch a costly failure? |
| Code explained, system not understood | Who can explain the whole? |
| Coding cheaper, the rest dearer | What does a verified change cost? |

## Summary

The article describes a slow decline in which each decision looks reasonable. An agent builds a notification feature with factories and interfaces, although the application sends one type of message. Another agent patches duplicate emails, then duplicate shipping notices, without touching the shared cause. A third writes both the code and its tests, so both repeat the same misunderstanding.

The remaining signs concern people. Developers can ask AI to explain any file, but this is not the same as knowing how the system behaves when parts of it fail. And when writing code speeds up, review, testing and corrections may absorb the saving.

The author does not advise against AI. Teams with clear ownership, reliable tests and good review can benefit. The same tools can also remove needless complexity.

- **Study of pull requests:** about half of those changing application code included no test changes. Existing tests ran 61.5% of the changed lines in Java projects and 27% in Python.
- **Study of productivity:** in early 2025, experienced developers were 19% slower with AI while believing they were faster. A 2026 follow-up suggests newer tools help more.
- **Before accepting code:** ask the agent what can be reused and what a much smaller version would look like.
- **For recurring bugs:** make finding the root cause a separate task.
- **For critical functions:** define the rules and failure cases before the code is written.
- **What to measure:** time to a verified change, later corrections and review effort, not lines of code.

## Credibility

**High.** The figures match the cited studies, and the author states their limits. The cost comparison in the fifth section is invented, which the article says openly. The five signs themselves are the author's reasoning, not findings of the studies.

## Author's interest

**None found.** The author presents themselves as a full-stack engineer. The article sells nothing, and its only self-promotion is a link to a free copy of itself.

## Critique

The article admits that people overengineer too, but offers no comparison with code written without AI, so readers cannot tell how much of the decline is new. The best counterargument is that the [2026 follow-up study](https://metr.org/blog/2026-02-24-uplift-update/) could not measure the current effect reliably, partly because many developers refused to work without AI.
