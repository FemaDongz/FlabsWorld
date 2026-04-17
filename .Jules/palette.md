## 2026-04-17 - [Accessibility & Focus States]
**Learning:** Icon-only buttons in glassmorphism UIs often lack clear focus indicators and screen reader labels, which can make navigation difficult for accessibility-reliant users. Applying `:focus-within` to container wrappers provides a cohesive visual cue for active input zones.
**Action:** Always ensure icon-only buttons have `aria-label` attributes and implement container-level focus states for complex input components to enhance both a11y and UX feedback.
