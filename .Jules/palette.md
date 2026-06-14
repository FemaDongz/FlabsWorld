## 2026-06-14 - Accessibility and State Synchronization in Glassmorphism UIs
**Learning:** In highly dynamic glassmorphism interfaces, relying solely on static `aria-label` attributes is insufficient for screen reader users when button functions (like 'Send' becoming 'Stop' or 'Save Changes') change via JavaScript.
**Action:** Always implement a synchronization pattern where `aria-label` is updated programmatically whenever the `title` or visual state of a button is modified by JavaScript.
