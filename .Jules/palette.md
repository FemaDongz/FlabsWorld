# Palette's Journal - Critical UX/Accessibility Learnings

This journal tracks critical UX and accessibility learnings.

Format:
## YYYY-MM-DD - [Title]
**Learning:** [UX/a11y insight]
**Action:** [How to apply next time]

---
## 2025-03-22 - [Accessibility & Interaction]
**Learning:** Icon-only buttons without `aria-label` are inaccessible to screen readers even if they have a `title`. Dynamic state changes (like Send to Stop) must update both for consistency. "Enter to Send" is a standard expectation in chat interfaces that significantly improves the flow of interaction. Focus-within provides much-needed visual feedback in glassmorphism designs.
**Action:** Always include `aria-label` on icon-only buttons. Sync `aria-label` with `title` in JS. Implement "Enter to Send" while preserving "Shift+Enter" for multi-line input. Use `:focus-within` to highlight active containers.
