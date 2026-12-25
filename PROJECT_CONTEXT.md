# KolhanHub (TataCollegeHub) — Master Project Context

> **Read this file first in every new conversation / with every new AI model.**
> Keep it updated: add a line to the Changelog (section 11) after every meaningful change.
> Last updated: 2026-12-18

---

## 0. First-message prompt for a new AI conversation

Paste this as the first message, then add your task:

```
Read PROJECT_CONTEXT.md in the project root fully before doing anything.
Follow its rules strictly (especially section 2 "Hard rules" and section 6 "Homepage playbook").
Task: <describe what you want>
```

---

## 1. What this project is

- **KolhanHub** — free student resource hub for **Kolhan University** (Tata College, Chaibasa) students: PYQs, syllabus, notices, results, CGPA calculator, exam info.
- Live site: **https://kolhanhub.in** (custom domain, GitHub Pages, HTTPS enforced). Repo: `TataCollegeHub`.
- Audience: mostly mobile users, students of FYUGP (NEP) batches 2022–2028.
- Brand tone: student-first, friendly, no pressure. Social recognition (names/Instagram) rather than money for contributors.
- Claims used on site: 10,000+ downloads, #1 on Google for several "kolhan pyq" keywords. Don't invent new numbers.

## 2. Hard rules (never break)

