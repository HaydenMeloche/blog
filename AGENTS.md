# AGENTS.md

## Writing

The prose is mine. Change layouts, styles, config and code freely, but don't write or reword posts, the about page or other content. If wording needs to change, point it out and leave it to me.

## Commands

- `npm run dev`: local server with drafts at http://localhost:1313
- `npm run build`: production build into `public/`
- `npm run deploy`: build and deploy to Cloudflare
- `npm run preview`: build and serve through wrangler

## Layout

Hugo site served from Cloudflare (`wrangler.jsonc`), config in `config.toml`.

- `content/posts/`: writing
- `content/reads/`: Worth reading links, one file each, grouped by the `topics` taxonomy. See `docs/worth-reading.md`.
- `content/about.md`, `content/resume.md`: about page and resume (the resume is also served as JSON and markdown)
- `layouts/`: templates. `layouts/partials/harbour.html` is the skyline on the home page.
- `static/`: `styles.css`, `harbour.css`, favicon
- `workers/api/`: the api.hayden.dev Worker (resume and reads endpoints)

## Checking visual changes

Screenshot the page with Playwright before saying a visual change works. Run `npx playwright install chromium` once on a new machine.

```sh
npm run dev
npx playwright screenshot --full-page --viewport-size=900,900 http://localhost:1313/about/ /tmp/about.png
```

Check light and dark themes and a mobile width (390px). The theme comes from `localStorage.theme`, so set it in an init script to screenshot a specific theme.
