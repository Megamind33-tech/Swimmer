## 2023-10-27 - Responsive Markup Duplication Pattern
**Learning:** This application uses a pattern of duplicated responsive markup (e.g., rendering separate structural blocks for desktop and mobile simultaneously, like in Navigation.tsx).
**Action:** When adding accessibility enhancements such as `aria-label`, `aria-hidden`, or `aria-current`, they must be explicitly applied to *both* structural versions (desktop and mobile) to prevent severe regressions or inconsistent screen reader experiences depending on viewport size.
