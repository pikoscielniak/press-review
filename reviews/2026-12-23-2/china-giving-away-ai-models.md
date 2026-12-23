## In one sentence

Chinese AI labs can afford to give their models away because the lasting advantage lies in running them cheaply and reliably at scale, not in owning the model itself.

## Credibility at a glance

**Medium.** Most of the figures are correct, but the article links to no evidence for them, and it leaves out two facts that weaken its main argument.

## Why giving the model away can make sense

Weights are the trained numbers that decide how a model behaves. An open-weight model is one whose weights anyone can download. The author compares the weights to a seed and the computing operation to a farm.

```mermaid
%%{init: {"themeVariables": {"fontSize": "22px"}}}%%
flowchart TD
    A[A lab trains a model] --> B[It publishes the weights for free]
    B --> C[Large firms run the model themselves]
    B --> D[Most firms do not want to run it]
    D --> E[They pay the lab for access]
    E --> F[The advantage is chips, power and skilled engineers]
```

## Main claims

- Moonshot's Kimi K3, released in July 2026, came close to the best American models and cost less per unit of text.
- Chinese labs publish weights, but not the training data and code that full open source would require.
- Moonshot gives the weights away and still sells access, because few companies want to run a model of 2.8 trillion parameters.
- Part of the lower price comes from a design in which only a small part of the model works on each request.
- Cheaper text does not always mean cheaper work. Kimi K3 cost about $0.94 per task in one test, against $1.04 for GPT-5.6 Sol.
- Closed models can be copied through their answers, so secrecy was never a lasting protection.

## What follows from it

The author advises readers to assume that any idea is free and to build the part that others cannot copy. Open weights matter most to regulated businesses, to startups with thin margins and to companies that sell computing power. Readers should also ask who benefits when rival companies agree about security.

## Do the claims hold up

| Claim | Verdict | Independent source |
|---|---|---|
| Kimi K3 was just behind the two best American models | Confirmed for July 2026 | [Artificial Analysis](https://artificialanalysis.ai/articles/kimi-k3-achieves-3-in-the-artificial-analysis-intelligence-index-comparable-to-opus-4-8-and-gpt-5-5) |
| Kimi K3 cost $0.94 per task and GPT-5.6 Sol cost $1.04 | Confirmed for one test | [Artificial Analysis](https://artificialanalysis.ai/articles/kimi-k3-achieves-3-in-the-artificial-analysis-intelligence-index-comparable-to-opus-4-8-and-gpt-5-5) |
| DeepSeek's $5.6 million covers only the final training run | Confirmed | [SemiAnalysis](https://newsletter.semianalysis.com/p/deepseek-debates) |
| The lab gives the model away, and its advantage is running it | Misleading | [Rhodium Group](https://rhg.com/research/winter-is-coming-the-diminishing-edge-of-chinese-ai-models/) and [Implicator on the license](https://www.implicator.ai/moonshot-attaches-20-million-revenue-clause-to-kimi-k3-open-weights/) |
| OpenAI and Anthropic stood against the letter on open weights | Partly | [NYU Shanghai](https://rits.shanghai.nyu.edu/ai/jensen-huangs-first-x-post-150-companies-sign-open-weights-letter-anthropic-doesnt/) |

**Giving the model away.** The license does not treat competitors generously. Companies that sell access to the model need a separate agreement when their group earns more than $20 million in a year. The article says only that the license is not fully open source.

**The advantage of running it.** Rhodium Group, a research firm, describes the opposite problem. Chinese labs lack advanced chips, and domestic chips serve users more slowly. By this account the "farm" is their weak spot. Rhodium published its report in December, after the date shown on the article. Researchers at [Takshashila](https://takshashila.org.in/content/publications/20260807-why-is-china-giving-away-its-ai-models.html) name several motives instead of one, including prestige, state support and pressure on American prices.

**The letter.** Nvidia's chief executive shared a public letter in defence of open weights. The article presents OpenAI and Anthropic as the side with a commercial reason to worry. It does not mention that OpenAI signed the letter within a day.

**Smaller errors.** ASML shares fell on [27 July](https://thenextweb.com/news/asml-slides-china-duv-lithography-tool-production), not on the next day. The article also says models match rivals at a third of the cost. That fits the price of text against Claude Fable 5, but not the author's own per-task comparison with GPT-5.6 Sol.

## The article's sources

| Source | Type | Does it support the author |
|---|---|---|
| YouTube channel TechButMakeItReal | Secondary commentary, named as the main source | Could not be checked |
| "One independent analysis" of cost per task | Test data, not named or linked | Yes, it matches Artificial Analysis |
| "Reports" about Moonshot copying a US model | Not named or linked | Partly, because the case had gone further |

The article links to only one source, the YouTube channel, and I could not open it. I found the other two myself. A White House official had already [publicly accused Moonshot](https://techcrunch.com/2026/07/22/treasury-threatens-sanctions-after-white-house-claims-moonshot-distilled-anthropics-fable/) of copying in July. Several [experts doubted](https://techcrunch.com/2026/07/23/experts-say-exploiting-anthropics-fable-isnt-how-kimi-k3-got-so-good) that copying explains the quality of the model.

## The author and their interest

**Fact:** Nada Shawky's Medium profile describes a writer who makes AI simple and invites writing projects and partnerships. **Fact:** The article advertises [The Deep Signal](https://promptengneer.gumroad.com/l/zjdjbl), a newsletter that promises to grade every claim and link its sources. This article does neither. **Fact:** The author openly credits the YouTube channel as the main source. I found no independent information about the author’s professional background. I found no sign of a link to any AI company in the article.

## Critique

The strongest part is the clear distinction between open weights and open source, together with the warning that cheap text does not mean cheap work. The weakest point is the central metaphor, because scarce chips make the "farm" hard for Chinese labs. The most important omission is the license clause that makes large hosting companies negotiate with Moonshot. The best counterargument is that labs publish weights to win users they could not otherwise reach, and not because they run models better than anyone else. Rely on the article for its simple explanations of the terms, but check current prices, rankings and licenses yourself, since its picture dates from July.
