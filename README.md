# CareLine Phase 1 — Research & Core Booking Flow (v1.0)

UX research, service structure, and mid-fidelity booking prototype for **Niramaya Diagnostics Private Limited, Jaipur** (LogicVeda Technologies internship engagement, Release v1.0).

## Project Overview

Niramaya Diagnostics operates one central lab, 11 collection centres, and a 34-phlebotomist home-collection service handling ~1,900 customers per day (~650 home visits). Roughly one in six home visits fails due to customers not being home, having eaten before a fasting test, unlocatable addresses, or visiting a centre instead.

**Core Client Question (BRD Section 4):**
> What would reduce failed home visits, and what does a fasting customer need to know and when?

**Scope (Release v1.0):**
- **Included:** Customer and front-desk research, 4-week register analysis, 2 personas, journey map, sitemap and task flows (book, reschedule, cancel, arrive + error paths), mobile booking wireframes, desktop coordinator day list, clickable prototype, 5-user usability testing, and Findings Report.
- **Out of scope:** Report delivery, online payments, phlebotomist route planning, and final visual/brand design (deferred to Release 2.0).

## Progress Tracker (As of December 18, 2026)

| Phase | Dates | Status | Completed & Pending Items |
| :--- | :--- | :--- | :--- |
| **Week 1: Read Brief & Set Up** | Dec 5 – Dec 11 | Completed | Reviewed Project Brief, Niramaya BRD v1.0 (`LV/DEL/BRD/2026-142`), paper forms (`ND_collection_formats.pdf`), and 4-week register; submitted Day 3 Open Points list; set up Figma, FigJam, and research repository; drafted Research Plan, screener, and interview guides. |
| **Week 2: Interviews & Register Study** | Dec 12 – Dec 18 | In Progress | Completed initial 16,195-row register breakdown; documented anonymized interview notes for `R01`, `R02`, `P01`, `P02`, and `P03`. Remaining: finalize `P04` (ensuring two 60+ and two under-60 customers), verify all consent records (`consent-*.pdf`), and finalize reproducible register tables. |
| **Week 3: Synthesis, Structure & Wireframes** | Dec 19 – Dec 25 | Upcoming | Build 2 evidence-backed personas, journey map, sitemap, task flows (including error states), respond to client Change Request (within 2 working days), and draft mobile + coordinator day-list wireframes. |
| **Week 4: Usability Test & Submission** | Dec 26 – Jan 5 | Upcoming | Build clickable prototype, test with 5 non-interviewed participants (`U01–U05`) on 4 tasks, log 3+ before/after design changes, write Findings Report (≤ 10 pages), record walkthrough video (≤ 8 min), and submit Release v1.0. |

## Completed Work Summary (Weeks 1–2)

