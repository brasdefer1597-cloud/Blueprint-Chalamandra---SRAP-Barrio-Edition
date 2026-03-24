## 2024-05-22 - [Event Handling Redundancy]

**Learning:** The codebase heavily utilizes inline `onclick` handlers (e.g., `onclick="renderLevel(0)"`) alongside programmatically added event listeners for accessibility (e.g., `keydown` to trigger `click()`). This dual approach creates a split in event logic.
**Action:** When optimizing or refactoring, prioritize unifying event handling (e.g., using delegation for both clicks and keyboard events) to reduce code duplication and potential sync issues, while respecting the existing inline handler pattern for now.

## 2024-05-22 - [DOM Manipulation Efficiency]

**Learning:** Frequent UI updates using `innerHTML` on static containers (like `#chaos-metric-display`) force unnecessary re-parsing and layout thrashing.
**Action:** For high-frequency updates, use static HTML structures with specific ID targets (e.g., `<span id="metric-val">`) and update `textContent` and `className` directly. This preserves the DOM tree and improves rendering performance.

## 2026-03-24 - [DOM Dirty Checking Type Mismatch]
**Learning:** When implementing DOM dirty checking to prevent layout thrashing (e.g., `element.textContent !== value`), numeric state values (like `insightPoints: 0`) will fail strict equality checks against `textContent`, which always returns a string. This causes the dirty check to fail and the DOM to write anyway.
**Action:** Always explicitly cast numeric state values to strings (e.g., `String(val)`) before comparing them against DOM properties like `textContent` during performance optimizations.
