# Tech

- Vanilla HTML, CSS, and JavaScript. No frameworks, no build step, no bundler.
- Each app is a single `index.html` with inline CSS and JS.
- Persistence uses `localStorage` only, with a per-app namespaced key (for example `pantry-phantom:v1`).
- No external network calls: no CDNs, no fonts from the web, no trackers, no analytics.
- Must work when served from GitHub Pages and when opened as a local file.
- Mobile-first responsive layout; usable at 360px width.
- Accessibility basics: every input has a label, focus states are visible, status is never conveyed by color alone (badges carry text).
- Dates are stored as ISO `YYYY-MM-DD` strings and compared as dates, not timestamps, to avoid timezone drift.
