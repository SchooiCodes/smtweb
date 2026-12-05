You are an AI coding agent working in the `smtweb` repository (static site, no build step, no framework; everything synced by hand per `AGENTS.md`).

**Goal:** Fix why `https://smt.xubi.org/` is not indexed in Google Search Console.

**Context document:** Read `SEARCH-CONSOLE-REPORT.md` in this repo first. It contains the full diagnosis from live Google Search Console + `curl`, the exact affected URLs, the GSC status codes (with Greek→English translations), what is ruled out, and ordered recommendations. Treat it as the source of truth for what is wrong.

**Repository rules you must follow (from `AGENTS.md`):**
- No build step; no framework. Edit files directly.
- Clean directory URLs in hrefs; trailing slash; **never link `index.html` directly; never use `/features` (no slash)** — use `features/`.
- Keep the two tool indexes in sync (`features/index.html` `const tools`, `tools-search.js` `window.SMT_TOOLS`) — but you do NOT need to touch them for SEO.
- Strict CSP `default-src 'none'`. Do not add external hosts. Do not add `noindex`, `Disallow`, or block Googlebot. Do not add scripts/styles/fonts/CDNs.
- Every page duplicates nav/footer; a nav/footer change means editing `index.html`, `features/index.html`, and all four legal pages (`privacy.html`, `terms.html`, `accessibility.html`, `license.html`).
- `sitemap.xml` and `robots.txt` exist at repo root. `node --check tools-search.js` must still pass.
- Keep diffs minimal; don't change page copy requirements, tool counts, or content unless required.

**Primary diagnosis to act on:** not a penalty, not robots, not a crawl failure — the site is technically indexable but has **0 internal + 0 external links** and pages are stuck at **"Discovered – currently not indexed"** (Google discovered them but hasn't crawled since ~Oct 2026). Secondary: stale **"Redirect error" on `/features`** (no trailing slash; live it's a clean `301 → /features/`, confirm no internal slashless links). Sitemap has 8 URLs but GSC sees 7; `lastmod` values are stale (hardcoded `2026-10-04`); `install-script.html` isn't discovered yet.

**Do these tasks, in order. Make real edits, then verify. Report what you changed and the verification output. Do NOT fabricate results.**

1. **Slashless-link sweep.** Find and fix any internal link to `/features` (no trailing slash) anywhere. Prefer trailing-slash clean URLs for directory pages. Ensure directory links are `features/`, `guide/`, `./`, `../`, never `features`, never `index.html`.
2. **Repair internal linking.** Ensure `index.html` (and page footers, which are duplicated) contain real `<a href>` links to `features/`, `guide/`, `privacy.html`, `terms.html`, `accessibility.html`, `license.html`, `install-script.html`. Currently GSC sees 0 internal links.
3. **Fix `sitemap.xml`.** Include all canonical URLs with correct trailing slashes; no slashless `/features`, no `/index.html`, no `get/`; include `install-script.html`; set accurate `lastmod` per URL (prefer `git log -1 --format=%cs -- <file>`; re-derive after committing); remove hardcoded `2026-10-04`; keep valid XML `<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">`; keep `robots.txt` `Allow: /` + `Sitemap: https://smt.xubi.org/sitemap.xml`.
4. **Confirm indexability** (don't introduce anything that blocks it): no `noindex` added; canonical stays self-referencing `https://smt.xubi.org/...`; no `Disallow`; CSP unchanged; no Googlebot block.

**Verify after edits (paste real output):**
```sh
curl -sS https://smt.xubi.org/robots.txt
curl -sS https://smt.xubi.org/sitemap.xml
curl -sS https://smt.xubi.org/ | grep -iE '<title|rel="canonical"|name="robots"|name="description"'
curl -sS -I https://smt.xubi.org/features  | grep -iE '^(HTTP/|Location:)'
curl -sS -I https://smt.xubi.org/features/ | grep -iE '^HTTP/'
node --check tools-search.js
git --no-pager diff --stat
```

**Then produce two outputs:** **A.** Summary of every file changed and why. **B.** Manual checklist for the human in Google Search Console (you cannot do these): Request Indexing on `/`, `features/`, `guide/`, `install-script.html`; re-validate "Redirect error" on `/features`; resubmit `/sitemap.xml`; then re-check Pages/Performance in 1–2 weeks. Plus non-repo actions: earn a few legitimate backlinks (e.g., GitHub README linking `https://smt.xubi.org/`); confirm nothing is `noindex`; verify no `www`/`http`/duplicate-origin duplicates.

**Constraints:** Keep changes minimal and scoped to indexing/SEO. Do not rewrite page copy, tool data, counts, legal text, nav/footer structure, CSP, or build tooling. Do not commit, push, or publish unless asked. Do not claim you clicked anything in Google Search Console or that pages are now indexed — report only what you edited and what your `curl`/grep checks prove. If a fix requires human action or you're unsure, say so explicitly.
