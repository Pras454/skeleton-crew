# Design — Skeleton Crew

## Architecture

Each deliverable is a single self-contained HTML file. No build step, no module bundler, no external dependencies. All CSS and JavaScript live inline in `<style>` and `<script>` tags.

```
/
├── skeleton/skeleton.html   ← runnable template, the canonical source of shared patterns
├── apps/
│   ├── pantry-phantom/index.html
│   └── graveyard-shift/index.html
└── index.html               ← landing page
```

The three runtime files share identical structural patterns (store, render loop, form handling, badge styles). The skeleton is the reference; both apps are derived from it. When a shared pattern changes, it must be mirrored in all three.

---

## Shared Skeleton Patterns

### 1. Data store

Every file defines two pure functions and one state object at the top of the script block:

```js
const STORAGE_KEY = '<app-name>:v1';

const state = { items: [] };

function load() {
  try {
    state.items = JSON.parse(localStorage.getItem(STORAGE_KEY)) || [];
  } catch {
    state.items = [];
  }
}

function save() {
  localStorage.setItem(STORAGE_KEY, JSON.stringify(state.items));
}
```

- `state.items` is the single source of truth in memory.
- `load()` is called once on `DOMContentLoaded`.
- Every mutation calls `save()` then `render()`.
- Items are plain objects; each gets a stable `id` assigned at creation: `Date.now().toString(36) + Math.random().toString(36).slice(2)`.

### 2. Page layout (HTML structure)

```html
<body>
  <header>
    <h1><!-- App name --></h1>
    <div id="stats"><!-- Stat pills rendered by JS --></div>
  </header>
  <main>
    <form id="item-form"><!-- Fields vary per app --></form>
    <div id="controls"><!-- Search input, optional filter --></div>
    <ul id="item-list" role="list"></ul>
    <p id="empty-state" hidden><!-- Context-specific empty message --></p>
  </main>
</body>
```

### 3. Render loop

`render()` is the only function that writes to the DOM (outside of the form itself). It runs after every mutation and on initial load.

```js
function render() {
  renderStats();
  renderList();
}

function renderStats() {
  // Compute aggregates from state.items; set innerHTML of #stats
}

function renderList() {
  const q = document.getElementById('search').value.toLowerCase();
  // Apply any additional filters
  const visible = state.items
    .filter(item => /* search and filter logic */)
    .sort(/* sort comparator */);

  const list = document.getElementById('item-list');
  const empty = document.getElementById('empty-state');

  if (visible.length === 0) {
    list.innerHTML = '';
    empty.hidden = false;
    return;
  }
  empty.hidden = true;
  list.innerHTML = visible.map(itemToHTML).join('');
}
```

### 4. Form handling

- The form uses `submit` event with `e.preventDefault()`.
- Validation is inline: required fields checked before any mutation; error text written into a `<span id="form-error">` beneath the submit button.
- On success: clear the form, call `save()`, call `render()`.
- Edit mode: a hidden `<input id="edit-id">` holds the id of the item being edited. When non-empty the submit handler updates the existing item instead of pushing a new one.
- Clicking an Edit button populates the form fields and sets `edit-id`. Clicking Delete prompts with `confirm()`, then splices the item, saves, and renders.

### 5. Badge styles

Badges are `<span class="badge badge--<variant>">` elements. Every badge carries visible text so status is never conveyed by color alone. The three canonical variants:

| Variant class     | Color            | Usage                        |
|-------------------|------------------|------------------------------|
| `badge--ok`       | green-toned      | Normal / safe state          |
| `badge--warn`     | amber-toned      | Warning / approaching limit  |
| `badge--danger`   | red-toned        | Expired / unsafe              |

### 6. Theme

- Background: `#0d0d0d` (near-black)
- Surface: `#1a1a1a`
- Primary accent: `#c084fc` (purple-400, spooky)
- Text: `#f0f0f0`
- Focus ring: `2px solid #c084fc` on all interactive elements (`outline-offset: 2px`)
- Font: system-ui stack, no web fonts
- Mobile-first: single column at 360 px; wider layouts use `max-width: 680px` centered

---

## Data Models

### Skeleton (generic item)

```js
{
  id: string,       // stable opaque id
  label: string,    // display name
  note: string      // optional free text
}
```

### Pantry Phantom item

```js
{
  id:       string,   // stable opaque id
  name:     string,   // e.g. "Oat milk"
  qty:      number,   // e.g. 2
  unit:     string,   // e.g. "carton"
  category: string,   // e.g. "Dairy"
  expiry:   string    // ISO YYYY-MM-DD
}
```

Stored under key `pantry-phantom:v1`.

### Graveyard Shift shift

```js
{
  id:        string,  // stable opaque id
  worker:    string,  // e.g. "Ada Lovelace"
  date:      string,  // ISO YYYY-MM-DD (shift calendar date)
  startTime: string,  // HH:MM (24-hour)
  endTime:   string   // HH:MM (24-hour); may be next-day if < startTime
}
```

Stored under key `graveyard-shift:v1`.

---

## Per-App Logic

