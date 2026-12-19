# PEP MA QC Portal

Web portal for quality-controlling the Pepsi Merchandising Audit data: QC users
compare each store/cooler photo against the values the auditor entered in the
KOBO survey, correct anything that is wrong, and save. Every save is logged, and
a corrected copy of the daily `KOBO RD <date>.xlsx` (with QC columns appended)
is maintained automatically.

## How it works

```
GitHub Pages (this repo)                Google (your account)
┌──────────────────────┐   HTTPS/JSON  ┌─────────────────────────────┐
│ index.html  QC portal │ ────────────► │ Apps Script Web App (API)   │
│ admin.html  Admin     │               │  • login / sessions         │
└──────────────────────┘               │  • reads photo folders      │
                                       │  • reads KOBO RD excel      │
                                       │  • writes QC results        │
                                       └──────────┬──────────────────┘
                                                  │
                          ┌───────────────────────┼───────────────────────┐
                          ▼                       ▼                       ▼
                 Shared Drive photos     "QC RD <date>" Sheets     "PEP MA QC Portal DB"
                 (read-only, untouched)  (copy of Kobo + QC cols)  (Users / Sessions / QCLog)
```

- The **original Kobo excel and photos are never modified**.
- For each date, the backend creates `QC RD <date>` — a Google Sheet copy of the
  Kobo file. Corrections are written there, plus 6 QC columns per photo folder
  (`QC <FOLDER> - User / Start / End / Status / Changes / Remarks`).
- Every save is also appended to the central **QCLog** sheet.
- The admin page can download `QC RD <date>.xlsx` at any time.

### What each folder shows in the left panel

| Photo folder   | Editable measures (from header row)                 |
|----------------|-----------------------------------------------------|
| PEP COOLER     | `2.1.5` … `2.1.24a`                                 |
| KO COOLER      | `2.2.5` … `2.2.24a`                                 |
| OTHERS COOLER  | `2.3.5` … `2.3.24a`                                 |
| MT SHELVES     | `3.1.1` … `3.1.16`                                  |
| STORES PHOTOS  | Store ID, Store Name, Channel Type, GPS lat / long  |

Columns are located by the question number in the header row (not by fixed
letters), so the portal keeps working if Kobo adds or reorders columns. The
ranges are configured at the top of `apps-script/Code.gs` (`CONFIG.FOLDER_TYPES`).

Photos are matched to survey rows by the numeric `_id` at the end of the file
name (e.g. `5.GJW_STOP_N_SHOP_SS_810019648.jpg` → `_id = 810019648`).

---

## Deployment (one time, ~15 minutes)

### Step 1 — Deploy the backend (Google Apps Script)

1. Go to <https://script.google.com> **while signed in to the Google account
   that can open the photos folder** and create a **New project**.
2. Replace the default `Code.gs` content with `apps-script/Code.gs` from this repo.
3. In the left sidebar click **Services (+)** → add **Drive API** (keep
   identifier `Drive`).
4. If the daily-folder root ever changes, update `CONFIG.ROOT_FOLDER_ID` at the
   top of the script (currently set to the `PEP MA STORE & COOLER PHOTOS` folder).
5. In the editor select the function **`setup`** and click **Run**. Authorize
   the permissions when prompted. This creates:
   - the `PEP MA QC Portal DB` spreadsheet (Users / Sessions / QCLog),
   - the `PEP MA QC OUTPUT` folder (receives the `QC RD <date>` sheets),
   - the first admin login: **admin / ChangeMe123!**
6. **Deploy → New deployment → Web app**:
   - Execute as: **Me**
   - Who has access: **Anyone**
   - Click Deploy and copy the web app URL (`https://script.google.com/macros/s/…/exec`).

### Step 2 — Configure the frontend

Open `js/config.js` and paste the web app URL into `API_URL`.

> Until you do this, both pages run in **demo mode** (sign in with `demo/demo`
> or `admin/admin`) so you can preview the UI safely.

