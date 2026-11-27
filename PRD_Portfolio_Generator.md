# Product Requirements Document (PRD): Docs-to-Slides Portfolio Generator

**Document Version:** 1.0  
**Status:** Draft for Review  
**Date:** 2026-11-26  
**Primary Author:** Ahmad Imam Munif (with AI Architecture Synthesis)  
**Reference Benchmarks:**
- [Portofolio Azhar Luqman Fadhlullah.pdf](file:///c:/Users/slim5pro/Munip/myprofile-work-apply/Portofolio%20Azhar%20Luqman%20Fadhlullah.pdf) (15 slides, 16:9, Transportation & Civil Engineering)
- [portfolio_ahmad_imam_munif_bsi_itdp_2026.pdf](file:///c:/Users/slim5pro/Munip/myprofile-work-apply/bsi-odp-it/portfolio_ahmad_imam_munif_bsi_itdp_2026.pdf) (13 slides, 16:9, Backend & Enterprise Systems — BSI ITDP 2026)

---

## 1. Executive Summary & Vision

### 1.1 Problem Statement — The "Design-First Trap"
Fresh graduates, Management Trainee (MT) / Officer Development Program (ODP) / IT Development Program (ITDP) candidates, and early-career professionals frequently fail to produce compelling visual portfolios because they fall into the **Design-First Trap**:
1. They open Canva, Figma, or PowerPoint first and spend hours nudging boxes before structuring their narrative, metrics, or proof points.
2. They copy raw screenshots containing sensitive client names, internal URLs, or financial figures without NDA sanitization.
3. They struggle to collect uniform software/tool logos, align photo aspect ratios, or tailor colors and messaging for different target companies.
4. They ship decks with inconsistent grammar, missing metrics, oversized PDF exports (>5–8 MB that fail job-portal upload limits), or unclickable contact links.

### 1.2 Product Vision
Build a **Content-First, Template-Driven Portfolio Generator** where users must first **"grind" and validate their content inside a structured Google Docs Master Draft**, select a **purposeful Theme Color Palette** (preset or target-company brand colors) and **target job profile**, and then **deterministically generate an editable Google Slides deck** (and portal-ready PDF) modeled on the proven visual DNA of Azhar Luqman Fadhlullah's and Ahmad Imam Munif's portfolios.

> **Core Principle:** *"Grind Content First in Docs → Style with Purpose → Generate Editable Google Slides → Export Portal-Safe PDF."*

---

## 2. Target Users & Jobs-to-be-Done (JTBD)

| Segment | Primary Goal | Key Pain Point Solved |
| :--- | :--- | :--- |
| **Fresh Graduates & MT / ODP / ITDP Applicants** | Stand out in competitive corporate graduate programs (banking, BUMN, tech, engineering) with an executive, proof-backed visual deck. | Eliminates blank-slide paralysis, enforces STAR impact bullets, and allows 1-click re-theming to match each target company's brand colors. |
| **Early-to-Mid Career Professionals & Engineers** | Showcase work experience, production architectures, and measurable business impact alongside side projects. | Enforces NDA/privacy sanitization and turns messy technical notes into structured KPI strips and clean skill-chip grids. |
| **Career Switchers & Bootcamp Graduates** | Bridge academic, capstone, freelance, and non-traditional/entrepreneurial experiences into one cohesive story. | Provides dedicated modular archetypes (`PROJECT`, `ORGANIZATION`, `OTHERS`, `HONORS`) without forcing a one-size-fits-all layout. |
| **Career Mentors, Campuses & Bootcamps** | Give cohorts a repeatable, high-bar portfolio standard they can review before slide generation. | Mentors review and comment directly inside the structured Google Doc draft before any slide layout is generated. |

---

## 3. Design System DNA (Synthesized from Reference Portfolios)

Both reference decks share a high-trust **16:9 horizontal visual storytelling structure** combining crisp white/soft-tint canvases, strong brand color framing, concise left/right narrative panels, and real-world photographic proof. The generator fuses Azhar's accessible layout clarity with Ahmad's executive polish while eliminating observed failure modes.

| Dimension | Inherited from Azhar's Deck (15 Slides) | Upgraded via Ahmad's Deck (13 Slides) | Failure Modes Eliminated by Generator |
| :--- | :--- | :--- | :--- |
| **Cover Hero** | Bold `"PERSONAL PORTFOLIO"` typography, full-bleed transparent portrait cutout, clean tagline. | Target-application badge pill (e.g., `PT Bank Syariah Indonesia Tbk • ITDP 2026`), circular portrait halo, dual-bar edge framing. | Eliminates title typos (`"PORTOFOLIO"`), uncropped portrait backgrounds, and generic untargeted covers. |
| **Profile & Tools** | 2-paragraph bio, social/contact icons, 3 Focus Fields, Education block with uni logo, Software & Tools grid. | **Structured 4×5 Skill-Chip Cards** (left accent stripe + tool name + micro-category) and bordered contact summary card. | Eliminates blurry, mismatched, or missing software PNG logos (still supports optional Logo Grid mode). |
| **Work Experience** | Top-right colored `"WORK EXPERIENCE"` header block, org logo, bullets on left, multi-photo/chart collage on right/bottom. | **Executive Context/KPI Banner** (e.g., `IDR 36B Avg. Monthly Revenue • 720 DB Tables`), **Bottom Tech/Impact Strip**, thinner accent framing bars. | Fixes inconsistent bullet punctuation (`·Performed`), title grammar (`"ASSISTANT LECTURE"`), and stretched photos. |
| **Project Experience** | Flipped left-side colored `"PROJECT EXPERIENCE"` sidebar with stacked left photos + right-side project details. | **4-Card Quantitative KPI Strip** (e.g., `409% ROI`, `15.06% IRR`, `Year 4/6 BEP`, `5.13 Yrs`), **Sanitized Architecture Diagram** slot, captioned photo strips. | Prevents walls of text and uncaptioned screenshots. |
| **Organization / Committee** | Photos on left, large rounded-corner primary-color card on right holding 2–3 stacked roles with org logos. | Single-focus **Deep-Dive Org Card** option (large rounded card on right + featured certificate/flyers collage on left). | Fixes typos (`"STEERING COMMITE"`) and cramped text when a single org needs deeper storytelling. |
| **Others / Non-Linear Experience** | Top-right rounded badge (`"OTHERS EXPERIENCE"`), narrative paragraph + rich 4–6 photo collage (wedding organizer, KKN, barbershop). | Summarized bottom pill bar summarizing key themes (`Field Documentation • Social Media Profile Design • Community Events`). | Ensures non-linear/entrepreneurial roles look intentional rather than cluttered. |
| **Honors & Certifications** | *(Not separated in Azhar's deck)* | Dedicated **`HONORS & CERTIFICATIONS`** slide: 3-column framed visual milestones + 2-column categorized bullet cards. | Gives verified credentials, bootcamps, and awards dedicated executive visibility. |
| **Closing CTA** | `"LET'S COLLABORATE"` headline, dual rounded bars, contact icons, transparent portrait cutout. | Tailored closing statement aligned to target company + framed contact card with clickable links. | Prevents dead non-clickable PDFs and overly large `8.7 MB` exports. |

---

## 4. End-to-End User Workflow (4 Phases)

```
┌──────────────────────────┐     ┌──────────────────────────────────┐     ┌──────────────────────────────────┐     ┌──────────────────────────────────┐
│ Phase 1: Initialize      │ ──▶ │ Phase 2: Content "Grinding"      │ ──▶ │ Phase 3: Target & Theme Config   │ ──▶ │ Phase 4: Generate, Tweak, Export │
│ • Copy Master Doc        │     │ • Fill structured prompts        │     │ • Select target role/company     │     │ • Build editable Google Slides   │
│ • Link Drive Assets Dir  │     │ • Enforce char/word budgets      │     │ • Toggle slides (Include/Exclude)│     │ • Adjust layout/crop if needed   │
│ • Set language (EN/ID)   │     │ • Pass Quality Gate & NDA check  │     │ • Pick 4-token Theme + Font      │     │ • Export Portal-Safe PDF (<2/5MB)│
└──────────────────────────┘     └──────────────────────────────────┘     └──────────────────────────────────┘     └──────────────────────────────────┘
```

### Phase 1: Initialize Workspace
1. User clicks **"New Portfolio Draft"** (or copies the Master Google Doc Template).
2. System creates/links a companion **Google Drive Assets Folder** (`00_Portrait`, `01_Logos`, `02_Work`, `03_Projects`, `04_Org_Others`, `05_Certificates`), or lets the user paste/insert images directly into designated Doc asset tables.
3. User chooses primary output language (**English** or **Bahasa Indonesia**) so headings, labels (`WORK EXPERIENCE` vs. `PENGALAMAN KERJA`), and spellcheck match consistently.

### Phase 2: Content "Grinding" & Quality Gate (Mandatory Before Generation)
Users are guided to **refine substance before styling**:
1. **Prompted Sections**: Every section includes inline coaching prompts (e.g., *Action Verb + Scope + Quantifiable Outcome*) and hard character/word budgets derived from the 16:9 slide geometry.
2. **Evidence & Metric Extraction**: Projects and Work items prompt for optional KPI callouts (`Metric Value + Label`) and Tech/Skill tags.
3. **NDA & Privacy Sanitization Check**: Users must explicitly confirm that uploaded screenshots do not expose confidential client identities, real revenue tables, internal production URLs, or personal PII.
4. **Quality Gate Validator ("Audit Draft")**: Before enabling slide generation, the validator checks completeness, overflow risks, missing images, broken links, and basic spelling/tense consistency.

### Phase 3: Target Tailoring & Theme Configuration
1. **Target Metadata**: User specifies `Target Company`, `Target Role/Program`, and optional `Job Description Keywords` to tailor Slide 1 (Cover badge), Slide 2 (Bio paragraph 2), and the Closing CTA.
2. **Modular Selection (`[INCLUDE: YES/NO]`)**: Users maintain one **Master Portfolio Doc** with all experiences, and toggle specific entries `YES` or `NO` per job application without deleting history.
3. **Theme Color Engine**: User picks a curated preset or supplies custom Primary + Accent hex colors (with automatic contrast verification), selects Typography pairing, and chooses `Tools Display Mode` (`Skill-Chip Cards` vs. `Software Logo Grid`).

### Phase 4: Google Slides Generation, Polishing & Export
1. **Deterministic Generation**: Engine generates a new Google Slides presentation (`Portfolio_<FullName>_<TargetSlug>_v<N>`) in the user's Google Drive using native Google Slides shapes, text boxes, tables/cards, rounded image masks, and clickable links—**100% manually editable**.
2. **Non-Destructive Iteration**: Users can either tweak slides directly in Google Slides OR update text in the Google Doc and sync text/theme placeholders without destroying manual image crops.
3. **Export & Delivery**: Built-in export helper generates PDFs in three size tiers (`Portal-Safe < 2 MB`, `Standard < 5 MB`, `High-Res Print`) while preserving clickable `mailto:`, `LinkedIn`, `WhatsApp`, and `Demo/Repo` hyperlinks.

---

## 5. Reusable Slide Master Taxonomy (10 Modular Archetypes)

Every generated deck is composed from **10 standardized 16:9 (`13.333" × 7.5"` / `1920×1080` equivalent) slide archetypes**:

| ID | Archetype Name | Repeatability | Visual Anchor & Layout | Required Fields | Optional Fields | Strict Text Budget | Photo / Asset Slots |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `01_COVER_HERO` | **Cover Hero** | `1` (Required) | Left-aligned stacked title (`PERSONAL PORTFOLIO`), Primary-colored name banner + Accent underline, role taglines, right-side portrait cutout with optional circular halo, edge framing bars. | Full Name, Headline Role/Tagline, Portrait Image. | Sub-tagline, Target Company/Program Badge Pill. | Name `≤ 32 chars`; Tagline `≤ 55 chars/line` (max 2 lines); Badge `≤ 70 chars`. | `1` Portrait Cutout (transparent PNG preferred; circular crop fallback). |
| `02_PROFILE_OVERVIEW` | **Profile Overview** | `1` (Required) | Left col (42%): `"HELLO! I'M [NAME]"` + 2 bio paragraphs + tinted Contact Card. Right col (55%): 3 Focus Fields, University Logo + Education card, Software & Tools grid. | Bio Para 1 & 2, ≥ 2 Contacts, 3 Focus Fields, Degree/School/GPA, ≥ 4 Tools. | Graduation year, Honors tag (e.g., `Cum Laude`), University Logo. | Para 1 `≤ 300 chars`; Para 2 `≤ 280 chars`; Focus Field `≤ 50 chars` each; Tools `8–20` items. | `1` University Logo + `0–20` Tool Logos (if Logo Grid mode). |
| `03_WORK_EXPERIENCE` | **Work Experience** | `0..N` | Top-right Primary block (`WORK EXPERIENCE`) w/ Accent underline; Top-left Org Logo + Role + Company/Location/Dates; Left bullets; Right 2–4 photo/chart collage + bottom tinted stack pill. | Role Title, Company, Dates, `3–4` STAR bullets. | Location, Company Logo, Context/KPI Banner, Bottom Tech/Summary Strip. | Role `≤ 45 chars`; Context Banner `≤ 85 chars`; `3–4` bullets @ `≤ 180 chars` each; Bottom strip `≤ 100 chars`. | `1` Org Logo + `1–4` Proof Photos/Screenshots (with optional captions). |
| `04_PROJECT_EXPERIENCE` | **Project Experience** | `0..N` | Left Primary sidebar (`PROJECT EXPERIENCE`) holding 1–2 featured screenshots + tinted bottom highlight box; Right area: Role/Project/Org/Dates, optional 4-Card KPI Strip, `3–4` bullets, bottom diagram or 2-photo strip. | Contributor Role, Project Name, Context/Timeline, `3–4` bullets. | 4-Card KPI Strip (`Value + Label`), Sanitized Architecture Diagram, Captioned photo slots. | Project Title `≤ 55 chars`; KPI `≤ 12 chars` value + `≤ 20 chars` label; `3–4` bullets @ `≤ 170 chars` each. | `2–4` Project Screenshots / Diagrams (`16:9` or `4:3` recommended) + `0–1` Org/Event Logo. |
| `05_ORG_EXPERIENCE_MULTI` | **Organization (Multi-Role Card)** | `0..N` | Azhar style: Left `"ORGANIZATION EXPERIENCE"` header + 3–5 photo collage; Right large rounded-corner Primary card holding `2–3` stacked org entries with white circular/square logo badges. | `2–3` Entries (Role, Organization, Dates). | Org logos, brief 1-line summary per entry. | `≤ 45 chars` role; `≤ 60 chars` org name; `≤ 35 chars` dates per entry. | `2–3` Org Logos + `3–5` Activity Photos. |
| `06_ORG_EXPERIENCE_DEEPDIVE` | **Organization (Deep-Dive)** | `0..N` | Ahmad style: Left `"ORGANIZATION EXPERIENCE"` header + 2×2 poster/certificate/photo collage; Right large rounded Primary card with top white logo pill, Accent role title, and `3` impact bullets. | Role Title, Organization, Dates, `3` impact bullets. | Organization Logo. | `3` bullets @ `≤ 140 chars` each. | `1` Org Logo + `3–4` Photos/Posters/Certificates. |
| `07_COMMITTEE_EXPERIENCE` | **Committee Experience** | `0..N` | Left `"COMMITTEE EXPERIENCE"` header + 3–5 event/poster collage; Right large rounded Primary card with `2–3` committee roles + event logos. | `2–3` Entries (Committee Role, Event Name, Dates). | Event logos/badges. | Same as `05_ORG_EXPERIENCE_MULTI`. | `2–3` Event Logos + `3–5` Event/Poster Photos. |
| `08_OTHERS_EXPERIENCE` | **Others / Community / Venture** | `0..N` | Top-right rounded Primary badge (`OTHERS EXPERIENCE`); Top-left Org Logo + Role + Entity + Dates + 1 cohesive narrative paragraph; Bottom/Right 4–6 photo collage + optional theme pill strip. | Role/Title, Entity/Program, Dates, Narrative Paragraph (`50–85` words). | Entity Logo, Bottom 3-tag theme pill strip. | Narrative Paragraph `≤ 450 chars` (~60–80 words); Theme strip `≤ 90 chars`. | `0–1` Entity Logo + `4–6` Collage Photos. |
| `09_HONORS_CERTIFICATIONS` | **Honors & Certifications** | `0..1` | Top-right Primary block (`HONORS & CERTIFICATIONS`); Top-left Title + Subtitle; Middle 3-column framed visual showcase cards with Primary/Accent caption bars; Bottom 2-column categorized honor cards. | `≥ 1` Category list of `3–5` honors/certs. | 3-Column Visual Certificate/Milestone Showcase. | Showcase caption `≤ 38 chars`; Bullet item `≤ 95 chars` (`3–4` items per column). | `3` Certificate / Graduation / Award Images. |
| `10_CLOSING_CTA` | **Closing CTA** | `1` (Required) | Left dual rounded bars (Primary + Accent/Primary), bold `"LET'S COLLABORATE"` headline, optional tailored 2-line pitch, framed contact card (clickable links), right-side transparent portrait cutout. | Headline, Tailored Closing Pitch (optional), Clickable Contact Links, Portrait Image. | Custom CTA Headline (default: `LET'S COLLABORATE`). | Closing Pitch `≤ 180 chars` (2 lines); `3–4` contact rows. | `1` Portrait Cutout (reused from Cover Hero by default). |

---

## 6. Theme & Brand Color Engine Specification

### 6.1 4-Token Color Architecture
Rather than hardcoding one color, every theme resolves to **4 semantic design tokens** plus fixed neutral canvas colors (`Canvas #F8FAFC` / `#FFFFFF`, `Body Ink #1E293B`, `Muted Ink #475569`):

1. **`Primary`** — Dominates section header blocks, name banner, rounded org cards, primary frame bars, and H1 titles (e.g., `#004AAD` or `#005A4E`).
2. **`Accent`** — Highlights secondary bars, underlines, KPI badge emphasis, right-column honor cards, and category markers (e.g., `#F5A623` or `#004AAD` in monochrome-blue mode).
3. **`Surface Tint`** — Soft 8–12% tinted background for Context/KPI banners, Contact box, Bottom Tech strips, and Portrait Halo (auto-derived from `Primary` if omitted, e.g., `#E6F4F1`).
4. **`Accent Surface`** — Soft warm/neutral tint for secondary callout boxes and right-column honor containers (auto-derived from `Accent` if omitted, e.g., `#FEF7E6`).

### 6.2 Built-in Curated Presets

| Preset Name | Primary | Accent | Surface Tint | Best For |
| :--- | :--- | :--- | :--- | :--- |
| **Emerald & Gold** *(Ahmad / BSI Style)* | `#005A4E` | `#EAA221` | `#E7F3F1` | Islamic/Corporate Banking, Fintech, Consulting, Executive Programs |
| **Royal Infrastructure Blue** *(Azhar Style)* | `#004AAD` | `#004AAD` | `#EAF1FB` | Civil/Transportation Engineering, Infrastructure, BUMN, Operations |
| **Deep Navy & Cyan** | `#0F294A` | `#0EA5E9` | `#EBF5FF` | Cloud, Data Engineering, Enterprise Tech, Aviation/Telecom |
| **Slate Charcoal & Coral** | `#1E293B` | `#F97316` | `#F1F5F9` | Product Management, Startups, Fullstack/Frontend Engineering |
| **Crimson & Warm Gold** | `#881337` | `#D97706` | `#FDF2F4` | FMCG, Commercial MT, Marketing, Retail Leadership |
| **Forest & Sage Minimal** | `#14532D` | `#65A30D` | `#ECFDF5` | Sustainability, ESG, Supply Chain, Agribusiness |

### 6.3 Custom Hex & Target-Company Brand Matching
- Users may enter custom `Primary` and `Accent` hex codes (e.g., matching Mandiri `#003D79` + `#FFB700`, Telkom `#E11D48` + `#1E293B`, BCA `#005BAA` + `#F59E0B`).
- *(Phase 3)* Optional **Brand Extractor**: Upload target company logo or URL → extracts dominant + accent hexes and previews them against Slide 1 and Slide 3.

### 6.4 WCAG AA Contrast Guardrail
- The generator computes relative luminance ($L$) for `Primary` and `Accent` fills.
- Text placed inside `Primary` or `Accent` containers automatically selects `#FFFFFF` or `#0F172A` to enforce **$\ge 4.5:1$ contrast ratio**.
- If a user picks a pastel/neon `Primary` that fails contrast against both white and dark ink on canvas headlines, the validator flags a **Theme Contrast Warning** and suggests the nearest compliant shade.

### 6.5 Typography Pairings (100% Google Slides Native Fonts)
All fonts must exist natively in Google Slides so slides render identically across devices without font substitution:
- **Modern Corporate (Default)**: `Plus Jakarta Sans` (Headings) + `Inter` (Body)
- **Clean Geometric**: `Poppins` (Headings) + `DM Sans` (Body)
- **Executive Classic**: `Montserrat` (Headings) + `Open Sans` (Body)

---

## 7. Visual Assets, Photo Collage & NDA Sanitization Pipeline *(Critical Additions)*

Building the text layout is only 50% of the visual quality in Azhar's and Ahmad's portfolios. The other 50% is **clean portraits, uncluttered collages, and sanitized screenshots**.

### 7.1 Portrait Cutout Pipeline
- **Ideal Input**: Transparent PNG torso-up formal/smart-casual portrait (`≥ 1000 px` height).
- **Fallback Mode**: If the user uploads a regular rectangular photo with a solid/cluttered background in Phase 1, the generator automatically applies a **Clean Circular/Rounded Mask with Theme Halo Border** (instead of pasting an ugly rectangular box over the hero layout).
- *(Phase 3)* Integrated 1-click AI Background Removal inside the web app.

### 7.2 Adaptive Photo Collage Engine
Users will upload different numbers and orientations of photos (portrait phone shots vs. landscape dashboard screenshots). Hardcoding fixed boxes breaks aspect ratios. The generator solves this with **Deterministic Grid Templates per Slot Count**:
- **1 Image**: Single large framed card (`16:9` or `4:3` centered in asset zone) with optional caption pill.
- **2 Images**: Side-by-side (`50/50`) if both portrait/square, OR Stacked Top/Bottom if both wide landscape.
- **3 Images**: `1` Hero Top/Left (`60%`) + `2` Secondary Tiles (`40%`).
- **4 Images**: `2×2` uniform grid (or `1` wide banner + `3` square/portrait thumbnails).
- **5–6 Images** (`08_OTHERS_EXPERIENCE` / `05_ORG`): Mosaic grid balancing wide and tall frames with consistent `6–8 pt` gutters and uniform `1 pt` subtle slate border (`#CBD5E1`) + subtle rounded corners (`4–8 pt`).
- **Aspect-Ratio Protection**: Images are always scaled with **"Fit/Cover Center-Crop"**—never stretched non-proportionally.

### 7.3 NDA & Privacy Sanitization Workflow
Inspired by Ahmad's portfolio (blurred customer/pricing rows in AppelHouse Odoo screenshot; custom sanitized DigiPOS architecture diagram):
- **Mandatory Doc Checklist per Screenshot**: Every Work/Project asset row requires an `NDA / PII Safe?` confirmation (`[YES - Public/Sanitized]`, `[YES - Blurred PII]`, `[NO - Needs Redaction]`).
- **Blocker Rule**: If any included asset is marked `[NO - Needs Redaction]`, slide generation warns/blocks until resolved.
- **Sanitized Diagram Helper *(Phase 3)***: Allow users to write a simple Mermaid/structured block flow in the Google Doc (`Client → API Gateway → Core Svc → DB`) and render a clean themed high-DPI `(SANITIZED)` architecture PNG automatically—replacing confidential internal screenshots.

---

## 8. Pre-Generation "Grinding" Validator & AI Coach

### 8.1 Deterministic Content Linter ("Audit Draft")
Runs synchronously on the Google Doc before slide generation and produces an **Audit Report**:

| Check Category | Rule / Heuristic | Severity |
| :--- | :--- | :--- |
| **Completeness** | Required Cover, Profile, and Closing sections populated; at least 1 Experience/Project marked `INCLUDE: YES`. | **Blocker** |
| **Character Budget Overflow** | Any field exceeds its archetype budget (e.g., bullet `> 190 chars` or `> 4` bullets per slide). Suggests split or trim. | **Warning** |
| **Asset Readiness** | Missing Cover Portrait; broken Drive link/image; `[NO - Needs Redaction]` NDA flag; low-res image `< 600 px` wide. | **Blocker / Warning** |
| **Impact & Metrics Check** | Flags bullets that lack numbers/metrics or start with passive phrasing (`"Responsible for..."`, `"Helped with..."`). | **Coaching Tip** |
| **Grammar, Typos & Tense** | Spellcheck + consistency check (current roles in present/active or consistent past, ended roles in past tense; flags `"PORTOFOLIO"`, `"COMMITE"`, `"LECTURE"`). | **Warning** |
| **Theme Contrast** | Validates `Primary` and `Accent` hex format and WCAG `≥ 4.5:1` contrast. | **Blocker** |
| **Link Integrity** | Verifies email format, `https://linkedin.com/in/...`, WhatsApp `wa.me/62...` or valid phone format. | **Warning** |

### 8.2 Optional AI "Grinding" Coach *(Phase 2/3 — Gemini API)*
- **Bullet Sharpener**: Rewrites rough user notes into concise STAR bullets within the exact `160–180 char` budget.
- **KPI Extractor**: Scans a project description and proposes a 4-card KPI strip (like `409% ROI | 15.06% IRR | Year 4/6 BEP | 5.13 Yrs`).
- **Target JD Alignment**: Accepts a pasted Job Description and scores/rewrites Bio Paragraph 2, Focus Fields order, and Closing Pitch to match target competencies.

---

## 9. Google Docs → Google Slides Schema & Sync Specification

### 9.1 Structured Doc Grammar
To make the Google Doc both **human-friendly to write** and **100% parseable** without fragile regex hacks:
- **Section Delimiters**: Standard `H1` / `H2` headings with machine-readable bracket tags, e.g.:
  - `# [CONFIG]`
  - `# [COVER_HERO]`
  - `# [PROFILE_OVERVIEW]`
  - `## [WORK_EXPERIENCE] — Role @ Company`
  - `## [PROJECT_EXPERIENCE] — Project Name`
  - `## [ORG_EXPERIENCE]`
  - `## [COMMITTEE_EXPERIENCE]`
  - `## [OTHERS_EXPERIENCE] — Role / Venture`
  - `## [HONORS_CERTIFICATIONS]`
  - `# [CLOSING_CTA]`
- **Metadata & Assets via Native Google Doc Tables**: Key-value pairs (`Include?`, `Target Company`, `Primary Hex`, `Role Title`, `Dates`, `KPI Card 1–4`, `Image | Caption | Orientation | NDA Safe?`) live inside 2-column or 4-column Google Doc tables so users cannot accidentally break indentation or YAML syntax.
- **Narrative & Bullets**: Standard Google Docs paragraphs and bulleted lists under subheadings (`### Bullets`, `### Narrative`).

### 9.2 Slide Deck Naming, Versioning & Non-Destructive Sync
- **Output Naming**: `Portfolio_<FullName>_<TargetSlug>_v<N>` stored in the user's chosen Google Drive folder.
- **Speaker Notes Traceability**: Each generated slide stores its source Doc block ID in Slide Speaker Notes (e.g., `SRC_ID: work_01_klairvo`).
- **Regeneration Modes**:
  1. **Create New Version (Default, Safe)**: Always creates `v(N+1)` so manual edits in `vN` are never lost.
  2. **Update Text & Theme Only *(Phase 2)***: Updates tagged text shapes and theme colors in-place while preserving manual photo placements/crops.

### 9.3 Hyperlinks & Portal-Safe PDF Export
- **Clickable Elements**: Email (`mailto:`), LinkedIn (`https://...`), WhatsApp (`https://wa.me/...`), GitHub/Live Demo links on Project slides are created as native Google Slides text/shape hyperlinks, preserved on PDF export.
- **PDF Size Optimization** *(Addressing the 8.7 MB bloat observed in Ahmad's reference PDF)*:
  - Google Slides native PDF export embeds high-DPI PNG/JPEG streams unoptimized, easily exceeding 2 MB / 5 MB ATS & banking portal caps.
  - **Pre-Insertion Image Resizing**: Before inserting uploaded/pasted photos into Google Slides, the generator downscales images to target slot pixel dimensions (`max 1200 px` wide for hero visuals, `max 800 px` for collage tiles) at JPEG quality `82–85%` (keeping PNG only for transparent portraits and crisp diagrams).
  - **Target Output Sizes**: `Portal-Safe ≤ 2 MB` (target), `Standard ≤ 5 MB`, `High-Res Print (uncompressed)`.

---

## 10. Feature Prioritization & Phased Roadmap

### Phase 1 — MVP: Zero-Infrastructure Google Workspace Script (2–3 Weeks)
*Goal: Validate the workflow end-to-end directly inside Google Docs & Google Slides with zero external hosting.*
- **Must Have (P0)**:
  - Master Google Doc Portfolio Draft Template (copyable by anyone).
  - Bound Google Apps Script (`Portfolio Generator` custom menu inside Google Docs):
    - `1. Audit Draft (Quality Gate)` — checks required fields, char budgets, NDA flags, hex validity, and typos.
    - `2. Configure Theme & Target` — modal/table reader supporting the 6 Theme Presets + Custom Primary/Accent Hex + Font Pairing + `Skill-Chip` vs `Logo Grid`.
    - `3. Generate Google Slides` — parses `[INCLUDE: YES]` sections and builds all 10 slide archetypes via Google Slides API (`SlidesApp` / Advanced Slides Service).
    - `4. Export Optimized PDF` — pre-scales inserted Drive images and exports downloadable PDF link.

### Phase 2 — V1.5 Smart Polish & Multi-Target Tailoring (3–4 Weeks)
- **Should Have (P1)**:
  - Adaptive Aspect-Ratio Photo Collage Engine (1-up to 6-up smart layouts).
  - WCAG AA Contrast Auto-Adjuster + live color preview sidebar.
  - Multi-Target Profile Switcher (save presets like `BSI_ITDP`, `Engineering_General`, `Product_MT` inside `[CONFIG]`).
  - Non-destructive "Sync Text & Theme Only" mode using Slide Speaker Notes IDs.

### Phase 3 — V2 Full Web Companion / Workspace Add-on (4–6 Weeks)
- **Could Have (P2)**:
  - **Gemini AI "Grinding" Coach**: Interactive STAR bullet rewriter, KPI extractor, and JD-to-Portfolio gap analyzer.
  - **1-Click Portrait Background Remover** (transparent cutout generator).
  - **Target Brand Color Extractor** from company logo upload.
  - **Sanitized Architecture Diagram Generator** (Mermaid/JSON → themed high-DPI PNG).
  - **Single-Source-of-Truth Sync**: Generate/update a matching 1–2 page ATS CV or LinkedIn summary from the exact same Master Doc.

---

## 11. Technical Architecture Comparison

| Option | How It Works | Pros | Cons | Recommendation |
| :--- | :--- | :--- | :--- | :--- |
| **A. Google Docs Bound Apps Script** | Template Doc contains an embedded Apps Script (`Extensions → Portfolio Generator`) using `DocumentApp` + `SlidesApp` + Drive API. | Zero server cost; works inside user's Google account; trivial to share (`Make a Copy`); native OAuth. | 6-min execution limit; limited image manipulation (no native bg removal); Apps Script UI is basic. | **Recommended for Phase 1 MVP** |
| **B. Standalone Web App (Next.js + Google APIs + Gemini)** | Web wizard connects via Google OAuth to user's Docs/Drive/Slides, runs AI coaching, crops/compresses images with Sharp/Canvas, calls Slides REST API. | Rich UI preview, fast image compression/bg-removal, Gemini streaming coach, easy PDF `<2 MB` compression. | Requires hosting, OAuth app verification with Google, and API cost management. | **Recommended for Phase 2/3** |
| **C. Google Workspace Marketplace Add-on** | Published Docs/Slides sidebar add-on backed by Cloud Functions / Cloud Run. | Appears inside Google Docs without copying scripts; scalable backend. | Slowest review/approval cycle with Google Workspace Marketplace. | **Post-V2 Distribution** |

---

## 12. Success Metrics (KPIs)

| Metric | Target | Measurement Method |
| :--- | :--- | :--- |
| **Draft-to-Deck Time** | `< 45 minutes` from blank template copy to polished first deck (down from 6–12 hours manual). | User onboarding survey & timestamp delta (`Doc Created` → `Slides Generated`). |
| **Quality Gate Pass Rate** | `100%` of generated decks pass blocker checks (0 missing portraits, 0 unredacted NDA flags, 0 text overflows). | Validator logs prior to generation. |
| **Manual Post-Generation Edits** | `≤ 15%` of slides require manual layout adjustment after generation. | User feedback / edit telemetry. |
| **Portal-Safe PDF Compliance** | `≥ 95%` of exported PDFs under `2.5 MB` (and `100%` under `5.0 MB`) with clickable links intact. | Output file size & link audit. |
| **Template Adoption / Reuse** | `≥ 2` tailored decks generated per active user (e.g., adapting 1 Master Doc to multiple companies). | Deck generation count per Master Doc. |

---

## 13. Risks, Edge Cases & Mitigations

| Risk / Edge Case | Impact | Mitigation |
| :--- | :--- | :--- |
| **Users paste huge 8–15 MB camera photos directly into Docs** | Slow generation, Slides API payload errors, bloated `> 8 MB` PDFs. | Downscale & re-encode images to slot resolution (`max 1200 px`) before `Slides.createImage`. |
| **Long project/work titles or 6+ bullets break slide bounds** | Text overlaps photos or clips off canvas. | Hard validator warning in Phase 2 + automatic font-size step-down (`13 pt → 11.5 pt`) or auto-split across 2 slides. |
| **User has only a non-cutout headshot (busy background)** | Rectangular photo ruins Slide 1 & Slide 10 aesthetic. | Auto-apply circular/pill mask + themed halo ring as graceful fallback. |
| **Non-uniform number of tools (e.g., 5 tools vs. 20 tools)** | Awkward whitespace on Slide 2 (`02_PROFILE_OVERVIEW`). | Dynamic grid sizing (`2×3`, `3×4`, or `4×5` Skill-Chip layout) based on tool count. |
| **Missing Google Slides custom font on viewer's machine** | Text reflows when viewed outside Google Slides. | Restrict font list exclusively to Google Workspace standard web fonts (`Plus Jakarta Sans`, `Inter`, `Poppins`, `Montserrat`). |

---

## 14. Open Decisions for Final Sign-Off

1. **MVP Distribution Channel**: Start as a shareable **Google Docs Template + Apps Script** (fastest for friends/community to duplicate today) or a **Web App** that reads a user's Google Doc URL?
2. **Skill-Chip Mode vs. Logo Grid Default**: Make Ahmad's **Structured Skill-Chip Cards** the default (zero broken logos, cleaner typography) with Azhar's **Software Logo Grid** as an optional toggle?
3. **Bilingual Support Scope**: Ship English-only section headers (`WORK EXPERIENCE`, `PROJECT EXPERIENCE`) in MVP, or include a `EN / ID` dictionary toggle from Day 1?
4. **PDF Export Target**: Enforce `≤ 2 MB` (strictest Indonesian banking/BUMN portal limit) vs. `≤ 5 MB` as the default export preset?
