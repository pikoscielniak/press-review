## In one sentence

Microsoft's Freehand gives a strong AI model only a command line, a short prompt and control of its own memory, and it beats the elaborate tools built by model vendors.

## Credibility at a glance

**Medium.** The figures match the first version of Microsoft's paper, but the title exaggerates them and the author missed a correction published two days earlier.

## What Freehand leaves to the model

A harness is the program around an AI model that gives it tools, instructions and memory.

| Decision | Typical harness | Freehand |
|---|---|---|
| How to approach a task | Long instructions and workflows | A prompt of about 200 words |
| Which tools to use | Often 10 to 30 built-in tools | One command-line tool |
| How long to wait | Often a fixed limit | The model sets the limit |
| What to remember | Automatic summaries | The model edits its own history |
| Fixed text sent each turn | 5,200 to 15,100 tokens | About 350 tokens |

A token is a small piece of text, and users pay for each one.

## Main claims

- Freehand scored 5.1 percentage points higher than the vendors' own harnesses and cost 49% less, across 11 test settings.
- Adding the prompt and 22 tools of OpenAI's Codex back into Freehand lowered scores by 2.5 to 3.8 points. Costs rose by 53% to 68%.
- On one task with long PDF reports, Freehand spent $2.66 and OpenCode spent $13.09, with almost the same score.
- Three weaker models did better with their vendors' harnesses, by 5 to 7 points.
- The author concludes that the command line suits models better than MCP. MCP is a standard way to connect AI models to external tools.

## What follows from it

The author advises giving strong models low-level access instead of many ready-made tools. Safety should then come from isolation, not from instructions. The article notes that Freehand is an early version without a sandbox, so it belongs in a container or a virtual machine.

## Do the claims hold up

| Claim | Verdict | Source checked |
|---|---|---|
| 5.1 points better in 11 settings | Partly | [Microsoft's paper](https://arxiv.org/abs/2612.02442), no independent test found |
| 49% cheaper | Misleading | [Revised paper: 45%](https://arxiv.org/abs/2612.02442) |
| Codex's prompt and tools make results worse | Partly | [Microsoft's paper](https://arxiv.org/abs/2612.02442), no independent test found |
| "10x better" and "Forget MCP" | Misleading | [Microsoft's paper](https://arxiv.org/abs/2612.02442) |
| No sandbox and no confirmation | Confirmed | [Project page](https://github.com/microsoft/FreeHand) |

**5.1 points.** Both versions of the paper report this average. The authors of the tool ran the tests themselves. One [outside review](https://groundtruth.day/news/microsoft-freehand-agent-harness-paper.html) calls for independent replication.

**49%.** The [first version](https://arxiv.org/html/2612.02442v1) said 49%. The revision of 9 December says 45%, and the article is dated 11 December. The saving remains large.

**Codex's tools.** The paper supports the numbers, and the revision changes the cost increases only slightly, to 52% and 67%. The test covers one vendor's prompt and tools on two benchmarks.

**The title.** Nothing in the paper is ten times better on average. The paper also has no separate test of MCP. It mentions MCP mainly as one of several ways to add tools.

**The waiting example.** The article says other frameworks have a fixed limit of 30 seconds. In the paper, this example concerns one tool, mini-swe-agent, which also uses only a command line. The $2.28 and the cost above $70 come from single runs. The revised paper gives averages of $4.27 and $42.60.

## The article's sources

| Source | Type | Does it support the author |
|---|---|---|
| [Microsoft's paper](https://arxiv.org/abs/2612.02442) | Research by the tool's makers | Partly, because the article uses older figures |
| [Freehand repository](https://github.com/microsoft/FreeHand) | The makers' own documentation | Yes on design and risks, but it now says 45% |

The article links to one substantive source, the repository, and I opened it. It describes the paper but does not link to it, so I found and opened both versions. The article also says that 98.4% of Claude Code is infrastructure. It gives no source for this, and I did not check the original study.

## The author and their interest

**Fact:** Gao Dalie runs a [Patreon page with paid membership](https://www.patreon.com/GaoDalie_AI), and the article sends readers there for the full code. **Fact:** The section called complete code contains only a prompt and a tool description, without the working loop. **Fact:** The article asks readers for 50 claps, which are Medium's form of applause. **Circumstantial:** Two other articles listed below the text also promise something "10x Better", so the title looks like a formula. I found no sign of a link to Microsoft. The Medium profile mentions a research role at NC State University, which I could not confirm.

## Critique

The strongest part is the clear explanation of what a harness decides for the model and what that costs. The weakest point is the title, which turns a gain of about five points and a halved cost into a tenfold victory. The most important omission is that the makers of Freehand produced all the results. The best counterargument is in the paper itself: against mini-swe-agent on Terminal-Bench 4, Freehand's lead was not statistically significant. Rely on the article for the idea and the safety warning, but take the numbers from the revised paper and test them on your own tasks.
