## 2025-05-14 - Accessible Glassmorphism Focus States
**Learning:** Dark mode glassmorphism interfaces often lack sufficient visual contrast for default browser focus states, making keyboard navigation difficult for users with low vision or those who rely on keyboard shortcuts.
**Action:** Implement explicit `*:focus-visible` high-contrast outlines (e.g., 2px solid with offset) and use `:focus-within` on interactive containers (like input wrappers) to provide redundant visual cues that "paint" the active area.
