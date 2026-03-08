# Palette's Journal - UX & Accessibility Lessons

## 2025-05-14 - [Enter to Send in Chat Interfaces]
**Learning:** In chat applications, users expect the 'Enter' key to send messages as it mimics popular messaging platforms. However, 'Shift+Enter' must be preserved for multi-line input to avoid frustration when composing longer messages.
**Action:** Always implement a keydown listener on chat textareas that triggers the send function on 'Enter' (without Shift) and prevents the default newline behavior only in that specific case.

## 2025-05-14 - [Security in Monolithic Files]
**Learning:** When working with monolithic HTML files that contain both logic and configuration, it is extremely easy to accidentally overlook hardcoded secrets (like API keys) that should be in environment variables or configuration files.
**Action:** Always grep for "KEY", "SECRET", or "API" when touching large monolithic files to ensure no sensitive data is being committed, even if not directly modified by the current task.
