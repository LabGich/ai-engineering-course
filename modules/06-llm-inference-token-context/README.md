
# Module 06: LLM Inference, Tokens, Context Windows and Model Parameters

**Status:** Complete

**Prerequisites:** Module 05 - Large Language Models.

## Overview

Explores the operational mechanics of Large Language Model inference and the engineering considerations involved in using LLMs in software applications.

The module focuses on tokenisation, context management, text generation, inference performance, caching, streaming, and API usage costs.

## Learning Objectives

By the end of this module, you should be able to:

1. Explain tokenisation.
2. Understand input, output, and special tokens.
3. Understand context windows.
4. Differentiate context capacity and maximum output tokens.
5. Understand model parameters and memory requirements.
6. Explain quantisation.
7. Understand logits and probability distributions.
8. Explain temperature, top-k, and top-p.
9. Understand prefill and decoding.
10. Understand TTFT and inter-token latency.
11. Explain KV caching.
12. Understand streaming responses.
13. Estimate token-based API costs.
14. Implement context-management strategies.
15. Measure and optimise inference performance.

## Topics Covered

1. Tokenisation and token IDs.
2. Input, output, and special tokens.
3. Context windows.
4. Model parameters versus tokens.
5. Quantisation.
6. Logits and probability distributions.
7. Generation strategies.
8. Temperature, top-k and top-p.
9. Maximum output tokens.
10. Prefill and decoding.
11. Inference performance metrics.
12. KV caching.
13. Prompt caching and application caching.
14. Streaming responses.
15. Token-based API pricing.
16. Context management.
17. Production inference architecture.

## Technology

- Python
- PyTorch
- Hugging Face Transformers

## Practical Implementation

A Python token inspection and API cost estimation utility using a pretrained Hugging Face tokenizer.

## Module Contents

- [Lesson Notes](lesson.md)
- [Practical Exercises](exercises.md)
- [Assessment](assessment.md)
- [References](references.md)
- [Python Examples](examples/)

## Key Takeaway

Reliable LLM applications require more than model integration. Developers must manage token usage, context limits, generation settings, inference performance, caching, and operational costs.
