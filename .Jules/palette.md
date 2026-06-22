## 2025-06-22 - [Accessibility & Security Polish]
**Learning:** Glassmorphism UIs often rely on icon-only buttons with tooltips (titles) which are insufficient for screen readers. Additionally, monolithic HTML files can accidentally leak API keys if not carefully audited.
**Action:** Always add explicit `aria-label` attributes to icon-only buttons (static and dynamic) and use a global `:focus-visible` style for keyboard navigation. Always grep for "AIzaSy" to ensure no Gemini API keys are leaked before submission.
