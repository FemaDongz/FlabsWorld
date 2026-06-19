## 2026-06-19 - [Aria Labels for Icon Buttons]
**Learning:** Icon-only buttons in the glassmorphism UI require explicit `aria-label` attributes for accessibility, as the `title` attribute is not consistently read by screen readers.
**Action:** Always add `aria-label` to icon-only buttons and update them dynamically if the button's state changes.
