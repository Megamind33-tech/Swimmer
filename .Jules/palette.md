## 2024-05-29 - Initializing Palette Journal\n**Learning:** Started tracking UX and accessibility patterns in this app.\n**Action:** Will log critical insights here.

## 2026-05-29 - Responsive Navigation Accessibility
**Learning:** The app's navigation UI renders both landscape (icon-only desktop) and portrait (icon+text mobile) elements. Icon-only elements are prone to missing semantic context and redundant screen reader noise if the icon isn't hidden.
**Action:** Always add `title` and `aria-label` to navigation buttons while explicitly hiding child SVG/Lucide icons using `aria-hidden="true"`. Use `aria-current="page"` to clearly demarcate the active tab for assistive tech.
