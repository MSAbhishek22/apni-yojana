# QA — Apni Yojana (Pixelcraft 2026, DS-02)

Run: 26 Nov 2026 · Headless Chromium (Playwright, chromium_headless_shell-1254)
over local HTTP (python http.server, port 8931) · Script: /tmp/pixelcraft-qa.py

## Result: 39 / 39 checks passed

### Navigation — every screen reachable, both ways
- All 5 screens open from the showcase screen list (Home, List, Detail,
  Checker, Docs) and the active panel copy updates with each.
- Prev/Next buttons walk the screens in order; Prev is disabled on Screen 1,
  Next on Screen 5.
- ← / → arrow keys switch screens.
- Bottom tab bar inside the phone switches Home / List / Checker / Docs.
- Detail and Docs screens are fully populated even when reached directly
  (not only via a scheme card) — this was a real bug in the first build
  (empty detail blocks); fixed by populating Ayushman Bharat at start-up.

### Working controls — nothing is decorative
- Category chip (किसान) on Home → list filtered to 2 schemes, with the
  count line in Hindi.
- Scheme card tap → detail screen for that scheme (name, benefit, documents).
- Detail → "कागज़ों की सूची बनाएँ" → checklist for the same scheme.
- Checklist ticks update the progress bar and count (2/4 → "सभी 4 कागज़
  तैयार हैं ✓"); ticks are kept per scheme.
- Eligibility checker: answered as a 60+ farmer, income ₹1–2.5 lakh, UP →
  exactly 5 matched schemes (Ayushman, PM-KISAN, Awas, Sukanya, Pension),
  each with a "क्योंकि…" reason line. Restart returns to Question 1.
- Search: typing "इलाज" + Enter → 1 result (Ayushman Bharat). A nonsense
  search shows the empty state with a working "सभी योजनाएँ देखें" button
  that restores all 7 schemes.
- Voice button opens the voice panel; a spoken-phrase chip runs the search.
- Language toggle swaps the app chrome Hindi ⇄ English and back (greeting,
  tab labels, placeholders).
- "ठीक है, समझ गया" on the Docs screen returns Home with a confirmation
  toast.

### Errors
- 0 console errors and 0 page errors from the page's own code on both pages.
- The single network error seen is the Google Fonts stylesheet fetch failing
  through this VM's egress proxy (ERR_TUNNEL_CONNECTION_FAILED) — an
  environment limit, not a page bug. Devanagari still rendered correctly in
  every screenshot (system Devanagari fonts); in a normal browser the Hind
  webfont loads from the CDN as linked.

### Case study
- case-study.html loads with 0 errors.
- Print output (A4, Chromium PDF) is **exactly 1 page** — verified by page
  count and by rendering page 1 (qa-shots/case-study-print.pdf). An earlier
  draft spilled the footer to page 2; print type/spacing was tightened
  until it fit, without cutting content.

### Responsive
- Mobile 390×844: no horizontal overflow (scrollWidth − clientWidth = 0);
  layout stacks (panel above phone); chip navigation works.

### Screenshots eyeballed (all in qa-shots/)
- desktop-home.png — warm paper background, big Hindi search, chips, green
  eligibility card; Devanagari renders cleanly.
- desktop-list.png / desktop-detail.png — cards and the four detail blocks
  (क्या मिलेगा / कौन ले सकता है / कागज़ / आख़िरी तारीख़) with content.
- desktop-checker-result.png — 5 matched schemes with reason lines.
- desktop-docs-ticked.png — all docs ticked, full progress bar, steps.
- mobile-home.png, mobile-list.png — stacked layout, readable type.
- case-study-screen.png + case-study-print.pdf — the 1-page case study.

### Notes for filing
- Not deployed and not registered — local build only, as instructed.
- Pre-existing files in this folder (SCREENS_PLAN.md, CASE_STUDY.md, from
  17 Nov) describe a different framing (presenting the live SchemeSathi
  product). This build follows the assigned brief instead: a fresh
  Hindi-first concept named "Apni Yojana" with its own case-study.html.
  The parent should pick one framing before filing — do not file both.
