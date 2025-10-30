## LLMClient Documentation

`LLMClient` is a flexible, provider-agnostic interface for interacting with large language models (LLMs) via LangChain. It currently supports the Anthropic provider (Claude) and is designed to handle initialization, configuration validation, flexible prompting, JSON parsing, and test-mode responses.

### Key Features
- **Provider-Agnostic**: Can support multiple LLM providers with the same interface (though only anthropic is currently supported).
- **Environment Integration**: Pulls API keys and the default model id (which LLM model to use) from `.env` and `SCANNER_DEFAULTS`.
- **Flexible Prompts**: Supports system and user prompts with adjustable temperature.
- **JSON Parsing**: Can parse LLM responses as JSON and handle malformed outputs.
- **Test Mode**: Returns deterministic mock responses for testing without API calls.

### Initialization
Create an instance of `LLMClient`:

```python
client = LLMClient(
    provider="anthropic",
    model="claude-v1",
    function_name="resume_parse",
    fallback_message="No response",
    test_mode=False
)
```

- `provider`: LLM provider (default from SCANNER_DEFAULTS).
- `model`: Model identifier (defaults to SCANNER_DEFAULTS model for the provider).
- `function_name`: Name of the feature invoking the LLM.
- `fallback_message`: Returned if the model response is empty.
- `test_mode`: If True, returns mock responses for testing.
- `test_response_type`: Type of mock response (`success`, `failed`, `unexpected_json`, `not_json`).

Call `initialize_client()` to set up the LangChain model client:

```python
client.initialize_client()
```

### Querying the LLM
Use `query()` to send prompts:

```python
response = client.query(
    system_prompt="You are a helpful assistant.",
    user_prompt="Summarize this resume.",
    temperature=0.5,
    expect_json=True
)
```

- `system_prompt`: Instruction to guide the model.
- `user_prompt`: Text or query to process.
- `temperature`: Controls creativity (0–1).
- `expect_json`: If True, parses the output as JSON.

Returns a `dict` if JSON is expected and valid, otherwise a string. Automatically applies `_clean_llm_json_response` to normalize outputs.

### JSON Response Cleaning
The `_clean_llm_json_response` method:
- Strips code fences (```json ...``` or ``` ... ```).
- Extracts JSON from malformed responses.
- Converts to Python `dict` or `list`.
- Raises `json.JSONDecodeError` if parsing fails.

### Test and Connection
- `test_connection()`: Checks API key validity and model connectivity.
- Supports provider-specific checks, e.g., `_test_anthropic_config()`.

### Helper: `initialize_llm_if_needed`
- Validates an existing `LLMClient` or initializes a new one if any extractor requires LLM.
- Skips initialization if extraction method is not "llm".
- Ensures a ready-to-use client for extractors that need LLM access.

### Example Usage
```python
from llm_client import LLMClient, initialize_llm_if_needed

client = LLMClient(provider="anthropic", model="claude-v1")
client.initialize_client()

response = client.query(
    system_prompt="You are a resume parser.",
    user_prompt="Extract name and email from this resume.",
    expect_json=True
)
print(response)
```

`LLMClient` thus provides a consistent interface for querying LLMs with built-in environment handling, testing, JSON normalization, and provider flexibility.