1. **NEVER run `git commit` / `git push` / stage files.** The owner does all Git manually (see `.agents/AGENTS.md`).
2. **Always run `npm run build` after edits.** It must finish with 0 errors. (Last known: 146 pages.)
3. **Only touch what the task asks.** `src/pages/index.astro` is ~2,300 lines with many unrelated sections — never "tidy up" other sections.
4. When deleting a section, also delete its own `<script>` block and any now-unused data. Leave at most one blank line behind.
5. Use **inline styles** + the CSS variables already used in the file. Don't introduce new CSS frameworks/classes.
6. Don't change webhook / Google Apps Script URLs, GA ID, or `CNAME`.
7. Don't edit `dist/`, `.astro/`, `node_modules/` (generated).
8. Never expose private student data (roll numbers etc. only exist in result JSON that is already public by design — don't add more personal data like phone numbers).
9. Ask the owner if a request is ambiguous (e.g. which semester/batch) instead of guessing dates or fees.

## 3. Tech stack

| Thing | Value |
|---|---|
| Framework | **Astro 6** (static output, `.astro` files = HTML + TS frontmatter) |
| Language | TypeScript in frontmatter, plain JS in `<script>` blocks, inline-style HTML |
| Icons | `@lucide/astro` (e.g. `<Download size={12} />`) |
| Charts | `chart.js` (results page) |
| SEO | `@astrojs/sitemap` → `sitemap-index.xml` |
| Node | >= 22.12 |
| Hosting/CI | GitHub Pages via `.github/workflows` (deploys on push to `main`) |
| Analytics | GA4 `G-TV5YZQ3ELX` (in `Layout.astro`) |
| Backend | **Google Apps Script** web app (`google-sheets-script.js`) → Google Sheets: logs downloads, paper requests/submissions, serves live download stats |
| Helper scripts | Python (`*.py` in repo root) for editing/validating JSON data; PowerShell on Windows |

Commands: `npm run dev` (local), `npm run build` (verify), `npm run preview`.
Windows + PowerShell is the dev environment (use `;` not `&&`).

## 4. Folder map

```
TataCollegeHub/
├─ src/
│  ├─ layouts/Layout.astro      # global shell: header/nav, GA, search, request toast, SEO schema
│  ├─ styles/global.css         # CSS variables (--text-primary, --radius-sm, --font-display …)
│  └─ pages/
│     ├─ index.astro            # HOMEPAGE (most edits happen here)
│     ├─ notices.astro  results.astro  recheck.astro  cgpa.astro  holiday-list.astro
│     ├─ exam-archive.astro  faq.astro  about.astro  contact.astro  privacy.astro
│     ├─ pyqs/ ([category]/…)   # PYQ browser pages
│     └─ syllabus/ (index, [department])
├─ public/
│  ├─ data/                     # ALL site content as JSON (see section 5)
│  ├─ pdf/ pdfs/ images/        # static assets; CNAME, robots.txt
├─ scripts/                     # result-scraping guides (ADMIT_CARD_GUIDE.md, KOLHAN_RESULT_KNOWLEDGE.md …)
├─ trackers/                    # PYQ coverage trackers
├─ google-sheets-script.js      # Apps Script source (deployed separately in Google)
├─ *.py                         # one-off data maintenance scripts (add_*, update_*, fix_*, check_*)
└─ md docs: Astro_Project_Handoff.md, DATA_REGISTRY.md, ideas_and_todo.md, ASTRO_REBUILD_SPEC.md, seo_history_report.md
```

Related but **separate** repo/folder: `kolhan-result` (Next.js results/leaderboard project). Don't mix the two.

## 5. Data files (`public/data/`)

| File | Purpose | Key shape |
|---|---|---|
| `pyqs.json` | Every PYQ (223 entries). Powers PYQ pages, homepage stats, "What's New" | `{id, title, paperCode?, year:"2022-2026", semester, category, subject, set?, downloadCount, fileSize, downloadUrl}` |
| `paper_marking_schemes.json` | Official NEP FYUGP marks & 40% passing rules (Practical vs Non-Practical) | `{schemes, categoryRules, subjects, exceptions}` |
| `notices.json` | Notices page + homepage pinned notices | `{id, title, date, category, isPinned, isArchived, description, links[]}` |
| `syllabus.json`, `kolhan_syllabi.json` | Syllabus listings | — |
| `mdc.json`, `sec.json`, `vac.json`, `aec.json`, `iks.json` | Subject lists per course type | — |
| `exam-schedule.json`, `exam-archive.json` | Exam dates / past exams | `[{date, day, sittings:[{sitting,time_start,time_end,paper_type,details}]}]` |
| `calendar.json`, `holidays-2026.json` | Academic calendar & holidays | — |
| `results*.json`, `results_semN_master.json` | Result data (Tata College only) | see `DATA_REGISTRY.md` |
| `faq.json` | FAQ | — |
| `notes.json` | **Paid notes** → `/notes` page, PYQ-page notes box | `{whatsapp, products:[{id,title,course,description,price,demoUrl,pyqPage,match:{category,subject,semester},emoji,color,available}], bundles:[{id,title,price,originalPrice,includes[]}]}` — `match` values are lowercase, same as PYQ URL params |

PYQ **categories**: Major, Minor, MDC, VAC, AEC, SEC, IKS. `category`/`subject` strings must match existing spelling or filters break (use the `check_*.py`/`verify_*.py` scripts).
Drive links must be `https://drive.google.com/file/d/<ID>/view?usp=drive_link` (or `usp=sharing`).

**Archiving a notice:** set `isPinned:false`, `isArchived:true` (never delete).

## 6. Homepage playbook (`src/pages/index.astro`)

Frontmatter imports `notices.json`, `calendar.json`, `pyqs.json`, `holidays-2026.json` and defines `baseUrl`.
Use `` {`${baseUrl}/path`} `` for internal links.

### Current section order (top → bottom; line numbers drift, search by the marker text)

1. Header welcome (`<!-- Header welcome -->`, hero text)
2. **Temporary banner zone** — directly after the hero, **before** the Thank You accordion. *Currently empty.* All time-limited items go here (exam clock, form fill-up notice, practical notes, etc.)
3. Thank You accordion — `THANK YOU - COLLAPSIBLE ACCORDION`, ids `thankyou-toggle` / `thankyou-content` (stats text only; **no contributors here**)
4. Contribute & Support — `CONTRIBUTE & SUPPORT - SIDE BY SIDE BOXES` ("Help Your Juniors" + "Support" boxes)
5. Requests Completed accordion — ids `completed-requests-trigger` / `completed-requests-content`
6. **File Contributors accordion** — `<!-- ===== FILE CONTRIBUTORS`, ids `contributors-trigger` / `contributors-content`, preview text `id="contributors-preview"` ("Ayushi & 17 others")
7. Quick Actions — `QUICK ACTIONS`
8. Can't find your paper (Request / Submit Paper) — `CAN'T FIND YOUR PAPER`
9. What's New + Activity Stats — `WHAT'S NEW + ACTIVITY STATS` (stats come from `pyqs.json` at build + live fetch from Apps Script)
10. Schedule & Calendar / Deadlines / Holidays modal + several `<script>` blocks (holidays logic appears **twice** — existing duplication, don't "fix" unless asked)
11. FAQ teaser, Notes Coming Soon, Buy Me a Chai donation + modal

### Design tokens (reuse, don't invent)

- Text: `var(--text-primary|secondary|tertiary)`, borders `var(--border-color)`, radius `var(--radius-sm|xs)`, headings `var(--font-display)`
- Accent colors (use as `rgba(...,0.2)` borders / `0.04–0.1` backgrounds): indigo `#818cf8`, green `#34d399`/`rgba(37,211,102,…)`, amber `#fbbf24`, red `#f87171`, purple `#a78bfa`
- Sizes: titles 0.82–0.95rem weight 800; body 0.68–0.85rem; pills `border-radius:20px; padding:2px 8px; font-size:.6rem`; buttons `border-radius:20px; padding:4px 12px`
- Mobile-first; flex rows with `flex-wrap: wrap`; emoji icons are fine.

### Banner template (compact, e.g. a PDF/notice link)

```html
<div style="margin-bottom: 1rem; border: 1px solid rgba(139,92,246,0.2); border-radius: var(--radius-sm); padding: 0.7rem 1rem; background: linear-gradient(135deg, rgba(139,92,246,0.04) 0%, rgba(0,0,0,0.12) 100%);">
  <div style="display:flex; align-items:center; justify-content:space-between; gap:0.5rem; flex-wrap:wrap;">
    <div style="display:flex; align-items:center; gap:0.5rem; min-width:0;">
      <span style="font-size:1rem; flex-shrink:0;">🔬</span>
      <div>
        <div style="font-size:0.82rem; font-weight:800; color:#a78bfa; font-family:var(--font-display);">TITLE</div>
        <div style="font-size:0.68rem; color:var(--text-tertiary); margin-top:1px;">subtitle</div>
      </div>
    </div>
    <a href="LINK" target="_blank" rel="noopener" style="display:inline-flex; align-items:center; gap:0.3rem; font-size:0.68rem; font-weight:700; color:#a78bfa; text-decoration:none; background:rgba(139,92,246,0.1); border:1px solid rgba(139,92,246,0.25); border-radius:20px; padding:4px 12px; white-space:nowrap;">
      <Download size={12} /> Download PDF
    </a>
  </div>
</div>
```

Wrap every temporary banner in a clearly named comment, e.g. `<!-- SEM 5 EXAM FORM FILL-UP -->` … so it is easy to find and delete later.

### Exam-clock pattern (used for Sem 4 and Sem 7 earlier; now removed)
Container with title + "Notice PDF" / "Centre PDF" buttons → toggle row showing next exam + live countdown → expandable per-date cards → one `<script>` with a `schedule` array and a `setInterval(tick,1000)`. Ids used before: `s4-toggle-row`, `s4-cards-grid`, `s4-all-done`. To rebuild: take the dates JSON the owner supplies (format in section 5), keep **IST (+05:30)**, and remove the whole block (HTML + script) once all exams finish. Previous versions are in git history (commit "removed sem7 exam table and sem4 practical and sem 3 exam form fill date" removed the latest one — `git show` its parent to copy the code).

### File Contributors — row pattern

Each contributor = one `req-row` grid + a 1px divider. Initial avatar with a unique gradient, name (optional `(nickname)`), small "major · college" line, description on the right, optional Instagram icon link (`https://instagram.com/<user>`, no `@`).
When adding/removing: also update `contributors-preview` ("Ayushi & N others", N = total − 1). Max ~20 rows. Full HTML + color palette are in the artifact `contributor_system_plan.md` (conversation history); copy a neighbouring row if unsure.
Collection message to contributors (soft tone): *"Thank you for sharing! If you'd like, we can add your name (and Instagram) to our contributors list — totally optional."* Ask name + optional Instagram first; major/college only if names clash.

## 7. Common tasks — checklists

**A. Add a new notice / banner**
1. Add the item to `notices.json` (pinned if urgent) **and/or** a banner in the banner zone.
2. Use Drive links in the `…/view?usp=drive_link` form.
3. `npm run build`.

**B. Remove an expired section** — delete HTML + its `<script>`; archive related notice in `notices.json`; build.

**C. Add PYQs (Naming & Upload Standard)**
1. **Google Drive PDF filename:** `{cat}_{subject}_sem{n}[_{code}]_{batch}[_set{k}].pdf`
   - Examples: `mj_mathematics_sem3_mj04_2023-2027.pdf`, `mn_physics_sem1_mn1a_2024-2028.pdf`, `mdc_psychology_sem1_2025-2029.pdf`, `aec_hindi_sem1_aec1_2024-2028_set1.pdf`, `vac_understanding_india_sem1_vac1_2025-2029_set1.pdf`.
2. **`year` field:** Always use 4-year batch format (`2022-2026`, `2023-2027`, `2024-2028`, `2025-2029`) for Kolhan University papers (4-digit exam year allowed only for non-Kolhan reference papers like BBMKU/VBU IKS).
3. **`pyqs.json` entry shape & clean `title`:**
   - Required: `id`, `title`, `category`, `subject`, `semester` (int 1–8), `year`, `downloadUrl` (`https://drive.google.com/file/d/<ID>/view?usp=drive_link`). Optional: `paperCode`, `set`.
   - Title patterns (no `.pdf`, no `_`, no mojibake):
     - Major/Minor: `{Subject} Major (MJ-04) — Sem 3 (2023-2027 Batch)`
     - MDC: `{Subject} MDC — Sem 1 (2025-2029 Batch)`
     - AEC/VAC/SEC: `AEC-1 Hindi — Sem 1 (2024-2028 Batch · Set 1)`
4. Validate & build: `python check_pyqs_standard.py` → must pass with 0 errors, then `npm run build`. Log completed requests in `ideas_and_todo.md`.

**D. Add/Update a contributor** — see section 6.

**E. Exam schedule update** — update/replace the dates in the exam clock `schedule` array (if one is live) and notice PDF links; double check day-of-week for each date.

## 8. University rules the site explains (FYUGP / NEP)

- Course types: **MJ** (Major), **MN** (Minor), **MDC** (Multidisciplinary), **AEC** (Ability Enhancement), **SEC** (Skill Enhancement), **VAC** (Value Added), **IKS**.
- **MDC rule:** you can only pick an MDC subject that is *not* in your 10+2 marksheet, *not* chosen as MDC-1 (Sem 1) or MDC-2 (Sem 2); no repeating; Commerce students can't take Commerce as MDC-3.
- **AEC-3 (Sem 3) and AEC-4 (Sem 4) are the same language** — choose after reading both syllabi. **SEC-3** is considered high-scoring.
- **Sem 3 exam form fees (2025-session notice):** Arts/Commerce (non-practical) ₹410 · Arts (practical) ₹480 · Science ₹500 · Vocational (Business Admin, Computer Application, IT, Mass Comm, Env & Water Mgt) ₹750. Late fine: ₹200 / ₹500 / ₹1000 in successive 5-day windows.
- Official portal for forms: **https://www.kuuniv.in/login** (NOT `kuuniv.ac.in`, which does not work).

## 9. Backend / integrations

- `google-sheets-script.js` (Apps Script web app) — handles: download count logging, "Request a paper", "Submit a paper", and returns live stats to the homepage (`STATS_URL` in `index.astro`; webhook in `Layout.astro`). Changing the script requires **re-deploying in Google Apps Script** (owner does this).
- Google Search Console property: `https://kolhanhub.in/` (sitemap submitted). SEO rank tracking scripts: `seo_rank_checker*.py`, `seo_history_manager.py`.
- Performance: the request toast auto-popup is **intentionally disabled** (it hurt LCP). Don't re-enable.

## 10. Known loose ends / ideas

- `notices.json` still has the Sem 3 form fill-up notice (`notice-sem3-formfillup-2024batch`) pinned & unarchived although the deadline passed (15 Oct) — likely should be `isArchived:true` (ask owner first).
- Holidays script block duplicated in `index.astro`.
- Results for newer semesters (Sem 5/7) are not on the site (see `DATA_REGISTRY.md`).
- Contributor list could move to a data-driven `contributors.json` if it grows beyond ~20 people.
- Sem 4 Physics Minor practical notes PDF: `https://drive.google.com/file/d/1ss3mpfG872iAHBmVeSrPVldMszXPV70N/view?usp=drive_link` — suggested permanent homes: a "Notes" section/Syllabus page for Physics instead of a homepage banner.
- Other docs with more detail: `ideas_and_todo.md` (requests log + to-do), `DATA_REGISTRY.md` (result data), `Astro_Project_Handoff.md` (domain/SEO history), `scripts/*.md` (scraping guides).

## 11. Changelog (newest first — append here)

| Date | Change |
|---|---|
| 2026-12-25 | **2025 Batch Semester 1 Result Notice & Direct `KolhanResult.in` Redirections (`index.astro` + `results.astro`).** Replaced the old Sem 7 homepage banner with a dedicated **2025–29 Batch Sem 1 Result Live** notice card in `src/pages/index.astro` and added a matching top notice card on `src/pages/results.astro` explaining that 2025 batch Sem 1 results (new NEP paper structure) are hosted directly on `KolhanResult.in` rather than the older local dashboard. Wired all 3 fixed redirection buttons (`https://kolhanresult.in/`, `https://kolhanresult.in/leaderboard?batch=2025&sem=1`, and `https://kolhanresult.in/colleges`) and updated KolhanResult stats labels from `1.25L+` / `2022–24` to `1.42L+` / `2022–25`. |
| 2026-12-18 | **2025+ Revised NEP Batch Syllabus Support & 19 New Official PDFs (`Major`, `Minor / AC`, `MDC`, `SEC`, `VAC`).** Added `"batch": "2025+"` entries and 19 official Google Drive syllabus links across `public/data/syllabus.json` (Mathematics Major MJ-1..2, Physics Major MJ-1..7 Sem 1–4, Chemistry Major MJ-1, Chemistry Minor/AC Sem 1–2 AC-1/2 creating `/syllabus/chemistry-minor/`, Mathematics Minor/AC Sem 1–2 AC-1/2, Physics Minor/AC Sem 1–4 AC-1/2 & AC-3/4), `public/data/mdc.json` (2025+ Mathematics & Physics), `public/data/sec.json` (2025+ SEC-1 Digital Education, SEC-2 Financial Literacy and Planning, SEC-3 Entrepreneurship Development), and `public/data/vac.json` (2025+ VAC-1 Understanding India Sem 1, VAC-2 Health/Wellness/Yoga & Sports Sem 2, VAC-3 Environmental Studies Sem 4). Built compact `2022–24` vs `2025+` segmented batch switchers (with `?batch=2025` deep-link support, dynamic semester/stream counts, collapsible Sem 1–8 `MJ-1..MJ-20` paper breakdown, and 2025+ AC paired-syllabus rules) across `/syllabus/` (`index.astro`), `[department].astro`, `vac.astro`, `sec.astro`, and `mdc.astro`, plus batch-disambiguated syllabus labels on PYQ pages (`[semester].astro`). Verified `npm run build` (`153` pages, 0 errors). |
| 2026-11-29 | **Dedicated `/sell-notes/` Creator & Founder Manifesto Page.** Created `src/pages/sell-notes.astro` (`rawTitle={true}`, 50-char title, `FAQPage` JSON-LD + 4 FAQs) sharing the honest founder story (quality over 1,000-page AI-slop dumps, real MJ-04/MJ-05 exam shortcuts, why tiny student-friendly pricing beats free psychologically & sustains servers, personal scan-quality guarantee, free-forever PYQs/syllabus promise, option to publish notes free with credit, 4-step workflow, checklist, and open call for ideas/PYQs/syllabus). Connected `/sell-notes/` from both `src/pages/index.astro` (upgraded Section 5 into 2-button grid: `Why & How It Works` + `Sell on WhatsApp →`) and `src/pages/notes.astro`. Verified `npm run build` (`152` pages, 0 errors). |
| 2026-11-28 | **Homepage Overhaul v3 (Visual QA Polish, Unified Community & Impact Stack, Official KU Portals, Live Requests & Support Copy).** Refined `src/pages/index.astro` after a 360px Dark+Light browser audit: updated hero (`...PYQs, Syllabus, Results & Notes`, `Free student-run portal for all 37 colleges...`), removed redundant `Kolhan University Study Hub` heading so the 2×2 grid & Live Holiday Bar sit higher on Screen 1; fixed `✍️ Notes ₹39` button padding, `KolhanResult.in` search placeholder clipping, `What's New` title wrapping (zero ellipsis), and FAQ `More FAQs →` wrapping; replaced empty internal Notices bar & pill with direct **Official Kolhan University Portals** links (`kuuniv.in/login` for Exam Form/Admit Card/Official Result + `kolhanuniversity.ac.in/event-and-news` for Official KU Notices & Circulars); upgraded Official Community into a 2×2 grid adding the **WhatsApp Group** (`chat.whatsapp.com/CzBBbOxMATlJdfIKmTgTHy`); consolidated Live Downloads Stats (`719+ Student Requests` + live `requestsCount` hook in `google-sheets-script.js`), 3-in-1 grouped accordion (**Completed Student Requests** → **File Contributors** → **Thank You**), and Request/Submit card into a unified **Community & Student Impact** section; and updated **Support KolhanHub** with the student-first contribution message and single `Contribute / View UPI QR →` CTA. |
| 2026-11-28 | **MDC `All Sems` Fix & Syllabus Light Mode Contrast Polish.** Updated `src/components/PastBatchScoreGlimpse.astro` so MDC papers skip semester-specific `bySubjectSem` lookup and always display/deep-link to `All Sems` (`cat=MDC&subject=...` without `&sem=`). Performed a 360px Light Mode QA audit across Syllabus pages and fixed muddy dark-alpha inset surfaces (`rgba(0,0,0,0.12–0.22)`) and low-contrast pastel accent text (`#fbbf24`, `#34d399`, `#818cf8`, `#f87171`) by introducing theme-aware variables (`--surface-subtle`, `--surface-accordion`, `--text-accent-indigo`, `--text-accent-green`, `--text-accent-amber`, `--text-accent-red`) in `src/styles/global.css` and applying them across `PastBatchScoreGlimpse.astro`, all `src/pages/syllabus/*.astro` pages, and the MDC Pro Tip callout in `src/pages/pyqs/[category]/[subject]/[semester].astro`. Verified `npm run build` (`151` pages, 0 errors). |
| 2026-11-28 | **Phase 2: Past Batch Score Glimpse (`PastBatchScoreGlimpse.astro`) Powered by `paper_score_stats.json`.** Built `src/components/PastBatchScoreGlimpse.astro` supporting two mobile-first modes: Single-Paper/Subject mode (alias-aware lookup in `bySubjectSem` → `bySubject`, showing Pass %, Average, Highest, Students Analyzed, clickable `paperCode=` pills when multi-paper exists, and CTA to `https://kolhanresult.in/paper-analysis`, cleanly rendering nothing when absent e.g. IKS) and Category Comparison mode (for `mdc.astro`, `aec.astro`, `vac.astro`, `sec.astro`). Integrated across `src/pages/pyqs/[category]/[subject]/[semester].astro` and Syllabus pages (`[department].astro`, `sec-3.astro`, `mdc.astro`, `aec.astro`, `vac.astro`, `sec.astro`). Verified `npm run build` (`151` pages, 0 errors). |
| 2026-11-28 | **Bidirectional PYQ → Syllabus Internal Links.** Updated `src/pages/pyqs/[category]/[subject]/[semester].astro` so all MDC, AEC, VAC, SEC, and IKS PYQ pages link internally to `/syllabus/mdc/`, `/syllabus/aec/`, `/syllabus/vac/`, `/syllabus/sec/`, and `/syllabus/iks/` alongside their existing direct Google Drive syllabus PDF links (completing the two-way SEO loop between Syllabus and PYQs). Verified `npm run build` (`151` pages, 0 errors). |
| 2026-11-27 | **Syllabus Mobile UI Cleanup + 5 Dedicated Category Pages (`/syllabus/mdc/`, `aec/`, `vac/`, `sec/`, `iks/`).** Polished `src/pages/syllabus/index.astro` for 360px mobile: removed the pinned 2022–2024 batch box, collapsed all 7 accordions by default, unified left-aligned single-row accordion headers (`Major (Honours)`, `Minor / AC`, `MDC`, `AEC`, `VAC`, `SEC`, `IKS`), removed redundant intro paragraphs and Minor/AEC info boxes (moved AEC Sem 4 Ranchi Univ. note to show only when `Sem 4` is selected with a "Have Kolhan Univ. PDF? Share →" trigger), removed search bars from VAC/SEC, switched Major/MDC filter tabs to single-row swipeable pills with 2-column mobile subject grids, and added internal links to the 5 new category hubs. Built `src/pages/syllabus/mdc.astro`, `aec.astro`, `vac.astro`, `sec.astro`, and `iks.astro` (`rawTitle={true}`, titles ≤ 56 chars, visible SSR subject lists, `paper_marking_schemes.json` exam pattern badges, matching `/pyqs/` cross-links, free IKS notes / SEC-3 Paid Notes funnel, `FAQPage` JSON-LD + visible FAQs, and 2×2 Student Tools strip). Verified `npm run build` (`151` pages, `40` syllabus HTML pages, 0 errors, 0 broken internal links). |
| 2026-11-27 | **Syllabus Section Overhaul (`/syllabus/`, all 33 `[department].astro`, and `sec-3.astro`).** Upgraded `src/pages/syllabus/index.astro` (`rawTitle={true}`, 55-char title `Kolhan University Syllabus 2026 PDF — NEP FYUGP Sem 1–8`, removed outdated Tata College / 2022-only hero framing, added honest 2022–2024 vs 2025–2026 batch note, opened Major accordion by default, fixed stray `</div>` knocking IKS out of the accordion container, fixed Minor/AC wording, linked SEC-3 internally to `/syllabus/sec-3/`, added Sem 3 Handwritten Notes & Guides strip, verified `paper_marking_schemes.json` criteria, moved community accordions below with independent toggles, removed dead DB JS, added Hindi helper box, `FAQPage` JSON-LD + visible FAQ, and 2×2 Student Tools strip). Upgraded all 33 pages in `src/pages/syllabus/[department].astro` (dynamic SEO `<title>` ≤ 59 chars with `rawTitle={true}`, custom `<meta description>`, `Kolhan University {Dept} Syllabus` `<h1>`, fixed `downloadLabels` rendering so Geography/Maths/Physics/History/English show exact semester labels, verified marking badge, honest 2025/26 batch check strip + WhatsApp update share link, auto cross-linking to matching `/pyqs/` semesters, Paid Notes & sibling Major/Minor pages, Maths Sem 3 quick-jump banner, `FAQPage` JSON-LD + visible FAQ, and Student Tools strip). Polished `src/pages/syllabus/sec-3.astro` (`rawTitle={true}`, 56-char title, preserved Paid Notes funnel + `/notes/` link, encoded trailing-slash PYQ URL, `FAQPage` JSON-LD + visible FAQ). Verified `npm run build` (`146` pages, 0 errors). |
| 2026-11-27 | **PYQs Overhaul (Subpages + Hub + `Layout.astro` + `pyqs.json` Standard).** Upgraded all ~98 `[semester].astro` pages (dynamic SEO `<title>` & `<meta description>`, `FAQPage` + `BreadcrumbList` JSON-LD, sibling semester switcher pills, Matching Syllabus links, MDC Sem 1–3 cross-links, verified Practical vs Non-Practical marking schemes via `public/data/paper_marking_schemes.json`). Overhauled `src/pages/pyqs/index.astro` (57-char title `Kolhan University Previous Year Question Papers (PYQ) PDF`, `Sem 1–8 (NEP FYUGP) • All 37 Colleges` subtitle, removed top search/filter clutter so Browse by Course Category appears immediately, un-orphaned AEC/VAC/IKS internal links, clickable Most Downloaded, fixed 3 stray `</div>` bugs & contributor avatars, Hindi helper, FAQ, Student Tools strip). Cleaned `src/layouts/Layout.astro` (removed header search bar & 5-JSON loader, exposed `window.gtag` globally, shortened default title suffix to `| KolhanHub`, added `pyq_request_submit` GA4 event while keeping `#req-contact` required). Standardized all `223` real entries in `public/data/pyqs.json` (removed 7 empty placeholders, fixed 12 mojibake titles, unified batch years & clean titles) and added `check_pyqs_standard.py`. |
| 2026-11-26 | **Homepage live college status pill + `/holiday-list/` v3 polish.** Added a live IST "College is open/closed today" clickable pill inside the hero of `src/pages/index.astro` linking directly to `/holiday-list/` (with next-holiday countdown hint and `?date=` support). On `src/pages/holiday-list.astro`: removed all "Add to Google Calendar" links from the calendar detail card and removed the bulk `.ics` download button, reordered the month-wise segmented filter to default to `Upcoming` when any holiday remains, moved the swipeable cards carousel to the top of the 2026 tab and expanded it to all 39 holidays with a `All 39 | Big Breaks · 5` toggle and vibrant themes, and simplified `2026 Holiday Insights` to the 4 summary cards. |
| 2026-11-26 | **Holiday page v2 polish (`/holiday-list/`).** Shortened hero intro to 2 pills + 1-line summary, moved the interactive calendar directly below the live status card, unified calendar holidays in red (`--hl-sun`) without boxy per-cell outlines, improved month-wise list readability (removed past-row opacity fade, removed search box and per-row Google Calendar buttons, switched to a 3-option segmented filter `All | Upcoming | Vacations`, decluttered rows), and moved quick stats + Big Vacations into a new **2026 Holiday Insights** section below the list. |
| 2026-11-26 | **Dedicated `/holiday-list/` Page (SEO + Mobile-First App UX).** Created `src/pages/holiday-list.astro` (`https://kolhanhub.in/holiday-list/`) featuring a live IST "Is Kolhan University Open Today?" hero card with next-holiday countdown / active vacation progress / 39-segment year strip / one-time confetti, 2×2 quick stats, `2026 | 2027` year switcher with tentative 2027 fixed dates, swipeable Big Vacations cards, interactive monthly calendar with continuous multi-day pills & 12-month heat strip, SSR month-wise searchable & filterable list of all 39 holidays, print-friendly full table, bulk `.ics` calendar export, official PDF download (`KU_holiday_list_2026.pdf`) + WhatsApp/copy/native share, Hindi helper box (`lang="hi"`), `FAQPage` JSON-LD + accordion, and `?date=YYYY-MM-DD` test override. Fixed `id: "1"` (New Year Day) `daysOfWeek` in `public/data/holidays-2026.json` (`Wednesday` → `Thursday`). Added `'holidays'` tab/breadcrumb & footer link in `src/layouts/Layout.astro`, plus internal links from `src/pages/index.astro` and `src/pages/notices.astro`. |
| 2026-11-26 | **Tabbed Kolhan University Insights Card + Batch 2022 Sem 7 Result PDF.** Added `public/data/ku_insights.json` (`18.7 KB`) and built the compact 1-card tabbed **Kolhan University Insights** section on `/results/` (`Toppers` with Top 3 Uni Toppers + smart Roll No / Name quick jump to `kolhanresult.in`, `Ranks` with Top 5 colleges + live selected/pinned college rank, and `Records` with Selected College #1 vs Uni #1 + batch high scores + swipeable 8-sem #1 Champions strip). Added Batch 2022 Sem 7 Result Gazette PDF link to `exam-archive.json`. |
| 2026-11-25 | **`/results/` SEO & Mobile Landing Overhaul + Tata College Sem 5.** Added `rawTitle` + `head` slot and changed header logo `<h1>` → `<span>` in `Layout.astro`. Added `results_sem5_master.json` (`1,166` Tata College students) and `ku_colleges.json` (37 colleges). Redesigned `/results/` landing view (`results.astro`): 57-char SEO `<title>`, `FAQPage` JSON-LD + accordion, `kolhanresult.in` funnel card, searchable 37-college selector with `localStorage` pinning (`kolhanhub_pinned_college`), compact 2-column batch/semester grid (Tata opens local dashboards; other 36 deep-link to `kolhanresult.in`), Official Result Gazette PDFs + `kuuniv.in` link, 4-step guide, Hindi helper box, and 2×2 Student Tools strip (`/cgpa`, `/recheck`, `/pyqs`, `/syllabus`). |
| 2026-10-31 | **Maths Major Sem 3 (MJ-04 & MJ-05) Deep Content Upgrade.** Consolidated 14 JSON files from AI Studio into `public/data/maths-sem3-complete.json` (cleaned all `[cite:...]` artifacts, merged 2022 & 2023 batch PYQs with step-by-step solutions, unit weightage, book chapters, strategy, FAQs, and Tata College 2023-batch Sem 3 result stats). Added build-time KaTeX math renderer (`src/utils/renderMath.ts`). Upgraded `/syllabus/mathematics` (batch selector 2022–24 vs 2025–26, interactive MJ-04/MJ-05 unit breakdown, must-do vs skip, book chapters, 2023 result stats, notes box, FAQs) and `/pyqs/major/mathematics/3` (full text PYQs + collapsible step-by-step solutions for 2022 & 2023 batches, repeated theorems, senior advice, 3-day plan, result stats, FAQs). |
| 2026-10-30 | **Paid Notes launched.** New `public/data/notes.json` (products, prices, demo links, bundles, WhatsApp no.), new page `/notes` (Notes Hub), auto "Notes for this paper" box on matching PYQ pages (`[semester].astro`, matched via `match` field), homepage banner `NOTES HUB BANNER` with highlighted SEC-3 badge (temporary — remove after Sem 3 exams). Buy = WhatsApp pre-filled message → owner sends UPI QR manually. Tracked in Google Sheets (`Notes` tab via `window.trackDownload('note', ...)` — logs banner clicks, Free Sample clicks, and Get Notes/Combo clicks) + GA events (`notes_buy`, `notes_sample`, `notes_banner_click`, `notes_creator`). To add/remove a product or change price → edit `notes.json` only. |
| 2026-10-30 | Created this `PROJECT_CONTEXT.md`. |
| 2026-10-23 | Removed expired homepage blocks: Sem 7 exam clock, Sem 3 form fill-up card, Physics Minor Sem 4 practical-notes banner. Build OK (143 pages). |
| 2026-10-02 | Moved "Top Contributors" out of Thank You; added contributor Afshan Ishaque (Zoology Major Sem 1); designed contributor system (nickname, major/college, Instagram link, PYQ count). |
| 2026-10 | Sem 7 (2022 batch) exam clock with **revised** dates (Oct 7–9, 12–13 …) + notice & centre PDFs. Added Physics Minor Sem 4 practical notes banner. |
| 2026-09 | Added Sem 3 form fill-up card (2024 batch + 2023 ex-regular), fees & tips dropdown; fixed form link to `https://www.kuuniv.in/login`; removed AEC exam clock and Sem 4 notices after exams ended. |
| 2026-08-13 | Result data registry updated (Sem 1/2/3/4/6 master JSONs live). |
| 2026-06-18 | Migrated to custom domain `kolhanhub.in`; GA4 + GSC updated; LCP fix (request toast auto-popup disabled). See `Astro_Project_Handoff.md`. |

