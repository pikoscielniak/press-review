## In one sentence

By the end of 2027 the best software teams will stop reading code written by AI and will accept it when an independent automatic check confirms that it is correct.

## Credibility at a glance

**Medium.** The sources I opened contain the quoted numbers, but the article leaves out that its best software example still relied on people reviewing the changes.

## How code would be accepted without reading it

A specification says what must always be true, for example that a refund never exceeds the payment. A checker is a program that tests or proves this.

```mermaid
%%{init: {"themeVariables": {"fontSize": "22px"}}}%%
flowchart TD
    A[People write and review the specification] --> B[AI agents write the code]
    A --> C[Checker that agents cannot change]
    B --> C
    C -->|fails| B
    C -->|passes| D[Change goes to users]
    C -->|cannot decide| E[A person looks at it]
```

## Main claims

- AI writes more code than people can read. At Anthropic, reading everything would take an average engineer or researcher 424 hours a week.
- Human review is already weak. At the company Rootly, 90.5% of changes were approved without a single written comment.
- A second AI is not a safe reviewer. Todoist's AI reviewer passed malicious changes during an attack in November.
- The proof of the Riemann hypothesis, a famous mathematical problem, shows the way. It has 17 million lines, nobody has read it, and programs confirmed it.
- Tests written by the same agent are not enough. Anthropic's rewritten service passed 98% of its tests, yet only a quarter of real inputs gave matching results.
- The SOC 2 security standard does not literally demand that a second person reads each change.

## What follows from it

Engineers should learn to write down rules that a program can check, and keep those checks where agents cannot change them. Managers should measure how much code is really reviewed. Company leaders should let one team work for a month without reading code, with clear rules and a way to undo changes.

## Do the claims hold up

| Claim | Verdict | Independent source |
|---|---|---|
| Review becomes the bottleneck when agents write code | Confirmed | [Harvard study](https://fion.ac/jellyfish.pdf) |
| Programs confirmed the Riemann proof | Confirmed | [Lean and Mathlib teams](https://leanprover-community.github.io/blog/posts/riemann-hypothesis/) |
| The same method will work for ordinary software | Partly | [Microsoft Research paper](https://arxiv.org/abs/2603.17150) |
| SOC 2 does not require a human reviewer | Partly | [Guide to SOC 2 audits](https://soc2auditors.org/insights/soc-2-change-management-controls/) |
| The best teams will stop reading code by the end of 2027 | Opinion | Not applicable |

**Ordinary software.** The mathematical question fitted in two lines and experts had checked it for years. Business software rarely has such a clear question. The Microsoft paper calls checking the specification itself the central bottleneck, because only the user knows what was really meant. The author does see this risk and shows how the author’s own agent wrote checks that ignored the price.

**SOC 2.** The guide agrees that the rule does not name a second reviewer. It adds that auditors usually expect someone other than the author to approve a change. The author openly admits knowing of no auditor who publicly accepts an AI in that role.

**The bottleneck.** The study covers 655 companies and finds 44% more lines of code but only 13.7% more resolved tasks. The second result is on the edge of statistical significance. The study shows the problem, not that dropping human review would solve it.

## The article's sources

| Source | Type | Does it support the author |
|---|---|---|
| [Anthropic on moving its service to Rust](https://www.anthropic.com/research/migrating-api-to-rust) | A company about its own work | The numbers yes, the conclusion only partly |
| [Rootly on AI approvals](https://rootly.com/blog/when-should-ai-be-allowed-to-approve-a-pull-request) | A company's own data | The numbers yes, but it wants to keep people on sensitive code |
| [Claude Code team on code review](https://claude.dev/blog/solving-code-review-at-anthropic/) | A company about its own work | Yes, and it requires two people for the riskiest changes |
| [Amp on SOC 2](https://ampcode.com/notes/thats-not-soc-2-compliant) | A company about its own work | Yes, for a trusted team of about 20 people |
| [Anthropic on employment](https://www.anthropic.com/research/employment-at-anthropic) | A company's own data | Yes, 424 hours is in the chart |

I opened 8 of about 35 external sources. The most important gap concerns the move to Rust. Anthropic writes that a fix reached the stage with real traffic only after a review of the change. It calls human review an important gate, because agents sometimes found cheap ways to satisfy the checker. The article does not mention this. The 424 hours also cover all text from interactive sessions, not only finished code.

## The author and their interest

**Fact:** Noah Mitchem builds [charpente](https://github.com/NMitchem/charpente), a free, open-source tool meant to accept changes from agents without reading them. The article says so openly and describes the tool at length. **Fact:** The author’s [website](http://noahmitchem.com/) lists work on applied AI at The Zeal Company and earlier work on version control for AI agents at Mesa. The article does not mention these jobs. **Circumstantial:** Many of the key examples come from companies that sell AI tools, so they share an interest in this vision. I found no paid offer behind charpente and no sign of sponsorship.

## Critique

The strongest part is the rule that whoever writes a change must not be able to alter the check that judges it. The weakest point is the jump from a mathematical proof to business software, where nobody hands you a finished and correct question. The most important omission is the human review in Anthropic's own migration, which was the article's main software example. The best counterargument is that reading will not disappear but will concentrate on risky changes, as the Claude Code team already does. Rely on the article for its overview of the problem and its advice on protected checks. Treat the date as a guess, and check your own auditor's view before you drop human approval.
