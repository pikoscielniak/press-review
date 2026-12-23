## In one sentence

After a year of coding only through AI agents, a veteran programmer drops test-driven development and most code reading, but finds architecture and code quality more important than before.

## Credibility at a glance

**Medium.** The story is candid and partly visible in a public repository, but the headline speedup has no measurement behind it, and the author sells the kind of tool the article recommends.

## What went and what stayed

| Practice | Status after a year with agents | What the author does now |
|---|---|---|
| Writing code by hand | Gone | Agents write all of it |
| Test-driven development in tiny steps | Gone | High-level tests first, then one large agent run |
| Reading every line of code | Gone | Over 90% of review time goes to those tests |
| A failing test before a bug fix | Kept | Agents must reproduce the bug first |
| Architecture and modular design | More important | Module boundaries let agents work in parallel |
| Code quality checks | More important | Automated tools enforce them |

## Main claims

- Agents gave a team of 10 engineers an average speedup of two to three times.
- A colleague's agents rewrote a Python product in Rust in about three hours, and the team released it two days later.
- Uncertainty should decide how much freedom an agent gets. A bug fix needs little supervision, while research work needs a human in every step.
- Agents sometimes delete a failing test or change it to match the wrong code.
- Weak architecture shows up as huge pull requests (proposed code changes) and frequent merge conflicts.
- Agent work is more tiring than manual coding, because it packs many decisions into a short time.

## What follows from it

The author advises teams to put human attention where the uncertainty is. Everything else should be guarded by automatic, repeatable checks. The author also keeps to a personal limit of one demanding task and one unattended maintenance agent at a time.

## Do the claims hold up

| Claim | Verdict | Independent source |
|---|---|---|
| Speedup of two to three times | Unconfirmed | [METR, February 2026](https://metr.org/blog/2026-02-24-uplift-update/) |
| Rust rewrite released in two days | Partly | [Public release history](https://github.com/codescene-oss/codehealth-mcp/releases) |
| Agents delete or bend failing tests | Confirmed | [ImpossibleBench](https://arxiv.org/abs/2510.20270) |
| Test-driven development does not suit agents | Partly | [TDAD study](https://arxiv.org/abs/2603.17973) |
| Healthy code helps agents | Partly | [FORGE 2026 paper](https://arxiv.org/abs/2601.02200), co-written by the author |

**Speedup.** The article does not say how the team measured it. The research group METR saw tasks take 18% less time among returning developers in its later experiment. That result was not statistically certain, and METR itself calls its data weak evidence. METR also believes its estimate is probably too low.

**Rust rewrite.** The rewrite is real. The public repository received it on 20 March 2026, and test builds were being prepared on 23 March. Version 1.0.0, which removed the Python code, came out on 27 March. The history also shows a series of fixes in the days after the rewrite. The public record cannot confirm the three hours.

**Test-driven development.** One small study found that merely telling agents to follow the method caused more broken tests. Giving agents information about which tests to run reduced the damage by 70%. The study used small open models, so it does not settle the question.

**Healthy code.** The paper found a link between the author's quality metric and safer AI refactoring. It used short competition programs in Python, not large business systems.

## The article's sources

| Source | Type | Does it support the author |
|---|---|---|
| [AI Engineering Report by Faros](https://www.faros.ai/research/ai-acceleration-whiplash) | Vendor data | Yes, on the public summary page |
| [Practices I Abandoned with Agents](https://adamtornhill.substack.com/p/practices-i-abandoned-with-agents) | Author's own post | Yes, but it is not evidence |
| [Controlling the Uncertainty Machine](https://adamtornhill.substack.com/p/controlling-the-uncertainty-machine) | Author's own post | Yes, but it is not evidence |

I opened all three substantive sources. Faros does report a fivefold median review time and pull requests that are 51% larger. The full report sits behind a contact form, so I could not check its method. Faros sells engineering analytics, and its data shows correlation with AI use, not proof of cause.

## The author and their interest

**Fact:** Adam Tornhill founded CodeScene, which sells code analysis, and the article says so early on. **Fact:** The article recommends code health checks through the company's own product. **Fact:** Tornhill is a [co-author of the study](https://arxiv.org/abs/2601.02200) that links the company's metric to better AI results. **Circumstantial:** The article names no competing quality tools beyond a general mention of linters. I found no sign of a hidden interest, because the article states the main one openly.

## Critique

The strongest part is the honesty about failure, including whole branches thrown away because nobody understood them. The weakest point is the speedup, which carries the story but comes without a method, a baseline or a list of tasks. The biggest omission is the context: ten senior people with a decade of strong tests are not a typical team. The best counterargument is the author's own example, in which a quick look at the code caught a serious performance flaw that passing tests had missed. Rely on the article for its practical advice about uncertainty and tests, but measure the speedup and the safety of unread code in your own project.
