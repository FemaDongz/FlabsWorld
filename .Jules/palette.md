## 2025-05-14 - [Input Interaction]
**Learning:** Adding 'Enter to Send' functionality to a chat interface significantly improves the flow of conversation for keyboard users, but must be carefully implemented to allow Shift+Enter for multi-line input to avoid frustration.
**Action:** Always check if a textarea in a chat UI has 'Enter to Send' and implement it as a standard micro-UX improvement if missing.

## 2025-05-14 - [Visual Feedback]
**Learning:** In glassmorphism UIs, standard borders might be subtle. Using :focus-within on an input container allows for a more prominent and elegant focus state that encompasses the entire interaction area.
**Action:** Apply :focus-within styles to multi-element input areas to provide clear visual cues of activity.
