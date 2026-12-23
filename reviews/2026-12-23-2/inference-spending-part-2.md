## In one sentence

Older systems for running language models wasted most of the memory reserved for conversations, and three techniques recover that space at three different prices.

## Credibility at a glance

**Medium.** The central figures match the original research, but one statement credited to the documentation is not on the linked page, and one cost is played down.

## Three fixes and their prices

While answering, a model keeps notes on every earlier token, which is a small piece of text. These notes are called the KV cache and they fill the memory of the GPU, the chip that runs the model.

| Technique | Problem it solves | Gain | Price |
|---|---|---|---|
| Paged attention | Reserved but empty memory | Waste falls below 4% | A table lookup at every read |
| 8-bit KV cache | Each number takes 16 bits | About twice the room | Rounding errors |
| Decode context parallelism | Several GPUs hold the same copy | Each GPU holds only a part | Data exchange between GPUs |

## Main claims

- In 2023, researchers found that 60% to 80% of the memory reserved for conversations held nothing.
- Paged attention splits the cache into small blocks and hands them out only when needed. Work finished per second rose 2 to 4 times.
- Storing numbers in 8 bits instead of 16 doubles the room, but each company must test the answers on its own tasks.
- Adding GPUs can multiply the cache instead of dividing it. DeepSeek R1 on 8 GPUs keeps 8 copies.
- Splitting the cache by token position removes the copies. The makers of the vLLM engine report 3 times the throughput on long tasks.

## What follows from it

The author treats paged attention as a standard that everyone should use. The other two techniques depend on the work. They help platforms that load very long documents, and give little to platforms with short questions.

## Do the claims hold up

| Claim | Verdict | Source checked |
|---|---|---|
| 60% to 80% of the memory was wasted | Confirmed | [vLLM paper](https://arxiv.org/abs/2309.06180), no independent test found |
| The cost of paging is small and nobody disputes it | Contradicted | [vAttention paper](https://arxiv.org/abs/2405.04437) |
| The loss of accuracy at 8 bits is typically minimal | Partly | [vLLM tests from April 2026](https://vllm.ai/blog/2026-04-22-fp8-kvcache) |
| DeepSeek R1 on 8 GPUs keeps 8 copies | Confirmed | [vLLM guide](https://docs.vllm.ai/en/latest/serving/context_parallel_deployment.html) |
| 3 times the throughput on long tasks | Partly | [vLLM report](https://vllm.ai/blog/2026-08-07-decode-context-parallelism) |

**Wasted memory.** The paper says that 20.4% to 38.2% of the memory held useful data. The author's calculation is therefore correct. The measurement comes from the creators of vLLM, who compared it with older systems.

**The cost of paging.** The vLLM paper itself measured 20% to 26% slower attention, the step that reads the cache. The whole system was still much faster. The authors of vAttention do argue against this price, and report up to 1.23 times higher throughput without paging.

**Accuracy at 8 bits.** The vLLM team found losses of at most 1 to 2 points in reasoning tests. Results on long texts varied more. One long-text test fell from 91% to 13% because of a calculation problem, and a fix brought it back to 89%.

**Three times.** The test used one model on one machine with 8 GPUs. It compares the new method at 512 simultaneous requests with the old one at its ceiling, which it reached at about 64.

## The article's sources

| Source | Type | Does it support the author |
|---|---|---|
| [vLLM documentation on the 8-bit cache](https://docs.vllm.ai/en/latest/features/quantization/quantized_kvcache/) | The makers' documentation | Partly, because I did not find the words about minimal loss |
| [vLLM report on splitting the cache](https://vllm.ai/blog/2026-08-07-decode-context-parallelism) | The makers' own test | Yes, but for one setup |
| [vLLM paper](https://arxiv.org/abs/2309.06180) | Research | Yes, all figures match |
| [vLLM guide to splitting the cache](https://docs.vllm.ai/en/latest/serving/context_parallel_deployment.html) | The makers' documentation | Yes |

I opened all 4 substantive linked sources. All of them come from the vLLM project or its creators. The page on the 8-bit cache does recommend calibration, as the author says. I also looked at several older versions of that page and did not find the statement about minimal loss there. It may have come from another page.

## The author and their interest

**Fact:** The [LinkedIn profile linked in the article](https://fr.linkedin.com/in/hanheloiryan) lists the AI company Mistral as the current employer. The article does not mention this. **Circumstantial:** The example is a bank that runs models on its own GPUs, a choice that may suit companies selling models for private use. The article recommends no Mistral product, and I found no sign that the employer influenced the text. **Fact:** The author states openly that the bank is invented. The article asks for 50 claps, which are Medium's form of applause, and leads to the other parts of the series.

## Critique

The strongest part is the patient explanation, which takes a reader from an empty block of memory to a split across GPUs. The weakest point is the claim that nobody objects to the cost of paging, because published research does exactly that. The most important omission is that every figure comes from the makers of one engine, vLLM. The best counterargument is that the 8-bit cache can do more harm than the text suggests when the software handles long texts badly. The title promises a story about spending, but this part gives no spending figures. Rely on the article to understand the three techniques, but test accuracy and speed on your own model and documents.
