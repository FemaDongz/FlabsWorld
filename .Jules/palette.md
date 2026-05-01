## 2026-05-01 - [Accessibility] Widespread Missing ARIA Labels on Icon Buttons
**Learning:** Monolithic HTML applications in this repository often use `title` attributes on icon-only buttons for tooltips but omit `aria-label`, making them less accessible to screen readers.
**Action:** Always verify that every `.glass-icon-button` or icon-only `<button>` has a descriptive `aria-label` that matches or improves upon its `title`.
