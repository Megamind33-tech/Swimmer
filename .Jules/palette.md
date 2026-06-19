## 2024-06-19 - Accessible Form Controls in Settings
**Learning:** Settings toggles in games often use custom visual representations instead of native HTML controls. Without appropriate `role="switch"` and `aria-checked` attributes, these interactive toggles are announced simply as "buttons" by screen readers, hiding their state.
**Action:** Always add `role="switch"` and `aria-checked={state}` to custom toggle buttons, and hide the decorative indicator elements with `aria-hidden="true"`.
