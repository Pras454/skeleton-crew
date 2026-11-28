# Tasks — Skeleton Crew

Numbered implementation checklist. Each task maps to one or more requirements. Work through them in order; shared infrastructure first, then per-app, then integration.

---

## Phase 1 — Shared skeleton

### 1. Scaffold repo structure ✅
- Create `skeleton/`, `apps/pantry-phantom/`, `apps/graveyard-shift/` directories.
- Create stub files: `skeleton/skeleton.html`, `skeleton/README.md`, `apps/pantry-phantom/index.html`, `apps/graveyard-shift/index.html`, `index.html`, `README.md`, `LICENSE`.
- **Requirement:** 1, 4, 5

### 2. Implement `skeleton/skeleton.html` ✅
- Storage key `skeleton-crew:v1`.
- Inline CSS: dark theme (`#0d0d0d` bg, `#1a1a1a` surface, `#c084fc` accent, `#f0f0f0` text), system-ui font, mobile-first single-column layout, focus ring on all interactive elements.
- HTML structure: `<header>` with `#stats` (aria-live="polite"), `<main>` with `#item-form`, `#controls` (search input), `#item-list` (role="list"), `#empty-state`.
- JS: `state`, `load()`, `save()`, `render()`, `renderStats()`, `renderList()`, `itemToHTML()`, form submit handler (add + edit mode via `#edit-id`), delete handler with `confirm()`, badge variants `badge--ok / badge--warn / badge--danger`.
- Verify: add/edit/delete works; data survives reload; empty state shows when list is empty; usable at 360 px.
- **Requirement:** 1

### 3. Write `skeleton/README.md` ✅
- Document the four steps to fork the skeleton into a new app: (1) copy the file, (2) change `STORAGE_KEY`, (3) replace item fields in the form and `itemToHTML`, (4) adjust badge logic.
- **Requirement:** 1 (AC 4)

---

## Phase 2 — Pantry Phantom

### 4. Implement form and data model ✅
- Storage key `pantry-phantom:v1`.
- Form fields: name (text, required), qty (number, required, min 1), unit (text, required), category (text, optional), expiry (date, optional).
- Validation: name non-empty, qty positive number, unit non-empty, expiry matches `YYYY-MM-DD` if provided.
- Errors written to `#form-error`.
- **Requirement:** 2 (AC 1, 5)

### 5. Implement expiry badge logic ✅
- Compute `today` and `threshold` (today + 3 days) as ISO strings on each `render()` call.
- Apply badge rules: `expiry < today` → `badge--danger` "Expired"; `expiry <= threshold` → `badge--warn` "Expires soon"; otherwise → `badge--ok` "OK".
- Items with no expiry carry no badge.
- **Requirement:** 2 (AC 2)

### 6. Implement sort and stats ✅
- Sort list by `expiry` ascending; items without expiry sort last.
- Stats header pills: Total, Expires soon (count with `expiry > today && expiry <= threshold`), Expired (count with `expiry < today`).
- **Requirement:** 2 (AC 1, 3)

### 7. Implement search and category filter ✅
- Text search: case-insensitive substring match on `name`.
- Category `<select>`: options built dynamically from distinct categories in `state.items` plus an "All" option at the top; rebuilt on every `render()` call preserving current selection.
- Both filters apply simultaneously (AND logic).
- **Requirement:** 2 (AC 4)

### 8. Verify Pantry Phantom end-to-end ✅
- Add several items with varying expiry dates (past, within 3 days, future); confirm badges, sort order, and stat counts are correct.
- Edit an item; confirm change persists on reload.
- Delete an item; confirm it is removed and stats update.
- Filter by category and search by name; confirm only matching items show.
- Resize to 360 px; confirm no horizontal scrolling.
- **Requirement:** 2, 5

---

## Phase 3 — Graveyard Shift

### 9. Implement form and data model ✅
- Storage key `graveyard-shift:v1`.
- Form fields: worker (text, required), date (date, required), start time (time, required), end time (time, required).
- Validation: worker non-empty, date matches `YYYY-MM-DD`, start and end time match `HH:MM`, start ≠ end.
- **Requirement:** 3 (AC 1, 5)

