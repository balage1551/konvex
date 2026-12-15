---
"@balage1551/konvex-editable-line": patch
---

Remove the `./style.css` export. It has pointed at a missing `dist/index.css` since 1.5.0, when the toolbar styles moved to core's `KonvexContextToolbar`; editable-line ships no CSS of its own. If you imported `@balage1551/konvex-editable-line/style.css`, import `@balage1551/konvex/style.css` instead.
