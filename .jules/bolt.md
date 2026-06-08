## 2024-05-20 - Caching Static DOM elements\n**Learning:** The application uses plain JavaScript in  where static DOM elements were being repetitively fetched using `document.getElementById` on every function call. This was a missed opportunity for caching.\n**Action:** Extract repetitive `document.getElementById` calls into a module-scoped constant object, to prevent layout recalculations.
## 2024-05-20 - Caching Static DOM elements
**Learning:** The application uses plain JavaScript in `index.html` where static DOM elements were being repetitively fetched using `document.getElementById` on every function call. This was a missed opportunity for caching.
**Action:** Extract repetitive `document.getElementById` calls into a module-scoped constant object, to prevent redundant lookups.
## 2024-06-08 - [Avoid cssText Overwrites for Targeted Updates]
**Learning:** Overwriting `cssText` with hardcoded layout properties redundantly applies styles already handled by CSS classes, causing measurable layout recalculation overhead and risking erasing important inline properties compared to a targeted single property update.
**Action:** Use targeted property updates (e.g., `element.style.background = '...'`) instead of replacing the entire `cssText` string for dynamic visual changes.
