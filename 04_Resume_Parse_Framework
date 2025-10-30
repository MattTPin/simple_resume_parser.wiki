# 4. ResumeParserFramework

`ResumeParserFramework` is the top-level orchestrator for parsing resumes, coordinating file reading, chunking, and field extraction into a single streamlined workflow.

---

## Key Features

- **Unified Pipeline:**  
  Handles the full process from raw resume file → parsed chunks → structured extraction → `ResumeData`.

- **Supports Multiple File Formats:**
  Custom parsers can be added by defined in the variable (housed directly in `ResumeParserFramework`) `FILETYPE_PARSER_MAP` which map filetypes to specific `FileParser` implementations.

  Uses file-specific parsers:
  - `.pdf` → `PDFParser`
  - `.docx` → `WordDocumentParser`


- **Seamless Extraction Integration:**  
  Automatically passes parsed chunks to `ResumeExtractor`, which handles field extraction, fallback strategies, and optional parallelization.

- **Testing Hooks:**  
  Supports `forced_document_chunk_list_output` to bypass file parsing, enabling unit tests with predefined chunk data.

---

## Initialization Parameters

- `chunk_size` (`int`, default=SCANNER_DEFAULTS.CHUNK_SIZE)  
  Maximum characters per text chunk during file parsing.

- `max_file_size_mb` (`float`, default=SCANNER_DEFAULTS.MAX_FILE_SIZE_MB)  
  Maximum allowed file size for parsing.

- `extractor_map` (`Optional[dict[str, list[FieldExtractor]]]`)  
  Optional map of field names to lists of extractor instances. Enables fallback strategies per field.

- `llm_client` (`Optional[LLMClient]`)  
  Optional LLM client shared across all extractors. If one isn't provided then one will be loaded.

- `max_threads` (`int`, default=SCANNER_DEFAULTS.MAX_THREADS)  
  Maximum threads used for parallel extraction in `ResumeExtractor`.

- `loaded_spacy_models` (`Optional[dict]`) / `loaded_hf_models` (`Optional[dict]`)  
  Preloaded caches of SpaCy models or HuggingFace pipelines that will automatically be passed to (and shared across) all extractors. If neither are provided dictionaries that hold these queues will be initiated.

- `forced_document_chunk_list_output` (`Optional[List[DocumentChunk]]`)  
  Overrides the file parser output, useful for testing.

---

## Core Methods

### `_setup_llm_client_and_extractor_map(extractor_map)`

- Verifies or builds the extractor map.
- Ensures all extractors share the same LLM client, SpaCy, and HuggingFace models.
- If no `extractor_map` is provided, generates a default one using `build_default_extractor_map()`.

### `_preload_llm_client()`

- Initializes the LLM client if any extractor requires `"llm"` extraction.
- Ensures a single shared LLM client instance is used.

### `_preload_spacy_models()` / `_preload_hf_models()`

- Preloads required models for all extractors in the map.
- Caches models in `loaded_spacy_models` / `loaded_hf_models` to avoid redundant loads.

### `_parse_file(file_path) -> List[DocumentChunk]`

- Selects the parser based on file extension.
- Returns parsed `DocumentChunk` list.
- Honors `forced_document_chunk_list_output` if provided.

### `parse_resume(file_path) -> ResumeData`

- Public entry-point for full resume parsing.
- Steps:
  1. Parse the file into `DocumentChunk`s.
  2. Run `ResumeExtractor` with configured extractors.
  3. Return populated `ResumeData`.
- Handles extraction failures gracefully by returning an empty `ResumeData`.

---

## Workflow Summary

1. **File Validation:** Checks the file extension against supported formats.
2. **Chunking:** Splits content into manageable `DocumentChunk`s.
3. **Extraction:** Runs `ResumeExtractor` for all fields (name, email, skills, etc.).
4. **Return Structured Data:** Outputs a `ResumeData` object with all extracted fields.
5. **Optional Overrides:** Allows pre-parsed chunks for testing or bypassing file reading.

---

## Example Usage

```python
from src.parse_classes.resume_extractor.resume_parser_framework import ResumeParserFramework```

framework = ResumeParserFramework()
resume_data = framework.parse_resume("path/to/resume.pdf")
```

This provides a single-call API to convert a resume file into structured information with robust field extraction and fallback support.