### Step 3 — Publish on GitHub Pages

```bash
git init            # already done if you received this folder from Claude
git add -A
git commit -m "PEP MA QC Portal"
# create an empty repo on github.com, then:
git remote add origin https://github.com/<your-user>/pep-ma-qc-portal.git
git push -u origin main
```

On GitHub: **Settings → Pages → Source: Deploy from a branch → main / (root)**.
After a minute the portal is live at
`https://<your-user>.github.io/pep-ma-qc-portal/`.

> Note: only the portal **code** is public on GitHub Pages. All data, photos and
> passwords stay in your Google account behind the Apps Script API.

### Step 4 — First login & users

1. Open `…/admin.html`, sign in with **admin / ChangeMe123!**
2. **Immediately reset the admin password** (Users → Reset password).
3. Create a login for each QC user (role: *QC user*).

### Optional — faster photo loading

By default photos are streamed through the API (always works, a bit slow).
If you share the photos root folder as **"Anyone with the link – Viewer"**, the
portal loads photos directly from Google's CDN (much faster). This is controlled
by `DIRECT_IMAGES` in `js/config.js` — the portal falls back to the API
automatically whenever a direct load fails, so it is safe to leave on.

---

## Daily QC workflow

1. Sign in → pick **Date** → **Folder** (PEP COOLER, KO COOLER, …) → optionally
   City / Auditor / Channel → **Load**.
2. The queue shows every photo of that selection, sorted by `_id`.
3. For each photo: check the values on the left, fix what's wrong (edited cells
   turn yellow), then **Save & Next** (`Ctrl+S`). Use **⚑ Flag** for unusable
   photos (wrong photo, unreadable…) with a remark.
4. Navigate with `←` / `→`, the dropdown, or the ‹ › buttons. "Skip already
   QC'd" jumps over finished items.
5. Admin → **QC progress & export** shows per-folder completion and downloads
   the corrected `QC RD <date>.xlsx`.
6. **Session summaries**: the queue bar shows a live counter of your activity,
   the **📊 Summary** button (and the Sign out button) show your session
   summary — pictures audited, changes made, session start / end and total
   time. Admins additionally get a **User sessions** report on the admin page
   with one row per sign-in session.

## Half-month combined sheet

QC produces one `QC RD <date>` sheet per day. For reporting, each month is also
combined into two half-month files in the **same** `PEP MA QC OUTPUT` folder:

| File | Covers |
|------|--------|
| `QC RD 2026-08-H1` | 1st – 15th |
| `QC RD 2026-08-H2` | 16th – end of month (28 / 29 / 30 / 31) |

**Column layout comes from the latest date in the half.** Kobo questions get
added and removed mid-month — Aug 1 2026 had 401 Kobo columns, Aug 2 onwards had
418 — so a fixed layout is not possible. The combined file is laid out as:

```
[ every column of the latest date's QC sheet, in its order ]  [ QC Source Date ]  [ extras ]
```

* **extras** are columns an older day had that the latest one no longer does.
  They are kept at the far end instead of being dropped, so a mid-month question
  change never silently loses data. For August H1 that is two columns —
  `Other (please specify the Store ID)` and
  `Other (please specify the Store Name and Address)`, both from Aug 1.
* **`QC Source Date`** holds the `QC RD <date>` each row came from.
* Rows are matched to columns **by header name**, never by position. A column the
  latest date has but an older day lacks comes through blank.
* Dates with no QC sheet yet (never opened in the portal) are **skipped**, and
  reported back so you know which ones to open and refresh first.

### Numbers stay numbers

`fmtValue()` stringifies everything, which is right for the JSON the QC page
renders and wrong for writing cells. `syncNewRows()` used it, so every row the
refresh appended was written through `valueInputOption: RAW` as **text** — a
`"1"` that no longer matched the numeric `1` the xlsx conversion produced for the
same question, and totals in the combined and reporting files stopped adding up.

