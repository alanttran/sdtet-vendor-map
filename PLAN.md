# Plan: SD Tết 2027 Vendor Map website

Turn the "Tết 2027 F Booths 3D" Claude artifact into a **public** website on GitHub Pages:
a 3D map of the food booths that the team can share, refreshed daily with
public-safe news about vendors.

## Decisions (Alan, 12/8)

| # | Decision |
|---|---|
| 1 | Public site only. No team page, no password. Internal status stays in Slack / TASKS. |
| 2 | Vendor shows on the map when **accepted + paid**, or **cleared by Alan** |
| 3 | Daily data updates merge automatically |
| 4 | Hosting: GitHub Pages, from this public repo |
| 5 | Zeffy is the source of truth for paid status |
| 6 | Storefront / booth photos only |

## What is public vs never committed

The repo and its history are public, so the rule is about what gets **committed**,
not just what is shown.

| Public (committed, shown) | Never committed |
|---|---|
| Vendor name, booth spot, menu items | Paid / unpaid, amounts, refunds, checks |
| Instagram handle (vendor's public account) | Pending, reserve, waitlist, passed-over vendors |
| Storefront / booth photo | Outreach status, DMs, emails, contact info |
| "Confirmed" / "new spot" / "menu added" news | Questions for Tom, TASKS ticket numbers, decisions |
| Last updated date | Food-safety or quality notes, internal opinions |
| | Inventory / sold counts, Zeffy order details |

A vendor who doesn't pass the rule simply isn't in the data. Their spot shows as a
plain "Food booth" tent.

## Sources (read by the daily job, never copied into the repo)

| Source | Used for |
|---|---|
| Artifact `Tết 2027 F Booths 3D` | three.js scene, site map v5 (2.95 px = 1 ft), spot coords F-00..F-22 / G-01..G-15, sinks, menus, IG handles, images |
| **Zeffy** | Paid check: *Open-Food Vendor Application SDTET2027*, *Prepackaged Food Vendor Application SDTET2027*, *Sponsorships-Partnerships* |
| Slack `#food-vendor-curation` | Acceptance decisions and booth assignments |
| Slack `#vendors-daily-updates` | Cross-check for changes since last run |

## Repo layout

```
data/
  spots.json            spot id -> map x,y, facing, group
  vendors.json          public vendors only: id, name, spot, menu, ig, photo
  clearances.json       vendor ids Alan cleared manually (ids only)
  updates.json          public "What's new" items, newest first
img/
  sitemap.jpg
  booths/<vendor>.jpg   storefront/booth photos only
src/
  scene.js              three.js scene (ported from the artifact)
  ui.js                 list, search, F/G chips, booth card, keyboard nav
  main.js               loads data/*.json, wires scene + ui
scripts/
  check-public.mjs      CI guard (see below)
index.html
.github/workflows/pages.yml   check -> deploy to Pages
```

## The site

- Full-screen 3D site map: overview, top view, walk the row, night mode, labels,
  tap a booth -> card, arrow keys, compass.
- Booth list drawer with search (vendor, spot or dish) and F row / G row chips.
- Booth card: name, spot, menu, Instagram link, storefront photo.
- Vendor without a storefront photo: neutral tent front with name + main dish.
- "What's new" strip: last 7 days of updates ("Pink Mango confirmed at F-09",
  "3 new prepack vendors in the G row").
- Removed from the artifact: PAID pill, photo-source notes, reserve/pending markers,
  mock banners, swap tool.
- Mobile-first; 2D fallback (site map image + clickable dots + list) if WebGL fails.
- Vietnamese / English toggle later (Phase 3).

## Daily job

Scheduled Claude task, daily ~6:45 AM PT (after Tom's 6:10 post), fresh session each run,
connectors: Zeffy and Slack (read-only use).

1. Read Zeffy orders for the food campaigns; read both Slack channels since last run.
2. Work out the public set: (accepted AND paid in Zeffy) OR in `clearances.json`.
   All of this happens in the session; none of the inputs are written to disk in the repo.
3. Write only public fields to `data/vendors.json`; append public-safe items to
   `data/updates.json`.
4. Branch `daily/<date>`, commit, open PR, enable auto-merge.
5. CI runs `check-public.mjs`, JSON schema check and a build. Pass -> merge -> deploy.
   Fail -> PR stays open; job posts one line in `#vendors-daily-updates`.
6. No changes -> no PR.

`check-public.mjs` fails the build if any file in `data/` has a field outside the allowed
list, or contains words like `paid`, `unpaid`, `$`, `refund`, `pending`, `reserve`,
`waitlist`, `check`, `@vayasd.org`, phone numbers or emails.

Alan clears a vendor by adding its id to `data/clearances.json` (or asking Claude to).

## Phases

**Phase 1 – Port (1–2 days)**
- Copy the artifact into the repo; split data into JSON with public fields only.
- Copy only storefront/booth photos (kind = photo) and the site map.
- Upgrade three.js r128 -> current (ES module OrbitControls, `outputColorSpace`).
- Strip team-only UI; add "What's new" strip.
- Playwright screenshots, desktop + phone.
- `pages.yml` + `check-public.mjs`; first deploy with vendors that pass the rule today.

**Phase 2 – Daily job (1–2 days)**
- Zeffy buyer name -> vendor id mapping (manual table for odd names).
- Create the scheduled task; verify one full run end to end.

**Phase 3 – Later**
- Full item menus (vendors submit every item) -> dish search.
- Other rows (H–P retail, Cultural Village) once spot coords are measured.
- Vietnamese toggle; festival-day "open now / sold out".

## Still to decide

- Custom domain (e.g. map.sdtet.com) or `alanttran.github.io/sdtet-vendor-map`.
- Wording of "What's new" items (proposed: confirmations, new spots, menu additions only).
- Ask vendors in the acceptance email that their photo and IG may be shown on the map.
