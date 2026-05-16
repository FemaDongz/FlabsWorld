## 2025-05-14 - [Enter to Send]
**Learning:** For chat-based applications, implementing "Enter to Send" while preserving "Shift+Enter" for new lines is a critical accessibility and UX pattern that aligns with user expectations from other platforms.
**Action:** Always check if chat interfaces support this keyboard shortcut and implement it if missing, ensuring `event.preventDefault()` is used to prevent newline insertion on send.

## 2025-05-14 - [Security Masking]
**Learning:** Hardcoded API keys in client-side HTML/JS files are high-risk vulnerabilities. In monolithic projects without environment variable support, masking these keys with descriptive placeholders is necessary for security.
**Action:** Scan for `API_KEY` or `ACTUAL_API_KEY` constants in monolithic HTML files and replace them with secure placeholders like `YOUR_GEMINI_API_KEY_HERE_XXXXXXXXX_30_CHARS`.
