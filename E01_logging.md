# Logging Overview

The `logging.py` module provides a centralized factory (`LoggerFactory`) for creating loggers with consistent behavior across the Simple Resume Parser.

---

## Local Logging Behavior

When running locally (development or test environment):

### **Test logs**  
  All test execution logs are written to: `logs/tests/`

Each test run generates a timestamped log file to prevent overwrites.

### **Field extraction failure logs**

Individual extraction failures are logged on a per-field basis.

For example:`logs/extraction_failures/name/`, `logs/extraction_failures/skills/`

Each method or extractor that fails writes its logs to a timestamped file inside the corresponding field subfolder.

- **Console output**  
Optionally, logs can also be printed to the console alongside file logging.

---

### AWS / Cloud Logging

- Cloud logging (e.g., AWS CloudWatch) is supported but not enabled by default.  
- If configured and the `watchtower` package is installed, logs can be sent to CloudWatch for staging or production environments.  
- This allows centralized logging for production deployments in the future.
