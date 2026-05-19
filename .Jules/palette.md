## 2025-05-22 - [Accessibility: ARIA labels in Monolithic UIs]
**Learning:** In large monolithic HTML files where buttons and inputs are managed by complex state-driven JavaScript, adding static ARIA labels is not enough. Dynamic UI updates must sync 'aria-label' with 'title' to ensure screen reader users receive the same state feedback as sighted users.
**Action:** When modifying buttons that change title/icon dynamically, always update 'aria-label' in the same logic block.
