# CLAUDE.md — Personal Academic Homepage (uye01.github.io)

## Project
Personal academic homepage for **Hankyeol Kim** (M.S. student — not an integrated program; Ph.D. position starting Spring 2027 — Industrial Engineering, Seoul National University; DSBA Lab, advisor Prof. Pilsung Kang; B.S. in Physics and Astronomy, SNU).
- Deployed via **GitHub Pages**, repo: `uye01/uye01.github.io`, branch `main`, root. Live at https://uye01.github.io
- **Hand-written static site. No templates (al-folio etc.), no frameworks, no build system.** One `index.html` with inline CSS/JS + assets (`profile.jpg`, `logos/`, `cv.pdf`).
- Communicate with the user **in Korean**. Code, comments in code, and site copy are in English.
- **See [DESIGN_LOG.md](DESIGN_LOG.md)** for the current design system (theme tokens, dark mode, active effects) and the change history. When it disagrees with a rule below, the DESIGN_LOG reflects the newer decision.

## Hard content rules (settled after several iterations — do not revisit without asking)
1. **Section order:** About → Education → Publications → Work Experience (renamed from "Professional Experience", 2026-11; nav label "Experience") → Research Projects → Other Activities (nav label "Activities"; Physical AI curriculum + DSBA YouTube link chips).
2. **Sticky top nav** linking to each section.
3. Sidebar (desktop-sticky): photo at top with name, role, affiliation, and contact links (email, GitHub, LinkedIn, **Google Scholar**) directly under the profile. **No separate Contact section.**
4. **No Korean name (김한결) anywhere.**
5. About = short (3 sentences max). **Updated 2026-12:** research interests are four plain chips with **no PAST/NOW/NEXT tiers** — LLM, VLM, Generative Model, Physical AI (VLA, World Model) (same list in the CV, one line, no Prior/Current/Pursuing). About copy is the direct first-person intro incl. B.S. Physics & Astronomy, with one sentence naming those four interests.
6. **CV link ("Curriculum Vitae" → cv.pdf) sits under the About text**, inside the About card.
7. Publications: title, authors (Hankyeol Kim in the text colour + underline, **not bold, no accent colour** — user's choice 2026-12, replacing the earlier blue; author marks `*`/`†` as superscripts, legend as the first line inside the card); legend reads "* Co-first author / † Corresponding author"; titles 16px / 500 (one step above the 15px Research Projects titles, user request 2026-12), venue line (plain text, **no box** — tried and removed 2026-12; accepted venues in `--ok` cyan, others "Preprint · 2026" in muted), and links in the order **Project Page (globe) / Paper (arXiv mark) / Code (GitHub mark)**: **borderless** soft grey shapes, neutral text, logos in brand colour — replaced the coloured outline pills, 2026-12. **Figure slot (2026-11, user request):** 200px 4:3 frame on the left, `figures/<name>.png` (`dssd`, `oddin`, `same-answer`, `napinn`); shows an empty dashed "Figure" frame until the file exists, click opens a lightbox. The user supplies the real figures — **never generate synthetic/placeholder teaser images.** (Older `publication_figures/` files were tried in other layouts and removed by the user.) No year grouping, no TL;DR toggle (user declined both).
8. Education / Experience items each have a **40×40 logo slot** in front (`logos/*.png`, `onerror` fallback hides gracefully). Other Activities rows use the same slot with an inline icon tile. **Research Projects** use the same 40×40 tile (with the margin-trimmed logos in `logos/inline/*.png`, so marks of different shapes fill it alike — an inline wordmark line looked messy because sizes varied), then a text organisation line above the title, with an `Ongoing` pill for "Present" items; no "Problem · My role · Results" panel (user declined).
9. All project/company names **verbatim from the CV** (full official names, e.g. "Meritz Fire & Marine Insurance Co., Ltd."). Experience projects are rendered as bullet lists, including all AIARA sub-roles (PM Team Leader / Project Manager / App Developer) with their own date ranges and client project lists.

## Design preferences (EVOLVED — see DESIGN_LOG.md for the current system)
- **Historical (early sessions):** user wanted **simple, plain, content-first**, rejected a canvas/wave animation, a full dark theme ("too much"), and flourishes on publications.
- **Superseded:** the user later **lifted the "simple/small-variation" constraint** ("be more creative") and **asked for a dark/light toggle**. The site now has dark mode + several ambient effects (aurora, grain, cursor spotlight, animated gradient name). So (b) "no dark theme" no longer holds; publications still stay restrained (icon links + hover only — no teaser images / no decorative flourishes).
- Still true: **the theme follows the visitor's system setting** (user request 2026-12, was light by default; the toggle overrides it for the session); subtlety within each effect (the user prunes anything that feels like "too much" — has already removed 3D tilt and the timeline connector).
- **Accepted design language:** dual light/dark via CSS variables; light = warm-white `#FBFBF9`, white cards, ultramarine `#2C46C7` + cyan `#3FBBD8`; fonts PT Sans (headings) / Roboto (body) / IBM Plex Mono — switched 2026-11 to match jinwwo.github.io (was Space Grotesk / Public Sans); page max-width 1260px (was 1060px). **Full token table + effect list live in [DESIGN_LOG.md](DESIGN_LOG.md).**
- Reference sites the user likes: https://onground-korea.github.io/ and https://jaeyongko.github.io/ (sidebar + card sections + pub link buttons).
- The **design-polish pass is DONE** (was previously deferred). Do not re-defer; make incremental design changes on request.

## Working style
- **Make changes incrementally**; don't rewrite the page or change design direction without asking.
- Keep the `✏️` HTML comments that mark user-editable spots (links, logos, CV). Add new ones when introducing placeholders.
- After any visual change, **verify by rendering** (e.g. headless Chromium screenshot) at desktop ~1280px and mobile ~390px before declaring done. Past bugs caught this way: distorted `img` (missing `height:auto`), header padding overriding wrapper padding, nav overflow on mobile.
- Respect `prefers-reduced-motion` for any animation; keep semantic HTML and focus-visible styles.
- Single-file philosophy: inline CSS/JS in `index.html`; assets as separate files.

## Current state & open TODOs
- `index.html` now carries the full design system (dual light/dark, ambient effects — see DESIGN_LOG.md), plus `profile.jpg`, `logos/`, `cv.pdf`. LinkedIn URL and real Paper/Code arXiv/GitHub links are filled in by the user.
- Visitor map (card above the footer, not a section): `.github/workflows/visitors.yml` writes `visitors.json` daily from the GoatCounter API (all-time, country level; repo secret `GOATCOUNTER_TOKEN`); the page draws pins on `maps/world-land.svg` using `maps/country-centroids.json`. Needs a local server to preview (`fetch`/`<use>` fail on `file://`).
- If Pages still 404s: Settings → Pages → toggle Source (GitHub Actions ↔ Deploy from a branch, main /root) and re-run, or delete the `github-pages` environment in Settings → Environments and re-run.
- Open placeholders (`href="#"` with `✏️` markers): **Google Scholar** URL in the sidebar. DSBA Lab URL is `http://dsba.snu.ac.kr` (`https://dsba.mycafe24.com/` was a temporary stand-in during an outage).

## Facts for content (from CV — do not invent beyond this)
- Publications (both "Under review, 2026", authors: Hankyeol Kim, Pilsung Kang†):
  1. "Asking Is Not Enough: Protocol Sensitivity in LLM Confidence Calibration"
  2. "naPINN: Noise-Adaptive Physics-Informed Neural Networks for Recovering Physics from Corrupted Measurement"
- Research projects: SK hynix i-TAP (May 2026–), Meritz contextual bandit (Apr 2026–), Samsung Fire retriever data (Mar 2025–Mar 2026), ETRI anomalous situation detection (Jul 2025–Nov 2025).
- Experience: Lunosoft PM (Feb–Nov 2024; Druid Rising / 2026 Trash King / Love Revolution), AIARA (Dec 2022–Feb 2024; Samsung Electronics, E-MART, Megastudy ×2, SNU Hospital, LUXROBO), SBA SeSAC Boost Camp Mentor — Service Design (Dec 2023–Mar 2024).
- Contact: hankyeol@snu.ac.kr · github.com/uye01