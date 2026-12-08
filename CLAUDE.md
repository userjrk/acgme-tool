# ACGME Tool — Claude Code Briefing

This file is read automatically by Claude Code at the start of every session.
Do not delete it. Update it as the project evolves.

---

## Critical Working Rules

This project has multiple working features used in a 
real clinical setting. Breaking existing functionality 
is worse than not fixing new things.

Before touching ANY file:
1. Read it completely first
2. Identify exactly what needs to change
3. Make only the targeted change — nothing else
4. Do not refactor, rename, or reorganize code 
   that is not directly related to the current task

Before each commit:
- Verify the specific feature you changed still works
- Verify features in adjacent files are not broken
- If you are unsure whether a change is safe, STOP
  and explain the risk before proceeding

Files with working features — touch with extreme care:
- app/case_log.html — live PWA used daily
- extension/popup.js — submission logic, state persistence
- extension/content.js — ACGME form filling
- extension/background.js — tab monitoring, messaging
- automation/submit.js — Playwright batch script

If a session is interrupted mid-task:
- Read CLAUDE.md and the task prompt again from scratch
- Check git log to see what was already completed
- Check git diff to see any uncommitted partial changes
- Do NOT assume prior state — verify everything
- Commit completed work before starting the next section

One section at a time. Commit after each. Never batch 
multiple sections into one commit.

## Service Worker Cache Version Rule

Every time app/case_log.html is modified and pushed,
the cache version key in app/service_worker.js MUST
be updated to match the current version number.

Format: 'acgme-cache-v{VERSION}'
Example: 'acgme-cache-v1.4.5'

This ensures existing PWA users automatically receive
the latest version of the app without reinstalling.

Failure to update the cache version means users on
older installs will continue running stale code and
will not see new features or bug fixes.

This is a required step in every commit that touches
app/case_log.html — treat it the same as updating
the version number in extension/manifest.json.

---
##Tools and Access 
  - gh CLI: installed and authenticated as userjrk,
    use for all GitHub releases and asset uploads
---

## Who This Is For

John, CA-1 anesthesia resident at AdventHealth Orlando.
Built to solve one problem: logging cases into the ACGME ADS portal is slow and tedious.
This tool makes entry fast (web app) and submission automatic (Playwright script).

---

## What This Project Does

**Part 1 — Web App** (`app/case_log.html`)
A single HTML file, no dependencies. Deployed on GitHub Pages.
Resident fills out a case after each OR day using tap-friendly chip buttons.
Hitting "Save Case" stores the entry in IndexedDB (primary) + localStorage (mirror).
Exports JSON and CSV backups. Syncs each saved case to Google Sheets.

**Live URL:** `https://userjrk.github.io/acgme-tool/app/case_log.html`
**Install page:** `https://userjrk.github.io/acgme-tool/app/install.html`

**Part 2 — Automation Script** (`automation/submit.js`)
Reads the exported JSON file.
Opens the ACGME ADS portal in a browser where the user is already logged in.
Fills and submits each case one at a time.
Pauses between cases for user review before proceeding.

---

## Project Structure

```
acgme-tool/
├── CLAUDE.md                        ← you are here
├── README.md                        ← human overview
├── index.html                       ← redirects / to app/case_log.html
├── docs/
│   ├── CONTEXT.md                   ← extended background and design decisions
│   ├── FORM_SPEC.json               ← full ACGME form field/value mapping
│   ├── ROADMAP.md                   ← future features
│   ├── GOOGLE_SHEETS_SETUP.md       ← Google Sheets integration guide
│   └── design-references/           ← approved UI reference designs
│       ├── README.md
│       ├── case_log_reference.html
│       ├── popup_reference.html
│       └── edit_reference.html
├── app/
│   ├── case_log.html                ← standalone web app (the live app)
│   ├── install.html                 ← Chrome extension install page
│   ├── manifest.json                ← PWA manifest
│   ├── service_worker.js            ← cache-first offline support
│   └── icons/
│       ├── icon-192.png
│       └── icon-512.png
├── extension/                       ← Chrome extension (MV3)
│   ├── manifest.json
│   ├── popup.html / popup.js        ← extension popup UI + logic
│   ├── content.js                   ← fills ACGME form fields
│   ├── background.js                ← service worker, handles navigation
│   ├── styles.css
│   ├── generate-icons.js            ← run once to regenerate PNG icons
│   ├── INSTALL.md
│   └── icons/
│       ├── icon-16.png
│       ├── icon-48.png
│       └── icon-128.png
├── automation/
│   └── submit.js                    ← Playwright submission script
├── data/                            ← JSON exports (gitignored, .gitkeep committed)
└── .gitignore
```

---

## Web App Features

