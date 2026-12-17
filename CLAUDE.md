# CLAUDE.md — Anesthesia Grants Tool

## What This Is

A standalone single-file HTML grant-finder tool for anesthesia trainees and early faculty. No server required — open `grants.html` directly in any browser. Can be emailed to collaborators as a single file; no JSON file or internet connection needed to use it. Built for UCSF Anesthesia & Perioperative Care but broadly useful for any physician-scientist.

## Files

| File | Purpose |
|---|---|
| `grants.json` | Source-of-truth database (165 grants, 28 categories, v2.5.2) |
| `grants tool 2.0.html` | Standalone tool with JSON embedded inline; current working file |

## HTML Layout

- **Primary navigation:** Training-level tabs (All / Resident / Fellow+Post-doc / Early Career / Mid Career) with live grant counts
- **Secondary filters (sticky bar):** Keyword search, Research Focus (category), LOI Required, Citizenship
- **Content:** Two-tier category layout within each tab:
  - **Core categories** (14) shown expanded: Anesthesia, NIH, General/Broad, Medical Education Research, Diversity & Inclusion, Institutional (UCSF), Technology & AI, Government/NSF, Physician Wellness, Health Services & Disparities, Environmental Health, Pharma IIR, Device IIR, Pulmonary & Critical Care
  - **Disease & Specialty Topics** accordion (14 categories) collapsed by default; auto-expands when a disease category is selected via the focus filter
- **Cards show:** title, org, amount, stage tags, eligibility, deadline badge, LOI badge, link

## Database Schema (grants.json)

Each grant object:
```json
{
  "id": "kebab-case unique ID",
  "title": "Full grant name",
  "org": "Sponsoring organization",
  "org_abbrev": "Short name",
  "category": "One of 28 categories",
  "amount_min": 50000,
  "amount_max": 75000,
  "amount_label": "$50,000–$75,000",
  "duration": "1–2 years",
  "stages": ["fellow", "early-faculty"],
  "stage_notes": "Free-text eligibility nuance",
  "topics": ["anesthesia", "pain"],
  "topic_tags": ["Display Tag 1", "Display Tag 2"],
  "eligibility": "Plain-language summary",
  "deadline": "Human-readable deadline",
  "deadline_type": "ok | soon | unknown",
  "loi_required": "yes | no | check",
  "url": "https://...",
  "citizenship": "us-only | open | check",
  "specialty_restricted": false,
  "last_verified": "YYYY-MM-DD or null"
}
```

`last_verified` is the date the entry was last checked against the funder's page (null = never recorded). Set it to today on every grant you check, even if nothing changed.

Valid stage slugs: `resident`, `fellow`, `postdoc`, `early-faculty`, `mid-career`, `graduate`

## Current Categories (28)

Anesthesia, NIH, Cardiovascular, Cancer, Neuroscience & Aging, Pediatrics, General / Broad, Diabetes, Autoimmune & Rheumatology, Multiple Sclerosis, Autism, Hematology, Surgery, Medical Education Research, Government / NSF, Technology & AI, Pharma — Investigator-Initiated, Device — Investigator-Initiated, Pulmonary & Critical Care, Institutional (UCSF), Obstetrics & Women's Health, Sleep Medicine, Palliative Care, Diversity & Inclusion, Trauma, Environmental Health & Sustainability, Physician Wellness & Mental Health, Health Services & Disparities

## Re-embedding JSON into HTML

Run this after any changes to `grants.json`:

```bash
python3 << 'EOF'
import json, re
db = json.load(open('grants.json'))
html = open('grants tool 2.0.html').read()
new_data = 'const db = ' + json.dumps(db, separators=(',',':')) + ';'
html2 = re.sub(r'const db = \{.*?\};', lambda m: new_data, html, flags=re.DOTALL)
open('grants tool 2.0.html','w').write(html2)
print('Done,', len(db['grants']), 'grants embedded')
EOF
```

**Critical:** Use `lambda m: new_data` in `re.sub` — the JSON contains `\u` Unicode escapes that Python's re module misinterprets as regex backreferences if passed as a plain string replacement.

## Validation

```bash
python3 -c "
import json
db = json.load(open('grants.json'))
ids = [g['id'] for g in db['grants']]
dupes = [x for x in ids if ids.count(x) > 1]
print('Grants:', len(db['grants']), '| Dupes:', dupes or 'none')
from collections import Counter
for cat, n in Counter(g['category'] for g in db['grants']).most_common():
    print(f'  {cat}: {n}')
"
```

## HTML Stage Filter Map

```javascript
const STAGE_FILTER_MAP = {
  "resident":       s => s === "resident",
  "fellow-postdoc": s => s === "fellow" || s === "postdoc",
  "early-career":   s => s === "early-faculty",
  "mid-career":     s => s === "mid-career",
};
```

