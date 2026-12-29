# Development and source review

[日本語](development.ja.md)

## Before sending a change

Run the checks CI runs:

```sh
npm test
npm run validate
npm run check
npm run build
```

For the browser checks, build first, start the preview server in one terminal and run E2E in another:

```sh
npm run preview -- --port 4323
npm run e2e
```

The preview serves the site below `/paypals-of-japan/`, which is the path the E2E script uses.

## Data and assets

- `src/data/families.json`: names, founding dates and sources of the companies people came from
- `src/data/members.json`: people, prior employers, founded companies and sources for each person
- `src/data/families-meta.json`: display labels, chart codes and colors
- `src/data/logos.json`: the logo list; the images are in `public/logos/`
- `public/logo.svg`: the site logo; `public/favicon.svg` is a simplified version for small sizes and `public/apple-touch-icon.png` is the home-screen icon
- `src/lib/data.ts`: typed data helpers, and the family, timeline and lineage structures built from the data
- `src/i18n.ts`: shared English and Japanese labels and routes

Run `npm run validate` after changing data or logos. It checks required fields, identifiers, references, sources, dates, statuses and logo files. Keep the English and Japanese names in sync, and keep existing IDs when you correct a name. Add or update tests when you change data helpers or interactions.

Companies are counted by the ID made from their English name.

## Weekly source review

The Source review workflow runs every Monday at 06:23 Japan time, and can be started by hand. It fetches every source and compares the quotations after normalizing spaces and notation. The job fails when a URL cannot be fetched. Rate limits and page edits also cause mismatches, so check the original page before changing data.

When `EDINET_API_KEY` is set, it also pulls candidates from the last 8 days of annual securities reports and lists them in the job summary. Nothing reaches the public data until its source has been checked.

Scripts to run by hand:

- `node scripts/audit-sources.mjs` writes results by source to `.cache/sources.json` and by person to `.cache/careers.json`.
- `node --import tsx scripts/audit-logos.mjs` writes a sheet of the logos and the missing IDs to `.cache/`.
- `node scripts/audit-ui.mjs` saves screenshots and measurements of a running preview, in both languages, to `.cache/screens/`. It uses `http://localhost:4323/paypals-of-japan` unless the environment variable `B` says otherwise.

Past results are in [source-review.md](source-review.md) (Japanese).
