## 2026-06-20 - [Icon Button Accessibility]
**Learning:** In glassmorphism UIs with many icon-only buttons, relying solely on 'title' attributes for tooltips is insufficient for screen readers and keyboard navigation.
**Action:** Always provide explicit 'aria-label' attributes for interactive icon-only elements and ensure they are updated dynamically if the button's state or title changes (e.g., Send/Stop buttons).
## 2026-06-20 - [Header Contrast in Dark Mode]
**Learning:** Secondary text colors (e.g., #a8adb4) may fail accessibility contrast requirements when used for large, primary headings against dark, semi-transparent backgrounds.
**Action:** Use primary text color (e.g., #e8eaed) for central welcome headings to ensure high legibility and compliance.
