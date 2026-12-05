# Google Search Console — why `smt.xubi.org` is not indexed

**Repo:** `smtweb` (static site, no build step, GitHub Pages + custom domain)
**Property in GSC:** `https://smt.xubi.org/` (verified, logged in as **Schooi** — GSC UI shown in **Greek**; original strings + translations included below)
**Generated:** 2026-12-05
**Source of truth captured live from Google Search Console in the user's Chrome, plus `curl` checks against the live site.**

> **TL;DR — Root cause.** This is **not** a manual action, **not** a security issue, **not** a robots.txt block, and **not** a crawl/fetch failure. The site is technically indexable (GSC live test passes) but it is stuck at **"Discovered – currently not indexed."** Google knows the URLs (mostly via `sitemap.xml`) but **has not crawled them since ~4–11 October 2026**. The single biggest contributing factor is **zero link signal: 0 external backlinks and 0 internal links**, so Google has no authority reason to spend crawl budget. A secondary, stale flag is a **"Redirect error" on `/features`** (no trailing slash); live re-checking shows a clean `301 → /features/`, so it is likely already resolved on the site and just not re-validated by Google. **Immediate action: use URL Inspection → Request Indexing on the key pages.** (No changes were made; verification + reproduction steps are below.)

---

## 1. Observed state (exactly what GSC reported)

### 1.1 Overview (6 Sep – 3 Dec 2026, 3-month window)

- **0** web-search clicks total
- **"δημιουργία ευρετηρίου": 8 not-indexed pages (`Μη καταλογοποιημένες`), 0 indexed pages (`Καταλογοποιημένες`)**, no daily indexing data shown
- **"Εμπειρία" (Experience):** no data available yet (`Δεν υπάρχουν διαθέσιμα δεδομένα εμπειρίας ακόμη`)
- **"Βελτιώσεις" (Enhancements):** no enhancements yet (`Δεν υπάρχουν βελτιώσεις ακόμη`)
- Sitemap referenced in GSC: `/sitemap.xml`, last updated 30/11/26

### 1.2 Page Indexing report (`/search-console/index`) — "Καταλογοποίηση σελίδας"

- **Not indexed (`Μη ευρετηριασμένες`): 8, from 2 reasons** · **Indexed (`Ευρετηριασμένες`): 0**
- "Pages that aren't indexed can't be shown on Google."
- Sitemap `/sitemap.xml`, last updated 30/11/26.

**Reasons table (columns: Αιτία=Cause | Πηγή=Source | Επικύρωση=Validation | Τάση=Trend | Σελίδες=Pages):**

| Cause (Greek) | Cause (English) | Source | Validation | Pages |
|---|---|---|---|---|
| `Σφάλμα ανακατεύθυνσης` | **Redirect error** | `Ιστότοπος` (Site) | `Αποτυχία` (Failed); started 4 Oct 2026, failed 5 Oct 2026 | **1** |
| `Ανιχνεύτηκε - μη ευρετηριασμένη προς το παρόν` | **Discovered – currently not indexed** | `Συστήματα Google` (Google systems) | `Αποτυχία` (Failed); started 20 Sep 2026, failed 5 Oct 2026 | **7** |
| `Εντοπίστηκε - μη ευρετηριασμένες προς το παρόν` | **Crawled – currently not indexed** | `Συστήματα Google` (Google systems) | `Δ/Υ` (N/A) | **0** |

### 1.3 Reason A — Redirect error (1 page)

Drill-down (`/search-console/index/drilldown`, cause `CAMYFCAC`):

- **Affected page:** `https://smt.xubi.org/features` · **Last detected:** 4 Oct 2026, 10:35:39 (`Googlebot` smartphone)
- Crawl allowed: **Yes**; Page fetch: **`Απέτυχε: Σφάλμα ανακατεύθυνσης`** ("Failed: Redirect error"); Indexing allowed: N/A
- User-declared canonical: N/A; Google-selected canonical: N/A
- Sitemap section: `Προσωρινό σφάλμα επεξεργασίας` ("temporary processing error"); Page references: none

**Live re-check (this is verified against the site, not GSC cache):**

