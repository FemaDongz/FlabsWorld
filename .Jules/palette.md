## 2025-03-24 - Accessibility: ARIA Labels for Icon-only Buttons
**Learning:** Icon-only buttons are completely inaccessible to screen reader users if they lack descriptive `aria-label` attributes. While `title` attributes provide a tooltip for mouse users, they are not a reliable substitute for `aria-label` in assistive technologies.
**Action:** Always ensure every icon-only button has an `aria-label` that clearly describes its function, mirroring the `title` attribute if one is present.

## 2025-03-24 - Security: Masking API Keys
**Learning:** Hardcoded API keys in monolithic HTML files are a critical security risk. Masking them with placeholders (e.g., `YOUR_GEMINI_API_KEY_HERE_XXXXXXXXX_30_CHARS`) is necessary before submission, but the placeholder must be long enough (>= 30 chars) to prevent the application's logic from disabling features (like chat).
**Action:** Use a sufficiently long placeholder for API keys to maintain UI functionality while ensuring security.
