## 2025-05-15 - Improving Visual Feedback in Glassmorphism UIs
**Learning:** In UIs with glassmorphism (transparency and blur), standard focus states on child elements (like textareas) may not provide enough visual context. Applying `:focus-within` to the parent container (e.g., `#input-area-wrapper`) creates a clearer 'active zone' by updating the background and border of the entire group.
**Action:** Always consider parent-level styling for focus states in grouped input components to improve visual hierarchy and accessibility.

## 2025-05-15 - Accessibility for Icon-Only Buttons
**Learning:** Icon-only buttons often rely on `title` attributes for tooltips, but screen readers require `aria-label` for reliable identification.
**Action:** Ensure all icon-only buttons in the chatbot interface have an `aria-label` that matches their `title` or descriptive purpose.
