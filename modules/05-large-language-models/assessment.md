
# Module 05: Assessment

Answer all questions before checking the answer key.

## Section A: LLM Fundamentals

### Question 1

What is a Large Language Model?

A. A relational database.

B. A neural network trained on large datasets to process and generate language.

C. A programming language.

D. An API gateway.

### Question 2

What are model parameters?

A. Values learned during model training.

B. API request headers.

C. Database columns.

D. User instructions.

### Question 3

What is next-token prediction?

A. Predicting the next database record.

B. Estimating the next token using preceding context.

C. Predicting the next API endpoint.

D. Selecting a random training dataset.

## Section B: Model Training

### Question 4

What is pretraining primarily intended to achieve?

A. Build a React frontend.

B. Learn general patterns from large datasets.

C. Configure API authentication.

D. Save chat history.

### Question 5

What is supervised fine-tuning commonly used for?

A. Improving a pretrained model's ability to follow examples and instructions.

B. Deleting learned parameters.

C. Replacing tokenisation.

D. Building database schemas.

### Question 6

Does few-shot prompting update the model's learned weights?

A. Yes, always.

B. No, it supplies examples within the current context.

C. Only when using Python.

D. Only when using GPUs.

## Section C: Generation and Limitations

### Question 7

What is the main difference between a base model and an instruction-tuned model?

A. A base model is always larger.

B. An instruction-tuned model has additional training intended to improve instruction following.

C. A base model cannot use tokens.

D. An instruction-tuned model does not use neural networks.

### Question 8

What does temperature influence during text generation?

A. The number of network layers.

B. The concentration or spread of the token sampling distribution.

C. The model's training dataset.

D. API authentication.

### Question 9

What is an LLM hallucination?

A. A database backup failure.

B. A fluent but potentially incorrect or unsupported generated response.

C. A model installation process.

D. A tokenisation algorithm.

## Section D: Software Engineering Application

### Question 10

A business assistant requires current revenue figures from PostgreSQL. What is the appropriate approach?

A. Assume the LLM already knows the revenue.

B. Use application-controlled database retrieval and provide relevant results to the LLM.

C. Fine-tune the model every morning.

D. Expose database credentials directly to the LLM.

### Question 11

What is the difference between RAG and fine-tuning?

A. RAG retrieves external information for generation; fine-tuning updates model weights.

B. They are identical.

C. RAG trains the model from scratch.

D. Fine-tuning only changes the prompt.

### Question 12

Where should a private LLM provider API key normally be stored in a React and FastAPI application?

A. Inside React source code.

B. In a public GitHub repository.

C. In backend-managed secrets or environment configuration.

D. Inside the browser URL.

---

# Answer Key

1.  **B** An LLM processes and generates language using learned patterns.
2.  **A** Model parameters are learned numerical values.
3.  **B** Autoregressive models predict subsequent tokens from preceding context.
4.  **B** Pretraining develops general language capabilities.
5.  **A** SFT adapts models using examples of desired responses.
6.  **B** Few-shot prompting provides examples without updating model weights.
7.  **B** Instruction tuning improves instruction-following behaviour.
8.  **B** Temperature controls the sampling distribution.
9.  **B** Hallucinations are plausible but potentially incorrect outputs.
10. **B** The backend should retrieve current, authorised business information.
11. **A** RAG supplies external context; fine-tuning changes learned weights.
12. **C** Private credentials must remain within backend-managed secrets.

## Assessment Review

Review the relevant lesson sections for incorrect answers.

The objective is to understand LLM concepts and apply them to real software engineering scenarios.
