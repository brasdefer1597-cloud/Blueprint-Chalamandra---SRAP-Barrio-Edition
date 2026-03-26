## 2024-03-26 - XSS Obfuscation Bypass in Sanitizer
**Vulnerability:** XSS vulnerability via obfuscated `javascript:` payloads in `href` attributes.
**Learning:** Checking for `javascript:` or `data:` prefixes after simple `.trim()` is insufficient, as attackers can use control characters (e.g., `\x01`) or internal whitespace (`java\nscript:`) to bypass checks.
**Prevention:** Explicitly strip all control characters and whitespaces (`value.replace(/[\x00-\x20\x7f-\xa0\n\r\t]/g, "")`) before prefix checks.
