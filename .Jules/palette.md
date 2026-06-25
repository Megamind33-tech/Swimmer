## 2025-02-12 - Navigation Responsive UX Parity
**Learning:** Responsive UI components that use dual DOM node rendering (separate desktop and mobile structures for the same logical component) are highly susceptible to accessibility regression when a11y attributes are only applied to one variant.
**Action:** Always ensure that `aria-label`, `aria-hidden`, and `aria-current` enhancements are mirrored precisely across all duplicated structural elements (e.g., both landscape side-nav and portrait bottom-nav) to ensure complete screen reader accessibility regardless of the viewport size.
