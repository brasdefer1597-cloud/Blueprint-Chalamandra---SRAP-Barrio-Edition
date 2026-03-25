## 2024-05-24 - [Fix XSS Bypass in sanitizeHTML]
**Vulnerability:** XSS payload bypass via control characters and newlines in attributes (e.g., `java\nscript:alert(1)`).
**Learning:** Using `trim()` on attribute values is insufficient for security checks. Browsers ignore whitespace and control characters in URLs and event handlers, allowing obfuscated XSS payloads to execute.
**Prevention:** Explicitly strip all control characters and whitespaces using `replace(/[\x00-\x20\x7f-\xa0\n\r\t]/g, "")` before checking for malicious schema prefixes like `javascript:`, `data:`, or `vbscript:`.
