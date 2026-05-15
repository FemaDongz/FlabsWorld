## 2025-03-24 - [Synchronized Accessibility Labels]
**Learning:** In monolithic HTML applications with interactive elements that change state dynamically (e.g., a "Send" button that becomes "Stop" or "Save"), providing a static `aria-label` in the HTML is insufficient for screen reader users. The accessibility label must be updated in tandem with the `title` and icon changes in JavaScript.
**Action:** When modifying buttons with dynamic functionality, ensure the `setAttribute('aria-label', ...)` call is included in the state transition logic.

## 2025-03-24 - [Keyboard Navigation Visibility]
**Learning:** Glassmorphism UIs often have subtle borders and backgrounds that can make default browser focus rings hard to see.
**Action:** Use `*:focus-visible` to provide high-contrast, themed focus indicators (e.g., `outline: 2px solid var(--primary-color)`) that respect user interaction mode (keyboard vs. mouse).
