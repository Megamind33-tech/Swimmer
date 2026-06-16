## 2024-06-16 - Responsive Navigation ARIA States
**Learning:** This app frequently renders duplicate navigation blocks for desktop and mobile simultaneously. Modifying accessibility attributes like `aria-label` or `aria-current` on just one structure (e.g., desktop side nav) causes severe screen reader confusion when the app switches breakpoints.
**Action:** Always verify if a component has dual responsive implementations in the same file and apply ARIA enhancements (like `aria-label`, `aria-hidden`, and `aria-current`) symmetrically across all structural variations to ensure parity.
