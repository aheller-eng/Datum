# Datum: working notes

Last updated 2026-12-15.

## What it is
A single HTML file (`site/index.html`, about 420 KB) with inline CSS and JavaScript. It runs entirely in the browser and fetches public data directly from city services. There is no server and no build step.

## Data sources
- NYC Open Data (Socrata), `https://data.cityofnewyork.us/resource/<id>.json`
  - MapPLUTO `64uk-42ks`
  - ACRIS legals `8h5j-fqxa`, master `bnx9-e6tj`, parties `636b-3b5g`, doc codes `7isb-wh4c`
  - DOF valuation `8y4t-faws`, exemptions `muvi-b6kx`
  - Rolling sales `usep-8jbt`, annualized sales `w2pb-icbu`
  - HPD violations `wvxf-dwi5`, registrations `tesw-yqqr`, contacts `feu5-w2e2`, buildings `kj4p-ruqc`, complaints `ygpa-z7cr`
  - DOB BIS jobs `ic3t-wcy2`, DOB NOW jobs `w9ak-ipjd`
  - DOB violations (BIS) `3h2n-5cm9`, DOB NOW safety violations `855j-jady`, DOB ECB summonses `6bgk-3dad`, DOB complaints `eabe-havv`
  - OATH hearings (all agencies) `jz4z-kudi`, FDNY violation orders (frozen March 2024) `bi53-yph3`
  - 311 `erm2-nwe9`, E-designations `jsrs-ggnx`, CONH pilot `bzxi-2tsw`, street centerline `inkn-q76z`
  - Elevators `e5aq-a4j2`, boilers `52dp-yji6`, facade filings `xubg-57si`, LL84 benchmarking `5zyy-y8am`, water tanks `gjm4-k24g`, cooling towers `y4fw-iqfr`, parking structures `9ycp-w8r6`
- NYC Planning GeoSearch (`geosearch.planninglabs.nyc/v2`) for address lookup
- Planning Labs Carto (`planninglabs.carto.com/api/v2/sql`, table `dcp_mappluto`) for lot geometry
- Google Maps embed for the satellite view

## Accounts and services
- Hosting: Netlify, site `datumnyc`
- Sign-in and saved lists: Supabase (email + password with confirmation, and Google). Only the publishable key is in the page. The secret key must never be added to this repository or the page.
- Table `public.my_buildings` (one row per user, row-level security on)
- Libraries loaded on demand from CDNs: pdf-lib 1.17.1, JSZip 3.10.1, pdf.js 3.11.174, supabase-js 2.119.2

## Page structure
- Routes are hash-based: `#bbl-XXXXXXXXXX`, `-violations`, `-laws`, `#my`, `#imd`, `#terms`, `#privacy`
- Building page tabs: Overview, Violations and complaints, Local laws
- Alternate addresses: on load, `altInfo()` collects every BIN on the lot (building footprints `5zhs-2jue`, plus BINs in DOB violations and jobs for the block and lot) and every address DOB has used for it. DOB queries run once per BIN; OATH summonses are also searched by each address and tagged when the ticket's lot doesn't match.
- Violation routing: `PB` (just above `cure()`) maps the most common violation codes to a lane (do it yourself, you + a trade, needs a licensed pro, case by case), who's needed, what to do, proof, cure eligibility and first-offense penalty. Keys are `dob:<ECB infraction code>`, `hpd:<order number>`, `fdny:<OATH charge code>`. OATH-sourced DOB summonses carry the code as `B<code>`, which is stripped. Codes not in `PB` fall back to a route by class. Every violation row shows its lane, each How to cure dialog opens with a Route box, and the Violations tab has a lane count. Source: the "Datum violation cure playbook" sheet (counts from DOB ECB, HPD and OATH open data, 2023 to Dec 2026).
- Violation cure flow (DOB summonses), five numbered steps: Cure steps, Filing answers, Proof packet, Expeditor review, File in DOB NOW
- Expeditor review is rule-based (keyword and date checks on the packet text). An AI review is planned and needs a server function holding an API key.
- Browser storage keys: `datum-my`, `datum-my-owner`, `datum-expeditor`, `datum-aeu`, `datum-pkt`, `datum-use`, `datum-imd-fc`, `nsr-recent`

## Testing
All testing so far used Playwright with mocked network responses. Nothing has been run end to end against live city data except what the owner has tried by hand. A live pass over ten or so real buildings is the first thing to do.

## Unverified content (label or verify before calling it accurate)
- Quality Housing height table (some source rows were garbled)
- City of Yes R1 to R5 apartment rules; cannabis treated as retail; auto repair in C2
- DOB complaint category and disposition code names
- DOB BIS violation type codes used to group local-law violations
- LL154, LL92/94 and LL196 lines in the Local laws tab
- LL157 deadline (postponed to no earlier than Jan 1, 2027, possibly 2029)
- CONH pilot may have lapsed September 27, 2026
- DOB NOW field labels and order in the Filing answers step (taken from DOB's written instructions, not the live screens)
- Violation routing content (`PB`): cure steps are summaries, not checked against agency rules; penalties were read from 1 RCNY 102-01 by an automated reader; FDNY cure eligibility unknown
- Terms and Privacy are drafts and have not been reviewed by counsel

## Open items
1. Live-data test pass
2. Custom domain (datumnyc.com is taken; datum.nyc or datumproperty.com were the candidates)
3. Mail service on that domain so confirmation and reset emails reach users
4. Publish the Google sign-in app, with the privacy link
5. Terms: operating entity and contact email (`LEGAL` constant near the end of the script)
6. Supabase free tier pauses after about a week idle
7. Usage counts and a feedback link
8. Alerts for saved buildings (new violations and complaints by email)
9. Per-building pages rendered on a server, plus a sitemap, for search visibility
10. AI packet review behind a server function
11. Assisted filing in the owner's browser: map the DOB NOW Certificate of Correction screens with a real filing