- **Resident name field** — sticky, program-wide, persisted in localStorage as `acgme_resident_name`
- **Supervisor field** — sticky, last used value persisted as `acgme_last_supervisor`
- **Chip UI** — tap-friendly, 44px minimum tap targets, dark theme
- **Storage** — IndexedDB primary + localStorage mirror, reconciled on load
- **Google Sheets sync** — `sendToSheets()` fires on each save (fire-and-forget, non-blocking)
- **Export** — JSON (Web Share on iOS) + CSV, download fallback on desktop
- **PWA** — installable on iOS (Safari → Add to Home Screen) and Android
- **Edit saved cases** — ✏️ button in saved cases panel repopulates the full form; Save button becomes "Update Case ✏️"; Cancel Edit restores clean state
- **Case Year selector** — CA-1 (`1`) / CA-2 (`2`); sticky, persisted as `acgme_last_case_year`
- **Header subtitle** — "<name> · AdventHealth · CA-<year>", built only by `updateSubtitle()`; follows the year selector (including while editing an old case)
- **Sticky site + case year** — last choice persisted in localStorage (`acgme_last_site`, `acgme_last_case_year`) and restored on load and after every save/cancel. Changes made while editing an old case do NOT become the new default (`editingIndex` guard in the change listener). See `STICKY_SELECTS` / `restoreStickySelects()` in `case_log.html`.
- **Patient age** — all 5 ACGME bands: `30` <3 mo, `31` 3 mo–3 yr, `32` 3–12 yr, `33` 12–65 yr, `34` ≥65 yr
- **Sites** — AdventHealth Orlando (`51592`, default), AdventHealth Celebration (`38096`), Center for Pain Management (`55630`)
- **Supervisor list** — `supervisors` object in `case_log.html`, synced to the live ACGME Attendings list (74). "Rawa, Randall" exists twice on ACGME (`772233`, `774010`), so the app labels each with its ID. Old cases with attendings no longer on ACGME (Davidovich, Weinstein, Wieland) still display, but can't be re-saved without picking a current attending.
- **Chrome extension** — `extension/` folder, MV3
  - Review mode (default): fills one case at a time, shows preview card, resident clicks "Submit & Next" or "Skip"
  - Auto mode: submits all cases sequentially without pausing
  - Submitted IDs tracked in `chrome.storage.local` to prevent duplicate submissions
  - Detect Manual Submit toggle (ON/OFF, persisted in `chrome.storage.local`, default ON)
  - Session state persistence (popup restores full state after close/reopen via `chrome.storage.session`)
  - Resubmit override (checkbox list + Apply button for previously submitted cases)
- **Extension install page** — `app/install.html`, live at `https://userjrk.github.io/acgme-tool/app/install.html`
- **Design references** — approved UI reference files archived in `docs/design-references/`

### Google Sheets Config
Google Sheets URL: see `app/case_log.html` SHEETS_CONFIG (not stored in docs for security)

---

## ACGME Form Technical Details

**Submission endpoint:** `https://apps.acgme.org/ads/CaseLogs/CaseEntry/Insert`
**Method:** POST
**Auth:** Requires active browser session (user logs in manually before running script)

### Key Field Names

| Field | Form name |
|---|---|
| Case Date | `0aa470cfec674edb8dfea78bae7c6db66d00275bb229ac151f877a914c53ab32` |
| Case ID | `241b5737466b842c64632223ab521623e1f224192dba83882fe0672ba38c7be4` |
| Case Year | `ProcedureYear` |
| Site | `Institutions` |
| Supervisor | `Attendings` |
| Patient Age | `PatientTypes` (select, not checkbox) |
| ASA, Anesthesia, Airway, etc. | checkbox by element ID = the value string |

| Comments | `Comments` (textarea, max 1000 chars) |
| Life-threatening | radio `CaseTypes[0]`: `46` non-trauma, `134` trauma |
| Difficult airway | radio `CaseTypes[1]`: `148` anticipated, `149` unanticipated |
| Procedures vs Pain | select `procedures`: `681` Procedures, `680` Pain Consultations and Procedures (reveals hidden pain sections) |

Full mapping in `docs/FORM_SPEC.json` — scraped from the live form on 2026-12-08 (every select option, all 93 checkboxes incl. 21 hidden pain options, radios, comments). It is the source of truth for option IDs.

**Entry page URL:** `https://apps.acgme.org/ads/CaseLogs/CaseEntry/Insert` (GET shows the form; `/Create` is a 404).

**Re-scraping the form:** open the Insert page signed in, read every `select`, `input[type=checkbox|radio]` and `textarea` from the DOM (labels via `label[for=id]`), and update `FORM_SPEC.json`. The 2026-12-08 scrape was from John's own anesthesia account. The page header has an org-switcher dropdown ("Switch Org...") listing another program/resident — that's an account-switch control, not the signed-in program; ignore it when reading the page.

### Not yet supported in the app
- Pain Consultations and Procedures (`procedures` = `680`) and its 21 pain checkboxes — in FORM_SPEC.json, not in the app or extension
- Comments textarea — the app's `note` field is not sent to ACGME
- Display labels in `extension/popup.js` and `automation/submit.js` only know ages `33`/`34` and the two original sites; new values still submit correctly, they just show the raw ID in previews

