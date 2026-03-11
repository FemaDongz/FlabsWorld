## 2025-03-11 - [Enter to Send & Button Accessibility]
**Learning:** In chat-based interfaces, users expect the `Enter` key to send messages by default, with `Shift+Enter` reserved for new lines. Providing `aria-label` for icon-only buttons is crucial for screen reader users who cannot rely on visual cues or `title` attributes alone.
**Action:** Always implement standard chat keyboard shortcuts (Enter to Send) and ensure every icon-only button has a descriptive `aria-label` mirrored from its `title`.
