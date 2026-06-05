## 2025-06-05 - Icon-only Button Accessibility
**Learning:** In glassmorphism UIs with many icon-only buttons, relying solely on the `title` attribute for tooltips fails to provide adequate information for screen reader users. Furthermore, when button states change dynamically (e.g., from 'Send' to 'Stop'), the accessibility label must be updated in sync with the visual and functional change.
**Action:** Always provide explicit `aria-label` attributes for icon-only buttons and implement dynamic updates for these labels in the state management logic when the button's purpose changes.
