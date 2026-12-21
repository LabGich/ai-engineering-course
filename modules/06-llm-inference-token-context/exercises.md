
# Module 06: Practical Exercises

## Exercise 1: Tokenisation

Use the Python implementation to inspect token usage.

Tasks:

1. Run the tokenizer script.
2. Compare token counts for different sample texts.
3. Add a longer English paragraph.
4. Add a longer Kiswahili paragraph.
5. Examine how terms are divided into tokens.
6. Explain why tokenizer counts differ between models.

## Exercise 2: Context Budget

A hypothetical model has a 16,000-token context window.
```text
Component               Tokens

System instructions     1,500
Developer instructions  1,000
Conversation history    5,000
Retrieved documents     4,500
Current user question   500
```

Tasks:

1. Calculate total input tokens.
2. Calculate remaining capacity.
3. Reserve 3,000 tokens for output.
4. Calculate unused capacity.
5. Explain how you would manage the request if conversation history increased to 8,000 tokens.

## Exercise 3: API Cost Estimation

Assume fictional rates:

- Input: $2 per million tokens.
- Output: $8 per million tokens.

A request uses 20,000 input tokens and 5,000 output tokens.

Tasks:

1. Calculate input cost.
2. Calculate output cost.
3. Calculate total request cost.
4. Estimate the cost of 1,000 similar requests.
5. Suggest three cost optimisation techniques.

## Exercise 4: Inference Performance

An LLM application produces:

- TTFT: 2 seconds.
- Average inter-token latency: 50 milliseconds.
- Output: 200 tokens.

Tasks:

1. Explain TTFT.
2. Explain inter-token latency.
3. Estimate the interval between the first and final generated tokens.
4. Estimate total generation time from these metrics.
5. Suggest two improvements to user experience.

## Exercise 5: Caching

Explain the difference between:

1. KV caching.
2. Provider prompt caching.
3. Application response caching.

For each, describe what is stored and why.

## Exercise 6: Python Implementation

Run examples/token_usage.py.

Tasks:

1. Install dependencies.
2. Run the program.
3. Examine token IDs.
4. Change sample prompts.
5. Change the fictional input and output rates.
6. Change token counts.
7. Explain how estimated cost changes.

## Exercise 7: Production Architecture

Design a token-aware conversation management service for React Native and FastAPI.

Include:

- Conversation storage.
- Token counting.
- Context budgeting.
- Message summarisation.
- Model configuration.
- Usage tracking.
- Streaming responses.

Explain how the design prevents unnecessarily large LLM requests.

## Exercise Completion

Document:

- Implementation approach.
- Engineering decisions.
- Challenges.
- Observations.
- Lessons learned.
