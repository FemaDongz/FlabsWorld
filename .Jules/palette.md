## 2025-03-19 - Input Area Focus Feedback in Glassmorphism UI
**Learning:** In glassmorphism UIs with transparent textareas, a standard text cursor might not provide enough visual feedback that the input area is active. Applying `:focus-within` to the parent container allows for a broader highlight (like a border or glow) that encompasses the entire input suite (buttons + textarea).
**Action:** Use `:focus-within` on complex input containers to provide a unified "active" state highlight.
