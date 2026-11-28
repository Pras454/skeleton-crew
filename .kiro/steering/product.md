# Product

Skeleton Crew is a Kiroween 2026 entry in the Skeleton Crew category: one lean, spec-driven app skeleton, plus two distinct applications built from it.

1. **Pantry Phantom** — a pantry inventory tracker with expiry alerts for households and small food stalls. It answers "what do I have, and what expires first?"
2. **Graveyard Shift** — a night-shift schedule planner that flags unsafe rosters: too many consecutive nights, or too little rest between shifts.

The skeleton provides the shared bones both apps are built on:

- A tiny localStorage data store with namespaced keys
- Hash-free single-page layout: stats header, add form, searchable list, empty state
- CRUD patterns (add, edit, delete) with inline validation
- A spooky-but-readable theme: dark background, high-contrast text, clear status badges

Both apps must run as static files with no build step and no backend, so anyone can open them from GitHub Pages or a local file.