### Pantry Phantom

#### Expiry badge rules

Today's date is computed once per `render()` call as an ISO string (`YYYY-MM-DD`) using:

```js
const today = new Date().toISOString().slice(0, 10);
```

Comparisons are string comparisons on ISO dates (lexicographic order equals chronological order for `YYYY-MM-DD`).

A "within 3 days" threshold date is:

```js
const d = new Date();
d.setDate(d.getDate() + 3);
const threshold = d.toISOString().slice(0, 10);
```

| Condition                          | Badge text        | Variant           |
|------------------------------------|-------------------|-------------------|
| `item.expiry < today`              | Expired           | `badge--danger`   |
| `item.expiry <= threshold`         | Expires soon      | `badge--warn`     |
| `item.expiry > threshold`          | OK                | `badge--ok`       |

An item with no expiry date set shows no badge.

#### Sort order

List sorted ascending by `expiry` (soonest first). Items with no expiry sort last.

#### Stats header

Three stat pills:
- **Total** — `state.items.length`
- **Expires soon** — count where `expiry > today && expiry <= threshold` (using same thresholds as badges)
- **Expired** — count where `expiry < today`

#### Search and filter

- Text search matches `item.name` (case-insensitive substring).
- Category filter: a `<select>` populated dynamically from the distinct categories present in `state.items`, plus an "All" option. Filters the visible list independently of search; both conditions apply simultaneously (AND logic).

#### Validation

- Name: required, non-empty after trim.
- Qty: required, must parse to a positive number.
- Unit: required, non-empty after trim.
- Expiry: required, must match `/^\d{4}-\d{2}-\d{2}$/`.

---

### Graveyard Shift

#### Shift duration and overnight detection

A shift whose `endTime` is numerically less than `startTime` crosses midnight. Its actual end is on the next calendar day. For rest-gap calculations:

```js
function shiftEndMs(shift) {
  const startMs = dateTimeToMs(shift.date, shift.startTime);
  const endMs   = dateTimeToMs(shift.date, shift.endTime);
  return endMs <= startMs ? endMs + 86400000 : endMs;  // add 24 h if overnight
}

function dateTimeToMs(date, time) {
  return new Date(`${date}T${time}:00`).getTime();
}
```

#### Night shift definition

A shift is a "night shift" when its `startTime` is `>= "21:00"` or `<= "06:00"` (i.e. starts between 21:00 and 06:00 inclusive). This is evaluated as a string comparison after zero-padding.

```js
function isNightShift(shift) {
  return shift.startTime >= '21:00' || shift.startTime <= '06:00';
}
```

#### Flag rules

Flags are computed fresh on every `render()` call and are **not stored** — they are derived state.

**Too many nights in a row (`flag--nights`)**

For each worker:
1. Collect their shifts that qualify as night shifts, sorted by date ascending.
2. Walk the sorted list counting consecutive calendar days (a gap of exactly 1 day between successive shifts counts as consecutive; any larger gap resets the counter).
3. If the run length ever exceeds 5, every shift in that run is flagged.

**Short rest (`flag--rest`)**

For each worker:
1. Sort all their shifts by start datetime ascending (using `dateTimeToMs`).
2. For each adjacent pair, compute `restMs = startMs[i+1] - shiftEndMs[i]`.
3. If `restMs < 11 * 3600 * 1000` (11 hours in ms), the later shift is flagged.

A single shift may carry both flags simultaneously. Flags are displayed as badges on the shift row using the `badge--warn` and `badge--danger` variants respectively.

#### Sort order

List sorted ascending by `date`, then by `startTime` within the same date.

#### Stats header

Three stat pills:
- **Total shifts** — `state.items.length`
- **Workers** — count of distinct `worker` values (case-sensitive)
- **Flagged workers** — count of distinct workers who have at least one flagged shift

#### Search

Text search matches `item.worker` (case-insensitive substring). No category filter.

#### Validation

- Worker: required, non-empty after trim.
- Date: required, must match `/^\d{4}-\d{2}-\d{2}$/`.
- Start time: required, must match `/^\d{2}:\d{2}$/`.
- End time: required, must match `/^\d{2}:\d{2}$/`. Must differ from start time.

---

## Landing Page (`/index.html`)

Static HTML only — no JavaScript. Contains:
- Project name and one-paragraph description of the skeleton-plus-two-apps idea.
- Three links: `skeleton/skeleton.html`, `apps/pantry-phantom/index.html`, `apps/graveyard-shift/index.html`.
- Same theme CSS as the apps (inlined) for visual consistency.
- Zero network requests.

---

## Accessibility Checklist (applies to all files)

- Every `<input>` and `<select>` has an associated `<label>` (via `for`/`id` or wrapping).
- All interactive elements are keyboard-reachable and have a visible focus outline.
- Badges use text labels, not color alone.
- `<ul id="item-list">` carries `role="list"` to restore list semantics when CSS removes bullets.
- Status regions that update dynamically use `aria-live="polite"` on `#stats`.
- Color contrast of text on backgrounds meets WCAG AA (4.5:1 for normal text).
