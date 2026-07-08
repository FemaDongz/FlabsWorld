## 2025-05-22 - [Accessibility & Security Polish]
**Learning:** Icon-only buttons in the glassmorphism UI lacked `aria-label` attributes, relying solely on `title`, which is insufficient for screen readers. Additionally, hardcoded API keys were present in the monolithic HTML files.
**Action:** Always implement `aria-label` for interactive elements and ensure they sync with dynamic `title` updates. Use secure placeholders for API keys in the codebase.
