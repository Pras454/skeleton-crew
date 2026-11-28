# Structure

```
/
├── .kiro/
│   ├── specs/skeleton-crew/   # requirements.md, design.md, tasks.md
│   ├── steering/              # product.md, tech.md, structure.md
│   └── hooks/                 # agent hooks
├── skeleton/
│   ├── skeleton.html          # the reusable template, runnable as-is
│   └── README.md              # how to grow a new app from the skeleton
├── apps/
│   ├── pantry-phantom/index.html
│   └── graveyard-shift/index.html
├── index.html                 # landing page linking skeleton + both apps
├── LICENSE                    # MIT
└── README.md
```

Rules:

- The `/.kiro` directory stays at the repo root and is never gitignored (Kiroween requirement).
- Shared patterns stay identical across skeleton and apps: store shape (`load`, `save`, `state.items`), render loop (`render()` re-renders stats + list), form handling, and badge styles. If a pattern changes in one app, mirror it in the skeleton.
- App-specific code stays inside that app's single `index.html`.
