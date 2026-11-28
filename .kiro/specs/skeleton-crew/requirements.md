# Requirements — Skeleton Crew

## Overview

Skeleton Crew is one lean app skeleton plus two distinct applications built from it, entered in the Skeleton Crew category of Kiroween 2026. The skeleton is a runnable template; each app reuses its bones (store, render loop, CRUD, theme) for a different job.

## Requirement 1 — The skeleton template

**User story:** As a developer, I want a small runnable template so I can grow a new local-first CRUD app in minutes.

Acceptance criteria:

1. WHEN a developer opens `skeleton/skeleton.html` THEN they see a working demo with a stats header, an add form, and a searchable list.
2. WHEN they add, edit, or delete an item THEN the list and stats update immediately and the change persists across reloads via localStorage.
3. WHEN the list is empty THEN an empty state explains what to do next.
4. WHEN they read `skeleton/README.md` THEN they find the steps to turn the skeleton into a new app (rename the storage key, change fields, adjust badges).

## Requirement 2 — Pantry Phantom

**User story:** As a home cook or food-stall owner, I want to track pantry stock and expiry dates so nothing rots unnoticed.

Acceptance criteria:

1. WHEN the user adds an item with name, quantity, unit, category, and expiry date THEN it appears in the list sorted by expiry date, soonest first.
2. WHEN an item's expiry date is in the past THEN it carries an "Expired" badge; WHEN expiry is within 3 days THEN it carries an "Expires soon" badge; otherwise it carries an "OK" badge.
3. WHEN the user views the stats header THEN it shows total items, items expiring within 3 days, and expired items.
4. WHEN the user searches by name or filters by category THEN only matching items are shown.
5. WHEN the user edits or deletes an item THEN the change persists across reloads.

## Requirement 3 — Graveyard Shift

**User story:** As a night-shift team lead, I want to plan shifts and spot unsafe rosters before they happen.

Acceptance criteria:

1. WHEN the user adds a shift with worker name, date, start time, and end time THEN it appears in the schedule sorted by date.
2. WHEN a worker has more than 5 consecutive night shifts THEN that worker is flagged with a "Too many nights in a row" warning.
3. WHEN a worker's rest between two shifts is under 11 hours THEN the later shift is flagged with a "Short rest" warning.
4. WHEN the user views the stats header THEN it shows total shifts, distinct workers, and the number of flagged workers.
5. WHEN the user edits or deletes a shift THEN flags and stats recompute and the change persists across reloads.

## Requirement 4 — Landing page

**User story:** As a visitor, I want one page that explains the Skeleton Crew idea and links to everything.

Acceptance criteria:

1. WHEN a visitor opens `/index.html` THEN they see the project name, a one-paragraph explanation of the skeleton-plus-two-apps idea, and links to the skeleton and both apps.
2. WHEN they follow a link THEN the target app loads with no build step and no network dependency.

## Requirement 5 — Shared constraints

1. WHEN any app loads THEN it makes zero network requests.
2. WHEN the viewport is 360px wide THEN all controls remain usable without horizontal scrolling.
3. WHEN an app is reopened THEN previously saved data is still there.
