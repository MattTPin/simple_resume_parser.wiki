# 2. Field Extractors (Expanded)

Field Extractors are responsible for identifying and extracting specific pieces of information from parsed documents. They operate on a **list of `DocumentChunk` objects**, which is exactly the output returned by file parsers. This ensures that text order is preserved and that extractors can process text in manageable segments.

## Error Handling: `FieldExtractionError`

If a field extractor fails to find a value, it raises a `FieldExtractionError`. This design has several advantages:

- **Debugging and logging:** Errors provide detailed context (including the chunked text) for logging or debugging purposes, which is lost if the extractor silently returns a default value.  
- **Orchestrator integration:** The `ResumeExtractor`, which runs multiple field extractors at once, can catch this error and decide to return a predefined default value for the field.  
- **Flexible fallback logic:** Allows the orchestrator to implement complex fallback strategies (e.g., trying secondary extraction methods or LLM queries) instead of always returning a static default.
- **Clear separation of concerns:** The extractor focuses purely on attempting to find the value, without worrying about defaults or fallback logic.  


## Configurable Variables in Concrete Implementations

Each concrete field extractor (e.g., `NameExtractor`, `EmailExtractor`) defines several class-level variables:

- `SUPPORTED_EXTRACTION_METHODS` – List of extraction method the extractor can use (`regex`, `ner`, `llm`, `rule`).  
- `DEFAULT_EXTRACTION_METHOD` – The extraction method used if none is specified when initializing the extractor.
- `REQUIRED_ML_MODELS` – Dict specifying any machine learning models needed for different methods, which can be preloaded. Example:
  
```python
REQUIRED_ML_MODELS = {
    "ner": {"spacy": ["en_core_web_sm"], "hf": []}
}
```  

- `COMMON_REGEX` – Common regex patterns, (e.g. such as for emails or phone numbers), that can be reused across extractors.

## Choosing an Extraction Method

Extraction methods can be specified when creating a FieldExtractor instance:

```python
extractor = NameExtractor(document_chunk_list=chunks, extraction_method="llm")
```

The chosen method must be in the extractor' `SUPPORTED_EXTRACTION_METHODS`. If none is provided, the `DEFAULT_EXTRACTION_METHOD` is used.

## Shared LLM Client

An optional langchain `llm_client` (derived from the `LLMClient` class) can be passed into an extractor.

Benefits:

- **Efficiency:** Multiple field extractors can share a single LangChain LLM client instead of initializing separate clients.  
- **Consistency:** Ensures all LLM calls use the same configuration and connection.  
- **Lazy initialization:** If no client is provided, the extractor initializes its own for easy execution.

## Mocking LLM Responses

Two variables allow simulating LLM responses:

- `force_mock_llm_response` – If `True`, bypasses live LLM queries.  
- `llm_dummy_response` – Provides the mocked output returned instead of a real LLM response.

This is useful for:

- Testing extraction logic without using the live LLM (reduces costs and speeds up tests).  
- Simulating different LLM outputs to ensure the orchestrator handles all scenarios.

## Shared ML Model Cache

- `loaded_spacy_models` and `loaded_hf_models` allow multiple extractors to reuse pre-loaded SpaCy and HuggingFace models.  
- If not provided, each extractor will load models independently, which can increase startup time and memory usage.  
- Using shared caches improves efficiency when running many extractors in parallel.

## Common Methods in Abstract Class

The abstract `FieldExtractor` provides reusable helper methods:

- `_query_llm` – Handles combining chunked text, optionally mocking responses, and querying the LLM.  
- `_hf_search` – Runs a HuggingFace NER pipeline over the chunks.  
- `_spacy_search` – Runs a SpaCy model over the chunks.  
- `_regex_extract_term` – Searches for a regex pattern in the chunks.

Concrete extractors can use these methods without re-implementing the extraction logic, ensuring consistency across different field types and reducing boilerplate code.


## Concrete Field Extractors Overview

### 1. EmailExtractor
- **File:** `email_extractor.py`  
- **Purpose:** Extracts email addresses from parsed resume chunks.  
- **Supported Methods:**
  - `regex`: Uses `COMMON_REGEX['email_address']` to locate email addresses in document chunks.
  - `rule`: Uses SpaCy token-level heuristic (`token.like_email`) to identify emails.  

---

### 2. NameExtractor
- **File:** `name_extractor.py`  
- **Purpose:** Extracts candidate names from parsed resume chunks.  
- **Supported Methods:**
  - `ner`: Uses HuggingFace NER (e.g., `dslim/bert-base-NER`) to identify PERSON entities with some post-processing to improve parsing of the output.
    - Merges subword tokens and applies heuristics to select the first full name candidate.
  - `llm`: Uses an LLM to isolate names from resume text.
    - Prepares a text prompt from relevant chunks and queries the model for a JSON-formatted response containing the full name.

    - To decide which chunks to pass to the LLM: 
        - First tries to find a Phone Number using regex and then retrieves the chunk containing it (and some surrounding chunks before and after with customizable variables) since they are often stored next to names.

        - If no phone number can be found then simply passes chunks until about ~2000 characters have been included (since names are often at the top of resumes.)

---

### 3. SkillsExtractor
- **File:** `skills_extractor.py`  
- **Purpose:** Extracts skills from parsed resume chunks.  
- **Supported Methods:**
  - `llm`: Uses an LLM to extract skills from text sections likely containing skill information.  

    - First, it identifies chunks that match common skills-related headings (`skills`, `tools`, `technologies`, etc.) using regex. Then it passes these chunks to an LLM with instructions to return a JSON object containing a list of skills. Validates the LLM response and returns the skills list. Returns an empty list if no skills are found.

---

**Note:** All concrete extractors inherit from `FieldExtractor` and must be registered in `DEFAULT_EXTRACTOR_CLASSES_MAP` in `ResumeExtractor` if you want them to be included by default when no `extractor_map` is explicitly provided to `ResumeExtractor`.


## Adding New Field Extractors

To add a new field extractor:

1. **Create a new file** in the same folder as `FieldExtractor` (`src/parse_classes/field_extractor/`).  
   Example: `src/parse_classes/field_extractor/phone_extractor.py`.

2. **Define a new class** that inherits from `FieldExtractor`. Implement the `extract` method and specify the class-level variables:

- `SUPPORTED_EXTRACTION_METHODS` – List all methods your extractor supports.  
- `DEFAULT_EXTRACTION_METHOD` – The default method used if none is specified.  
- `REQUIRED_ML_MODELS` – Any models needed for your methods.  
- `COMMON_REGEX` – Optional: add regex patterns specific to this field.

Example skeleton:

```python
from src.parse_classes.field_extractor.field_extractor import FieldExtractor

class PhoneExtractor(FieldExtractor):
    SUPPORTED_EXTRACTION_METHODS = ["regex", "ner"]
    DEFAULT_EXTRACTION_METHOD = "regex"
    REQUIRED_ML_MODELS = {"ner": {"spacy": ["en_core_web_sm"], "hf": []}}

    def extract(self):
        # Implement extraction logic using helper methods
        pass
```

3. **Add the extractor to `DEFAULT_EXTRACTOR_CLASSES_MAP`** in `src/parse_classes/resume_extractor/resume_extractor.py` if you want it to run automatically when an `extractor_map` is not explicitly provided to `ResumeExtractor`.  

This ensures that your new extractor is included in the default orchestration flow without additional configuration.