```
$ curl -sS -I -L https://smt.xubi.org/features
HTTP/1.1 301 Moved Permanently
Location: https://smt.xubi.org/features/
Server: GitHub.com
HTTP/1.1 200 OK
Server: GitHub.com
Content-Type: text/html; charset=utf-8

$ curl -sS -I https://smt.xubi.org/features/
HTTP/1.1 200 OK
Server: GitHub.com
Content-Type: text/html; charset=utf-8
```

- `/features` → **clean 301** → `/features/` → **200**. No loop, no chain. **Site likely fixed; GSC flag is stale.**
- Note: the canonical trailing-slash form `/features/` is a *separate* entry in reason B and is also not indexed.

### 1.4 Reason B — Discovered – currently not indexed (7 pages)

Drill-down (cause `CAMYFyAC`). All "discovered" but not crawled. Google-selected canonical not evaluated.

| URL | Last detected | Source |
|---|---|---|
| `https://smt.xubi.org/` | 11 Oct 2026, 01:20:17 | sitemap + discovery |
| `https://smt.xubi.org/features/` | 4 Oct 2026 | sitemap |
| `https://smt.xubi.org/guide/` | 4 Oct 2026 | sitemap |
| `https://smt.xubi.org/accessibility.html` | 24 Sep 2026 | sitemap |
| `https://smt.xubi.org/terms.html` | 24 Sep 2026 | sitemap |
| `https://smt.xubi.org/privacy.html` | 24 Sep 2026 | sitemap |
| `https://smt.xubi.org/license.html` | 24 Sep 2026 | sitemap |

