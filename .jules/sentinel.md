## 2024-03-24 - XSS Bypass in DOMParser Sanitizer
**Vulnerability:** XSS bypass due to unstripped control characters and missing vbscript: check in custom HTML sanitizer.
**Learning:** DOMParser parses null characters into \uFFFD. If not stripped, attackers can bypass javascript: prefix checks by prefixing with \uFFFD or control characters.
**Prevention:** Strip [\x00-\x20\uFFFD] from attribute values before checking prefixes and include all malicious schemes like vbscript:.
