## In one sentence

Two engineers, one of them part-time, replaced a startup's no-code platform in four months by surrounding AI agents with strict automatic checks.

## Credibility at a glance

**Medium.** The article gives unusually detailed data and quotes its main outside source correctly, but almost every key number comes from the author's own company and cannot be checked.

## How the software factory works

A pull request is a proposed code change. A guardrail is any measure that prevents problems.

```mermaid
%%{init: {"themeVariables": {"fontSize": "22px"}}}%%
flowchart TD
    A[Humans agree on a specification] --> B[Orchestrator runs 3 to 5 pull requests at once]
    B --> C[Automatic checks and tests]
    C --> D[Merge queue: a separate agent reviews the work]
    D -->|not ready| B
    D -->|ready| E[Release check with human responsibility]
    E --> F[Users]
    F -->|a bug gets through| G[New guardrail against this whole class of bugs]
    G --> C
```

## Main claims

- The team rebuilt the hiring marketplace Twill between April and 2 August 2026, about a month later than first planned.
- Written rules for agents are not enough. Tests appeared reliably only after an automatic check demanded them.
- About a third of all output should be guardrails.
- An agent that did not write the code reviews it more strictly than the agents that did.
- Every bug should lead to a measure that makes its whole class impossible. After prices appeared a hundred times too high, mixing dollars and cents became a compile error.
- Experience in running a team of more than 80 people transfers well to running agents.

## What follows from it

The author advises managers to teach engineers how to direct several agents at once. Teams should turn old incident reports into automatic checks and separate human work from agent work. She warns that going faster is not a strategy, because someone still has to choose what matters.

## Do the claims hold up

| Claim | Verdict | Independent source |
|---|---|---|
| A new platform in four months with two engineers | Unconfirmed | Not found |
| Meta's code grew far faster than its user-facing changes | Confirmed | [Reuters investigation](https://www.reuters.com/investigations/mark-zuckerberg-had-bold-plan-replace-meta-staff-with-ai-heres-how-it-imploded-2026-08-26/) |
| Written rules alone do not control agents | Partly | [TDAD study](https://arxiv.org/abs/2603.17973) |
| About a third of output should be guardrails | Opinion | Not applicable |
| Output was still up in September | Misleading | The article's own chart |

**Four months.** The author is open about the wider picture. Stabilizing the old platform took from December to April, and an intern helped for six weeks. No outside source describes the project.

**Written rules.** One small study found that procedural instructions alone made agents break more tests. Concrete information about the affected tests helped. It used small open models, so it supports the idea only in part.

**A third.** The chart shows guardrails at 23% in June, 31% in July, 30% in August and 36% in September. This describes what one team did. It does not show that a third is the best share.

**September output.** Merged pull requests rose from 603 to 779. Features fell from 29% to 16% of them, which is a drop from about 175 to about 125. Fixes made up 38%. More output therefore did not mean more features that month, although the author does say that most of the work was maintenance. She also reports only one urgent fix after a release in September, compared with about ten in August.

## The article's sources

| Source | Type | Does it support the author |
|---|---|---|
| [Dan Shapiro on the dark factory](https://www.danshapiro.com/blog/2026/01/the-five-levels-from-spicy-autocomplete-to-the-software-factory/) | Commentary | Partly, because his version has no people in it |
| [Reuters on Meta](https://www.reuters.com/investigations/mark-zuckerberg-had-bold-plan-replace-meta-staff-with-ai-heres-how-it-imploded-2026-08-26/) | Investigative journalism | Yes, all four figures match |
| Charts of Twill's pull requests and guardrails | The company's own data | Yes, but they cannot be checked |

I opened 2 of the 3 substantive linked sources. I did not check the third, a LinkedIn post by Twill's chief executive. Reuters based its figures on internal Meta posts, so they are not audited data. Shapiro describes a factory where people are neither needed nor welcome, while this team keeps people responsible for releases and database changes.

## The author and her interest

**Fact:** Cate Huston is a [part-time chief technology officer at Twill](https://leaddev.com/community/cate-huston), and the article makes her role there clear. **Fact:** She co-founded DRI Your Career, whose [$499 course on the shift to AI](https://driyourcareer.com/navigating-the-ai-shift) is advertised below the article. **Fact:** The article mentions that she applied the same method to that company's platform. **Circumstantial:** The conclusion that managers are well suited to the AI era also fits the audience of her courses. I found no sign of sponsorship by an AI vendor.

## Critique

The strongest part is the concrete detail: dated examples show how one bug became a permanent, automatic protection. The weakest point is the lack of any comparison, so nobody can tell how much came from AI and how much from experience and a firm refusal of new features. The most important omission is money, because the article compares costs only as proportions and gives no amounts. The best counterargument is that a third of the work on guardrails and over a third on fixes may be the price of generating code so quickly. Rely on the article for its catalogue of guardrails, but test the speed, the cost and the one-third rule on your own project.
