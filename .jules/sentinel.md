## 2024-05-17 - DOMParser Null Character XSS
**Vulnerability:** XSS via null characters (\0) in javascript: URIs bypassing sanitizeHTML.
**Learning:** DOMParser converts null characters (\0) to the Unicode replacement character (\uFFFD). If not stripped before checking prefixes, it bypasses validations like value.startsWith('javascript:').
**Prevention:** Strip control characters ([\x00-\x20]) and the Unicode replacement character (\uFFFD) from attribute values before validation.
