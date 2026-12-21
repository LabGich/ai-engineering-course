
# Module 06: References and Further Reading

## OpenAI Documentation

### Conversation State and Context Windows

Explains context windows, token limits, and conversation management.

https://developers.openai.com/api/docs/guides/conversation-state

### API Pricing

Current model-specific input, output, and cached-input pricing.

https://developers.openai.com/api/docs/pricing

### Tokenizer

Inspect how text is tokenised by supported OpenAI models.

https://developers.openai.com/api/docs/tokenizer

## Hugging Face Documentation

### Tokenizers

Documentation covering tokenisation and encoding.

https://huggingface.co/docs/transformers/main_classes/tokenizer

### Text Generation

Generation parameters, maximum output tokens, and decoding strategies.

https://huggingface.co/docs/transformers/main_classes/text_generation

### How Caching Works

Explains KV caching during autoregressive inference.

https://huggingface.co/docs/transformers/main/cache_explanation

### Cache Strategies

Covers dynamic, static, quantised, and offloaded caches.

https://huggingface.co/docs/transformers/kv_cache

## Inference Performance

### Microsoft Azure - Understanding LLM Latency

Explains TTFT, inter-token latency and total response latency.

https://learn.microsoft.com/en-us/azure/ai-foundry/openai/how-to/latency

### vLLM - Production Metrics

Provides examples of inference performance metrics and monitoring.

https://docs.vllm.ai/en/latest/design/metrics/

### NVIDIA - LLM Inference Benchmarking

Explains TTFT, inter-token latency, throughput and benchmarking.

https://developer.nvidia.com/blog/benchmarking-llm-inference-at-scale-with-aiperf/

## Recommended Reading Order

1. OpenAI - Context Windows and Conversation State.
2. Hugging Face - Tokenizers and Text Generation.
3. Hugging Face - How Caching Works.
4. Microsoft - Understanding LLM Latency.
5. OpenAI - API Pricing.

## Notes

Token counts and generation behaviour are model-specific.

Provider pricing, model context limits and API capabilities can change. Verify current documentation when implementing real applications.

The practical implementation uses DistilGPT2 for educational token inspection.
