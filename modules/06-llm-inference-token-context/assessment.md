
# Module 06: Assessment

Answer all questions before checking the answer key.

## Section A: Tokens and Model Architecture

### Question 1

What is a token?

A. A database record.

B. A text unit processed by a language model.

C. A model parameter.

D. An API endpoint.

### Question 2

Are model parameters and tokens the same thing?

A. Yes.

B. No. Parameters are learned model values; tokens represent input or output text units.

C. Yes, but only during training.

D. They are both database fields.

### Question 3

What does a context window represent?

A. The maximum number of users.

B. The model's maximum token capacity for a request.

C. The size of the model's database.

D. The number of API calls per minute.

### Question 4

How is quantisation used?

A. To increase database rows.

B. To represent model values using lower numerical precision and reduce memory requirements.

C. To increase token count.

D. To automatically fine-tune models.

## Section B: Text Generation and Inference

### Question 5

What are logits?

A. Raw scores for candidate output tokens.

B. Stored conversation messages.

C. API authentication tokens.

D. Model pricing values.

### Question 6

What does temperature influence?

A. The number of model parameters.

B. The sharpness of the token sampling distribution.

C. The training dataset.

D. The context window size.

### Question 7

What is the primary purpose of prefill?

A. Store chat messages permanently.

B. Process the input prompt before autoregressive decoding.

C. Fine-tune the model.

D. Delete the KV cache.

### Question 8

What does KV caching improve?

A. Database transactions.

B. Inference efficiency by reusing previous Key and Value representations.

C. The model's training dataset.

D. Frontend routing.

## Section C: Performance and Engineering

### Question 9

What does TTFT measure?

A. Total database query time.

B. Time from submitting a request until the first token arrives.

C. Number of generated tokens.

D. Total model parameters.

### Question 10

What is the primary benefit of streaming?

A. It eliminates model inference.

B. It delivers generated content incrementally rather than waiting for the complete response.

C. It removes tokenisation.

D. It eliminates API costs.

### Question 11

A request uses 10,000 input tokens and 2,000 output tokens. Input costs $2 per million tokens and output costs $8 per million tokens. What is the total cost?

A. $0.012

B. $0.020

C. $0.036

D. $0.100

### Question 12

Your chat application repeatedly sends a very long conversation history. What is an appropriate improvement?

A. Increase history indefinitely.

B. Use recent-message windows, summaries or retrieval-based context management.

C. Put all history in frontend code.

D. Train a new LLM for every message.

---

# Answer Key

1.  **B** Tokens are text units processed by LLMs.
2.  **B** Parameters are learned values; tokens represent text.
3.  **B** Context windows limit the token capacity of a request.
4.  **B** Quantisation reduces numerical precision and memory requirements.
5.  **A** Logits are raw token scores.
6.  **B** Temperature changes the probability distribution used for sampling.
7.  **B** Prefill processes the input before generation.
8.  **B** KV caching avoids repeated computation.
9.  **B** TTFT measures first-token responsiveness.
10. **B** Streaming progressively delivers generated output.
11. **C** Input cost $0.020 plus output cost $0.016 equals $0.036.
12. **B** Context management controls request size while preserving relevant information.

## Assessment Review

Review the appropriate lesson sections for incorrect answers.

The objective is to understand LLM inference and apply its principles to production software systems.
