## 2024-05-24 - Add ARIA Labels to Icon-Only Buttons
**Learning:** Found multiple icon-only close and profile buttons missing accessible names, leading to poor screen reader experience in critical overlays.
**Action:** Adding explicit `aria-label` and `title` to icon-only interactive elements and explicitly hiding the SVG via `aria-hidden='true'` to avoid redundant announcements.