Category filter and topic filter are auto-populated from JSON at runtime.

## Coverage Notes

- **Anesthesia subspecialties:** trauma (EAST, AAST, Shock Society), OB/obstetric anesthesia (SOAP/FAER, SMFM), preeclampsia, malignant hyperthermia, cardiac/congenital, global health/surgery, regional anesthesia, pain medicine (ASRA ×3, IASP ×2, Rita Allen/USASP), sleep medicine, critical care (SCCM ×2, SOCCA, ESICM), sepsis, delirium/POCD (NIDUS, ADS), palliative care, neuroanesthesia (SNACC, NCS)
- **Diversity & equity:** RWJF Harold Amos, AAMC Nickens, Ford Foundation, NMA, NHMA, NIH MOSAIC K99/R00, NIH Diversity Supplement, NIH ORWH/BIRCWH K12
- **New categories (v1.7+):** Environmental Health & Sustainability (NIEHS, HEI, Wellcome, EPA STAR), Physician Wellness & Mental Health (AFSP, ACGME Back to Bedside, NIMH, AMA Foundation), Health Services & Disparities (AHRQ ×2, NIMHD ×2, Greenwall Bioethics, Commonwealth Fund Harkness, SGIM, AHA)
- **Deadlines:** flag `deadline_type: "soon"` for anything <6 weeks out; `"unknown"` if unverifiable
- **URL audit (v1.9.0):** All 167 URLs verified via live fetch. Removed 9 defunct/wrong entries; corrected 18 URLs. Do not restore removed grants without re-verifying the program is active.
- **v2.1.0 additions (2026-05-26):** ABA/FAER REG (not active this cycle), FAER Transition to Independence Grant (post-MRTG), PhRMA Foundation Faculty Starter Grants ($100K/1yr), Doris Duke CSDA (~$450K/3yr; no open cycle currently), Parker B. Francis Fellowship ($225K/3yr, pulmonary/critical care/sleep).
- **v2.2.0 changes (2026-05-26):** Renamed "Graduate Medical Education" → "Medical Education Research". Added ABMS REF Grant ($75K/2yr), SAEM Foundation ERTG ($100K/2yr, EM), AAMC GEA National Grant (up to $10K/2yr).

## Known URL Caveats

- Several sites block automated fetches (403) but are valid — APSF, FAER/ASA, EAST, ATS, Wellcome. Treat 403 as "probably fine, verify manually."
- NIH program announcement numbers (PA/PAR) rotate annually — use the canonical NIGMS/NIH institute pages rather than specific PA file URLs.
- RWJF program pages sometimes 404 when grants close; fall back to `rwjf.org/en/grants/active-programs.html`.
- AHRQ due dates live at `ahrq.gov/funding/process/dates/index.html` (ahrq.gov blocks the fetcher; open it in a browser). Its table lists R01, R03, R18, R13, K01/K08, F32 but no R21.
- AAMC moved award pages under `aamc.org/about-us/aamc-awards/` (Nickens is there now).
- Doris Duke: use `dorisduke.org` (not `ddcf.org` — that domain has an expired SSL cert as of 2026-05-26).

## Publishing (GitHub Pages)

Live site: https://chinng1.github.io/anesthesia-grants/ (repo `chinng1/anesthesia-grants`, public).

- Every push to `main` runs `.github/workflows/pages.yml`, which runs `build_site.py` (embeds `grants.json` into `grants tool 2.0.html` → `_site/index.html`) and deploys it. Live in ~1 minute.
- To update the site: edit `grants.json`, commit, push. No need to re-embed by hand for the website (still re-embed if you want the emailable HTML file current).
- Test locally: `python3 build_site.py` then open `_site/index.html`. `_site/` is gitignored.

## Monthly check

