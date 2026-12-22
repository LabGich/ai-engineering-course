
# Module 07: Practical Exercises

## Exercise 1: Understanding Model APIs

Explain:

1. What an AI Model API is.
2. Why software developers use hosted LLM APIs.
3. The difference between an AI model and an AI application.
4. What an API key does.
5. Why model-provider credentials must not be stored in frontend applications.

## Exercise 2: Request and Response Design

Design a request and response structure for a conversational AI endpoint.

Your request should support:

- User message.
- Optional model configuration.
- Optional output token limit.

Your response should contain:

- Generated response.
- Model identifier.
- Input token usage.
- Output token usage.
- Request identifier.

Explain why your application should expose its own response contract rather than returning provider-specific response objects directly.

## Exercise 3: Provider Abstraction

Consider an application that initially uses OpenAI but may later support another model provider.

Tasks:

1. Explain the purpose of the provider interface.
2. Identify which modules should change when adding another provider.
3. Explain why API route handlers should not directly depend on provider SDKs.
4. Describe how dependency injection helps.
5. Identify one disadvantage of introducing unnecessary abstractions.

## Exercise 4: Asynchronous Integration

Explain:

1. The difference between synchronous and asynchronous model clients.
2. Why AsyncOpenAI is appropriate for FastAPI.
3. Why asynchronous I/O does not make the underlying model generate tokens faster.
4. Why a reusable client should be initialised during application startup.

## Exercise 5: Error Handling

For each scenario, identify appropriate backend handling.
```text
Scenario                    Your task

Invalid provider API key    Explain how to handle it
Provider rate limit         Explain retry behaviour
Provider timeout            Explain application response
Invalid user input          Explain request validation
Provider server failure     Explain error mapping
Incomplete stream           Explain how the frontend should respond
```

## Exercise 6: Practical FastAPI Implementation

Implement the project in examples/fastapi-llm-api/.

Tasks:

1. Create the Python virtual environment.
2. Install dependencies.
3. Configure the environment variables.
4. Implement the provider interface.
5. Implement the OpenAI provider.
6. Implement the chat service.
7. Implement the Pydantic schemas.
8. Implement both chat endpoints.
9. Initialise the application using FastAPI lifespan.
10. Run the application.
11. Test the health endpoint.
12. Test non-streaming generation.
13. Test streaming generation.

## Exercise 7: Frontend Integration

Using React or React Native:

1. Create a reusable chat API service.
2. Send a message to FastAPI.
3. Display the generated response.
4. Handle application errors.
5. Implement progressive text rendering using the streaming endpoint.

Explain why the frontend never needs the provider's private API key.

## Exercise 8: Production Architecture

Identify what additional components would be required before deploying the learning application publicly.

Consider:

- Authentication.
- Authorisation.
- Usage limits.
- Cost management.
- Logging.
- Monitoring.
- Conversation persistence.
- Rate limiting.
- Privacy.
- Provider failure handling.

## Exercise Completion

Document:

- Implementation decisions.
- Project structure.
- Errors encountered.
- Tests performed.
- Observations.
- Lessons learned.