Sheet writes now go through `sheetValue()`, which keeps numbers and booleans as
they are, formats Dates, and converts a numeric-looking string. It deliberately
leaves alone anything where converting would lose information: leading zeros
(`007`, phone numbers), runs longer than 15 significant digits, and anything with
spaces, commas or other characters — so store IDs like `1.KHI`, names and GPS
text are untouched.

The combine applies it too, so QC sheets written before this fix are normalised
on their way into the combined file and therefore the reporting cut. The daily
`KOBO RD <date>.xlsx` was never affected — Kobo's export types its numbers
correctly, verified across three dates with zero text-numeric cells.

### Refresh before combine

`QC RD <date>` is a snapshot taken the first time that date is opened in the
portal, so rows the field team uploads later that day are missing from it. A
combine can only copy what the QC sheets hold, so the build runs `syncNewRows()`
on each date first (`CONFIG.HALF_REFRESH`, on by default). That is append-only:
existing rows and QC corrections are never touched.

It roughly doubles build time — a Drive copy plus a full read of the Kobo
workbook per date — so set `HALF_REFRESH: false` if you would rather refresh by
hand with the portal's ↻ button. A date that cannot be refreshed (missing Kobo
workbook, say) is still combined from whatever its QC sheet holds, and the
failure is counted and named in the result rather than sinking the build.

### Yes / No as 1 / 0

The three "Is the cooler switched ON and operational?" questions (PEP 2.1.7,
KO 2.2.7, OTHERS 2.3.7) come from Kobo as `Yes`/`No`. The combine writes them as
`1`/`0` so they sum, matched on the question-code prefix so neighbours like
2.1.8 and 2.1.70 are not caught. `CONFIG.YES_NO_HEADER_PREFIXES`.

The daily `QC RD <date>` sheets are left exactly as Kobo produced them — the QC
portal reads and edits that field, so changing the stored value there risks
breaking how it is displayed and saved.

### Blank measures read as 0

Reporting columns **O..DX** (1-based 15–128, 114 columns) get `0` where the
source is blank, so the measure block sums without holes. That range is the
cooler and shelf block: availability, cooler counts, types, placement, shelves,
facings, and MSL compliance. Set by `CONFIG.REPORT_ZERO_FROM` / `REPORT_ZERO_TO`.

Everything outside it keeps a genuine blank — store identifiers, photo links,
GPS (0,0 is a real coordinate), the QC columns and dates.

The **combined** file zero-fills the same measures, using the source columns that
feed that band rather than a separate heuristic, so the two files can never
disagree about what a measure is. On the live October layout that resolves to 111
source columns — the 114 in the band minus the 3 derived VISI & CHEST columns,
which have no source and are covered by the reporting zero-fill instead — with no
identifier, QC or photo column caught.

A blank is only filled where it means "nothing there". `0` in a store name, a
date, a QC status or a missing photo link would be wrong data, so those stay
blank.