### 10. Implement overnight shift detection and helper functions ✅
- `dateTimeToMs(date, time)`: returns `new Date(\`\${date}T\${time}:00\`).getTime()`.
- `shiftEndMs(shift)`: detects overnight (endTime ≤ startTime) and adds 86 400 000 ms if so.
- `isNightShift(shift)`: true when `startTime >= '21:00' || startTime <= '06:00'`.
- **Requirement:** 3 (AC 2, 3)

### 11. Implement consecutive-nights flag ✅
- Per worker: collect night shifts, sort by date ascending.
- Walk list counting consecutive calendar days (gap of exactly 1 day = consecutive; larger gap resets counter).
- Run length > 5: flag every shift in that run with `badge--warn` "Too many nights in a row".
- **Requirement:** 3 (AC 2)

### 12. Implement short-rest flag ✅
- Per worker: sort all shifts by start datetime ascending.
- For each adjacent pair: `restMs = startMs[i+1] - shiftEndMs[i]`.
- `restMs < 11 * 3600 * 1000`: flag the later shift with `badge--danger` "Short rest".
- A shift may carry both flags simultaneously.
- **Requirement:** 3 (AC 3)

### 13. Implement sort and stats ✅
- Sort list by `date` ascending, then `startTime` ascending within same date.
- Stats header pills: Total shifts, Workers (distinct worker count), Flagged workers (distinct workers with ≥ 1 flagged shift).
- **Requirement:** 3 (AC 4)

### 14. Implement search ✅
- Case-insensitive substring match on `worker`.
- **Requirement:** 3 (AC 4)

### 15. Verify Graveyard Shift end-to-end ✅
- Add a worker with 6 consecutive night shifts; confirm all 6 are flagged "Too many nights in a row" and stats show 1 flagged worker.
- Add a shift with < 11 h rest after a previous shift; confirm it is flagged "Short rest".
- Confirm flags clear after editing shifts so they no longer violate rules.
- Edit and delete shifts; confirm stats recompute and data persists on reload.
- Resize to 360 px; confirm no horizontal scrolling.
- **Requirement:** 3, 5

---

## Phase 4 — Landing page

### 16. Implement `index.html` ✅
- Static HTML, no JavaScript.
- Inline CSS matching app theme.
- Project name, one-paragraph description of skeleton-plus-two-apps concept.
- Links to `skeleton/skeleton.html`, `apps/pantry-phantom/index.html`, `apps/graveyard-shift/index.html`.
- Zero network requests (no CDN, no external fonts).
- **Requirement:** 4

---

## Phase 5 — Cross-cutting checks

### 17. Accessibility audit ✅
- Confirm every `<input>` and `<select>` has a `<label>` with matching `for`/`id`.
- Confirm focus outlines are visible on all interactive elements across all three app files and the landing page.
- Confirm all badges carry text labels.
- Confirm `#stats` has `aria-live="polite"` in skeleton and both apps.
- **Requirement:** 5 (AC 2)

### 18. Zero-network-request audit ✅
- Open each file from a local path (no server). Confirm DevTools Network tab shows no external requests in skeleton, both apps, and landing page.
- **Requirement:** 5 (AC 1)

### 19. LocalStorage persistence audit ✅
- In each app, add data, close the tab, reopen; confirm data is present.
- Confirm storage keys are namespaced: `skeleton-crew:v1`, `pantry-phantom:v1`, `graveyard-shift:v1`.
- **Requirement:** 1 (AC 2), 2 (AC 5), 3 (AC 5), 5 (AC 3)

### 20. Shared-pattern sync check ✅
- Confirm `state`/`load`/`save` shape, `render()` structure, form-handling pattern, and badge class names are identical across `skeleton/skeleton.html`, `apps/pantry-phantom/index.html`, and `apps/graveyard-shift/index.html`.
- **Requirement:** 1, 5
- **Note (Phase 3):** Synced three shared-pattern improvements to skeleton and both apps: `.field-row` CSS, `scrollIntoView` in `startEdit()`, and `escHtml()` applied inside `badge()` for XSS safety.

---

**Verification note (2026-11-29):** Tasks 8, 15, 17–20 verified via automated jsdom tests (19/19 passed: expiry badges/sort/stats/search/category filter, consecutive-nights and short-rest flags incl. 5-night negative case, stats, empty state, aria-live), label/for-id audit (all non-hidden inputs labeled), external-reference grep (zero network references in all HTML files), and shared-pattern comparison across the three app files. 360 px layout and DevTools network tab were verified by CSS inspection (single-column, max-width 680px, no fixed widths) rather than a real browser.
