## 2025-06-08 - [Accessibility]
**Learning:** For glassmorphism UIs with many icon-only buttons, relying solely on the `title` attribute is insufficient for screen readers; explicit `aria-label` attributes are mandatory for accessibility. Dynamic buttons like the send/stop button must have their `aria-label` synchronized with their visual state changes.
**Action:** Always include `aria-label` for icon buttons and ensure JS logic updates them when the button's purpose changes.

## 2025-06-08 - [Wait for Visibility]
**Learning:** Large monolithic HTML files with complex loading sequences may require waiting for specific initialization markers (like `#app-layout-container.visible`) in Playwright to avoid blank screenshots.
**Action:** Use specific visibility selectors instead of just presence when capturing screenshots of complex UIs.
