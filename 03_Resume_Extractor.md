# 3. ResumeExtractor

`ResumeExtractor` is the orchestrator for running multiple `FieldExtractor` subclasses on a parsed resume (a list of `DocumentChunk` instances). It manages extractor selection, fallback logic, and optional parallelization for efficiency.

---

## Key Features

- **Flexible Extractor Map:**  
  Accepts an `extractor_map` dict that maps field names to one or more extractor instances (passed as a list). Multiple extractors can serve as fallbacks if the primary extraction fails.

    Example:
    ```python
    extractor_map = {
        "name": [
            NameExtractor(extraction_method="ner"),  # Primary
            NameExtractor(extraction_method="llm")   # Backup
        ],
        "email": [EmailExtractor(...)],
        "skills": [SkillsExtractor(...)]
    }
  ```

- **Automatic Default Map:**  
  If no `extractor_map` is provided, `ResumeExtractor` uses `build_default_extractor_map()` to generate default instances for `name`, `email`, and `skills`. This map is defined in `extractor_map.py` and ensures all standard fields are covered with primary and backup extractors.

- **Parallel Extraction:**  
  Detects available CPU cores and can extract multiple fields concurrently using `ThreadPoolExecutor`. The `max_threads` argument controls the concurrency level and defaults to `SCANNER_DEFAULTS.MAX_THREADS`.

- **Fallback Mechanism:**  
  Each field extraction tries all extractors in the specified order. Failures are logged per-field, and the next extractor is attempted automatically. If all fail, a default value from `ResumeData` is returned.

## Return Value — `ResumeData`

After all field extractors finish, the `ResumeExtractor` returns a single `ResumeData` object that contains the structured information extracted from the resume.

### Description

`ResumeData` is a simple data container that holds the standardized output for parsed resumes. It ensures that results from different extractor types (rule-based, ML, or LLM-driven) are stored consistently and can be easily serialized or passed downstream.

### Attributes

- **`name`** (`Optional[str]`):  
  The candidate’s full name, if successfully extracted.

- **`email`** (`Optional[str]`):  
  The candidate’s primary email address found in the document.

- **`skills`** (`List[str]`):  
  A list of detected skills, typically extracted from skill sections, bullet points, or experience text.

### Example

```python
resume_data = ResumeExtractor(document_chunk_list=chunks).extract()

print(resume_data.name)    # "Jane Doe"
print(resume_data.email)   # "jane.doe@email.com"
print(resume_data.skills)  # ["Python", "Data Analysis", "Machine Learning"]
```

## Extraction Workflow

1. `_extract_field_with_fallback(field_name)`:
   - Attempts extraction for a single field using all extractors in order.
   - Returns extracted value or default if all extractors fail.

2. `extract()`:
   - Sequentially (or in parallel) extracts all fields in `extractor_map`.
   - Returns a `ResumeData` instance populated with extracted values.

---

## Initialization

Arguments:

- `document_chunk_list` (`List[DocumentChunk]`): Parsed resume chunks.
- `extractor_map` (`Optional[Dict[str, List[FieldExtractor]]]`): Field-specific extractors and fallback order.
- `max_threads` (`int`): Maximum number of threads for parallel extraction.
- `llm_client` (`Optional[LLMClient]`): Pre-initialized LLM client shared across extractors.
- `loaded_spacy_models` / `loaded_hf_models` (`Optional[dict]`): Caches of preloaded models to avoid redundant loading.

Default behavior ensures validation of the chunk list and builds a fully initialized extractor map if none is provided.

---

## Integration with Default Extractor Map

- Default extractors are defined in `src/parse_classes/resume_extractor/helpers/extractor_map.py`.
- Each field maps to a list of dicts specifying:
  - `model`: The `FieldExtractor` subclass
  - `extraction_method`: Optional override of the default extraction method
- The map is used to instantiate extractor instances with shared resources (LLM, SpaCy, HF models) and document chunks.

---

## Logging

- Each field has a dedicated logger via `get_field_logger(field_name)`.
- Extraction <b>failures</b> are recorded but do not stop the pipeline, allow for a growing list of fields that fail to extract for certain extraction methods.