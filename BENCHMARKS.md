# AXERN and LatentBridge · Benchmark notes

[Back to the article](README.md)

## AXERN-Solo v2 on Tesla T4

I used [Qwen2.5-Coder-0.5B-Instruct](https://huggingface.co/Qwen/Qwen2.5-Coder-0.5B-Instruct-GGUF/tree/ebb2015119c907b064c512bf053e945850b5875f) with three GGUF quantizations. Each run used one Tesla T4. Two GPUs ran independent experiments in parallel. The base model stayed frozen.

Each of 64 synthetic tasks offered four functions. In the second version of each task, two descriptions traded places. Identifiers came from real code or deliberately similar spellings. The descriptions were synthetic, so a familiar function name could be misleading. A correct answer had to call the right function with the right integer. The benchmark checked the parsed expression and never executed the call.

I measured each of the 128 prompts twice in shuffled order. The answers matched across repeats. Latency uses all 256 measurements per row. Each prompt counts once for accuracy. Timing includes building and tokenizing the prompt, processing the input, selecting or generating the output and reconstructing the call. It excludes loading weights, calibration, scoring and any time spent running a tool.

### Where the time went

The first two rows of each group require the model to generate the argument. The final three supply the argument directly to the runtime. Only the calibrated selector uses the 256 labeled calibration examples. The speed column divides the full-call median by the median for that row within each quantization.

| Weights | Output task | Median | Speed | Correct / 128 | Pairs / 64 |
| --- | --- | ---: | ---: | ---: | ---: |
| Q4_K_M | Full call | 50.66 ms | 1.00× | 50 | 11 |
| Q4_K_M | Short name + generated argument | 39.64 ms | 1.28× | 9 | 0 |
| Q4_K_M | Constrained full name | 20.88 ms | 2.43× | 67 | 19 |
| Q4_K_M | Compact reference | 14.29 ms | 3.55× | 50 | 8 |
| Q4_K_M | Calibrated selector | 20.15 ms | 2.51× | 97 | 41 |
| Q5_K_M | Full call | 55.26 ms | 1.00× | 49 | 10 |
| Q5_K_M | Short name + generated argument | 41.32 ms | 1.34× | 15 | 0 |
| Q5_K_M | Constrained full name | 21.28 ms | 2.60× | 66 | 18 |
| Q5_K_M | Compact reference | 15.56 ms | 3.55× | 54 | 9 |
| Q5_K_M | Calibrated selector | 21.49 ms | 2.57× | 97 | 39 |
| Q6_K | Full call | 58.00 ms | 1.00× | 47 | 9 |
| Q6_K | Short name + generated argument | 42.19 ms | 1.37× | 16 | 0 |
| Q6_K | Constrained full name | 20.28 ms | 2.86× | 63 | 17 |
| Q6_K | Compact reference | 14.92 ms | 3.89× | 53 | 9 |
| Q6_K | Calibrated selector | 20.91 ms | 2.77× | 99 | 42 |

Shortening the name alone hurt accuracy in all three runs. With Q6_K, generating the shortened call got just 16 answers right. The much faster compact selection result includes a change in what the model has to do.

The closest comparison for a known argument is **compact reference versus constrained full name**. In Q6_K that saved 5.36 ms per request at the median (1.36×), with 10 fewer correct answers. The calibrated selector gained 36 correct answers over constrained full names at a cost of 0.63 ms at the median. These figures describe this task distribution.

### A control that changed my next experiment

Half of the prompts repeated a description word for word. Exact text matching solved those 64 prompts and abstained on the rest. The other half used paraphrases. In the Q6_K run the calibrated selector solved 58 of 64 literal prompts and 41 of 64 paraphrases.

A second control used the same calibration labels available to the selector. Each of the 32 distinct request phrases always mapped to one description. A dictionary could therefore find the matching description in each new menu, even after the swap. With the supplied argument, that solved **128 of 128** calls. It also solved all 32 edits when given the insertion point.

The calibration and evaluation prompts differed, but their vocabulary of requests was closed. For a known menu with this much repetition, I'd use the dictionary. For the next experiment I'd hold out whole operations and phrasings, give each method the same input fields, and count retries and rejected calls in the elapsed time.

### Code edits

On 32 synthetic edits, generating the whole file and verifying proposed spans both produced zero correct edits at every quantization. In the Q6_K run, verification matched all the original output token sequences and cut median time from 180.01 to 69.31 ms. In 30 of 32 cases the original output still contained the placeholder. Reproducing a failed edit faster doesn't help a developer.

### A separate phone observation

An earlier prototype on a Meizu 20 running Qwen4-35B took 21.0 seconds for three cached, repeated tool selections, compared with 72.1 seconds for the baseline. Both got two of three correct. This **3.43×** figure comes from a small prior run with caching. I have no comparable result for free-form conversation. The phone measurement is separate from the T4 results above.

## LatentBridge K3

The CPU test started from static input embeddings of [Qwen2.5-Coder-1.5B](https://huggingface.co/Qwen/Qwen2.5-Coder-1.5B). It measured transport of identifiers that were already known to the sender. The 2,314 distinct names came from 368 repositories held out from the earlier sample. The test did not require a model to discover a name in a program.

| Payload on the held-out names | Exact / 2,314 | Total bytes |
| --- | ---: | ---: |
| Original UTF-8 text | 2,314 | 35,283 |
| Embedding signature prefixes | 2,314 | 23,037 |
| Packed signature ranks | 2,314 | 16,724 |
| Packed original token IDs | 2,314 | 16,724 |

The shared table occupies about 3 MB. Payload totals exclude that table, the version check and transport headers. The signature methods had to abstain on both inputs in a separate collision test. Across the vocabulary, 2,585 of 151,651 tokens had ambiguous signatures. If the sender already knows the token IDs, packing them directly is simpler.

K3 measures exact recovery and payload size. It provides no end-to-end speed measurement for two communicating models. The figures for AXERN, QXERN and LatentBridge come from separate experiments and cannot be multiplied together.

## Scope of this preview

These are aggregate results from my runs. The AXERN and LatentBridge source, notebooks, model artifacts and raw traces are private, so this preview alone cannot reproduce those runs. [QXERN](https://github.com/bezvka/Qxern) has a separate public release with notebooks and results.
