## In one sentence

Amazon Ergo uses only about 5% of its 1.1 trillion parameters for each token, which saves computation but not the memory needed to hold the whole model.

## Credibility at a glance

**High.** Amazon's model files and an independent technical guide confirm the main facts, although the article links to none of its sources.

## How one layer handles a token

A token is a small piece of text. Parameters are the learned numbers inside a model. An expert is one of many small networks inside a layer.

```mermaid
%%{init: {"themeVariables": {"fontSize": "22px"}}}%%
flowchart TD
    A[A token enters the layer] --> B[Router scores 256 experts]
    B --> C[The 8 best experts run]
    A --> D[1 shared expert always runs]
    C --> E[Results are combined]
    D --> E
    E --> F[Next layer, with a new choice of experts]
```

## Main claims

- Ergo has 1.1 trillion parameters, of which 55 billion work on each token.
- Each of its 63 expert layers chooses 8 of 256 experts and always adds one shared expert.
- The router scores experts with the sigmoid function, so the scores do not have to add up to 1.
- All weights must stay available, because the next token may need other experts. The smallest version takes 626 GB.
- Using 5% of the parameters does not make the model 20 times cheaper. Communication, uneven load and memory also cost money.
- Amazon reports more than 400 output tokens per second, and up to 2,200 in a limited preview called Turbo.

## What follows from it

The author advises developers to look at active parameters for computation and at total parameters for memory. Open weights do not mean that a company can easily run the model itself. For coding agents, the article recommends measuring the cost of a successfully finished task instead of raw speed.

## Do the claims hold up

| Claim | Verdict | Source checked |
|---|---|---|
| 1.1 trillion parameters, 55 billion active | Confirmed | [Artificial Analysis](https://artificialanalysis.ai/models/amazon-ergo) |
| 63 expert layers, 8 of 256 experts, 1 shared | Confirmed | [SGLang guide](https://lmsysorg.mintlify.app/cookbook/autoregressive/Amazon/Ergo) |
| The smallest version takes 626 GB | Confirmed | [SGLang guide](https://lmsysorg.mintlify.app/cookbook/autoregressive/Amazon/Ergo) |
| Sigmoid lets the router score independently before choosing | Partly | [Model configuration](https://huggingface.co/Amazon-FMR/Ergo/raw/main/config.json) |
| More than 400 tokens per second | Partly | [Artificial Analysis](https://artificialanalysis.ai/models/amazon-ergo) |

**Sigmoid.** Ergo does use it. The explanation is incomplete, though. For a single token, sigmoid and the more common softmax put the same raw scores in the same order. In the article's own example code, both would choose the same two experts. The difference appears in the weights of the experts, in training and when a correction is added to the scores.

**Speed.** Artificial Analysis, an independent testing site, showed 349 tokens per second when I checked. That is fast, but about 13% below Amazon's figure. I found no independent test of the 2,200 figure. The author does say that these are Amazon's own numbers.

## The article's sources

| Source | Type | Does it support the author |
|---|---|---|
| [Amazon's model card](https://huggingface.co/Amazon-FMR/Ergo) | The maker's documentation | Yes, on experts, memory and context length |
| [Bedrock documentation](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html) | The maker's documentation | Yes, on price, launch date and standard speed |
| [Trainium3SR announcement](https://aboutamazon.com/news/aws/aws-trainium3sr-ai-inference-chip) | Company news about its own product | Yes, on 2,200 tokens per second |
| "Independent inspection" of the architecture | Not identified | Could not be checked |

The article links to no outside sources. All its links lead to the author's profiles and other articles. I found the named Amazon materials myself. The article does not say who made the independent inspection, but the SGLang guide gives the same layer count.

## The author and their interest

**Fact:** Nitin Bisht's Medium profile lists writing about AI agents, language models and shipping AI products. I found no reliable page about the author's employer, so I cannot say whether there is a professional link to Amazon. **Fact:** The article ends with links to five other texts by the author and a request to follow. I found no sign of sponsorship, a partner link or a product for sale. The article also separates Amazon's claims from independent results, which speaks in its favour.

## Critique

The strongest part is the clear separation of computation from memory, which many descriptions of such models blur. The weakest point is the lack of links, because readers cannot check the figures without searching for them. The most important omission is how much the model writes: Artificial Analysis measured about 186,000 output tokens per task, against a median of 141,000. This strengthens the author's own warning that a low price per token does not guarantee a cheap task. The best counterargument to the focus on self-hosting is that most developers will rent Ergo and never face its memory needs. Rely on the article for the basic mechanism, but check speed and cost on your own tasks.
