## 2024-05-14 - Responsive Navigation Accessibility Parity
**Learning:** The application uses duplicate responsive markup for navigation (side nav for desktop, bottom nav for mobile). Applying accessibility attributes like `aria-label` or `aria-current` to only one structure causes severe screen reader regressions for users on the other form factor.
**Action:** When updating generic UI elements that have separate desktop/mobile implementations, strictly ensure that accessibility enhancements are applied consistently to both structural versions.
