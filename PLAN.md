# Plan: SD Tết 2027 Vendor Map website

Turn the "Tết 2027 F Booths 3D" Claude artifact into a website on GitHub Pages:
a public map to share, and a hidden password-gated team page with details,
dashboards and current vendor status, refreshed daily.

## Decisions (Alan, 12/8)

| # | Decision |
|---|---|
| 1 | Both: public map + hidden URL with password prompt for team details |
| 2 | Vendor shows on public map when **accepted + paid**, or **cleared by Alan** |
| 3 | Daily data updates merge automatically |
| 4 | Hosting: GitHub Pages only |
| 5 | Zeffy is the source of truth (payments, orders, inventory) |
| 6 | Public map uses storefront / booth photos only |

## Constraint: this repo is public

GitHub Pages has no server-side login, and everything committed to a public repo
(including history) is readable by anyone. So:

- **Nothing internal is ever committed in plain text**: payments, $ amounts, pending/reserve
  status, outreach notes, questions for Tom, food-safety notes, contact info.
- Team data is committed **only as encrypted blobs** and decrypted in the browser
  after the password prompt.
- A CI check blocks any commit that puts team-only fields into public files.

### How the password gate works (no secrets needed in the daily job)

Hybrid encryption with the browser's built-in WebCrypto:

1. One-time setup (Alan, locally): generate an RSA-OAEP keypair.
   - `team/pubkey.json` – public key, committed in plain text.
   - `team/key.enc.json` – private key, encrypted with AES-GCM using a key derived
     from the team password (PBKDF2-SHA256, 600k iterations). Committed.
2. Daily job: builds the team JSON, encrypts it with a fresh AES key, wraps that key
   with the **public** key, commits `team/data.enc.json`. The job never knows the password.
3. Team page (`/team-<random-slug>/`): password prompt → unwrap private key →
   decrypt data → render. Password kept in `sessionStorage` only.
4. Changing the password = re-wrap `key.enc.json` only.

Limits to accept: strength = password strength (use a long passphrase); old encrypted
blobs stay in git history, so a leaked password exposes past data too (rotate keypair if so).
The hidden URL is obscurity only; the encryption is the real protection.

Alternative if we ever want real login: make the repo private (GitHub Pro, ~$4/mo)
or move to Cloudflare Pages + Access. Not needed for now.

## Sources

| Source | Used for |
|---|---|
| Artifact `Tết 2027 F Booths 3D` | three.js scene, site map v5 (2.95 px = 1 ft), spot coords F-00..F-22 / G-01..G-15, sinks, vendor menus, IG handles, images |
| **Zeffy** (truth) | Campaigns: *Open-Food Vendor Application SDTET2027*, *Prepackaged Food Vendor Application SDTET2027*, *Sponsorships-Partnerships*, *Exhibitor Application SDTET2027*. Paid status, orders, refunds, inventory per column |
| Slack `#food-vendor-curation` | Acceptance decisions, booth assignment changes, outreach |
| Slack `#vendors-daily-updates` | Tom's 6:10 AM Claude post: questions, decisions, drafts (team view only) |
| TASKS Google Sheet | Ticket numbers and decision status (team view only) |

Rule when sources disagree: Zeffy wins for money; Slack/Alan wins for acceptance and spot.
Conflicts are listed on the team dashboard, never silently resolved.

## Repo layout

```
data/                         PUBLIC, plain text
  spots.json                  spot id -> map x,y, facing, group
  public-vendors.json         only vendors passing the public rule: name, menu, spot, ig, photo
  clearances.json             vendor ids Alan cleared manually (ids only)
  updates.json                public "What's new" items (safe text only)
img/
  sitemap.jpg
  booths/<vendor>.jpg         storefront/booth photos only
team/
  pubkey.json, key.enc.json   see above
  data.enc.json               encrypted: full vendor table, payments, status, daily log, conflicts
src/
  scene.js                    three.js scene (ported), takes a vendor list
  ui.js                       list, search, filter chips, booth card, keyboard nav
  public.js                   loads data/*.json
  team.js                     password prompt, decrypt, dashboards
  crypto.js                   WebCrypto helpers (shared with scripts/encrypt.mjs)
scripts/
  encrypt.mjs                 encrypt team JSON with pubkey
  setup-keys.mjs              one-time keypair + password wrap (run locally)
  check-public.mjs            CI guard: no team-only fields / words in public files
index.html                    public map
team-<slug>/index.html        team page
.github/workflows/pages.yml   check → build → deploy to Pages
```

