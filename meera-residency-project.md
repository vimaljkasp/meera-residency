# Meera Residency — Project Knowledge Base

## Project Overview
A real estate plotted development landing website for **Meera Residency**, a residential colony in **Sakriya, Nimbahera, Rajasthan**. The site started as a self-contained single HTML file with an interactive SVG masterplan where visitors can click individual plots to see size, facing, and price. It has since grown into a **two-file, bilingual (English/Hindi), JSON-data-driven site**:

- `index.html` — all markup, styling, and logic
- `plot-status.json` — the live source of truth for every plot's status (`available` / `hold` / `sold`), fetched by the page at load time

No backend, no build tools, no npm — still just static files, now split so plot availability can be updated by editing one small JSON file instead of touching the HTML.

---

## Recent Updates (reverse chronological)

1. **Fixed a real data-integrity bug**: `plot-status.json` had silently drifted from `index.html`'s built-in defaults — 7 originally-sold plots (9, 19, 29, 39, 49, 59, 69) had reverted to `available` in the JSON file while the HTML still correctly had them as `sold`. Resynced the JSON from the HTML defaults. **This is the likely cause of "GitHub Pages not showing proper data"** — if the drifted file was what got pushed, the live site would undercount sold plots (10 instead of 17). Cause of the drift itself wasn't conclusively identified — worth double-checking after any future manual edits to the JSON.
2. Set plots **4, 14, 24, 34, 64** (previously "On Hold") to `available` — there is currently no real "on hold" inventory.
3. Added two more hero stat tiles — **Available Plots** and **Sold Plots** — alongside the existing Total Plots / Sq.Ft Range / Rate / Home Loan tiles. These read live from the same plot data as the masterplan, in both languages.
4. Set plots **16, 17, 44, 45, 46, 47, 52, 53, 54, 56** to `sold` (client-requested).
5. Updated the Google Maps location to `24.613027, 74.648328`.
6. Made **Hindi the default language** on first visit (previously defaulted to English); still remembers whichever language a returning visitor last picked.
7. **Discussed and decided the plot-status hosting approach** (see "Publishing Plot Status Updates" below): site will be hosted on **GitHub Pages** from a **public repo**, and plot status is updated by **editing `plot-status.json` directly on GitHub.com** — no in-page login needed.
8. **Removed the admin login feature** (see below — it was tried, then deliberately reverted) and replaced it with the static `plot-status.json` file + `fetch()` approach described above.
9. *(Superseded)* Briefly built an in-page "Login" (`admin` / `abc@123`) → click-to-change plot status feature using `localStorage`. Removed because: (a) `localStorage` is per-browser, so changes weren't visible to other visitors — the client wanted changes visible to everyone; (b) a hardcoded client-side password isn't real security anyway. Replaced by the JSON-file approach.
10. Full **mobile-friendliness audit**: verified responsive breakpoints, touch interactions, the mobile plot-detail drawer, and the contact form on a simulated small viewport. Found and fixed two real bugs: the hamburger menu's `aria-expanded` attribute never updated (accessibility issue), and the plot-detail heading stayed as English "Plot #71" even in Hindi mode (translation gap, word "Plot" was hardcoded).
11. General site review pass — found and fixed: the "Book a Plot" button was appearing **twice** on desktop (nav list + separate CTA button, both visible at once due to a CSS/flex issue); added the missing `1,250 Sq.Ft (Corner)` option to the plot-size dropdown (Plot #20's size, present in project data but missing from the form); added a favicon and Open Graph meta tags (previously none); added `aria-label`s to icon-only buttons and connected form `<label>`s to their inputs via `for`/`id` (accessibility); added a floating WhatsApp button (bottom-right, bilingual pre-filled message).
12. **Removed the embedded PDF layout-plan image** from the hero section (was a ~650KB base64 PNG) — dropped the file from ~736KB to ~88KB. Hero is now a single-column text layout instead of the old two-column text+image layout.
13. Added a **real embedded Google Map** (iframe) to the Location section, replacing the old hand-drawn SVG location diagram. Clicking it opens Google Maps in a new tab.
14. Added **full English/Hindi bilingual support** — a language toggle in the header, a `data-i18n` attribute system with a JS translation dictionary, covering all static copy plus dynamically-generated content (plot detail panel, filter chips, WhatsApp messages, form). One deliberate exception: text baked directly into the masterplan SVG diagram itself (road widths, "PARK", "N", "MAIN ENTRANCE") stays in English since it's part of the approved layout graphic, not overlay UI.
15. Added **WhatsApp integration on the contact form** — submitting the form opens WhatsApp (`wa.me/917014156795`) with a pre-filled message containing the visitor's name, phone, preferred plot size, and message, instead of (or alongside) the old "request received" confirmation-only behavior.

---

## Client & Approval Details
| Field | Value |
|-------|-------|
| Project Name | Meera Residency |
| Location | Sakriya, Nimbahera, Rajasthan |
| Proximity | 100 metres inside Nimbahera–Udaipur Foreline |
| Approval | Nagar Parishad Nimbahera |
| RAJKAJ Ref No. | 18282810 |
| Approval Date | 11-10-2025 |
| Total Land | 1.13 Hectare (121,588 Sq.Ft) |
| Layout | Block-A, 71 Residential Plots |

---

## Contact Details
| # | Name | Address | Phone |
|---|------|---------|-------|
| 1 | Babulal Acharya | Sanwariya Timber Mart, Chhoti Sadri Road, Near Mandi Gate, Nimbahera | 9413316264 |
| 2 | Dilawar Aanjana | Aanjana Bhavan, Chhoti Sadri Road, Near Mandi Gate, Nimbahera | 7014156795 |

---

## Plot & Pricing Details
| Type | Rate | Size Range |
|------|------|------------|
| Non-Corner Plot | ₹800 / Sq.Ft | 870 – 1,329 Sq.Ft |
| Corner Plot | ₹850 / Sq.Ft | 870 – 1,537 Sq.Ft |

**Loan Facility:**
- 70% Plot Purchase Loan available
- 100% Home Construction Loan available from banks

**Plot Size Options:** 870, 880, 900, 1000, 1080, 1179, 1250, 1329, 1537 Sq.Ft

---

## Amenities
- Gated colony with secured entrance
- 40 ft wide main tar road + 30 ft internal tar roads
- Electricity lines to every plot
- Underground sewerage system
- Park area (public green space)
- Public utility / water supply
- 100 m from Nimbahera–Udaipur Foreline
- 70% plot loan + 100% home loan from banks

---

## Layout Plan — Exact Structure (from CAD PDF)

### Source File
`Final_Plan_Sakriya_65.pdf` — AutoCAD 2014 export, A3 page (1191 × 842 pt), Scale 1" = 60'

### PDF Coordinate System
- Page size: **1191 × 842 pt** (y increases downward)
- Content mapped to SVG: **x = 55–1000 pt**, **y = 148–580 pt**
- SVG canvas: **1100 × 530 px**

### Y-Axis Boundaries (PDF pt)
| Zone | Y Start | Y End |
|------|---------|-------|
| Top zones (Park, Utility) | 163 | 228 |
| Upper plot rows | 228 | 358 |
| Main 40 ft horizontal road | 358 | 444 |
| Bottom row plots (1–20) | 444 | 556 |

### X-Axis Column Layout (PDF pt)
| Zone | X Start | X End | Notes |
|------|---------|-------|-------|
| Public Utility (top-left) | 55 | 103 | Triangle zone |
| Column-Pair 1 (left) | 103 | 168 | Plots 71,70,69,68,67 |
| Column-Pair 1 (right) | 168 | 233 | Plots 62,63,64,65,66 |
| 30 ft Vertical Road | 233 | 282 | |
| Column-Pair 2 (left) | 282 | 347 | Plots 61,60,59,58,57 |
| Column-Pair 2 (right) | 347 | 412 | Plots 52,53,54,55,56 |
| 30 ft Vertical Road | 412 | 460 | |
| Column-Pair 3 (left) | 460 | 526 | Plots 51,50,49,48,47 |
| Column-Pair 3 (right) | 526 | 591 | Plots 42,43,44,45,46 |
| 30 ft Vertical Road | 591 | 639 | |
| Column-Pair 4 (left, wide) | 639 | 713 | Plots 41,40,39,38,37,36,35 |
| Column-Pair 4 (right, wide) | 713 | 786 | Plots 28,29,30,31,32,33,34 |
| 30 ft Vertical Road | 786 | 834 | |
| Column-5 (single) | 834 | 910 | Plots 27,26,25,24,23,22,21 |
| Park (large, right) + Reserve | 910 | 985 | Green zone + Reserve For Facility |

### Zone Positions (PDF pt)
| Zone | X1 | Y1 | X2 | Y2 |
|------|----|----|----|----|
| Public Utility (top-left) | 55 | 163 | 103 | 358 |
| Park (top-center strip) | 233 | 163 | 591 | 228 |
| Park (large right) | 910 | 163 | 985 | 358 |
| Reserve For Facility (right) | 910 | 228 | 985 | 358 |
| Reserve For Facilities (bottom-left) | 55 | 444 | 224 | 556 |
| Public Utility (bottom-right) | 910 | 444 | 985 | 556 |
| Main Road (horizontal) | 55 | 358 | 1000 | 444 |

### Row Configuration
- **Column-Pairs 1, 2, 3** → 5 rows each (row height = 26 pt)
- **Column-Pair 4 + Column-5** → 7 rows each (row height ≈ 18.6 pt)

---

## All 71 Plots — Sizes & Assignments

### Bottom Row (Plots 1–20, South Facing)
| Plot | Size (Sq.Ft) | Type |
|------|-------------|------|
| 1 | 1537 | Corner |
| 2–19 | 1000 each | Regular |
| 20 | 1250 | Corner |

> Plot 1 is rightmost, Plot 20 is leftmost. Bottom row x starts at 224 pt.

### Column-Pair 1 (Plots 62–71)
| Left (E-facing) | Right (W-facing) | Size |
|-----------------|------------------|------|
| 71 (corner) | 62 (corner) | 880 |
| 70 | 63 | 880 |
| 69 | 64 | 880 |
| 68 | 65 | 880 |
| 67 (corner) | 66 | 1179 / 1179 |

### Column-Pair 2 (Plots 52–61)
| Left | Right | Size |
|------|-------|------|
| 61 (corner) | 52 (corner) | 880 |
| 60 | 53 | 880 |
| 59 | 54 | 880 |
| 58 | 55 | 880 |
| 57 | 56 | 1179 / 1179 |

### Column-Pair 3 (Plots 42–51)
| Left | Right | Size |
|------|-------|------|
| 51 (corner) | 42 (corner) | 880 |
| 50 | 43 | 880 |
| 49 | 44 | 880 |
| 48 | 45 | 880 |
| 47 | 46 | 1179 / 1179 |

### Column-Pair 4 (Plots 28–41, 7 rows)
| Left (E-facing) | Right (W-facing) | Left Size | Right Size |
|-----------------|------------------|-----------|------------|
| 41 (corner) | 28 (corner) | 1012 | 945 |
| 40 | 29 | 900 | 900 |
| 39 | 30 | 900 | 900 |
| 38 | 31 | 900 | 900 |
| 37 | 32 | 900 | 900 |
| 36 | 33 | 1080 | 1080 |
| 35 | 34 | 1329 | 1329 |

### Column-5 (Plots 21–27, 7 rows, West Facing)
| Plot | Size (Sq.Ft) |
|------|-------------|
| 27 (corner) | 940 |
| 26 | 930 |
| 25 | 910 |
| 24 | 890 |
| 23 | 870 |
| 22 | 1020 |
| 21 | 1179 |

### Corner Plots (rate ₹850/sqft)
1, 20, 27, 28, 41, 42, 51, 52, 61, 62, 67, 71

---

## Tech Stack
No frameworks, no build tools, no npm — two static files.

| Technology | Usage |
|------------|-------|
| **HTML5** | Structure, sections, forms, SVG container |
| **CSS3** | Dark navy theme, CSS variables, Grid/Flexbox, transitions, media queries |
| **Vanilla JavaScript** | SVG generation, pan/zoom, click handlers, filter chips, form handling, `fetch()`-based i18n and plot-status loading |
| **SVG** | Interactive plot map — all 71 plots, roads, zones drawn with JS `createElementNS` |
| **JSON** | `plot-status.json` — live plot availability, fetched at page load |
| **Google Fonts CDN** | Playfair Display, Inter, JetBrains Mono |

**Files:**
- `index.html` (~88 KB) — the site itself
- `plot-status.json` (~1.4 KB) — plot statuses keyed by plot number, e.g. `{"9": "sold", "71": "available", ...}`

The old embedded base64 PDF-plan image (~650KB) was removed from the hero section — that's most of the size drop from the original ~736KB file.

---

## Website Sections
1. **Hero** — Project name, tagline, approval badge, 6 key stats (Total Plots, Sq.Ft Range, Rate, Home Loan, **Available Plots**, **Sold Plots** — last two computed live from plot data)
2. **Info Bar** — Location, loan info, approval ref, road widths
3. **Interactive Masterplan** — SVG map with all 71 clickable plots, filter chips, zoom/pan, plot detail panel (desktop side panel / mobile bottom drawer)
4. **Amenities** — 8 cards (gate, roads, electricity, sewerage, park, utility, foreline, bank loan)
5. **Pricing** — 3 rate cards + loan banner
6. **Location** — real embedded Google Map (iframe, click-through to full Google Maps) + distance list
7. **Contact** — 2 contact cards + enquiry form (submitting opens WhatsApp with a pre-filled message to the sales team)
8. **Footer** — Nav links + approval reference

**Also present:** a language toggle (EN/हिं) in the header, and a floating WhatsApp button (bottom-right) for direct contact outside the form.

---

## Design System
| Token | Value |
|-------|-------|
| Background | `#0c1520` (deep navy) |
| Surface | `#1a2e42` |
| Gold accent | `#d4a843` |
| Available plots | `rgba(46,204,135,0.2)` green |
| On Hold plots | `rgba(245,158,11,0.22)` amber |
| Sold plots | `rgba(239,68,68,0.18)` red |
| Heading font | Playfair Display (serif) |
| Body font | Inter |
| Mono / labels | JetBrains Mono |

---

## What Still Needs To Be Done
- [x] **Hosting** — LIVE at meeraresidency.sahyoghub.com via Cloudflare Pages, repo https://github.com/vimaljkasp/meera-residency. This SUPERSEDES the original plan below of the client self-hosting on their own GitHub Pages account — Sahyog Hub now hosts and maintains this site directly.
- [x] **Analytics** — Cloudflare Web Analytics enabled (automatic setup, zone-wide, zero code changes).
- [ ] **UNRESOLVED sold-plot count**: the live site currently shows 10 sold plots. Both `index.html`'s baked-in defaults and `plot-status.json` agree with each other (verified — no technical drift bug right now), but the original data-drift diagnosis (see Recent Updates #1) described 17 as the correct count. Need to confirm with the client which number reflects real-world sales before touching `plot-status.json` again — do NOT guess/edit this without client confirmation, since it's a live sales site.
- [ ] **Form backend** — currently the enquiry form only opens WhatsApp with a pre-filled message; there's no email/CRM capture. Consider a form service (Formspree, EmailJS) if a record of every enquiry (not just ones sent via WhatsApp) is wanted.
- [ ] **Real photography** — hero no longer shows the PDF plan image at all (removed); could add actual site renders / drone photos when available.
- [ ] **RERA number** — add when available (currently showing RAJKAJ ref only).

**Done, previously listed here as TODO:** Google Maps embed ✓, WhatsApp CTA (both the floating button and the form-submit integration) ✓.

---

## How to Update Plot Statuses
Plot status is **no longer edited in the JS**. Edit `plot-status.json` directly — it's a flat map of plot number → status:

```json
{
  "1": "available",
  "9": "sold",
  "71": "available"
}
```

Valid values: `"available"`, `"hold"`, `"sold"`. The page `fetch()`s this file on load and applies it over the built-in defaults baked into `index.html`'s `PLOTS` array (those defaults are only a fallback for when the fetch fails, e.g. offline, or opening the file directly via `file://` instead of a real server — browsers block local `fetch()` of sibling files under `file://`).

**Important:** whenever you hand-edit `plot-status.json`, it's worth spot-checking it still matches `index.html`'s baked-in defaults for plots you *didn't* intend to change (see Recent Updates #1 — these two can silently drift apart). A quick way to check both files agree, from the `SourceCode` folder:
```bash
node -e "
const fs=require('fs');
const html=fs.readFileSync('index.html','utf8');
const plots=JSON.parse(html.match(/var PLOTS=(\[.*?\]);/)[1]);
const json=JSON.parse(fs.readFileSync('plot-status.json','utf8'));
plots.forEach(p=>{ if(p.status!==json[p.n]) console.log('MISMATCH plot',p.n,': html=',p.status,'json=',json[p.n]); });
console.log('done');
"
```

### Publishing Plot Status Updates (GitHub Pages workflow)
Decided approach (client chose this after discussing trade-offs — see conversation history for the full reasoning):
- **Repo: public.** GitHub Pages from a *private* repo needs a paid plan (GitHub Pro), and the published site is publicly viewable either way once Pages is on — so going public costs nothing extra in practice.
- **No in-page admin login.** An earlier version had a click-to-edit admin panel, deliberately removed (see Recent Updates #9) since `localStorage`-based edits are per-browser only, not visible to other visitors, and a hardcoded client-side password isn't real security.
- **To update a plot's status:** log into github.com, open `plot-status.json` in the repo, edit the value, commit directly to the branch GitHub Pages serves from. Changes go live for all visitors after GitHub's CDN cache catches up (typically a few minutes).
- Both `index.html` and `plot-status.json` should live at the **same folder level** in the repo (the page fetches `./plot-status.json`, a relative same-origin path) — if they end up in different folders, the fetch will 404 and the site will silently fall back to the defaults baked into the HTML.

---

## Multi-language Support (English / Hindi)
- Toggle buttons (`EN` / `हिं`) live in the header, always visible on both desktop and mobile.
- **Hindi is the default** for first-time visitors (no saved preference); the choice is remembered via `localStorage` (`mr_lang`) for returning visitors.
- Implementation: static text elements carry a `data-i18n="someKey"` (or `data-i18n-ph` for placeholders) attribute; a JS object `I18N = { en: {...}, hi: {...} }` holds every translated string; an `applyLang()` function swaps `innerHTML`/placeholder text for every tagged element when the language changes, and also updates `<html lang>` and `document.title`.
- Dynamically-generated content (the plot detail panel, filter-chip labels, the WhatsApp pre-filled messages, form success message) reads from the same `I18N` dictionary via a `tt('key')` helper rather than using `data-i18n`, since that content doesn't exist in the DOM until JS builds it.
- **Deliberate exception:** text baked directly into the masterplan SVG diagram (road widths, "PARK", "N", "MAIN ENTRANCE") is left in English — it's part of the approved layout graphic, not overlay UI, so translating it risked misrepresenting the actual approved plan.
- Plot-size dropdown values in the contact form stay in English internally (the `value` attribute) even when displayed in Hindi, so the WhatsApp message sent to the sales team is consistent regardless of which language the visitor used.

---

## Build Script (historical — original generation only)
The site was *originally* generated by `/home/claude/site/build_final.py`, which:
1. Read the base64 plan image from `/home/claude/pdf_work/plan_b64_150.txt`
2. Defined all 71 plot rectangles using exact PDF coordinates
3. Generated the static SVG background (roads, zones, labels)
4. Injected plot data as JSON into the JS
5. Output a single self-contained HTML file

Source PDF: `Final_Plan_Sakriya_65.pdf` (AutoCAD 2014, A3, Scale 1"=60')

**This script is not used for ongoing updates** — the base64 plan image it embedded has since been removed from the page entirely, and plot statuses are now edited directly in `plot-status.json` (see above), not by re-running this script. It's kept here only as a record of how the SVG plot geometry (coordinates in the "Layout Plan" and "All 71 Plots" sections above) was originally derived from the CAD PDF.
