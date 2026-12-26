# TrimWell landing page (preview)

Single-file static page: `index.html`. Served by GitHub Pages from the repository root.

- Preview build: `noindex` is set, so search engines skip it. Remove that line before going public.
- The pilot form has three optional dropdowns and opens a pre-filled email to support@trimwell.dev, the only contact address on the site. It sends and stores nothing itself.
- `assets/`: tab icons and the link preview image (`og-image.png`). They are loaded from the site root.
- Savings are always shown as a minus (fewer AI credits), never as extra budget.
- `assets/fonts/`: IBM Plex, served from the site with its licence files. Do not load fonts from Google.
- The privacy notice (`#privacy` in `index.html`) says the site sets no cookies or analytics. Update it before adding either.
- `method.html`: how the benchmark works and how the targets are set.
- "At least X%" figures are pilot targets and are labelled as such. Measured results come from the report of 2026-12-05.
- `assets/marketing/`: PNG versions of the three hero views, for decks and posts. The page itself does not load them.
