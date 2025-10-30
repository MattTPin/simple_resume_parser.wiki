# 1. File Parsers
File Parsers handle the reading and parsing of different file formats into text that can be analyzed by extractors.

- **FileParser** (abstract base class)  
  The base class from which all specific file parsers inherit.
- **PDFParser**  
  Parses PDF files (`.pdf`) using PyMuPDF.
- **WordParser**  
  Parses Word documents (`.docx`) using `docx2txt`.

## Output

All file parsers return their output as a list of DocumentChunk objects. Each DocumentChunk contains:

- chunk_index – the sequential number of the chunk within the document (starting at 1).

- text – the text content of the chunk.

Returning a list of DocumentChunks ensures that the order of the text is preserved, making it easy to reconstruct the document or process it in sequential order.


## Chunking Strategy

To facilitate text analysis, large documents are split into smaller, manageable segments called DocumentChunks. This chunking prevents memory issues and enables downstream processes like LLM Querying or NLP tasks to operate efficiently on large texts.

- Word-Safe Splitting:
    Chunking avoids splitting words in the middle by extending the chunk boundary to the next whitespace character. This may cause chunks to slightly exceed the specified chunk_size.

## Configuration

### Chunk Size

- Chunk Size Configuration:
    Each parser can accept a chunk_size parameter, which specifies the approximate number of characters per chunk. If chunk_size is None or less than 1, the entire file is returned as a single chunk.

The `SCANNER_DEFAULTS.CHUNK_SIZE` variable in `src.config` can be adjusted to change the default chunking size. It was initially set to 500.

Usage Example:

```python
from src.parse_classes.file_parser.file_parsers import PDFParser

parser = PDFParser(file_path="resume.pdf", chunk_size=1000)
chunks = parser.parse()  # returns a list of DocumentChunk objects
```

This strategy ensures that text is split in a logical and readable way while maintaining sequential chunk indexing.

### Maximum File Size
To prevent excessively large files from being uploaded, the file parsers enforce a maximum file size. This limit is configurable via the `SCANNER_DEFAULTS` dictionary in `src.config` and was initially set to **25 MB**. You can override this on a per-parser basis by providing the `max_file_size_mb` parameter when instantiating a parser:

```python
from src.parse_classes.file_parser.file_parsers import PDFParser

parser = PDFParser(file_path="resume.pdf", max_file_size_mb=50)
```

If a file exceeds the specified limit, a FileTooLargeError will be raised.

## Adding Support For New Filetypes

The framework is designed to be extensible. To add support for a new file type:

1. Create a New Parser Class:
    Create a new file or class in src.parse_classes.file_parser that inherits from FileParser.

2. Implement the parse Method:
    The new parser must implement the parse method, which returns a list of DocumentChunk objects. This method should handle reading the specific file format and optionally apply chunking.

3. Register the Parser:
    To enable automatic filetype detection, add the new parser to the FILETYPE_PARSER_MAP in resume_parse_framework.py. The map links file extensions to their corresponding parser classes.

Once registered, files with the new extension will automatically be processed using your custom parser.

This approach allows the parsing framework to remain modular and extensible while ensuring all files are processed consistently and efficiently.