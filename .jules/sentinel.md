## 2024-05-18 - XSS Bypass in Custom HTML Sanitizer
**Vulnerability:** The `sanitizeHTML` function relied on `.trim()` to clean attribute values before validating scheme prefixes (`javascript:`, `data:`). This allowed attackers to bypass the validation by inserting control characters or whitespaces within the attribute value.
**Learning:** Custom HTML sanitization must account for obfuscated inputs. `.trim()` only removes leading and trailing whitespaces, failing to address internal obfuscation techniques.
**Prevention:** Explicitly strip all control characters and whitespaces (e.g., `value.replace(/[\x00-\x20\x7f-\xa0\n\r\t]/g, "")`) before checking for potentially malicious scheme prefixes to prevent XSS.