`.github/workflows/monthly-check.yml` runs `check_grants.py` on the 1st of each month, plus the 15th from September through December, and opens a GitHub issue with the report: deadline-text problems, every grant with a date in the next 8 weeks, the 15 least recently verified grants (never-recorded first), broken links, and links that block bots (usually fine). It never edits `grants.json`. **Treat every row as "verify on the funder's page", never as an instruction to apply:** the check only compares `grants.json` against itself and cannot see a funder moving a deadline (in Dec 2026 the SCA grants moved from Feb 9 to Dec 3 and the check's old suggestion would have hidden it). Work through the issue, fix entries, set `last_verified`, bump `_meta.version`/`updated`, push, and close the issue. Run it locally with `python3 check_grants.py` (add `--no-links` for a fast deadline-only pass). Run it on demand: `gh workflow run monthly-check.yml`.
- **v2.3.0 (2026-11-13):** First monthly-check cleanup. Updated 14 moved URLs, rolled 12 passed deadlines to their next cycle, marked upcoming ones "soon". Removed 6 discontinued: EPA STAR fellowship, ASF postdoc fellowship, AAHPM research grant, GE HealthCare IIR, NIH MOSAIC K99/R00, NIH diversity supplements (NIGMS pages gone, PA-23-189 expired). Re-verify before restoring any of them.
- **v2.4.0 (2026-11-19):** Added Shock Society Faculty Research Award (Trauma; $83K = $80K research + $3K meeting travel; early faculty only; Shock Society membership required). 2027 deadline not yet posted; the 2026 deadline was March 6.
- **v2.5.0 (2026-12-02):** December check cleanup. SCA 2027 research grants are one application due Dec 3, 2026 (no LOI); SCA/IARS Starter not offered in 2027 (kept, marked unknown). Rolled AHA, McKnight, RWJF HPF, NIH LRP to next-cycle wording; Apple ISP now healthresearch.apple.com. snacc.org and afar.org drop bot requests but work in a browser; the checker now reports dropped connections as blocked.
- **v2.5.1 (2026-12-02):** Opened every bot-blocked link in a real browser. All load except: AHA Health Equity Research Grant (old page 404; no current call) and Masimo Foundation (site redirects to masimo.com) — both marked unknown; NIDUS shows a Cloudflare human check, so it could not be confirmed. A "blocked" link in the report has not been proven to work; spot-check them in a browser.
- **v2.5.2 (2026-12-17):** Mid-December check. SCA grants and Rita Allen rolled to next cycle. AHRQ R21 dates corrected: Jan 25 / May 25 / Sep 25 are AHRQ's R18 dates; entry now cites NIH standard R21 dates and says to confirm in the opportunity. AASM Physician Scientist (Jan 4, 2027) and AAST SPRINT (Jan 18, 2027; now a faculty-led multicenter study grant, not a trainee award) marked soon. AAMC Nickens: new URL, $25,000 (was listed as $5,000). AABB, ADA postdoc, ADA Pathway amounts updated. AAMC GEA grant (page 404; GEA group listed as inactive) and ACGME Back to Bedside (2026–2028 recipients named) marked unknown.
- Write deadline text so the checker reads it correctly: only put real *due dates* as "Mon D[, YYYY]"; describe opening dates loosely ("opens in December") or the check will treat them as deadlines.

## How to work a check issue

1. Ask Claude to "work through the latest grant check issue." Every row is a prompt to verify on the funder's page, not an edit to apply.
2. Sites that block automated tools (AHA, AFAR, SNACC, ABF, pharma portals) usually open fine in a normal browser; check them there.
3. Edit `grants.json`, set `last_verified` to today on every grant checked (even if unchanged), bump `_meta.version`/`updated`, re-embed (see above), run `python3 check_grants.py --no-links`, commit, push, close the issue.
4. Write deadline text the checker can read: real due dates as "Mon D, YYYY"; opening dates and past-cycle dates described loosely, or the check treats them as deadlines.

## Carry-over for the next checks (Jan 1 and Feb 1, 2027)

- **Jan 1:** AASM Physician Scientist due Jan 4; AAST SPRINT Jan 18; ABMS REF LOI Jan 29; AAST Research Scholarships Feb 1. Confirm each and mark "soon" inside 6 weeks.
- **Feb 1:** UCSF RAP spring 2027 call opens early February, deadline Mar 1, 2:00 PM PT; mark "soon".
- **AHRQ R21:** confirm whether AHRQ has a current R21 funding opportunity (search grants.gov / NIH Guide for AHRQ R21). If not, mark unknown or remove.
- **ACS CSDG and ACS IRG:** the ACS page is long and only a summary was read (CSDG shows June 1 / Dec 1 cycles; IRG due June 1 each year; IRG up to $120K/yr new). Open in a browser and update amounts and deadlines.
- **ADA:** the Junior Faculty Development Award is not on ADA's current pages; remove if still absent in spring 2027. Postdoc and Pathway calls usually launch in early February.
- **AbbVie IIS:** abbvie.com refuses automated requests; check in a browser.
- **Doris Duke CSDA:** the old URL now lands on a general Medical Research page with no CSDA mention; find the current page or mark the program discontinued.
- **Pending decision:** `aha-disparities-grant` (old page 404, no current call) and `masimo-foundation` (site gone) are kept as "unknown" by the owner's choice; `aamc-gea-grant` (page 404, GEA listed as inactive) was marked unknown on Dec 17 and awaits the owner's decision; the AHA one is flagged each month because it mentions 2024. Remove if still nothing by spring 2027.
- **Unverifiable by tools:** `ags-nidus-pilot` (deliriumnetwork.org shows a Cloudflare human check); confirm in a browser.
- **Rotation:** 111 grants have no `last_verified`; the report lists 15 per run. Doing 15–20 per month covers everything in under a year.

