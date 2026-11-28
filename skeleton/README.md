# Skeleton Crew — Template

`skeleton.html` is a fully working single-file CRUD app you can open right now.  
It stores items in `localStorage`, renders a stats header, a form, a searchable list, and an empty state — all in one file, with no build step.

## How to fork it into a new app

### Step 1 — Copy the file

```bash
cp skeleton/skeleton.html apps/my-app/index.html
```

Open the copy in your editor. That file is now yours; `skeleton.html` stays as the reference.

### Step 2 — Change `STORAGE_KEY`

Near the top of the `<script>` block, find:

```js
const STORAGE_KEY = 'skeleton-crew:v1';
```

Replace it with a key namespaced to your app:

```js
const STORAGE_KEY = 'my-app:v1';
```

Use a unique key so your app's data never collides with the skeleton or other apps.

### Step 3 — Replace item fields in the form and `itemToHTML`

The skeleton has two generic fields: **Label** and **Note**.  
Swap them out for whatever your app needs.

1. In the HTML, edit the `<form id="item-form">` block — add, remove, or rename `<input>` / `<select>` / `<textarea>` elements. Give every input a `<label>` with a matching `for`/`id` pair.
2. In the form's `submit` handler, read the new field values and validate them. Write errors to `<span id="form-error">`.
3. Update the object pushed into `state.items` to match your new shape, e.g.:
   ```js
   state.items.push({ id: newId(), name, qty, expiry });
   ```
4. Update `itemToHTML(item)` to render the new fields in each list card.
5. Update `renderStats()` to compute the aggregates that matter for your app.

### Step 4 — Adjust badge logic

The skeleton ships a placeholder badge rule (note present → `badge--warn`, no note → `badge--ok`).  
Replace `itemBadge(item)` with logic that makes sense for your domain, e.g.:

```js
// Pantry-style expiry badge
function itemBadge(item) {
  const today = new Date().toISOString().slice(0, 10);
  if (item.expiry < today)  return badge('danger', 'Expired');
  if (item.expiry <= threshold) return badge('warn', 'Expires soon');
  return badge('ok', 'OK');
}
```

The three canonical badge variants are:

| Class           | Colour      | Meaning                     |
|-----------------|-------------|-----------------------------|
| `badge--ok`     | Green-toned | Normal / safe               |
| `badge--warn`   | Amber-toned | Warning / approaching limit |
| `badge--danger` | Red-toned   | Expired / unsafe            |

Every badge carries visible text so status is never conveyed by colour alone.

---

## Shared patterns to keep intact

When you change something in a forked app, mirror any structural changes back here if the pattern itself improves:

- **Store shape** — `load()`, `save()`, `state.items`
- **Render loop** — `render()` calls `renderStats()` then `renderList()`; it is the only function that writes to the DOM (outside the form)
- **Form handling** — `submit` with `e.preventDefault()`, errors to `#form-error`, edit mode via `#edit-id`
- **Badge classes** — `badge--ok`, `badge--warn`, `badge--danger`

## Constraints (enforced by the product rules)

- Vanilla HTML + CSS + JS only. No frameworks, no bundler.
- All CSS and JS inline in the single file.
- `localStorage` for persistence, namespaced key.
- Zero external network requests (no CDN, no fonts from the web).
- Mobile-first; usable at 360 px.
- Every `<input>` and `<select>` has a `<label>`.
- `#stats` carries `aria-live="polite"`.
