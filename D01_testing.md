## Testing Overview

Simple Resume Parser uses **pytest** as the primary testing framework. All tests are executed using pytest, and logging is integrated to provide detailed output during test runs.

---

### Running Tests

To run the tests, use the following command from the project root:

```bash
pytest
``` 

or, if you want to specify an LLM test mode:

```bash
pytest --llm-mode=mock_only       # default, uses mock LLM responses
pytest --llm-mode=basic_only      # minimal live LLM queries
pytest --llm-mode=full            # all live LLM queries
``` 

---

### Test Directory Structure

- The `tests/` folder mirrors the `src/` folder structure to make it easier to locate corresponding tests for each module.
- Example:

```text
src/
├─ parse_classes/
│  ├─ field_extractor/
│  └─ file_parser/
tests/
├─ test_parse_classes/
│  ├─ field_extractor/
│  └─ file_parser/
``` 

- This organization allows developers to quickly find or add tests relevant to any source module while keeping the project structure intuitive.








---

### `conftest.py` and LLM Test Modes

The `conftest.py` file provides setup and configuration for pytest, including:

1. **Test Logging**
   - Each test session is logged using a dedicated logger.

2. **LLM Test Modes**
   - Tests are designed to run under three LLM modes to avoid unnecessary live queries, save cost, and speed up testing:
     - `mock_only` (default): All LLM calls are stubbed with mock responses.
     - `basic_only`: A minimal subset of live LLM queries is executed to validate core functionality.
     - `full`: All tests use live LLM queries.

3. **Test Categorization**
   - Some tests, such as those in **ResumeParserFramework** and **ResumeExtractor** tests always use mock LLM responses, because their primary goal is to verify orchestration logic rather than field extraction accuracy.
   - **FieldExtractor** tests that use LLMs generally have tests that only run in `basic_only` mode to verify that the LLM extraction works in practice. Edge case logic can be safely tested with mock LLM responses.

4. **Field Extraction Behavior**
   - Failure to extract a field is **not considered a test failure**.
   - Instead, warnings are raised to indicate potential weaknesses or limitations.
   - This reflects real-world conditions where perfect extraction is impossible, particularly for challenging or diverse test data such as complex names.
   - The goal of warnings is to provide insights on the extraction method's performance, not to guarantee perfect results.