### Default Values (pre-selected in web app)
- Site: `51592` (AdventHealth Orlando)
- Case Year: `1` (CA-1) — selectable, `2` (CA-2) also offered (live form has years 1–2)
- Anesthesia: `1256330` (General Maintenance)

---

## JSON Case Format

```json
{
  "id": 1716580000000,
  "resident_name": "John Doe",
  "case_date": "2026-05-24",
  "case_id": "",
  "case_year": "1",
  "site": "51592",
  "supervisor": "741070",
  "supervisor_name": "Cole, Britten",
  "patient_age": "33",
  "life_threat": null,
  "difficult_airway": null,
  "asa": ["156634"],
  "anesthesia": ["1256330"],
  "airway": ["156654"],
  "proc": [],
  "vasc": [],
  "mon": [],
  "neuraxial": [],
  "pnb_site": []
}
```

---

## Auto-Selection Rules

| Trigger | Auto-action |
|---|---|
| DLT (`1256336`) selected | Auto-expand proc_other, select Intrathoracic Non-Cardiac (`156683`) |
| Intracranial Nonvasc Open (`156689`) selected | Auto-expand mon, select IONM (`156708`) |
| Intracranial Vascular Open (`156687`) selected | Auto-expand mon, select IONM (`156708`) |

---

## Tech Stack

- **Web app:** Vanilla HTML/CSS/JS, zero dependencies, single file, GitHub Pages
- **Storage:** IndexedDB + localStorage dual-layer with reconciliation
- **Sheets sync:** Google Apps Script web app (POST, no-cors)
- **Automation:** Node.js + Playwright
- **Version control:** GitHub (`userjrk/acgme-tool`, public)

---

## Current Status

- [x] Web app built, deployed to GitHub Pages
- [x] Google Sheets sync enabled
- [x] PWA — installable on iOS and Android
- [x] Form spec documented
- [x] Playwright submission script complete
- [x] Edit saved cases (✏️ button, full form repopulation)
- [x] Chrome extension — review mode + auto mode
- [x] Extension install page (`app/install.html`)
- [x] Design references archived in `docs/design-references/`
- [x] FORM_SPEC.json refreshed from live form (2026-12-08)
- [x] App synced to live form: case year, 5 age bands, 3 sites, 74 attendings (v1.4.6)
- [x] Sticky site + case year (v1.4.7)
- [ ] Pain consult/procedure case type
- [ ] Send app notes to ACGME Comments field
- [ ] End-to-end test with real ACGME session

## Version History (recent)

| Version | Date | Change |
|---|---|---|
| v1.4.8 | 2026-12-08 | App: header subtitle follows the Case Year selector (`updateSubtitle()`). Cache `acgme-cache-v1.4.8`. Web app only. |
| v1.4.7 | 2026-12-08 | App: site + case year sticky across cases and app restarts. Cache `acgme-cache-v1.4.7`. Web app only. |
| v1.4.6 | 2026-12-08 | App: 5 age bands, Celebration site, attendings synced to live (74). Cache `acgme-cache-v1.4.6`. Web app only — no extension release. |
| v1.4.5 | 2026-12-08 | App: selectable case year. Extension manifest bumped, GitHub release v1.4.5 (no extension code change). FORM_SPEC.json replaced with live scrape. |
| v1.4.4 | 2026-05-28 | Extension fixes: dead code, key mismatch, timing, typo |

Web app version = service worker cache key. Extension version = `extension/manifest.json` + GitHub release + `app/install.html` link. They don't have to move together.

## Testing the web app (how it was done)

Serve the repo locally (`python -m http.server 8765 --bind 127.0.0.1`), open `http://127.0.0.1:8765/app/case_log.html` in a test browser, and drive it through its own functions (`saveCase`, `editCase`, `exportCSV`).
- **Stub `window.sendToSheets` first**, or test cases get posted to the real Google Sheet.
- Delete test cases afterwards (`cases.splice(...)`, `persistAll()`).
- Auto-select rules fire from the chip's `onclick`, not inside `toggleChip` — use `.click()` to test them.
- The service worker is cache-first: after a cache bump, the first load still serves the old page and the second gets the new one. That's the normal update path for installed users.

## Untracked local files (not on GitHub, intentionally)
`AUDIT_PROMPT.md`, `EXTENSION_FIXES_PROMPT.md`, `TASK_PROMPT.md`, `V14_FIXES_PROMPT.md`, and root copies of `install.html`, `edit_reference.html`, `popup_reference.html`. Working notes and duplicates — don't commit without asking (repo is public).

---

## Key Decisions Made

- **No server, no database.** Everything runs locally or via GitHub Pages static hosting.
- **No PHI.** Only procedure codes, attending names, dates, and site are stored/synced.
- **JSON as the handoff format** between web app and automation script.
- **User stays in control.** Script pauses between submissions. No bulk fire-and-forget.
- **Patient data stays off GitHub.** The `data/` folder is gitignored.

---

## When Resuming Work

Always start by reading this file. Ask John what has changed or what he wants to work on today.
