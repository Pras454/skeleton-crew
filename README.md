# Skeleton Crew

A [Kiroween 2026](https://kiroween.dev) entry in the **Skeleton Crew** category: one lean app skeleton plus two distinct applications built from it.

## How to run

Open `index.html` directly in a browser, or serve the repo root with any static file server. No installation, no build step.

```
# one-liner with Python
python3 -m http.server 8000
# then visit http://localhost:8000
```

GitHub Pages works without any extra config — just push to the `main` branch and enable Pages for the repo root.

## The apps

### 🧅 Pantry Phantom — `apps/pantry-phantom/index.html`

A pantry inventory tracker for households and small food stalls. It answers _"what do I have, and what expires first?"_

Key features:

- Add items with name, quantity, unit, and expiry date.
- Items are sorted by expiry date, nearest first.
- Status badges — **Fresh**, **Expiring soon** (within 7 days), **Expired** — are shown in text, not color alone.
- Search filters the list in real time.
- Edit and delete any item inline.
- Data stored under the key `pantry-phantom:v1` in `localStorage`.

### 🌙 Graveyard Shift — `apps/graveyard-shift/index.html`

A night-shift schedule planner that flags unsafe rosters before they go out.

Key features:

- Add shifts with employee name, date, start time, and end time.
- Automatically flags **too many consecutive nights** (more than 5 in a row) and **too little rest** (less than 11 hours between shifts).
- Unsafe shifts are marked with a text badge so the problem is clear without relying on color.
- Search filters by name or date.
- Edit and delete shifts inline.
- Data stored under the key `graveyard-shift:v1` in `localStorage`.

## Skeleton — fork your own app

`skeleton/skeleton.html` is a self-contained, runnable template that provides the shared bones both apps are built on:

- A namespaced `localStorage` store (`load` / `save` helpers, `state.items` array).
- A single-page layout: stats header, add form, searchable list, empty state.
- Full CRUD — add, edit, delete — with inline validation.
- A dark spooky theme: `#0d0d0d` background, `#c084fc` accent, high-contrast text, visible focus rings.

To build your own app from it, see [`skeleton/README.md`](skeleton/README.md) for the four steps.

## Kiro usage

This project was built with [Kiro](https://kiro.dev) using its spec-driven workflow:

- **Specs** (`.kiro/specs/skeleton-crew/`) — `requirements.md`, `design.md`, and `tasks.md` capture the full feature breakdown used to drive implementation phase by phase.
- **Steering** (`.kiro/steering/`) — `product.md`, `tech.md`, and `structure.md` are always-on context files that keep every Kiro session aligned on project rules: vanilla JS only, single-file apps, mobile-first layout, no network calls, and consistent store/render patterns across the skeleton and both apps.
- **Hooks** (`.kiro/hooks/`) — agent hooks that fire on events like file saves to enforce constraints automatically.

## Tech

| Constraint | Detail |
|---|---|
| Language | Vanilla HTML, CSS, and JavaScript — no frameworks |
| Build | None — open the file and it runs |
| Persistence | `localStorage` only, namespaced per app |
| Network | Zero — no CDN, no fonts, no analytics |
| Compatibility | Works from GitHub Pages and from a local `file://` path |
| Layout | Mobile-first, usable at 360 px wide |
| Accessibility | Every input labelled, focus rings visible, status badges carry text not just color |
| Dates | Stored as `YYYY-MM-DD` strings to avoid timezone drift |

## License

MIT — see [LICENSE](LICENSE).
