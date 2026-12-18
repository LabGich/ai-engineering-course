
# Module 04: Practical Exercises

## Exercise 1: Transformer Components

Explain the purpose of:

1. Token embeddings.
2. Positional information.
3. Query, Key and Value.
4. Multi-head attention.
5. Feed-forward network.
6. Residual connections.
7. Layer normalisation.

## Exercise 2: Attention Mechanism

Consider a sequence of five tokens.

Tasks:

1. Explain how Q, K and V are generated.
2. Why calculate Q multiplied by the transpose of K?
3. Why divide by the square root of the key dimension?
4. What does Softmax achieve?
5. Why multiply attention weights by V?

## Exercise 3: Architecture Selection

Select a suitable Transformer family for:

1. Customer feedback classification.
2. Generating responses to customer questions.
3. Translating English into Kiswahili.

Explain your decisions.

## Exercise 4: Practical Implementation

Run examples/attention_demo.py.

Tasks:

1. Create a Python environment.
2. Install PyTorch.
3. Execute the script.
4. Examine the attention output shape.
5. Examine the attention weights.
6. Confirm that future-token weights are zero.
7. Explain why the attention matrix has dimensions [2, 5, 5].
8. Change the sequence length from 5 to 8.

## Exercise 5: Software Architecture

Imagine integrating an LLM into a FastAPI application.

Explain:

1. Where tokenisation happens.
2. What the Transformer receives as input.
3. How attention contributes to contextual representations.
4. How the model generates a response.
5. Which responsibilities remain in the conventional backend.
6. Why using a pretrained model is preferable to building a Transformer from scratch for this application.

## Exercise Completion

Document:

- Your implementation approach.
- Important decisions.
- Challenges encountered.
- Observations.
- Lessons learned.