### 1. Discovery & Requirements
- **Client BRD Audit:** Reviewed `Niramaya-BRD-v1.0.pdf` and logged Day 3 Open Points (`docs/open-points.md`) covering arrival-time precision, cancellation/reschedule cut-offs, test selection, centre fasting priority, failed-visit fees, and early `REACHED` timestamps.
- **Paper Forms Review:** Audited `ND_collection_formats.pdf` (Home Collection Slip and WhatsApp Phlebotomist's Day List, noting ~1 in 5 entries list `"ask on phone"` for address).

### 2. Collection Register Baseline (`ND_COLLECTION_REGISTER_19OCT_15NOV.csv`)
Initial counts verified across **16,195 rows** (Oct 19 – Nov 15):
- **Booking channels:** Phone (`9,432`), WhatsApp (`5,617`), Walk-in (`1,146`).
- **Top test categories:** Fasting (`7,481`), Non-Fasting (`4,846`), Diabetes Package (`1,581`), Full Body Package (`1,272`), Thyroid (`1,015`).
- **Key recorded failure & drop-off statuses (raw labels before normalization):** `NO SHOW` (`1,005`), `NOT AT HOME` (`566`), `HAD EATEN` (`560`), `CANCELLED` (`527`), `ADDRESS NOT FOUND` (`383`), `WENT TO CENTRE` (`216`), plus blank/abbreviated entries (`NS`, `CXL`, `CANCEL`, `DID NOT COME`).

### 3. Research Artifacts & Coded Interview Notes

| Code | Group | Interviewer | Date | Audio Recorded | File |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `R01` | Reception / front-desk staff (Lab technician / front desk) | Akhilan | 17-12-2026 | Yes | `notes-R01.md.pdf` |
| `R02` | Reception / front-desk staff | K Varshita | 17-12-2026 | No | `notes-R02.md.pdf` |
| `P01` | Customer | Akhilan | 18-12-2026 | Yes | `notes-P01.md.pdf` |
| `P02` | Customer — Under 60 (18+) | Akhilan | 18-12-2026 | Yes | `notes-P02.md.pdf` |
| `P03` | Customer | Akhilan | 18-12-2026 | Yes | `notes-P03.md.pdf` |
| `P04` | Customer | K Varshitha | 17-12-2026 | Yes |`notes-P04.md.pdf` |

Additional guides prepared:
- `CareLine_Customer_Interview_Workbook_P01_P04.pdf` (16-question printable Research Plan workbook)
- `Patient_Top_6_Questions_and_Answers.pdf` (6-question customer reference sheet)
- `Receptionist_Top_6_Questions_and_Answers.pdf` (6-question receptionist reference sheet)

## Repository Structure

```text
.
├── README.md
├── docs/
│   ├── open-points.md
│   └── research-plan/
├── research/
│   ├── consent/                 # Anonymized consent records (consent-P01.pdf, etc.)
│   ├── interview-notes/         # Coded notes (notes-P01.md.pdf .. notes-R02.md.pdf)
│   └── register-analysis/       # Reproducible counts from the 16,195-row CSV
└── deliverables/                # Synthesis, flows, prototype links, test results, report
```

## Tools & Links

- **Design & Prototype:** Figma *(add shared link)*
- **Synthesis Board:** FigJam *(add shared link)*
- **Research Repository:** Google Docs / Notion *(add shared link)*
- **Recruitment Screener:** Google Forms *(add shared link)*
- **Client Contact:** Ms. Shalini Rathore (COO, Niramaya Diagnostics) via Team Workspace

## Privacy, Evidence & Accessibility Standards (BRD Annexure A)

- **Zero PII in Repository:** No real customer or participant names, phone numbers, home addresses, workplace names, or health details appear in any file, screenshot, or prototype. The name-to-code key (`P01–P04`, `R01–R02`, `U01–U05`) is stored privately outside this repository.
- **Traceable Evidence:** Every persona trait, journey pain point, and before/after design change traces back to a coded interview observation (`P01-01`, `R01-01`, etc.) or a reproducible register figure.
- **Separate Test Pool:** Usability test participants (`U01–U05`) must be different individuals from interviewees (`P01–P04`, `R01–R02`).
- **Accessibility:** Minimum 4.5:1 contrast, ≥ 44pt touch targets, no information conveyed by colour alone, one-handed small-phone usability, and clear Hindi/English readability for 60+ users.
- ## Figma Link
- https://www.figma.com/design/57edMxvEr0RCwhTXRgXyby/CareLine-Phase-1-v1.0?node-id=7-2&t=NgeK2aKWlWLknLfy-1

# CareLine Phase 1 v1.0 – Usability Design Changes

[Figma: Change Log page](https://www.figma.com/design/57edMxvEr0RCwhTXRgXyby/CareLine-Phase-1-v1.0?node-id=7-3)

| # | Screen | Change | Test evidence |
|---|---|---|---|
| 1 | 05 Review & Fasting | Fasting instructions moved into a high-contrast box with the stop-eating time (09:00 PM) and a required checkbox | https://www.figma.com/design/57edMxvEr0RCwhTXRgXyby/CareLine-Phase-1-v1.0?node-id=86-6&t=XIeoXr0cPKyYRN4s-1 |
| 2 | 04 Address & Landmark | Single address box split into house/floor, area, required landmark, gate note and map pin | https://www.figma.com/design/57edMxvEr0RCwhTXRgXyby/CareLine-Phase-1-v1.0?node-id=86-59&t=XIeoXr0cPKyYRN4s-1 |
| 3 | 07 Morning Arrival | Added three-step status bar, narrower arrival window, delay alert and 5-minute wait / 2-call note | https://www.figma.com/design/57edMxvEr0RCwhTXRgXyby/CareLine-Phase-1-v1.0?node-id=86-111&t=XIeoXr0cPKyYRN4s-1 |