## Public map (`/`)

- Same 3D scene: overview, top view, walk the row, night, labels, tap booth → card,
  arrow keys, search, F/G chips, compass. No swap tool, no PAID pill, no reserve/pending.
- Booth card: name, spot, menu, IG link, storefront photo.
- Vendor without a storefront photo: neutral tent front with name + main dish (no mocks).
- Unassigned/unconfirmed spots: plain "Food booth" tent.
- "What's new" strip: last 7 days of public items ("Pink Mango confirmed at F-09").
- Mobile-first; 2D fallback (site map + clickable dots + list) if WebGL fails.

## Team page (`/team-<slug>/`)

- Everything the artifact shows today: PAID pill, photo kind, reserve/pending, source notes,
  local-only swap tool, copy list.
- **Status dashboard**: per vendor – accepted? paid (Zeffy amount, date)? cleared? on public map?
  spot, days since acceptance unpaid.
- **Inventory**: per column from Zeffy (H–K, L, M–P, prepack, open food), oversell warnings.
- **Daily log**: one entry per day mirroring the Slack post + Zeffy deltas; filter by
  questions / orders / food / payments. Vendor card shows that vendor's history.
- **Conflicts**: e.g. Slack says paid, Zeffy has no order.
- **Gaps view**: Vietnamese / warm food / carry-around sweets / Tết staples coverage.

## Daily job

Scheduled Claude task, daily ~6:45 AM PT (after Tom's 6:10 post), fresh session each run,
connectors: Zeffy (read-only), Slack (read-only).

1. Pull Zeffy: orders + payment status for the open-food, prepack, sponsorship
   and exhibitor campaigns since last run.
2. Read `#vendors-daily-updates` latest post and `#food-vendor-curation` since last run.
3. Apply rule: public = (accepted AND paid in Zeffy) OR in `clearances.json`.
4. Write `data/public-vendors.json`, append `data/updates.json` (public-safe wording only),
   build full team JSON → `scripts/encrypt.mjs` → `team/data.enc.json`.
5. Branch `daily/<date>`, commit, open PR, enable auto-merge.
6. CI (`check-public.mjs` + JSON schema + build) must pass → auto-merge → Pages deploy.
   If CI fails, the PR stays open and the job posts a short note in `#vendors-daily-updates`.

Alan clears a vendor by adding its id to `data/clearances.json` (or asking Claude to).

## Phases

**Phase 1 – Port (1–2 days)**
- Copy artifact code + images into repo; split data into JSON.
- Upgrade three.js r128 → current (ES module OrbitControls, `outputColorSpace`).
- Playwright screenshots: compare against the artifact.
- Pages workflow live with the public map (initially only vendors that meet the rule).

**Phase 2 – Team page (1–2 days)**
- `setup-keys.mjs`, `crypto.js`, password prompt, decrypt, port full artifact view.
- `check-public.mjs` guard in CI.
- Status dashboard + inventory.

**Phase 3 – Daily job (1–2 days)**
- Zeffy mapping: Zeffy buyer name → vendor id (manual table for odd names).
- Backfill daily log Nov 29 – today from Slack.
- Create scheduled task; verify one full run end to end.

**Phase 4 – Later**
- Item-level menus (vendors submit full item lists) → dish search, gaps view.
- Other rows (H–P retail, Cultural Village) once spot coords are measured.
- Vietnamese toggle; festival-day "open now / sold out".

## Still to decide

- Team password: Alan sets it locally in Phase 2 (never sent in chat or committed).
- Custom domain on Pages (e.g. map.sdtet.com) or `alanttran.github.io/sdtet-vendor-map`.
- Wording of public "What's new" items (proposed: only confirmations and new spots).
