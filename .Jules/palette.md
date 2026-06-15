## 2024-11-20 - Navigation Accessibility
**Learning:** Adding accessible names (`aria-label`) and state (`aria-current`) to icon-heavy navigation, while hiding the decorative nested elements (`aria-hidden="true"`), is essential to prevent redundant or confusing screen reader announcements, especially when responsive layouts duplicate markup.
**Action:** Always add `aria-label`, `title`, and `aria-current` to navigation elements, and ensure child icons and visually toggled text use `aria-hidden="true"`.
