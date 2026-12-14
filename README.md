# Datum

Development diligence for New York City real estate. One search returns the whole file on a lot: zoning and floor area, height limits, neighbors and air rights, ownership and ACRIS history, sales, taxes, violations and complaints, local law coverage, and deadline tracking.

Live site: https://datumnyc.netlify.app

- `site/index.html` is the entire app: one self-contained file, no build step.
- `netlify.toml` tells Netlify to publish the `site` folder.
- `NOTES.md` explains how it is built, what is unverified, and what is next.

Every push to `main` deploys to Netlify.
