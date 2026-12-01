# Can you compare the classic attention mechanism and paged attention mechanism for transformer model architecture?

## 1. Abstract

Anyone serving a transformer language model to many users must decide how attention stores its key-value (KV) cache, which grows with every token. Both mechanisms compute the same attention. Classic attention reserves one contiguous region per request; paged attention allocates small blocks as tokens arrive. When cache memory limits the batch, vLLM, built on paged attention, sustains 1.7 to 2.7 times an idealized classic system's request rate. Those figures are its own authors', against baselines they rebuilt. With plentiful memory and short requests, the lead shrinks.

**Key takeaways:**

- The attention arithmetic is identical; only the cache layout differs.
- Contiguous reservation can leave as little as 20.4% of cache memory in use.
- Blocks waste at most part of one block per request, and requests can share them.
- Paged attention's attention kernel takes 20 to 26% longer than FasterTransformer's.

## 2. Terminology

| Term | Definition |
|---|---|
| **Query, key, value (Q, K, V)** | The three matrices attention works on: queries, and an unordered set of key-value pairs [\[1\]](../sources/attention-wikipedia-machine-learning.md#standard-scaled-dot-product-attention). |
| **KV cache** | The keys and values of earlier tokens, kept so they are not recomputed for each new token [\[2\]](../sources/transformer-wikipedia-deep-learning-architecture.md#kv-caching). |
| **Prefill** | The step that computes the cache for the whole prompt at once, before tokens are generated one at a time [\[2\]](../sources/transformer-wikipedia-deep-learning-architecture.md#kv-caching). |
| **Block** | A fixed number of tokens' keys and values, stored together [\[3\]](../sources/paged-attention-kwon-sosp2023.md#41-pagedattention). |
| **Block table** | The map from a request's logical blocks to physical blocks in GPU memory [\[4\]](../sources/paged-attention-kwon-sosp2023.md#42-kv-cache-manager). |
| **[→]** | Our own reasoning, after a statement or on a section's heading: a conclusion, comparison or example no cited source states. |
| **[?]** | A gap, after a statement or on a heading: something the question needs that the sources don't answer. |

## 3. The choices

The choice comes up whenever a GPU serves a transformer to many users at once [→]. It decides how many requests fit on the GPU together: batch size is limited by GPU memory, and throughput is memory-bound [\[5\]](../sources/paged-attention-kwon-sosp2023.md#3-memory-challenges-in-llm-serving).

The base scenario is a chat service serving the 13-billion-parameter Open Pre-trained Transformer (OPT), OPT-13B, on one GPU [→]. One token's keys and values take 800 KB: 2 (a key and a value) × 5,120 (the hidden state size) × 40 layers × 2 bytes per 16-bit number, 819,200 bytes, where a KB is 1,024 bytes [\[5\]](../sources/paged-attention-kwon-sosp2023.md#3-memory-challenges-in-llm-serving). OPT-13B generates at most 2,048 tokens, so one request can need 2,048 × 800 KB, about 1.6 GB [\[5\]](../sources/paged-attention-kwon-sosp2023.md#3-memory-challenges-in-llm-serving). A GPU holds tens of gigabytes, so even with all of it given to the cache, only a few tens of requests fit [\[5\]](../sources/paged-attention-kwon-sosp2023.md#3-memory-challenges-in-llm-serving). Prompts vary in length, and nobody knows in advance how long each answer will be [\[5\]](../sources/paged-attention-kwon-sosp2023.md#3-memory-challenges-in-llm-serving).

### 3.1 Classic attention reads one contiguous cache

Classic attention computes $\mathrm{softmax}\left(QK^{\mathsf{T}}/\sqrt{d_k}\right)V$ [\[1\]](../sources/attention-wikipedia-machine-learning.md#standard-scaled-dot-product-attention), in several heads at once [\[6\]](../sources/attention-wikipedia-machine-learning.md#multi-head-attention). The paper measures it in two classic designs: FasterTransformer, an inference engine optimized for latency, and Orca, a serving system optimized for throughput [\[7\]](../sources/paged-attention-kwon-sosp2023.md#62-basic-sampling). Neither ran as published: the authors added their own scheduler to FasterTransformer and, as Orca was not publicly available, built their own Orca, assuming a buddy allocator [\[7\]](../sources/paged-attention-kwon-sosp2023.md#62-basic-sampling). Every end-to-end number below is from this one paper by vLLM's own authors; no independent measurement was read [?]. The authors' Orca comes in three variants that differ only in how much each reserves per request: Orca (Max) reserves the model's maximum, 2,048 tokens; Orca (Pow2) reserves up to twice the true output length; Orca (Oracle) is told each output length in advance, an upper bound the paper calls infeasible in practice [\[7\]](../sources/paged-attention-kwon-sosp2023.md#62-basic-sampling). vLLM is the authors' serving system built on paged attention [\[8\]](../sources/paged-attention-kwon-sosp2023.md#abstract). Serving systems before paged attention stored each request's KV cache as one contiguous tensor, because most deep learning operators expect contiguous memory [\[5\]](../sources/paged-attention-kwon-sosp2023.md#3-memory-challenges-in-llm-serving). Not knowing the output length, they reserved space for the request's maximum possible length [\[5\]](../sources/paged-attention-kwon-sosp2023.md#3-memory-challenges-in-llm-serving).

The difference a newcomer misses: the cost is not in the arithmetic but in the reservation. Reserved slots, over-provisioning for the maximum length and the memory allocator's gaps all waste memory [\[5\]](../sources/paged-attention-kwon-sosp2023.md#3-memory-challenges-in-llm-serving). In the paper's measurements, as little as 20.4% of the reserved memory held keys and values [\[5\]](../sources/paged-attention-kwon-sosp2023.md#3-memory-challenges-in-llm-serving). How much a classic system reserves changes the gap: against Orca (Max), vLLM sustains 2.7 to 8 times the request rate on ShareGPT [\[7\]](../sources/paged-attention-kwon-sosp2023.md#62-basic-sampling). Against FasterTransformer the gap reaches 22 times, but part of it is scheduling, not the cache: FasterTransformer lacks fine-grained scheduling and reserves memory like Orca (Max) [\[7\]](../sources/paged-attention-kwon-sosp2023.md#62-basic-sampling).

Classic attention comes closest when one condition changes: memory is plentiful for the requests served. Take OPT-175B, whose server leaves a large GPU memory space for the cache, serving the short requests of the Alpaca dataset. There, Orca (Oracle) and Orca (Pow2) batch many requests despite the waste. The workload becomes bound by computation rather than memory, and vLLM's lead over them is less pronounced [\[7\]](../sources/paged-attention-kwon-sosp2023.md#62-basic-sampling). In that case the kernel's speed counts for more, and the classic kernel measured, FasterTransformer's, is the faster one (see Speed) [→]. The sources measure no workload where classic attention wins end to end [?].

### 3.2 Paged attention reads the cache in blocks

Paged attention "allows storing continuous keys and values in non-contiguous memory space" [\[3\]](../sources/paged-attention-kwon-sosp2023.md#41-pagedattention). It splits each request's KV cache into blocks of a fixed number of tokens and computes attention block by block, which gives the same result [\[3\]](../sources/paged-attention-kwon-sosp2023.md#41-pagedattention). A block manager allocates a physical block only when a request needs one, fills each request's blocks from left to right, and records the mapping in a block table; only the last block's unfilled positions are reserved [\[4\]](../sources/paged-attention-kwon-sosp2023.md#42-kv-cache-manager). The idea is virtual memory's paging: fixed-size pages, mapped to physical pages, allocated as needed [\[4\]](../sources/paged-attention-kwon-sosp2023.md#42-kv-cache-manager).

The difference from its nearest neighbor, classic attention: the reservation is gone, but the kernel must look up and fetch each block separately [\[3\]](../sources/paged-attention-kwon-sosp2023.md#41-pagedattention), [\[9\]](../sources/paged-attention-kwon-sosp2023.md#71-kernel-microbenchmark).

Paged attention wins in the base scenario. On ShareGPT conversations, vLLM batches 2.2 times as many OPT-13B requests at once as Orca (Oracle) [\[7\]](../sources/paged-attention-kwon-sosp2023.md#62-basic-sampling). Across the paper's three models, vLLM sustains 1.7 to 2.7 times Orca (Oracle)'s request rate at similar latency [\[7\]](../sources/paged-attention-kwon-sosp2023.md#62-basic-sampling). If the chat service's users ask for several samples or a beam search, the lead grows. Samples share their prompt's blocks, and beams also share the blocks of text they generated in common [\[5\]](../sources/paged-attention-kwon-sosp2023.md#3-memory-challenges-in-llm-serving), [\[8\]](../sources/paged-attention-kwon-sosp2023.md#abstract).

## 4. When to choose which

```mermaid
flowchart TD
    A["Counting one copy per sample or beam,<br/>does cache memory limit the batch?"] -->|yes| P["Paged attention"]
    A -->|no| C["Classic attention is competitive"]
    classDef pick fill:#dbeafe,color:#111
    class P pick
```

*Figure 4-1: The condition the scenarios changed, whether cache memory limits the batch, with sharing counted as one copy per sample or beam; the shaded answer is the base scenario's [\[7\]](../sources/paged-attention-kwon-sosp2023.md#62-basic-sampling), [\[5\]](../sources/paged-attention-kwon-sosp2023.md#3-memory-challenges-in-llm-serving).*

- **If cache memory limits how many requests run at once, use paged attention** [\[7\]](../sources/paged-attention-kwon-sosp2023.md#62-basic-sampling). Long or varied requests are the usual sign [→].
- **If requests share a prompt, or use parallel sampling or beam search, count one contiguous copy per sample or beam:** those copies are what makes memory the limit, and blocks remove them [\[5\]](../sources/paged-attention-kwon-sosp2023.md#3-memory-challenges-in-llm-serving), [\[8\]](../sources/paged-attention-kwon-sosp2023.md#abstract). The sources measure sharing only where memory already limits the batch [?].
- **If memory is plentiful for the requests served and nothing is shared, classic attention is competitive** [\[7\]](../sources/paged-attention-kwon-sosp2023.md#62-basic-sampling).

## 5. At a glance

| Dimension | Classic attention (contiguous cache) | Paged attention (block cache) |
|---|---|---|
| What the attention computes | $\mathrm{softmax}(QK^{\mathsf{T}}/\sqrt{d_k})V$ [\[1\]](../sources/attention-wikipedia-machine-learning.md#standard-scaled-dot-product-attention) | The same, block by block [\[3\]](../sources/paged-attention-kwon-sosp2023.md#41-pagedattention) |
| Memory reserved and wasted | The maximum length, up front; as little as 20.4% used [\[5\]](../sources/paged-attention-kwon-sosp2023.md#3-memory-challenges-in-llm-serving) | Part of the last block per request [\[4\]](../sources/paged-attention-kwon-sosp2023.md#42-kv-cache-manager) |
| Sharing | Prevented by each request's reservation [\[5\]](../sources/paged-attention-kwon-sosp2023.md#3-memory-challenges-in-llm-serving) | Within and across requests [\[8\]](../sources/paged-attention-kwon-sosp2023.md#abstract) |
| Speed | FasterTransformer's kernel, the faster one measured [\[9\]](../sources/paged-attention-kwon-sosp2023.md#71-kernel-microbenchmark) | Attention kernel takes 20 to 26% longer [\[9\]](../sources/paged-attention-kwon-sosp2023.md#71-kernel-microbenchmark); 1.7 to 2.7 times Orca (Oracle)'s request rate [\[7\]](../sources/paged-attention-kwon-sosp2023.md#62-basic-sampling) |
| Running out of memory | Reserving the maximum up front never runs out mid-answer; it admits fewer requests instead [→] | Preempts whole requests; swaps or recomputes their blocks [\[10\]](../sources/paged-attention-kwon-sosp2023.md#45-scheduling-and-preemption) |
| What operating it takes | Standard contiguous kernels and a reservation policy [\[5\]](../sources/paged-attention-kwon-sosp2023.md#3-memory-challenges-in-llm-serving), [\[7\]](../sources/paged-attention-kwon-sosp2023.md#62-basic-sampling) | A block-aware kernel [\[11\]](../sources/paged-attention-vllm-design-doc.md#concepts) and a block size, 16 by default [\[12\]](../sources/paged-attention-kwon-sosp2023.md#73-comparing-recomputation-and-swapping) |

## 6. Dimensions to think through

### 6.1 What the attention computes

This dimension rules out a worry: both give the same outputs. Paged attention rewrites the attention sum as a sum over blocks [\[3\]](../sources/paged-attention-kwon-sosp2023.md#41-pagedattention), [\[1\]](../sources/attention-wikipedia-machine-learning.md#standard-scaled-dot-product-attention). Only where the keys and values are read from changes [→].

### 6.2 Memory reserved and wasted

Memory decides the batch size (see The choices). Classic attention's contiguous cache wastes memory three ways: slots reserved for future tokens, internal fragmentation from reserving the maximum length, and external fragmentation from the allocator [\[5\]](../sources/paged-attention-kwon-sosp2023.md#3-memory-challenges-in-llm-serving). Paged attention reserves only the last block's unfilled positions, which removes most of that waste [\[4\]](../sources/paged-attention-kwon-sosp2023.md#42-kv-cache-manager). At 16 tokens a block, a request wastes at most 15 token slots: 15 × 800 KB = 12,000 KB, about 12 MB, for OPT-13B [\[4\]](../sources/paged-attention-kwon-sosp2023.md#42-kv-cache-manager), [\[12\]](../sources/paged-attention-kwon-sosp2023.md#73-comparing-recomputation-and-swapping), [\[5\]](../sources/paged-attention-kwon-sosp2023.md#3-memory-challenges-in-llm-serving). A classic system that reserves the maximum holds all 2,048 slots, about 1.6 GB, per request, so the paged waste is under 1% of that: 15 ÷ 2,048 slots ≈ 0.7% [\[5\]](../sources/paged-attention-kwon-sosp2023.md#3-memory-challenges-in-llm-serving).

![Line chart of KV cache memory one OPT-13B request holds against tokens so far: a dashed flat line at about 1.6 GB for the contiguous cache, and a line rising from 0 to about 1.6 GB at 2,048 tokens for 16-token blocks](figures/how-does-classic-attention-compare-with-paged-attention-in-transformers/memory-per-request.svg)

*Figure 6-1: A contiguous cache holds 2,048 × 800 KB, about 1.6 GB, from the first token (dashed). Blocks hold what the request has used, rounded up to the next 16 tokens: steps of 12,800 KB, or 12.5 MB. A request that stops early never takes the rest [\[5\]](../sources/paged-attention-kwon-sosp2023.md#3-memory-challenges-in-llm-serving), [\[4\]](../sources/paged-attention-kwon-sosp2023.md#42-kv-cache-manager), [\[12\]](../sources/paged-attention-kwon-sosp2023.md#73-comparing-recomputation-and-swapping).*

### 6.3 Sharing

Sharing matters when requests repeat a prompt, because each copy of its cache takes memory that could hold another request [→]. Parallel samples from one prompt can share the prompt's cache, which was 12% of cache memory in the paper's experiment [\[5\]](../sources/paged-attention-kwon-sosp2023.md#3-memory-challenges-in-llm-serving). Sharing saved 6.1% to 9.8% of the blocks for parallel sampling on Alpaca. Beam search saved 37.6% to 55.2%, or up to 66.3% on ShareGPT [\[13\]](../sources/paged-attention-kwon-sosp2023.md#63-parallel-sampling-and-beam-search). Blocks make this sharing possible within and across requests [\[8\]](../sources/paged-attention-kwon-sosp2023.md#abstract); a contiguous reservation prevents it [\[5\]](../sources/paged-attention-kwon-sosp2023.md#3-memory-challenges-in-llm-serving).

### 6.4 Speed

Speed matters once memory stops limiting the batch: then each step's kernel time sets the throughput [→]. Reading through a block table costs time: extra lookups, branches and handling of variable lengths make the attention kernel take 20 to 26% longer than FasterTransformer's [\[9\]](../sources/paged-attention-kwon-sosp2023.md#71-kernel-microbenchmark). Only the attention operator pays this, not the model's other layers [\[9\]](../sources/paged-attention-kwon-sosp2023.md#71-kernel-microbenchmark). The sources read don't give attention's share of a step's time, so how much of that 20 to 26% reaches end-to-end latency when memory is plentiful is unknown [?]. End to end, the larger batch outweighs it while memory is the limit [\[9\]](../sources/paged-attention-kwon-sosp2023.md#71-kernel-microbenchmark), [\[7\]](../sources/paged-attention-kwon-sosp2023.md#62-basic-sampling).

### 6.5 Running out of memory

Running out of memory matters because a preempted request waits and redoes work, adding latency [→]. Output lengths are unknown, so paged attention can run out of free blocks mid-answer [\[10\]](../sources/paged-attention-kwon-sosp2023.md#45-scheduling-and-preemption). vLLM then preempts the latest requests first, evicting all of a request's blocks or none [\[10\]](../sources/paged-attention-kwon-sosp2023.md#45-scheduling-and-preemption). It brings them back by swapping them to CPU memory or by recomputing them in one prefill step [\[10\]](../sources/paged-attention-kwon-sosp2023.md#45-scheduling-and-preemption). Recomputation suits small blocks and swapping large ones; from 16 to 64 tokens a block, the two perform alike [\[12\]](../sources/paged-attention-kwon-sosp2023.md#73-comparing-recomputation-and-swapping). A classic system that reserves the maximum length cannot run out mid-answer: it pays up front by admitting fewer requests [→]. How one that reserves less handles a request outgrowing its reservation is not described in the sources read [?].

### 6.6 What operating it takes

A setting matters because a wrong value costs throughput on the workload it was chosen for [→]. Paged attention adds one setting, the block size. Too small, and the GPU reads the cache with too little parallelism; too large, and fragmentation grows inside blocks and sharing becomes less likely [\[14\]](../sources/paged-attention-kwon-sosp2023.md#72-impact-of-block-size). A block size of 16 works for most workloads [\[14\]](../sources/paged-attention-kwon-sosp2023.md#72-impact-of-block-size), and vLLM uses it by default [\[12\]](../sources/paged-attention-kwon-sosp2023.md#73-comparing-recomputation-and-swapping). Classic attention has its own setting instead: how much to reserve per request, from the model's maximum length, as in Orca (Max), to at most twice the output, as in Orca (Pow2) [\[7\]](../sources/paged-attention-kwon-sosp2023.md#62-basic-sampling). Its kernels use the contiguous tensors that most framework operators expect [\[5\]](../sources/paged-attention-kwon-sosp2023.md#3-memory-challenges-in-llm-serving).

## 7. Pitfalls

- **Expecting different answers.** Paged attention computes the same attention [\[3\]](../sources/paged-attention-kwon-sosp2023.md#41-pagedattention). If outputs differ, look at the implementation, not the mechanism [→].
- **Reading the headline as universal.** The paper's abstract reports 2 to 4 times the throughput of FasterTransformer and Orca at the same latency, more with longer sequences, larger models and more complex decoding [\[8\]](../sources/paged-attention-kwon-sosp2023.md#abstract). Its per-baseline results span wider, from 1.7 times Orca (Oracle) to 22 times FasterTransformer on ShareGPT; the sources read don't say how the abstract's range was drawn [?]. With short requests and plentiful memory, the gap narrows [\[7\]](../sources/paged-attention-kwon-sosp2023.md#62-basic-sampling). All of these figures are the vLLM authors' own, against baselines they rebuilt [\[7\]](../sources/paged-attention-kwon-sosp2023.md#62-basic-sampling).

## 8. Appendix

<!-- sllmwiki:reading-order: written by sllmwiki finish-narrative and wiki-check; your own next reads go after its end -->

### 8.1 Where to go next

<!-- /sllmwiki:reading-order -->

- How does vLLM schedule requests across GPUs?
- How does FlashAttention speed up the attention arithmetic itself?

## 9. References

### 9.1 Sources read

- [paged-attention-kwon-sosp2023](../sources/paged-attention-kwon-sosp2023.md): the memory problem, the paged design, scheduling under memory pressure, and the measurements (abstract; sections 3, 4.1, 4.2, 4.5, 6.2 and 7.1 to 7.3).
- [paged-attention-vllm-design-doc](../sources/paged-attention-vllm-design-doc.md): how the paged kernel divides its work.
- [attention-wikipedia-machine-learning](../sources/attention-wikipedia-machine-learning.md): the attention formula and multi-head attention.
- [transformer-wikipedia-deep-learning-architecture](../sources/transformer-wikipedia-deep-learning-architecture.md): the KV cache, prefill and decode.
- The original attention paper (Vaswani and colleagues, 2017) is recorded as a link; no claim here cites it.

### 9.2 Citations

1. [attention-wikipedia-machine-learning: Standard scaled dot-product attention](../sources/attention-wikipedia-machine-learning.md#standard-scaled-dot-product-attention)
2. [transformer-wikipedia-deep-learning-architecture: KV caching](../sources/transformer-wikipedia-deep-learning-architecture.md#kv-caching)
3. [paged-attention-kwon-sosp2023: 4.1 PagedAttention](../sources/paged-attention-kwon-sosp2023.md#41-pagedattention)
4. [paged-attention-kwon-sosp2023: 4.2 KV Cache Manager](../sources/paged-attention-kwon-sosp2023.md#42-kv-cache-manager)
5. [paged-attention-kwon-sosp2023: 3 Memory Challenges in LLM Serving](../sources/paged-attention-kwon-sosp2023.md#3-memory-challenges-in-llm-serving)
6. [attention-wikipedia-machine-learning: Multi-head attention](../sources/attention-wikipedia-machine-learning.md#multi-head-attention)
7. [paged-attention-kwon-sosp2023: 6.2 Basic Sampling](../sources/paged-attention-kwon-sosp2023.md#62-basic-sampling)
8. [paged-attention-kwon-sosp2023: Abstract](../sources/paged-attention-kwon-sosp2023.md#abstract)
9. [paged-attention-kwon-sosp2023: 7.1 Kernel Microbenchmark](../sources/paged-attention-kwon-sosp2023.md#71-kernel-microbenchmark)
10. [paged-attention-kwon-sosp2023: 4.5 Scheduling and Preemption](../sources/paged-attention-kwon-sosp2023.md#45-scheduling-and-preemption)
11. [paged-attention-vllm-design-doc: Concepts](../sources/paged-attention-vllm-design-doc.md#concepts)
12. [paged-attention-kwon-sosp2023: 7.3 Comparing Recomputation and Swapping](../sources/paged-attention-kwon-sosp2023.md#73-comparing-recomputation-and-swapping)
13. [paged-attention-kwon-sosp2023: 63-parallel-sampling-and-beam-search](../sources/paged-attention-kwon-sosp2023.md#63-parallel-sampling-and-beam-search)
14. [paged-attention-kwon-sosp2023: 7.2 Impact of Block Size](../sources/paged-attention-kwon-sosp2023.md#72-impact-of-block-size)

## 10. Metadata

- **Version:** 2.3
- **Template:** comparison
- **Language:** en
- **Model:** claude-opus-5-5
- **Created:** 2026-10-27
- **Last modified:** 2026-12-01
- **Words:** 2,165 (about 9 min)
- **History:**
  - 2.3 (2026-12-01): Lint 1.5: memory figures set up once from the paper's own factors, in one unit convention (about 1.6 GB, 12.5 MB a block); the reimplemented baselines and the one-paper evidence called thin; the Orca variants defined before use; the decision diagram asks one condition, counting a copy per sample or beam; classic attention's reservation named as its own setting
  - 2.2 (2026-11-24): An SVG figure drawn from the narrative's own cited numbers, where a chart shows what a diagram can't
  - 2.1 (2026-11-24): Lint: classic attention comes closest rather than wins when memory is plentiful; Orca (Oracle) as an upper bound and the Orca (Max) and FasterTransformer gaps; the baselines introduced; the default block size cited to its section; one name per candidate; why each dimension matters
  - 2.0 (2026-11-24): Regenerated under sllmwiki 1.4.0's guides: a new spine and outline on the paper's OPT-13B scenario; the decision rule now rests on the paper's measurements (memory-bound against compute-bound workloads, the kernel's 20 to 26% overhead) instead of known output lengths; new dimensions for running out of memory and the block size; read sections 4.5, 6.2 and 7.1 to 7.3
  - 1.1 (2026-10-27): Lint: corrected two overstated claims (waste, sharing), split statements that were both cited and marked, cited the Q, K, V definition
  - 1.0 (2026-10-27): First version.
- **Reading plan:**
  1. `transformer-wikipedia-deep-learning-architecture`, in full: medium relevance, authority C, undated
  2. `attention-wikipedia-machine-learning`, in full: high relevance, authority C, undated
  3. `paged-attention-vllm-design-doc`, in full: high relevance, authority A, undated
  4. `paged-attention-kwon-sosp2023`, in full: high relevance, authority A, 2023-09-12
  5. `attention-vaswani-2017-attention-is-all-you-need`, not read: a link, no saved copy
