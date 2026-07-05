## 2024-05-24 - Accessibility improvements for navigation block
**Learning:** Adding standard accessibility attributes like aria-label, title, aria-current, and aria-hidden to navigation buttons is a textbook example of high-quality micro-UX improvements.
**Action:** When adding aria-label to buttons, ensure decorative child elements are explicitly hidden from assistive tech to prevent redundant screen reader announcements (e.g., use aria-hidden="true" for SVG/Lucide icons). Apply these enhancements consistently to both structural versions of a component to prevent severe regressions.
