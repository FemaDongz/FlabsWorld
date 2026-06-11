## 2025-05-24 - [Visual Feedback in Glassmorphism UIs]
**Learning:** Glassmorphism and dark-mode interfaces often suffer from poor focus visibility, as default browser outlines can be obscured by translucent backgrounds or dark color schemes. Relying solely on `title` for icon buttons also excludes screen reader users.
**Action:** In glassmorphism designs, implement high-contrast `*:focus-visible` rings and use `:focus-within` on containers (like input wrappers) to provide clear spatial feedback. Always pair `title` attributes with explicit `aria-label` tags for all interactive elements.
