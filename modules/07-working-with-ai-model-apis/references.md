
# Module 07: References and Further Reading

## OpenAI API Documentation

### Text Generation

Official documentation for generating model responses using the Responses API.

https://developers.openai.com/api/docs/guides/text

### OpenAI Python SDK

Official Python SDK, including synchronous and asynchronous request examples.

https://github.com/openai/openai-python

### Streaming Responses

Official documentation for streaming Responses API output using Server-Sent Events.

https://developers.openai.com/api/docs/guides/streaming-responses

### Structured Outputs

Documentation for generating schema-constrained model outputs.

https://developers.openai.com/api/docs/guides/structured-outputs

### API Error Handling

Official SDK documentation covering authentication, rate limits, connection failures, status codes and retries.

https://github.com/openai/openai-python#handling-errors

## FastAPI Documentation

### Request Bodies

Using Pydantic models to validate request payloads.

https://fastapi.tiangolo.com/tutorial/body/

### Response Models

Response validation, serialization and filtering.

https://fastapi.tiangolo.com/tutorial/response-model/

### Application Lifespan

Resource initialisation and cleanup using lifespan management.

https://fastapi.tiangolo.com/advanced/lifespan/

### Streaming Responses

Streaming data from FastAPI endpoints.

https://fastapi.tiangolo.com/advanced/stream-data/

## Pydantic Documentation

### Pydantic Settings

Managing application configuration and environment variables.

https://docs.pydantic.dev/latest/concepts/pydantic_settings/

## Recommended Reading Order

1. OpenAI - Text Generation.
2. OpenAI - Python SDK Async Usage.
3. FastAPI - Request Bodies.
4. FastAPI - Application Lifespan.
5. OpenAI - Streaming Responses.
6. OpenAI - Error Handling.
7. FastAPI - Streaming Responses.

## Notes

The practical implementation uses the OpenAI Responses API.

The provider integration is isolated so other model providers can be added later.

Model availability, API capabilities, SDK versions and pricing can change. Verify the provider documentation when implementing or deploying real integrations.
