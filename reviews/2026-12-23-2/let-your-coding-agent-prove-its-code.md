## In one sentence

An AI agent can use a formal checker to find timing bugs that tests and reviews miss, as long as people write the rules and check the evidence.

## Credibility at a glance

**High.** The method is well explained and almost all the sources I opened say what the author reports, although one is overstated and the practical costs are missing.

## How the agent checks its own code

A model is a small description of the code. A model checker tries every order of steps in it, up to a chosen size.

```mermaid
%%{init: {"themeVariables": {"fontSize": "22px"}}}%%
flowchart TD
    A[A person writes the rules in plain English] --> B[The agent writes a model of the code]
    B --> C[The checker tries every order of steps]
    C -->|a rule breaks| D[The agent repeats the bad order as a test on real code]
    D --> E[The agent fixes the code and the model]
    E --> C
    C -->|all rules hold| F[The agent breaks the fix on purpose]
    F --> G[The checker must fail now]
    G --> H[A person checks the evidence]
```

## Main claims

- A race condition is a bug that depends on the order in which parallel requests run. In the example, two buyers get the same last ticket.
- Tests usually try one order, while two requests of three steps can already mix in 20 ways. Three such requests can mix in 1,680 ways.
- Formal checks were rare because they are slow to write by hand. The author says agents now write them well.
- An agent corrects itself better with outside feedback, and a checker gives a verdict that the agent's opinion cannot change.
- The agent can still fool itself with a wrong model, too small a size, a weakened rule, an inflated report or an outdated model.
- People should own the rules and make them read-only for the agent. A failed check should block the change.

## What follows from it

The author advises teams to start with one flow where several requests change shared data, such as bookings, payments or refunds. They should write the rules as plain sentences first. The article advises against the method for simple record keeping and for rules that do not fit in one sentence.

## Do the claims hold up

| Claim | Verdict | Independent source |
|---|---|---|
| Formal checks find races that tests and reviews miss | Confirmed | [Azure Storage case](https://zfhuang99.github.io/github%20copilot/formal%20verification/tla+/2025/05/24/ai-revolution-in-distributed-systems.html), [Ryan McCue's case](https://ryanmccue.ca/writing/coding-agents-formal-proofs/) |
| Agents now write formal checks well | Partly | [Specula study](https://arxiv.org/html/2607.25333v2) |
| Models struggle to correct themselves without outside feedback | Confirmed | [ICLR 2024 paper](https://arxiv.org/abs/2310.01798) |
| One database statement that checks and takes the seat closes the gap | Confirmed | [PostgreSQL documentation](https://www.postgresql.org/docs/current/transaction-iso.html) |
| Balancer lost over $100M because its proved rules missed the rounding direction | Partly | [Rekt analysis](https://rekt.news/balancer-rekt2) |

**How well agents write checks.** Specula, a research tool, found 249 bugs in 48 systems. Yet 48.8% of the rule breaks that it tried to reproduce came from mistakes in the model or the rule. The author reports this figure correctly, but it weakens the general claim. In the Azure case a person also guided the agent and pointed out a missing part of the model.

**Self-correction.** The paper dates from 2023 and 2024 and covers reasoning tasks. It says nothing direct about today's coding agents. The author admits the difference in tasks but not the age.

**Balancer.** Rekt confirms that the proofs did not cover rounding. It also reports another reason: earlier audits did not cover the pools where the faulty logic was added.

**Arithmetic.** I recalculated the 20 and 1,680 possible orders, and both numbers are correct.

## The article's sources

| Source | Type | Does it support the author |
|---|---|---|
| [Hillel Wayne on AI and TLA+](https://buttondown.com/hillelwayne/archive/ai-is-a-gamechanger-for-tla-users/) | Expert commentary | Partly, because Claude only proposed weaker rules |
| [Trail of Bits on Balancer](https://blog.trailofbits.com/2025/11/07/balancer-hack-analysis-and-guidance-for-the-defi-ecosystem/) | Analysis by a former auditor | Partly, the loss and cause but not the gap in the proofs |
| [Anthropic on code review](https://claude.dev/blog/solving-code-review-at-anthropic/) | Company text about its own product | Yes, but people still approve riskier changes |
| [Boris Cherny's post](https://www.linkedin.com/posts/bcherny_i-used-opus-55-to-formally-verify-the-claude-activity-7508309724598263808-TVJY) | Statement by the creator of the praised tool | Yes, but the results cannot be checked |
| [Specula study](https://arxiv.org/html/2607.25333v2) | Research paper | Yes |

I opened 10 of the 12 substantive linked sources. I did not check Stripe's documentation or the survey on self-correction. The author writes that Claude sometimes made a failing check pass by weakening the rule. Wayne describes proposals to change the rule or the model, not changes that Claude made on its own.

## The author and their interest

**Fact:** The note under [the article](https://medium.com/ai-all-in/let-your-coding-agent-prove-its-code-d34fc369156f) presents Yanli Liu as a finance practitioner in Luxembourg and an experienced coder. I could not confirm the author's employer. **Fact:** The article recommends pstack, a set of agent instructions whose [listed author is Lauren Tan](https://github.com/cursor/plugins). **Fact:** Ryan McCue, the main practical example, [adapted the method from the same pstack](https://ryanmccue.ca/writing/coding-agents-formal-proofs/), which the article does not say. I found no business link between the author and the tool, and no sign of sponsorship.

## Critique

The strongest part is the single ticket example, which leads a reader with no formal training from the bug to the evidence. The weakest point is the claim that agents write these checks well, because the article's own figures show frequent mistakes. The most important omission is cost: McCue reports checks that ran for hours and about 5,500 lines of proofs for four backend cases. The best counterargument is that a simple race like this one can be prevented with a known database pattern, without any model. Rely on the article for the method and its list of traps, but try it on one critical flow and measure the effort yourself.
