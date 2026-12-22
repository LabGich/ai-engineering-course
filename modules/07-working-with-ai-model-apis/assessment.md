
# Module 07: Assessment

Answer all questions before checking the answer key.

## Section A: API Fundamentals

### Question 1

What is an AI Model API?

A. A database management system.

B. An interface that allows applications to communicate with hosted AI models.

C. A frontend framework.

D. A machine learning training dataset.

### Question 2

Where should a private LLM API key be stored in a React and FastAPI application?

A. React source code.

B. Public GitHub repository.

C. Backend-managed environment configuration or secrets.

D. Browser URL.

### Question 3

What is the primary responsibility of Pydantic request schemas?

A. Train neural networks.

B. Validate and structure incoming application data.

C. Host LLMs.

D. Generate tokens.

## Section B: API Integration

### Question 4

Why use AsyncOpenAI with asynchronous FastAPI endpoints?

A. It eliminates API costs.

B. It supports non-blocking asynchronous model requests.

C. It makes the model generate better answers.

D. It removes the need for error handling.

### Question 5

What is the purpose of a provider interface?

A. To expose API keys.

B. To separate application logic from provider-specific implementations.

C. To replace Pydantic.

D. To store conversation messages.

### Question 6

What is the purpose of a service layer?

A. To contain all database credentials.

B. To coordinate application-level operations independently of HTTP handling and provider implementation.

C. To render React components.

D. To train foundation models.

### Question 7

Which API interface does our implementation use for OpenAI text generation?

A. Responses API.

B. PostgreSQL API.

C. React API.

D. File Storage API.

## Section C: Streaming and Error Handling

### Question 8

What is the purpose of Server-Sent Events?

A. To train a model.

B. To stream events from a backend to a client incrementally.

C. To store API keys.

D. To replace HTTP authentication.

### Question 9

Why should a frontend distinguish stream completion from receiving a text chunk?

A. A text chunk does not guarantee the entire generation completed successfully.

B. Text chunks contain database credentials.

C. Completion events are used for authentication.

D. Streaming always generates incorrect text.

### Question 10

A provider returns a rate-limit error. What should your application do?

A. Retry continuously without delay.

B. Apply appropriate backoff and return a controlled error if the request cannot proceed.

C. Expose the API key to the user.

D. Restart the frontend.

## Section D: Architecture and Engineering

### Question 11

Why should an application expose its own normalised response schema?

A. To make the frontend depend on one provider's response format.

B. To keep the application contract independent of provider-specific response structures.

C. To avoid validation.

D. To eliminate model usage tracking.

### Question 12

Why should the model provider client be initialised through the application lifespan?

A. To create a new API client for every request.

B. To manage reusable resources and close them during application shutdown.

C. To store user passwords.

D. To bypass authentication.

---

# Answer Key

1.  **B** Model APIs expose hosted AI capabilities to applications.
2.  **C** Private credentials belong in backend-managed secrets.
3.  **B** Pydantic validates and structures application data.
4.  **B** AsyncOpenAI supports non-blocking network I/O.
5.  **B** Provider interfaces separate application logic from SDK-specific code.
6.  **B** Service layers coordinate application operations.
7.  **A** Our implementation uses the OpenAI Responses API.
8.  **B** SSE streams backend events incrementally to clients.
9.  **A** Partial text is not proof of successful completion.
10. **B** Controlled backoff avoids excessive repeated requests.
11. **B** Normalised response contracts reduce provider coupling.
12. **B** Application lifespan manages reusable clients and cleanup.

## Assessment Review

Review the corresponding lesson sections for every incorrect answer.

Practical implementation is an important part of this module. Understanding the architecture is more important than memorising SDK method names.
