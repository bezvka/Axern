# AXERN · How much of a tool call does a model need to write?

**Research preview** · [@bezvka](https://github.com/bezvka) · December 2026 · [Benchmark notes](BENCHMARKS.md) · [QXERN](https://github.com/bezvka/Qxern)

Imagine an agent looking up order 481. The application already knows the order number and the exact spelling of every tool it offers. Once the model has picked the right tool, why spend more time generating `get_order_by_id(481)` one token at a time?

That's the question behind **AXERN**. I'm experimenting with compact references for structured actions. The model makes a choice, and the software around it reconstructs the full call from information it already has.

![An illustrative request to look up order 481. The model selects tool C from four choices. The runtime combines that reference with the supplied order number to reconstruct get_order_by_id(481).](tool-selection.png)

## AXERN on a smartphone · Qwen4-35B

I ran an early AXERN prototype on my Meizu 20 (Snapdragon 8 Gen 2) without retraining Qwen4-35B. For three repeated tool selections with caching enabled, total time fell from **72.1 seconds to 21.0 seconds**. Both the baseline and AXERN chose the right tool **2 out of 3 times**.

That **3.43× speedup** applies to this small cached run. I'd like to see how much of it holds up on new requests with an empty cache. I haven't demonstrated a similar speedup in free-form conversation.

## Tesla T4 · The fastest run and the one I'd build on

On a Tesla T4, I gave Qwen2.5-Coder-0.5B-Instruct four function descriptions and a request. In one version the model wrote the call. In another it only selected the function, and the runtime supplied the known integer argument.

That change brought median latency down from **58.00 ms to 14.92 ms** in the Q6_K run. The **3.89×** speedup came with an important catch. The faster version got just **53 of 128** calls right.

| Q6_K experiment | Median latency | Correct calls | Both versions of a pair correct |
| --- | ---: | ---: | ---: |
| Generate the full call | 58.00 ms | 47 / 128 | 9 / 64 |
| Choose among valid full names | 20.28 ms | 63 / 128 | 17 / 64 |
| Choose a compact reference | **14.92 ms** | 53 / 128 | 9 / 64 |
| Choose with a calibrated selector | 20.91 ms | **99 / 128** | **42 / 64** |

How much of the speedup came from the shorter reference? When both methods received the argument, switching from full names to compact references gave a smaller **1.36×** speedup and cost 10 correct answers.

The last column is the one I care about most. I kept the request and function names fixed, then swapped two descriptions so the correct answer changed. A model that always picked the same name would fail every pair.

I'd build on the **calibrated selector**. It handled 42 pairs correctly in about the same time per request as choosing among valid full names, which handled 17. The base model stayed frozen. The selector used 256 calibration examples.

There's a reason to be cautious even about that result. **All 32 request phrasings appeared in calibration.** A simple lookup table learned from those examples solved all 128 calls. The experiment measures the cost of making a structured choice, but it leaves the most interesting question open. Will the selector still work when someone asks for a tool in a way it has never seen?

[Read the full benchmark notes](BENCHMARKS.md) for all three quantizations, the phone experiment, the failed code edits and the controls.

## How QXERN led me here

AXERN's sister project [**QXERN**](https://github.com/bezvka/Qxern) explores latent communication between two language models. Qwen2.5-Coder-1.5B reads code and sends a compact representation to Qwen3.5-0.8B. I wanted to know how much the receiver could understand without reading the whole program.

The receiver could often tell whether a function returned a value. Spelling its name was harder. In a [follow-up audit](https://github.com/bezvka/Qxern/tree/main/independent_audit), the receiver recovered the exact name in **0 of 96 attempts** using only the latent channel and no candidate list.

QXERN v6 sends exact symbols separately using information from the syntax tree. On the [published benchmark](https://github.com/bezvka/Qxern/blob/main/results/qxern_v6_results.json), that hybrid took **511 ms** at the median versus **1,222 ms** for the text relay. That's **2.39×** on that particular model pair and workload. AXERN asks a related question inside a single agent. If the software already knows the exact spelling, can the model just point to it?

## LatentBridge and the problem of exact names

I'm also working on **LatentBridge**. Suppose the sender has the static input embeddings for a known identifier. Can the receiver reconstruct the spelling without sending the original text or token IDs?

In the K3 experiment, the receiver recovered **2,314 of 2,314 identifiers from 368 repositories** using short signatures derived from those embeddings. Both sides shared a compatible tokenizer and a fixed lookup table. The original token IDs stayed out of the transmitted signature packets. Tokenization still happened at the endpoints.

There are limits. Two deliberately ambiguous inputs made the receiver abstain. A compact index into the shared table also took exactly as many bytes as sending packed token IDs directly. The result I find useful is the ability to recover an exact name from a particular kind of vector. Recovery from arbitrary hidden states remains an open question.

## Work with me

I'm **16 and from Russia**. I run experiments on the hardware I can access, including free Kaggle GPUs and my phone. I don't have a dedicated GPU budget.

I'd love to work with people building coding agents, inference engines or communication protocols for language models. A particularly useful joint experiment would be to take a set of real tool calls, hold out entire tool families and measure **time to a correct action**, including retries. If you have an evaluation suite, spare GPU time or a different idea for a joint project, I'd be glad to hear from you.

**[Contact me through my GitHub profile](https://github.com/bezvka)**

---

This preview shares the research questions, diagram and measurements. The AXERN and LatentBridge implementations remain private. [All rights reserved](LICENSE). QXERN has its own license.