(8th sitemap URL `https://smt.xubi.org/install-script.html`, `lastmod=2026-12-05`, **not** counted in GSC's "7 discovered" — see §3.1.)

### 1.5 URL Inspection — `https://smt.xubi.org/`

- "**Το URL δεν βρίσκεται στο Google**" = **URL is not on Google; this page has not been indexed.**
- **Indexing (`Καταλογοποίηση σελίδας`):** `Η σελίδα δεν έχει καταλογοποιηθεί: Ανιχνεύτηκε - μη ευρετηριασμένη προς το παρόν` = **page not indexed: Discovered – currently not indexed.**
- **Discovery (`Ανακάλυψη`):**
  - `Χάρτες ιστοτόπου` (referring sitemaps): **`Δεν εντοπίστηκαν χάρτες ιστοτόπου παραπομπής`** = **no referring sitemaps found** *(yet the standalone Sitemaps report shows `/sitemap.xml` read successfully — see §1.6; treat as stale/inconsistent GSC data.)*
  - `Αναφορά σελίδας` (page references / inbound links): **`Δεν εντοπίστηκε καμία`** = **none found**; "URL may be known from other sources for which reports aren't currently supported."
- **Detection (`Ανίχνευση`):**
  - Last detected: **11 Oct 2026, 01:20:17**
  - Detected as: **`Googlebot` smartphone**
  - Crawling allowed (`Επιτρέπεται η ανίχνευση`): **Yes**
  - Page fetch (`Ανάκτηση σελίδας`): **`Επιτυχής`** = **Successful**
  - Indexing allowed (`Επιτρέπεται η δημιουργία καταλόγου`): **Yes**
  - `Κανονικό με δήλωση χρήστη` (user-declared canonical): `https://smt.xubi.org/`
  - `Κανονικό, επιλεγμένο από την Google` (Google-selected canonical): `https://smt.xubi.org/`
- **Enhancements & experience:** `Μόνο τα ευρετηριασμένα URL μπορούν να έχουν βελτιώσεις` (only indexed URLs can have enhancements).

### 1.6 Live test (`Δοκιμή ζωντανού URL` / URL Inspection "test live")

- Tested **5 Dec 2026, 21:54**.
- "**Το URL είναι διαθέσιμο στο Google**" = **URL is available to Google; if indexed and chosen as canonical it could appear in Google Search.**
- `Διαθεσιμότητα σελίδας` (page availability): **`Η σελίδα μπορεί να καταλογοποιηθεί`** = **page can be indexed.**
- No enhancements (`Το URL δεν διαθέτει βελτιώσεις`).
- **Crawlable + indexable + canonical correct + no noindex, but still not indexed.** This is the crux.

### 1.7 Sitemaps report (`/search-console/sitemaps`)

- **`/sitemap.xml`, `Χάρτης ιστοτόπου`, submitted `20 Σεπ 2026`, last read `26 Νοε 2026`, status `Επιτυχία` (Success), `Σελίδες που ανακαλύφθηκαν` = 7, videos = 0.**
- No sitemap errors.

### 1.8 Links report (`/search-console/links`) — **KEY**

- **`Εξωτερικοί σύνδεσμοι` (external links): `Σύνολο: 0`** — no linking sites, no top linked pages, no anchor text.
- **`Εσωτερικοί σύνδεσμοι` (internal links): `Σύνολο: 0`** — no data.
- Inspection corroborates: no referring sitemaps, no page references for any URL.

### 1.9 Clear / empty reports

- **Removals (`Καταργήσεις`):** no requests submitted in last 6 months. *(Note: `Cache removal updates no longer available; snippet updates can still be requested`.)*
- **Manual actions (`Μη αυτόματες ενέργειες`): `Δεν εντοπίστηκαν ζητήματα`** = **no manual actions found.**
- **Security issues (`Ζητήματα ασφάλειας`): `Δεν εντοπίστηκαν ζητήματα`** = **no security issues found.**
- **Core Web Vitals / experience / enhancements:** no data (nothing indexed).

### 1.10 Performance report (`/search-console/performance/search-analytics`, web-text search, 3-month window shown ~17 Sep – 3 Dec 2026)

- **0 clicks, 0 impressions, 0% CTR, 0 average position.** No top queries, no top pages. Nothing in GSC's data shows the site ever surfacing in search.

---

## 2. Site-side technical verification (live `curl` + HTML inspection; **not** GSC cache)

### 2.1 `robots.txt` — `https://smt.xubi.org/robots.txt` → `200`, `Server: GitHub.com`

```
User-agent: *
Allow: /

Sitemap: https://smt.xubi.org/sitemap.xml
```

No `Disallow`, no `Crawl-delay`. Everything is crawlable.

### 2.2 `sitemap.xml` — `https://smt.xubi.org/sitemap.xml` → `200`, valid XML `<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">`, **8 URLs**

| URL | lastmod | changefreq | priority |
|---|---|---|---|
| `https://smt.xubi.org/` | 2026-10-04 | weekly | 1.0 |
| `https://smt.xubi.org/features/` | 2026-10-04 | weekly | 0.9 |
| `https://smt.xubi.org/guide/` | 2026-10-04 | monthly | 0.7 |
| `https://smt.xubi.org/install-script.html` | **2026-12-05** | monthly | 0.6 |
| `https://smt.xubi.org/privacy.html` | 2026-10-04 | yearly | 0.3 |
| `https://smt.xubi.org/terms.html` | 2026-10-04 | yearly | 0.3 |
| `https://smt.xubi.org/accessibility.html` | 2026-10-04 | yearly | 0.3 |
| `https://smt.xubi.org/license.html` | 2026-10-04 | yearly | 0.3 |

Issues:
- **Sitemap has 8 URLs; GSC reports only 7 discovered.** `install-script.html` (lastmod today) likely not yet read by GSC — or excluded for a reason to verify. Re-resubmit after fixing.
- **Stale `lastmod`:** 7 of 8 URLs say `2026-10-04` regardless of actual edits. `lastmod` should reflect real last-modified dates (GSC ignores it if it can't trust it). Use a build script or real values.
- `install-script.html` is in the sitemap but **not** in any GSC discovered/not-indexed list — confirm it isn't noindexed (it wasn't in the inspected legal set; verify).
- **`https://smt.xubi.org/features` (no slash) is NOT in the sitemap** (correctly) but IS a known GSC URL with a redirect-error flag. Clean.

### 2.3 Homepage `https://smt.xubi.org/` → `200`, `Server: GitHub.com`, `Content-Type: text/html; charset=utf-8`

- `<title>Schooi's Multitool (SMT) - Free Windows Multitool | 152 Windows Tools for Windows 10 & 11</title>`
- `<link rel="canonical" href="https://smt.xubi.org/">`
- `<meta name="description" ...>` present
- `<meta name="robots" content="index, follow, max-image-preview:large, max-snippet:-1, max-video-preview:-1">`
- No `noindex`. Canonical matches property. Hosting is GitHub Pages; property matches `https://smt.xubi.org/`.

### 2.4 Repo conventions (from `AGENTS.md`, `smtweb`)

- Static site; no build step; `index.html`, `features/index.html`, `guide/index.html`, standalone `privacy.html`/`terms.html`/`accessibility.html`/`license.html`, `404.html`, `error.html`. `get/` removed; `/install-script.html` exists.
- **Clean directory URLs in hrefs — trailing slash, never `index.html`:** `features/`, `guide/`, `./`, `../`. (`/features` without slash relies on GitHub Pages' own 301; always link `features/`.) The GSC redirect error on `/features` originates from a known-URL `/features`, not necessarily an internal link — grep internal links to confirm (§3.3).
- `sitemap.xml` (exists at repo root; referenced in `robots.txt`); version in `version.js`. `sitemap.xml` not mentioned in `AGENTS.md` count discipline — currently manual.
- Strict CSP `default-src 'none'`; only fonts.googleapis.com / fonts.gstatic.com / cdnjs.cloudflare.com. (Not an SEO blocker; CSP doesn't block Googlebot.)
- `node --check tools-search.js`.

---

## 3. Root-cause analysis

### What is ruled OUT (verified)

- **No manual action** (Manual Actions: none).
- **No security issue** (Security Issues: none).
- **No removal** (Removals: none).
- **Not blocked by robots.txt** (`Allow: /`, no disallow; GSC "Crawling allowed: Yes").
- **Not a fetch failure on indexed pages** (GSC "Page fetch: Successful"; `curl` returns `200`; live test passes).
- **Not noindex** (`robots=index,follow`; GSC "Indexing allowed: Yes").
- **Canonical is correct** (self-referencing `https://smt.xubi.org/`; Google agrees; `/features`→`/features/` slash issue handled by clean 301).
- **Sitemap is read successfully** (Success; 7 discovered).
- **Not duplicate-canonical conflict** (no second host; canonical self).

### Primary cause — **"Discovered – currently not indexed" + zero link signal + stale data**

The pattern (all 7 indexable pages discovered, **none crawled since early Oct 2026**, last detection 11 Oct, **0 external + 0 internal links**, 0 impressions ever) is **crawl-budget / prioritization + authority**, not a misconfiguration. Google has found the URLs but doesn't consider them worth crawling yet. Contributing factors:

1. **No inbound links** (0 external backlinks; URL inspection "no page references"). Chicken-and-egg: nothing indexed ⇒ no internal link equity ⇒ no authority ⇒ Google defers crawling. **(inference, consistent with all evidence)**
2. **No fresh crawl since ~4–11 Oct 2026**, while sitemap `lastmod` values are stale (`2026-10-04`) and partly unreliable. **(observed)**
3. **GSC data is internally inconsistent/stale**: inspection says "no referring sitemaps" while Sitemaps report says `/sitemap.xml` read OK and 7 discovered; `/features` flag stale vs. clean live 301. **(observed)**

### Secondary cause — **stale Redirect error on `/features`**

`https://smt.xubi.org/features` (no trailing slash) was flagged **Redirect error** on **4–5 Oct 2026**. Live re-check shows a **clean `301 → /features/` → 200**. Not the main blocker; likely transient then or already fixed. Ensure all internal links use `/features/`, then request re-validation. **(observed)**

### Not the cause

- Site not verified (it is verified); wrong property (matches `https://smt.xubi.org/`); HTTP vs HTTPS; `www` vs apex; `schooi.github.io` duplicate (no evidence; verify §3.4 if desired); thin legal pages are a *quality* concern, not the current indexing block.

---

## 4. Recommended fixes (ordered)

### Immediate (this week)

1. **Request indexing** in GSC URL Inspection for, in order: `https://smt.xubi.org/`, `https://smt.xubi.org/features/`, `https://smt.xubi.org/guide/`, `https://smt.xubi.org/install-script.html`. (`Αίτημα δημιουργίας ευρετηρίου`.) **Daily quota is limited — prioritize homepage + features + guide.** Do **not** request `/features` without slash.
2. **Re-validate the redirect error** on `https://smt.xubi.org/features` after confirming no internal link uses the slashless form (GSC "Start new validation"). Live site already returns clean `301 → /features/`.
3. **Fix `sitemap.xml`**:
   - Ensure all **8 canonical URLs** are listed; confirm `install-script.html` isn't `noindex`.
   - Set **accurate `lastmod`** per file (real mtime or known edit date), not hardcoded `2026-10-04`.
   - Keep `robots.txt` `Sitemap: https://smt.xubi.org/sitemap.xml`.
4. **Re-resubmit** `/sitemap.xml` in the Sitemaps report (it's already submitted; "resubmit" forces re-read) and watch `last read` + `discovered` counts.

### Short term (structure + signal)

5. **Trailing-slash discipline.** Link directory URLs as `features/`, `guide/`, `./`, `../`. **Never `/features`.** (Matches `AGENTS.md`.) Grep repo to verify no slashless `features` links remain.
6. **Fix internal linking.** Add real `<a href>` links from `index.html` to `features/`, `guide/`, `privacy.html`, `terms.html`, `accessibility.html`, `license.html`, `install-script.html`. GSC currently sees **0 internal links**.
7. **Get legitimate backlinks** (0 external today). Easy first sources: the project's **GitHub repo README** linking `https://smt.xubi.org/`, GitHub Pages metadata, social profiles, relevant directories. **No link schemes.** This is the long-term root-cause fix.
8. **Do not** ship `noindex`, `Disallow`, `rel=canonical` off-site, or `robots` blocks. Do not block Googlebot in CSP/hosting.

### Quality (if still stuck after 1–2 weeks)

9. **Content substance.** "Discovered – currently not indexed" often reflects perceived low value. Ensure homepage/features/guide have substantive unique content. The thin duplicated legal boilerplate is the weakest pages; it's acceptable to leave it noindexed **or** leave indexed, but be aware. (Decide explicitly; don't accidentally noindex important pages.)
10. **Structured data** is present (JSON-LD per `AGENTS.md`); GSC shows no richness problems. Re-verify JSON-LD has no syntax errors once pages are crawled. No structured-data requirement for plain indexing.

### Monitoring

- Re-check **Pages** report after 1–2 weeks. Success = reason "Discovered – currently not indexed" counts drop; `Καταλογοποιημένες` (indexed) rises.
- Watch **Performance** for first impressions, and **Sitemaps** `last read`.
- Use **URL Inspection → "View crawled page"** to confirm Googlebot sees the same HTML.
- Fix anything appearing under **Manual actions / Security issues** (currently clean).

---

## 5. Concrete instructions for an agent to apply in `smtweb`

> Read `AGENTS.md`. No build step; keep pages in sync by hand. These edits are SEO-only and must not alter page content requirements (counts, two tool indexes, CSP). Keep diffs minimal.

### 5.1 Verify no slashless `/features` links

```sh
grep -RIn --exclude-dir=.git -E 'href="(/?features)"|href="[^"]*/features"' .
```
Ensure every internal link points to `features/`. (AGENTS.md already requires trailing-slash clean URLs.)

### 5.2 Internal links on homepage

Ensure `index.html` contains real anchors to `features/`, `guide/`, `privacy.html`, `terms.html`, `accessibility.html`, `license.html`, `install-script.html`. (No templating; same nav/footer duplicated — update every page per `AGENTS.md`.)

### 5.3 `sitemap.xml` — regenerate / correct

- List all canonical URLs, trailing slashes, **no `/features` slashless, no `/index.html`, no `get/`.**
- Set `lastmod` to actual last-modified date (e.g. `YYYY-MM-DD`), **not** hardcoded `2026-10-04`. If automating, derive from `git log -1 --format=%cs -- <file>`.
- Keep `robots.txt` line `Sitemap: https://smt.xubi.org/sitemap.xml`.

### 5.4 Sanity checks (run before/after)

```sh
# robots allows crawling
curl -sS https://smt.xubi.org/robots.txt

# sitemap reachable + lists URLs
curl -sS https://smt.xubi.org/sitemap.xml

# homepage indexable + canonical + robots
curl -sS https://smt.xubi.org/ | grep -iE '<title|rel="canonical"|name="robots"|name="description"'

# redirect error repro for /features
curl -sS -I https://smt.xubi.org/features | grep -iE '^(HTTP/|Location:)'
curl -sS -I https://smt.xubi.org/features/  | grep -iE '^HTTP/'

# project's own check
node --check tools-search.js
```

### 5.5 Re-validation in GSC (manual; agent can guide, user clicks)

- URL Inspection → **Request indexing** (key pages).
- Pages → **Redirect error** on `/features` → **Start new validation** after fixes.
- Sitemaps → **Resubmit** `/sitemap.xml`.
- Confirm no `noindex`, no manual actions, no security issues.

---

## 6. Timeline observed in GSC (evidence)

- **20 Sep 2026** — `/sitemap.xml` submitted.
- **24 Sep 2026** — legal pages last detected (not indexed).
- **6–22 Sep 2026** — indexing-overview trend window shows pages rising then flat at 9, no indexed pages.
- **4 Oct 2026** — `/features` (no slash) last detected; `/features/`, `/guide/` last detected.
- **4 Oct 2026** — redirect-error validation started.
- **5 Oct 2026** — **validation failed** for both "Discovered – currently not indexed" (since 20 Sep) and "Redirect error" (since 4 Oct).
- **11 Oct 2026, 01:20** — homepage last detected by `Googlebot` smartphone.
- **26 Nov 2026** — sitemap last read; 7 pages discovered.
- **30 Nov 2026** — sitemap last updated (GSC page-indexing).
- **5 Dec 2026** — **today**: live test passes ("URL available to Google / can be indexed"); still 0 indexed, 8 not indexed; no crawl since early October.
- **Sitemap file itself** has `install-script.html lastmod=2026-12-05`, homepage/features `lastmod=2026-10-04`.

---

## 7. Reproduction steps (how this was verified)

1. Chrome connected via `browse`. Opened `https://search.google.com/search-console` → auto-selected property `resource_id=https://smt.xubi.org/`. (UI in Greek.)
2. **Overview** read innerText → 0 clicks, 8 not-indexed / 0 indexed, no experience/enhancements.
3. **Pages** (`/search-console/index`) → read table → 8 not indexed / 2 reasons; opened each drill-down (`/search-console/index/drilldown?item_key=...`):
   - Redirect error (`CAMYFCAC`): URL `/features`, last detected 4 Oct, fetch failed redirect, no canonical, sitemap temp error.
   - Discovered – currently not indexed (`CAMYFyAC`): 7 URLs listed above, validation failed 5 Oct.
4. **URL Inspection** (`/search-console/inspect`) on `/` and `/features` → read inspection + ran **Test live URL** (results §1.5/§1.6).
5. **Sitemaps** (`/search-console/sitemaps`) → `/sitemap.xml` Success, 7 discovered, last read 26 Nov.
6. **Links** (`/search-console/links`) → 0 external / 0 internal.
7. **Removals / Manual actions / Security issues** → empty / none.
8. **Performance** (`/search-console/performance/search-analytics`) → 0/0/0/0.
9. **`curl`** → `robots.txt`, `sitemap.xml`, homepage headers + meta, `/features` vs `/features/` redirect; `Server: GitHub.com`.
10. **In-repo** → `AGENTS.md` conventions; `sitemap.xml`, `robots.txt`, `index.html` head, `version.js`, no-build static structure.

---

## 8. Confidence & caveats

- **Observed (high confidence):** everything in §1–§2 read live from GSC or fetched from the site. Reasons/pages/dates verbatim (Greek + translation). `curl` outputs are real responses.
- **Inference (medium):** the *explanation* that zero link signal + stale crawl + stale `lastmod` causes crawl-prioritization is inference from the pattern; Google doesn't expose its ranking formula. It is consistent with every observation and GSC's own "Discovered – currently not indexed" definition. **The stale `/features` flag being already-fixed on the live site is likely but must be confirmed by GSC re-validation.** GSC data appears **stale** (last crawl Oct vs. sitemap read Nov); re-requesting indexing is how to refresh it.
- **Not checked:** `www.smt.xubi.org`, non-`https`, `schooi.github.io` duplicate origin, DNS, GitHub Pages custom-domain/HTTPS enforcement in repo settings, or whether `install-script.html` has `noindex` (recommend verifying §5.4). No content/quality audit of every page. No Core Web Vitals data (nothing indexed). No GSC property-settings screenshots beyond what was read.
- **No changes were made** to the site or GSC; this document is the findings + plan only.

---

## 9. Exact GSC strings (Greek → English) for matching the UI

- `Καταλογοποίηση σελίδας` → Page indexing
- `Μη ευρετηριασμένες` → Not indexed
- `Ευρετηριασμένες` → Indexed
- `Σφάλμα ανακατεύθυνσης` → Redirect error
- `Ανιχνεύτηκε - μη ευρετηριασμένη προς το παρόν` → Discovered – currently not indexed
- `Εντοπίστηκε - μη ευρετηριασμένες προς το παρόν` → Crawled – currently not indexed
- `Ιστότοπος` → Site · `Συστήματα Google` → Google systems
- `Αποτυχία` → Failed · `Δ/Υ` → N/A · `Επιτυχία` → Success
- `Επικύρωση αποτυχία` → Validation failed · `Ξεκίνησε` → Started · `Απέτυχε` → Failed
- `Το URL δεν βρίσκεται στο Google` → URL is not on Google
- `Επιθεώρηση URL` → URL Inspection · `Δοκιμή ζωντανού URL` → Test live URL
- `Αίτημα δημιουργίας ευρετηρίου` → Request indexing
- `Επιτρέπεται η ανίχνευση;` → Crawling allowed · `Επιτρέπεται η δημιουργία καταλόγου;` → Indexing allowed
- `Ανάκτηση σελίδας: Επιτυχής` → Page fetch: Successful · `Απέτυχε: Σφάλμα ανακατεύθυνσης` → Failed: Redirect error
- `Κανονικό με δήλωση χρήστη` → User-declared canonical · `Κανονικό, επιλεγμένο από την Google` → Google-selected canonical
- `Ανακάλυψη` → Discovery · `Χάρτες ιστοτόπου` → Sitemaps · `Αναφορά σελίδας` → Page references
- `Δεν εντοπίστηκαν χάρτες ιστοτόπου παραπομπής` → No referring sitemaps found
- `Ανίχνευση` → Detection · `Τελευταία ανίχνευση` → Last detected · `Googlebot από smartphone` → Googlebot (smartphone)
- `Χάρτης ιστοτόπου` → Sitemap · `Υποβλήθηκαν` → Submitted · `Τελευταία ανάγνωση` → Last read · `Κατάσταση` → Status
- `Σελίδες που ανακαλύφθηκαν` → Discovered pages · `/sitemap.xml` → `/sitemap.xml`
- `Εξωτερικοί σύνδεσμοι: Σύνολο 0` → External links: total 0 · `Εσωτερικοί σύνδεσμοι: Σύνολο 0` → Internal links: total 0
- `Μη αυτόματες ενέργειες: Δεν εντοπίστηκαν ζητήματα` → Manual actions: no issues found
- `Ζητήματα ασφάλειας: Δεν εντοπίστηκαν ζητήματα` → Security issues: no issues found
- `Καταργήσεις` → Removals · `Δεν υποβλήθηκαν αιτήματα τους τελευταίους 6 μήνες` → No requests submitted in last 6 months
- `Συνολικός αριθμός κλικ: 0` → Total clicks: 0 · `Συνολικές εμφανίσεις: 0` → Total impressions: 0
- `Το URL είναι διαθέσιμο στο Google` → URL is available to Google · `Η σελίδα μπορεί να καταλογοποιηθεί` → Page can be indexed

---

*End of report. Primary action: request indexing; fix sitemap `lastmod` + `/features` slash links; build link signal; then re-monitor.*
