## Config and .env Settings Documentation

The `config.py` file and accompanying `.env` environment variables define default parameters for the Simple Resume Parser, including file parsing, extraction behavior, and LLM client configuration.

---

### `config.py` - `ScannerDefaults`

`ScannerDefaults` is a dataclass that centralizes default values for the parser framework. It is imported as:

```python
from src.config import SCANNER_DEFAULTS
```

#### Key Settings

**FileParser Settings**
- `CHUNK_SIZE` (int, default=500)  
  Maximum number of characters per text chunk when parsing files.
- `MAX_FILE_SIZE_MB` (float, default=25.0)  
  Maximum allowed file size for parsing resumes.

**ResumeExtractor Settings**
- `MAX_THREADS` (int, default=3)  
  Maximum number of parallel threads used during extraction.

**LLMClient Settings**
- `LLM_PROVIDER` (str, default="anthropic")  
  Specifies the LLM provider used by the framework.
- `ANTHROPIC_MODEL_ID` (str, default="claude-haiku-4-5")  
  Default model ID for Anthropic Claude. This is used if no model is explicitly provided when initializing `LLMClient`.

> Note: Placeholders exist for OpenAI and Mistral model IDs, but these are not currently implemented.

---

### `.env` - API Keys

Environment variables are used to provide sensitive credentials without hardcoding them. The main variable for the LLM client is:

```text
ANTHROPIC_API_KEY=<REPLACE_ME>
```

- Replace `<REPLACE_ME>` with your actual Anthropic API key.
- `LLMClient` will automatically pull the key from the environment based on the provider.
- Additional environment variables could be added if support for other LLM providers (OpenAI, Mistral) is implemented in the future.

---

### Usage Example

```python
from src.config import SCANNER_DEFAULTS
from src.parse_classes.field_extractor.helper_functions.llm.llm_client import LLMClient

# Access default chunk size
chunk_size = SCANNER_DEFAULTS.CHUNK_SIZE

# Initialize LLM client using defaults
client = LLMClient(
    provider=SCANNER_DEFAULTS.LLM_PROVIDER,
    model=SCANNER_DEFAULTS.ANTHROPIC_MODEL_ID
)
client.initialize_client()
```

These configurations ensure consistent defaults across file parsing, extraction, and LLM usage while allowing overrides where needed for customization or testing.
