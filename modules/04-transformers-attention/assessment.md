
# Module 04: Assessment

Answer all questions before checking the answer key.

## Section A: Transformer Fundamentals

### Question 1

Why were Transformers introduced as an alternative to traditional recurrent sequence architectures?

A. To replace databases.

B. To avoid recurrent sequential dependencies and enable more parallelisable sequence processing.

C. To eliminate training data.

D. To replace programming languages.

### Question 2

What is the purpose of tokenisation?

A. Converting text into smaller units that can be mapped to IDs.

B. Converting database records into JSON.

C. Training model weights.

D. Creating attention masks.

### Question 3

Why do Transformers need positional information?

A. To encrypt token IDs.

B. To help represent token order and position.

C. To increase database performance.

D. To remove the need for embeddings.

## Section B: Attention Mechanisms

### Question 4

What are Query, Key and Value used for?

A. Authentication and authorisation.

B. Matching relevant positions and combining their information.

C. Database indexing.

D. Training the tokenizer.

### Question 5

Why is scaled dot-product attention divided by the square root of the key dimension?

A. To reduce the number of tokens.

B. To keep dot-product scores at a manageable scale before Softmax.

C. To add positional information.

D. To remove the Value vectors.

### Question 6

What distinguishes self-attention from cross-attention?

A. Self-attention operates within one sequence; cross-attention connects different sequences.

B. Self-attention requires a database.

C. Cross-attention is used only for images.

D. There is no difference.

### Question 7

What is the purpose of multi-head attention?

A. Increase database connections.

B. Allow multiple learned attention patterns to operate in parallel.

C. Prevent all token relationships.

D. Replace the Transformer feed-forward network.

## Section C: Transformer Architectures

### Question 8

What does causal masking prevent?

A. Attention to all previous tokens.

B. Attention to future positions.

C. Tokenisation.

D. The use of embeddings.

### Question 9

Which Transformer family is typically used for GPT-style autoregressive generation?

A. Encoder-only.

B. Decoder-only.

C. Traditional RNN.

D. Database transformer.

### Question 10

What is the main purpose of a feed-forward network inside a Transformer block?

A. Store external documents.

B. Apply learned transformations to each position's representation.

C. Tokenise text.

D. Perform API authentication.

---

# Answer Key

1.  **B** Transformers remove recurrent processing dependencies and support parallel computation during training. |
2.  **A** Tokenisation breaks text into model-specific units. |
3.  **B** Positional information represents sequence order. |
4.  **B** Q and K determine attention compatibility; V supplies information. |
5.  **B** Scaling controls score magnitude before Softmax. |
6.  **A** Self-attention works within one sequence; cross-attention connects separate sequences. |
7.  **B** Multiple heads learn different attention representations. |
8.  **B** Causal masking blocks future positions. |
9.  **B** GPT-style models typically use decoder-only Transformers. |
10. **B** The feed-forward network transforms contextual representations. |

## Assessment Review

Review the relevant lesson sections for incorrect answers.

The objective is to understand Transformer architecture and attention rather than memorise terminology.
