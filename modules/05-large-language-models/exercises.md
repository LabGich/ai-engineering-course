
# Module 05: Practical Exercises

## Exercise 1: Understanding LLMs

Answer:

1. What distinguishes an LLM from a conventional neural network?
2. Why are large training datasets important?
3. What are model parameters?
4. What is next-token prediction?
5. Why do LLMs use tokenisation?

## Exercise 2: Training Approaches

A company wants an LLM that responds according to internal customer-support guidelines.

Explain:

1. What pretraining achieves.
2. How instruction fine-tuning helps.
3. What preference training is intended to achieve.
4. Whether adding examples to a prompt updates model weights.
5. When fine-tuning might be appropriate.

## Exercise 3: Prompting

Develop a customer feedback classification task.

Write:

1. A zero-shot prompt.
2. A one-shot prompt.
3. A few-shot prompt containing at least three examples.

Explain how you would evaluate the consistency and quality of the generated responses.

## Exercise 4: LLM Selection

You are selecting an LLM for Little Learners.

Evaluate:

- English and Kiswahili support.
- Age-appropriate responses.
- Instruction following.
- Response latency.
- Privacy and safety.
- Cost.

Explain why the largest available model is not necessarily the best choice.

## Exercise 5: Pretrained LLM Implementation

Run examples/generate_text.py.

Tasks:

1. Install PyTorch and Transformers.
2. Load the pretrained DistilGPT2 model.
3. Inspect tokenisation output.
4. Examine token IDs.
5. Generate text.
6. Change temperature from 0.8 to 0.2.
7. Compare generated outputs.
8. Explain why outputs may differ.
9. Explain why this process is inference rather than training.

## Exercise 6: LLM Application Architecture

Design an LLM-powered educational tutor using FastAPI.

Identify:

1. Frontend request.
2. Backend authentication.
3. Prompt construction.
4. LLM provider integration.
5. Response validation.
6. Conversation persistence.
7. Frontend response.

Explain why private LLM API credentials must not be exposed in frontend code.

## Exercise Completion

Document:

- Your implementation approach.
- Important decisions.
- Challenges encountered.
- Observations.
- Lessons learned.
