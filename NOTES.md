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
- Routes are hash-based: `#bbl-XXXXXXXXXX`, `-feasibility`, `-violations`, `-laws`, `#my`, `#imd`, `#terms`, `#privacy`
- Home page has two path cards: Violations and compliance (`comp`) and Zoning and acquisition diligence (`dev`). Choosing one saves `datum-mode` in browser storage, and lookups then open on the Violations or Feasibility tab (`getMode`, `setMode`, `modeTab`). The `#modeSel` dropdown in the header changes it; Overview clears it.
- Price per buildable foot calculator, inside the Feasibility tab (`priceBlock` in `feasDraw`): asking price divided by the floor area that fits the envelope, plus lot sf, gross sf, per apartment, an optional market $/buildable sf for implied land value, and an optional air rights price for a blended basis. Offers the last recorded ACRIS sale (`S.lastSale`) as a starting price.
- Building page tabs: Overview, Feasibility, Violations and complaints, Local laws
- Feasibility tab (`feas`, `lotModel`, `feasEnv`, `feasCalc`, `feasDraw`, `feasMass`): the Quality Housing envelope for R6 to R12 and their commercial equivalents.
  - `lotModel` reads the lot shape, marks the lot lines that don't touch another lot on the block as street lines, and classes the lot as interior, corner or through. Street width is measured across to the nearest lot on another block; 74 ft or more counts as wide. The user can override wide or narrow per frontage.
  - `feasEnv` builds the shell floor by floor: rear yard or rear yard equivalent, lot coverage cap, base height, setback, maximum height.
  - `feasCalc` fills the shell from the ground up with the lot's permitted floor area, then any neighbor air rights the user ticks, and reports what fits.
  - Room in the envelope only counts as usable up to the supply: unused floor area on adjacent lots (`C.adjAvail`) plus landmark transfers (`C.lmAvail`). `C.fillable` is the smaller of `C.spare` and that supply.
  - Transfer routes table (`xferBlock`): zoning lot merger, landmark transfer (75-42), landmark bulk relief (75-24, 74-79), off-site UAP/MIH affordable housing (27-16: same community district, or adjacent district within half a mile; UAP off-site only in former IH Designated Areas and R10), and special district routes shown when PLUTO's special district code matches: East Midtown (81-642), Theater Subdistrict (81-744, and 121-342 for Midtown South), High Line Transfer Corridor (98-33), Hudson River Park (89-21), South Street Seaport (91-60, not read in detail). The PLUTO codes `MSX` and `HRP` are guesses. Only mergers and landmark transfers have donor lists and count in the numbers.
  - Landmark transfers (ZR 75-42, read 2026-12-15): individual landmarks on the same block, or on a block the lot faces across a street or intersection, found with a PLUTO query on `landmark`. Capped at 20% of the lot's permitted floor area, 30% in C or M districts at 15 FAR or more. Prior transfers by the landmark are not checked.
  - Site toggle: Demolish and rebuild (default, builds from the ground) or Keep existing building (new floors start at the existing roof, and PLUTO's gross building area is taken off the permitted floor area).
  - `feasMass` draws the massing as an SVG the user can turn, with neighbors from the building footprints dataset (`5zhs-2jue`, `height_roof`).
  - Lot shapes come from one Carto query for everything within about 260 ft. If that fails it falls back to the block-only query (street widths then unmeasured), and if there is no shape at all, to a rectangle from PLUTO's frontage and depth.
  - Not modelled: R1 to R5, manufacturing, tower and sky exposure plane buildings, dormers, special districts, split lots, commercial rear yard rules, the part of a corner lot beyond 100 ft.
- Alternate addresses: on load, `altInfo()` collects every BIN on the lot (building footprints `5zhs-2jue`, plus BINs in DOB violations and jobs for the block and lot) and every address DOB has used for it. DOB queries run once per BIN; OATH summonses are also searched by each address and tagged when the ticket's lot doesn't match.
- Violation cure flow (DOB summonses), five numbered steps: Cure steps, Filing answers, Proof packet, Expeditor review, File in DOB NOW
- Expeditor review is rule-based (keyword and date checks on the packet text). An AI review is planned and needs a server function holding an API key.
- Browser storage keys: `datum-feas` (floor heights and deduction), session key `datum-fz-<bbl>` (per-lot feasibility choices), `datum-my`, `datum-my-owner`, `datum-expeditor`, `datum-aeu`, `datum-pkt`, `datum-use`, `datum-imd-fc`, `nsr-recent`

- Loft buildings tab: `ownScan()` looks up each building's HPD registration (owner entity, head officer, agent, business addresses), falls back to the PLUTO owner name, and counts other registrations at the same owner mailing address to name the likely operator. Cached in `datum-imd-own`. Built for Andiamo outreach to IMD owners.

## Testing
All testing so far used Playwright with mocked network responses. Nothing has been run end to end against live city data except what the owner has tried by hand. A live pass over ten or so real buildings is the first thing to do.

## Unverified content (label or verify before calling it accurate)
- Feasibility rules, read from the Zoning Resolution on 2026-12-15 and not yet checked by a zoning professional: rear yard 20 ft to 75 ft of height and 30 ft above, 30 ft on lots under 40 ft wide, shallow-lot reductions (23-342); rear yard equivalent 40 and 60 ft, none under 110 ft (23-343); no rear yard within 100 ft of a corner (23-344); coverage 80% interior and through, 100% corner (23-362, 23-363); setbacks 10 ft wide and 15 ft narrow (23-433); 680 sf per dwelling unit (23-52). The narrow-building cap (23-738) is applied only in non-contextual districts, carried over from the Overview tab.
- The Carto query that fetches lots by bounding box (`the_geom && ST_MakeEnvelope`) has not been run against the live service
- Quality Housing height table (some source rows were garbled)
- City of Yes R1 to R5 apartment rules; cannabis treated as retail; auto repair in C2
- DOB complaint category and disposition code names
- DOB BIS violation type codes used to group local-law violations
- LL154, LL92/94 and LL196 lines in the Local laws tab
- LL157 deadline (postponed to no earlier than Jan 1, 2027, possibly 2029)
- CONH pilot may have lapsed September 27, 2026
- DOB NOW field labels and order in the Filing answers step (taken from DOB's written instructions, not the live screens)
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