`PEP/KO/OTH COOLER - TYPE VISI & CHEST COOLER` (#19, #52, #83) have no source
column in Sheet3 because they are **derived**: 1 only when that block's Visi and
Chest option columns are both set, otherwise 0. `REPORT_DERIVED` in
`ReportMap.gs` holds those rules.

Four columns in the range hold text rather than numbers, so a blank there
becomes `0` alongside Yes/No values: the three `SWITCHED ON` columns (#28, #59,
#90) and `4.4.1: MSL Compliance(GT)` (#125).

### Drive photo links

Every half-month file ends with **12** Drive links per row — every photo a visit
can have, in Kobo order:

| Columns | Folder | Count |
|---------|--------|-------|
| `GD LINK - STORE PHOTO`, `… 2`             | STORES PHOTOS | 2 |
| `GD LINK - PEP COOLER`, `… 2`, `… 3`       | PEP COOLER    | 3 |
| `GD LINK - KO COOLER`, `… 2`, `… 3`        | KO COOLER     | 3 |
| `GD LINK - OTHERS COOLER`, `… 2`, `… 3`    | OTHERS COOLER | 3 |
| `GD LINK - MT SHELVES`                      | MT SHELVES    | 1 |

The counts mirror `config.json`'s `categories` in the downloader — STORES asks two
photo questions, each cooler three, MT one — and match what the folders actually
hold. Each cell is `https://drive.google.com/open?id=<file id>&usp=drive_fs`.

The downloader names the 2nd and 3rd photo of a category `..._2.jpg` / `..._3.jpg`,
so `_2` fills the `… 2` column. A slot with no photo is blank. The columns are
appended after the source-date and extra columns, so they never shift the
positions `ReportMap.gs` depends on.

The **reporting** files carry the same 12 links in columns **OM:OX** (403–414),
straight after the 402 mapped columns. They are copied from the half-month file by
header name, so extra columns from a mid-month question change can't misplace them,
and they are outside the O:DX zero-fill, so a missing photo stays blank.

Built automatically from now on. For a file that predates them, run
`backfillAllPhotoLinks()` once from the editor — it adds just the five columns to
each existing half-month file, leaving every other cell untouched, so a settled
month does not need a full rebuild. It is idempotent, and if it runs out of time
it says which files are left; run it again to finish.

### Running it

Admin page → **Half-month combined sheet** → pick the half → **Build / rebuild**.

**Build / rebuild** always redoes the whole combine — every date refreshed from
Kobo — and the reporting cut runs only once that finishes. For a full half-month
that is several passes of a few minutes each, and the tab has to stay open for
all of them; close it early and you get a rebuilt combine with no report.

**⟳ Reporting only** rebuilds just the reporting cut from the combined file
that is already there. Use it when the combine is current and only the report
needs refreshing — after a `ReportMap.gs` change, say.

A rebuild **reuses the same file**, wiping and refilling it, so a link you have
shared or bookmarked keeps working. Wiping resizes the grid back to a single
header row: `Values.clear()` empties the cells but leaves the rows in place, and
appends insert fresh ones rather than reusing them, so without the resize every
rebuild stacked another ~4,500 blank rows on the last. At 449 columns that
reaches Sheets' 10,000,000 cell ceiling in about five rebuilds, after which every
append fails with "would increase the number of cells above the limit".

That resize only happens when a build starts fresh, so a build that **resumes**
would inherit the bloat and fail on the same append forever. Every pass
therefore also trims the grid back to the rows actually in use — a no-op on a
fresh build, and the thing that lets an already-bloated sheet recover. Because the file is emptied at the start of a
rebuild, it is briefly incomplete while one is running.

A half-month is roughly 4,500 rows × 450 columns — far more than one Apps Script
execution can move. The build is therefore **resumable**: each request processes
as many dates as fit in `CONFIG.HALF_BUDGET_MS` (4 minutes), records progress in
Script Properties, and returns `done / total`. The admin page just keeps calling
until it reports `complete`, and every call is guaranteed to advance by at least
one date.

The budget is **predictive, not reactive**: a date is only started if the
previous one's duration says it will finish in time. Checking elapsed time alone
lets a date begin at 3:59 and get killed at the 6-minute ceiling part way
through writing. For the same reason the nightly job's combine and reporting
passes share one budget rather than getting 300 s each.

Pressing **Build / rebuild** on a half that stopped part way **resumes** it. The
backend decides: a finished build (or one older than `HALF_RESUME_MAX_MS`, 6 h)
starts over, anything still in progress carries on. The frontend never forces a
reset, so pressing the button again can't wipe a half-finished file.

Progress is saved after **every** date, and a date is marked pending before any
of its rows are written. Appends are durable the moment they land, so an
execution killed part way through a date would otherwise leave orphan rows that
a retry would duplicate; on the next call the pending date's rows are deleted
before it is redone. For the same reason a failed append does not silently retry
through the other API — it gives up on the date and lets the retry path handle
it cleanly.

### Nightly rebuild

`installHalfMonthTrigger()` — run once from the Apps Script editor — installs a
daily ~02:00 trigger that rebuilds the **current** half-month. Time-based
triggers get the same 6-minute ceiling, so the run books itself a one-off
continuation a minute later until it finishes.

Just after a half turns over, the one that closed is usually still being QC'd, so
on days 1–5 the previous month's H2 is refreshed too, and on days 16–20 the same
month's H1 is. Older halves are rebuilt on demand with the admin button.

## Reporting format

Alongside each half-month file the portal produces a reporting cut of it:

| File | Is |
|------|----|
| `QC RD 2026-08-H1` | 449 columns — the raw QC data, layout follows the latest date |
| `REPORTING 2026-08-H1` | **402 columns**, in reporting order, ready to drop into the pack |

The column map lives in **`apps-script/ReportMap.gs`**, generated from
`KOBO RAW DATA/QC RD To Reporting Format.xlsx` (Sheet3). One entry per reporting
column:

```js
[ 'CITY NAME', 14, 'Select City Name' ]     // title, source column, expected source title
```

A source column of `0` means the reporting column has no source and is emitted
blank — there are 4 of those. Built **only from the half-month sheet**, never
from the daily QC sheets.

### The map is positional, so it is checked

Reporting column N takes source column C by *number*. If a Kobo question is
added or removed, every column after it shifts and the whole report would be
quietly wrong. So before a single row is copied, the live header is compared
against the expected title of all 398 mapped columns; a mismatch aborts the
build and names the offending columns. Set `CONFIG.REPORT_STRICT = false` to
build anyway, but the right fix is to regenerate `ReportMap.gs`.

### Four corrections to the source map

Sheet3 assumed the PEP option order (Backend Inside, then Outside) held for the
KO and OTHERS blocks as well, but those forms list Outside first, so four
columns were crossed. `ReportMap.gs` corrects them to match the reporting column
names — PEP's own entries were already right:

| Reporting column | Sheet3 said | Corrected to |
|---|---|---|
| KO COOLER PLACEMENT - AT BACK/IN | 88 | **89** |
| KO COOLER PLACEMENT - AT BACK/OUT | 89 | **88** |
| OTH COOLER PLACEMENT - AT BACK/IN | 130 | **131** |
| OTH COOLER PLACEMENT - AT BACK/OUT | 131 | **130** |

### Running it

The admin **Build / rebuild** button runs it automatically once the half-month
file finishes, and the nightly job does the same. Like the combine it is
resumable, working through the source in row chunks
(`CONFIG.REPORT_CHUNK_CELLS`). Rebuilding reuses the same file, so shared links
keep working.

### Every photo of a visit

A category's 2nd and 3rd photo are named `..._2.jpg` / `..._3.jpg`, so
`imageMap()` matches the visit id as the digits **before** that optional suffix.
Matching the digits immediately before the extension instead — as it did until
v5.6 — dropped every suffixed file, because `_2.jpg` ends in one digit, not five.

That hid about a third of all photos from QC: 1,587 of 4,966 across
2026-12-11..15. `STORES PHOTOS` was worst, at 668 files over 334 visits — exactly
half, the second shot of every visit, never shown. Nothing reported it, because
an unmatched file is simply absent from the map rather than raised.

Each visit's photos are sorted by that suffix, so index 0 is the primary photo
the viewer opens and `_2` / `_3` follow in the thumbnail strip — the strip
`app.js` already had, which could never appear while the backend sent one image.

The cache key moved `imgs3` → `imgs4` with the fix, so the six-hour caches
holding truncated maps were not served afterwards. Bump it again if this
matching ever changes.

## Performance notes

The backend is tuned for a ~400-row × ~400-column Kobo sheet and ~900 photos
per day. If it ever feels slow again, these are the levers:

- **Reads go through the Sheets REST API**, not `SpreadsheetApp` — opening a
  sheet that size costs seconds, so `getQueue` fetches only the 8 columns it
  needs and `getRecord` fetches a single row.
- **Drive is listed with `Drive.Files.list`** (1000 files per call) instead of
  a `DriveApp` iterator (one round trip per file).
- **A per-date index** (spreadsheet id, tab name, header row, `_id` → row map)
  is cached for 6 h, so repeat requests skip the lookup entirely. The photo
  list per folder is cached the same way. Both rebuild automatically.
- **Saves are batched** into a single write call.
- **Photos**: served straight from Google's CDN when the folder is link-shared,
  otherwise through the API as a size-limited thumbnail (`IMAGE_SIZE` in
  `js/config.js`), never the full original.
- **The portal prefetches the next few photos** while the QC user works on the
  current one, and caches recently viewed photos in the browser.

### Why the portal warms several photos at once

A photo from Google's CDN is latency-bound, not size-bound. Measured against
the live photo folder (same six photos in both arms, arms run in both orders,
cache-busted so nothing is served twice):

| how the photos are fetched | per photo | six photos |
|---|---|---|
| one at a time (old behaviour) | ~535 ms | ~3.2 s |
| several in flight together    | ~120 ms | ~0.7 s |

That is a **4.3–4.6x** speedup, and it comes from overlapping the wait, not
from sending fewer bytes. So the frontend:

- warms `PREFETCH_AHEAD` (3) items ahead plus the previous one, in parallel —
  `prefetchAhead()` in `js/app.js`;
- warms the *other* photos of the record on screen once the first one is on its
  way, so clicking a thumbnail does not wait — `prefetchSiblings()`;
- holds 40 resolved photos instead of 12. A CDN photo caches only its URL here
  (the bytes sit in the browser's own HTTP cache — lh3 sends
  `Cache-Control: max-age=86400`), so the larger cap costs almost nothing;
- **preconnects** to `lh3.googleusercontent.com` and `script.google.com` in the
  page head, which saves the ~0.3 s TLS handshake on the first photo and the
  first API call of a session.

Note that `IMAGE_SIZE: 1600` does **not** downscale anything: these photos are
already smaller than 1600 px on the long edge, so `=s1600` and `=s1200` return
the identical file. Lowering it to 800 would roughly halve the bytes of the
larger photos (211 KB → 86 KB) but costs detail needed to count facings, and
would save little, since the time is latency and not transfer.

A cold first request of the day is always slower (Apps Script cold start plus
building the caches). After that, requests are served warm.

## Updating the backend after a code change

When `apps-script/Code.gs` changes in this repo, the deployed web app does NOT
update automatically:

1. Paste the new `Code.gs` over the old one at script.google.com.
2. **Deploy → Manage deployments → ✏️ (edit) → Version: New version → Deploy.**
   The web app URL stays the same, so nothing else needs to change.

## Repo layout

```
index.html          QC portal (login + queue + photo viewer + editable measures)
admin.html          Admin portal (users, progress, export, half-month combine)
css/styles.css
js/config.js        ← paste your Apps Script web app URL here
js/api.js           API client (+ built-in demo mode)
js/app.js           QC portal logic
js/admin.js         Admin logic
apps-script/
  Code.gs           Backend API — paste into script.google.com
  ReportMap.gs      QC RD -> reporting column map (402 entries)
  appsscript.json   Apps Script manifest (Drive advanced service, scopes)
```

## Security notes

- Passwords are stored salted + SHA-256 hashed in the DB spreadsheet; sessions
  expire after 12 h. This is appropriate for an internal QC tool — do not reuse
  passwords from other systems.
- The web app runs under your Google account; QC users never get direct access
  to the Drive files.
- Anyone with the web app URL can *attempt* to call the API, but every action
  except `login` requires a valid session token.
