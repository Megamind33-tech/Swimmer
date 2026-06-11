## 2026-06-11 - Add ARIA Labels and Clean decorative elements on custom Navigation/TopHUD icon buttons
**Learning:** Found an accessibility issue pattern specific to this app's components, where decorative nested elements inside icon-only buttons (like Lucide icons, decorative indicators) are not explicitly hidden, and there is a lack of aria-labels in responsive custom icon buttons.
**Action:** Always add `aria-label`/`title` and apply `aria-hidden='true'` to decorative child elements to prevent redundant or confusing screen reader announcements.
