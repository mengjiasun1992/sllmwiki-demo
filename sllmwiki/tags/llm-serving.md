# llm-serving

<!-- sllmwiki:generated: rewritten by sllmwiki wiki-check; edit tags.yaml and the manifests instead -->

Serving large language models: running inference for many requests on limited accelerator memory

**Path:** [machine-learning](machine-learning.md) / llm-serving

## Subtopics

- [paged-attention](paged-attention.md): Paged attention: storing the attention key-value cache in fixed-size blocks, as an operating system pages memory

## Narratives

In the order to read them.

1. [Can you compare the classic attention mechanism and paged attention mechanism for transformer model architecture?](../narratives/how-does-classic-attention-compare-with-paged-attention-in-transformers.md) · 9 min (supporting)

## Sources

- [paged-attention-kwon-sosp2023](../sources/paged-attention-kwon-sosp2023.md): Kwon and colleagues (SOSP 2023) introduce PagedAttention and vLLM, an LLM serving system built on it.
- [paged-attention-vllm-design-doc](../sources/paged-attention-vllm-design-doc.md): The vLLM project's design document for its PagedAttention kernel, the GPU code that computes attention when the KV cache is stored in blocks.
