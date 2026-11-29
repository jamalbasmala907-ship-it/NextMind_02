<div align="center">

<img src="figures/fuelandgo_logo.png" alt="Fuel&Go Logo" width="150" />

# Fuel&Go — Preliminary Design Report

### *Unified Smart Fueling & EV Charging Platform — Assignment 02 Engineering Report*

**Business Context · System Architecture · Integration Boundaries · Safety Controls · Verification Plan**

<p>
  <img src="https://img.shields.io/badge/Course-Generative%20AI%20(875523402)-1D5B63?style=for-the-badge" alt="Course: Generative AI 875523402" />
  <img src="https://img.shields.io/badge/Institution-Bar--Ilan%20University-403011?style=for-the-badge" alt="Institution: Bar-Ilan University" />
  <img src="https://img.shields.io/badge/Team-NextMind-626C3B?style=for-the-badge" alt="Team: NextMind" />
</p>
<p>
  <img src="https://img.shields.io/badge/Authors-Basmala%20Jamal%20%26%20Maria%20Mnasra-B57614?style=flat-square" alt="Authors: Basmala Jamal & Maria Mnasra" />
  <img src="https://img.shields.io/badge/Build-LuaLaTeX%20%2B%20Biber%20(IEEE)-1D5B63?style=flat-square" alt="Build: LuaLaTeX + Biber" />
  <img src="https://img.shields.io/badge/Report-25%20Pages%20Exact%20(main.pdf)-626C3B?style=flat-square" alt="Report: 25 Pages Exact" />
  <img src="https://img.shields.io/badge/Independent%20QA-PASS%20(15%2F15%20Closed%2C%200%20Open)-2E7D32?style=flat-square" alt="Independent QA: PASS" />
  <img src="https://img.shields.io/badge/Status-Working%20v1.0%20%7C%20Partner%20Review%20Pending-C67D1A?style=flat-square" alt="Status: Working v1.0 | Partner Review Pending" />
</p>

<p>
  <a href="#-executive-overview">Executive Overview</a> &nbsp;•&nbsp;
  <a href="#-visual-showcase--report-previews">Visual Showcase</a> &nbsp;•&nbsp;
  <a href="#-repository-architecture">Repository Architecture</a> &nbsp;•&nbsp;
  <a href="#-deliverables--ownership-matrix">Ownership Matrix</a> &nbsp;•&nbsp;
  <a href="#-build--reproduction-instructions">Build &amp; Reproduce</a> &nbsp;•&nbsp;
  <a href="#-multi-agent-workflow--quality-assurance-summary">Multi-Agent QA</a> &nbsp;•&nbsp;
  <a href="#-project-status-completed-vs-in-progress">Project Status</a>
</p>

</div>

---

## 🎯 Executive Overview

**Fuel&Go** is a conceptual, driver-first mobile platform engineered by **Team NextMind** (**Basmala Jamal** & **Maria Mnasra**) to unify **internal-combustion (ICE) liquid fueling** and **electric vehicle (EV) charging** inside a single cross-operator workflow:

> **Discover Station / Charger → Verify Bay (QR/NFC + Geofence) → Pre-Authorize & Remote Unlock → Monitor Live Telemetry (Liters / kWh / kW / SoC) → Tokenized Contactless Settlement & Digital Receipt**

This repository contains the working, reproducible **Assignment 02** LaTeX engineering report (`main.tex` → [`main.pdf`](main.pdf)), built with our custom WCAG 2.2 AA–hardened document class ([`nextmind-pdr.cls`](nextmind-pdr.cls) `v0.3.3`), verified IEEE bibliography ([`bib/references.bib`](bib/references.bib)), reproducible Python vector plotting pipeline ([`scripts/generate_figures.py`](scripts/generate_figures.py)), TikZ vector system diagrams (`figures/`), multi-agent role skill definitions (`agents/` & `.agents/skills/`), verbatim prompt archive (`prompts/`), and independent Red-Team / defect-remediation evidence (`qa/`).

### Key Deliverable Snapshot (Verified on Disk)

| Metric | Verified Value | Source Artifact |
| :--- | :--- | :--- |
| **Compiled Report** | **Exactly 25 English pages** (`838,144 bytes`), 0 LaTeX/Biber errors, max overfull `\hbox` `1.60pt` | [`main.pdf`](main.pdf), [`qa/redteam/redteam_audit_main.md`](qa/redteam/redteam_audit_main.md) |
| **Report Structure** | 3 Front Matter pages + 9 Modular Body Chapters + IEEE References + 2 Appendices | [`main.tex`](main.tex), [`front/`](front/), [`sections/`](sections/), [`back/`](back/) |
| **Core Scope** | Unified ICE Fueling & EV Charging (`FR-01`–`FR-06b`, `NFR-01a`–`NFR-07b`) | [`PRD.md`](PRD.md), [`sections/sec03_requirements.tex`](sections/sec03_requirements.tex) |
| **Verified Bibliography** | **27 / 27 IEEE references** (including Hebrew-titled Israeli competitor sources `[13]`–`[15]`, 0 missing glyphs) | [`bib/references.bib`](bib/references.bib) |
| **Visuals & Diagrams** | **2 reproducible Python vector plots** + **6 TikZ vector architecture/flow diagrams** + cover art | [`scripts/plots/`](scripts/plots/), [`figures/`](figures/) |
| **Independent QA** | **15 / 15 defects logged & closed (`0` open)** with 5-part Fixer/Detector incident records | [`qa/DEFECTS.md`](qa/DEFECTS.md), [`qa/incidents/`](qa/incidents/) |
| **Prompt Provenance** | **21 verbatim prompts preserved** (`001`–`019` + `prompt_01`/`prompt_02`) & shared [Gemini Planning & PRD Chat — Fuel&Go EX02](https://share.gemini.google/P61gh6SxKx7S) | [`prompts/README.md`](prompts/README.md) |

> **Epistemic Boundary Notice:** The Fuel&Go platform specified in `main.pdf` is a **Conceptual System Design**. No production software deployment, commercial operator agreements, or empirical field measurements are claimed. Every quantitative figure and target adheres to an explicit 4-category data provenance standard: `[Sourced Measurement]`, `[Calculation]`, `[Assumption]`, and `[Illustrative / Simulated Data]`.

---

## 🖼️ Visual Showcase & Report Previews

All previews below were rendered directly from the compiled 25-page [`main.pdf`](main.pdf) and the reproducible vector PDFs in [`figures/`](figures/) using `pdftoppm` and verified visually on disk.

### 1. Cover Page & Executive Summary (`main.pdf`, Pages 1–2)

<table>
  <tr>
    <td align="center" width="50%">
      <img src="docs/previews/report_p01_cover.png" alt="Fuel&Go Report Cover Page (Page 1)" width="100%" /><br />
      <sub><b>Page 1 — Cover Page</b> (<code>front/cover.tex</code> &amp; <code>figures/cover_illustration.tex</code>): Fuel&amp;Go brand palette, vector dual-energy forecourt illustration, and Team NextMind governance card.</sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/previews/report_p02_exec_summary.png" alt="Document Control and Executive Summary (Page 2)" width="100%" /><br />
      <sub><b>Page 2 — Document Control &amp; Executive Summary</b> (<code>front/executive_summary.tex</code>): Core scope, four-interface integration summary, residual risks, and decision-maker vs. evaluator framing.</sub>
    </td>
  </tr>
</table>

### 2. Reproducible Python Vector Charts (`scripts/generate_figures.py` → `figures/*.pdf`)

<table>
  <tr>
    <td align="center" width="50%">
      <img src="docs/previews/fig2_1_market_context.png" alt="Figure 1: Global EV Sales Momentum and Regional Public Charging Density" width="100%" /><br />
      <sub><b>Figure 1 — EV Market Context</b> (<code>scripts/plots/fig2_1_market_context.py</code> → <code>figures/fig2_1_market_context.pdf</code>): 2024 global EV sales KPIs &amp; bound-aware China vs. EU public charging density. <i>Provenance: [Sourced Measurement] IEA Global EV Outlook 2025 + [Calculation].</i></sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/previews/fig5_2_telemetry_sizing.png" alt="Figure 6: Telemetry Bandwidth Scaling and Authorization Latency Budget" width="100%" /><br />
      <sub><b>Figure 6 — Telemetry Bandwidth &amp; Latency Budget</b> (<code>scripts/plots/fig5_2_telemetry_sizing.py</code> → <code>figures/fig5_2_telemetry_sizing.pdf</code>): Liquid-fuel vs. EV aggregate telemetry bandwidth (up to 5,000 sessions) &amp; authorization latency breakdown. <i>Provenance: [Calculation] + [Assumption].</i></sub>
    </td>
  </tr>
</table>

### 3. System Architecture, State Machine, Sequence, UX, Safety & Risk Register (`main.pdf`)

<table>
  <tr>
    <td align="center" width="50%">
      <img src="docs/previews/report_p08_use_cases.png" alt="Page 8: Chapter 3 Core Use-Case and Actor Interaction Diagram" width="100%" /><br />
      <sub><b>Page 8 — Core Use-Case &amp; Actor Boundary (Fig. 2)</b> (<code>figures/use_case_diagram.tex</code>): Maps ICE/Hybrid &amp; EV Drivers across <code>FR-01</code>–<code>FR-06b</code> and external Forecourt/POS, EV CPMS, and PSP contexts.</sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/previews/report_p12_session_fsm.png" alt="Page 12: Multi-Layer System Architecture and Unified Session FSM" width="100%" /><br />
      <sub><b>Page 12 — Multi-Layer Architecture (Fig. 3) &amp; Unified Session FSM (Fig. 4)</b> (<code>figures/arch_multilayer.tex</code>, <code>figures/session_fsm.tex</code>): Six-tier architecture, local safety boundary (<code>NFR-06</code>), and idempotent fueling/EV state machine with <code>RECONCILING</code> timeout recovery.</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="docs/previews/report_p15_sequence.png" alt="Page 15: Six-Interface Protocol Matrix and Authorization Sequence Diagram" width="100%" /><br />
      <sub><b>Page 15 — Protocol Matrix (Table 6) &amp; End-to-End Sequence (Fig. 5)</b> (<code>figures/sequence_auth_settlement.tex</code>): Separates proposed Fuel&amp;Go core interfaces (REST/WS, OCPI, IFSF/POS, Tokenized PSP) from external context domains (OCPP, ISO 15118).</sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/previews/report_p17_ux_flow.png" alt="Page 17: Dual-Energy Mobile UX Journey and WCAG 2.2 AA Controls" width="100%" /><br />
      <sub><b>Page 17 — Dual-Energy Mobile UX &amp; Error Guardrails (Fig. 7)</b> (<code>figures/ux_journey_flow.tex</code>): Four-stage driver journey, wrong-fuel/connector lock guardrails, fault-recovery banners, and WCAG 2.2 Level AA contrast targets.</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="docs/previews/report_p19_safety_trust.png" alt="Page 19: Trust Boundaries, PCI DSS Tokenization Scope, and Hardware Safety Isolation" width="100%" /><br />
      <sub><b>Page 19 — Trust Boundaries &amp; Hardware Safety Isolation (Fig. 8)</b> (<code>figures/safety_trust_boundary.tex</code>): Four trust zones (Z1–Z4), PCI DSS v4.0.1 PAN vault isolation, OWASP MASVS/API controls, and autonomous local dispenser/EVSE cutoffs.</sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/previews/report_p22_roadmap_risks.png" alt="Page 22: Product Risk Register and Phased Delivery Roadmap" width="100%" /><br />
      <sub><b>Page 22 — Risk Register (Table 11) &amp; Phased Product Roadmap (Table 12)</b> (<code>sections/sec09_plan_conclusions.tex</code>): Quantified risk scores (<i>R = P × I</i>) and 3-phase delivery roadmap keeping quarantined extensions outside Core MVP.</sub>
    </td>
  </tr>
</table>

---

## 🏗️ Repository Architecture

The directory layout below reflects the exact tracked files and folders on disk (note that chapters reside in `sections/`, agent skills in `agents/*/SKILL.md` and `.agents/skills/*/SKILL.md`, and the external multi-agent utility `agy-multi-agent-mesh/` is strictly excluded via `.gitignore`):

```text
NextMind-ex02/
├── main.tex                              # Master LuaLaTeX + Biber (IEEE) harness (25-page Option A)
├── main.pdf                              # Compiled 25-page Preliminary Design Report (QA PASS)
├── nextmind-pdr.cls                      # Custom LuaLaTeX document class (Working v0.3.3, WCAG AA)
├── PRD.md                                # Product Requirements Document (v1.2.0-draft — Basmala Jamal)
├── PLAN.md                               # Project Execution Plan (v1.1.0 — Maria Mnasra)
├── TODO.md                               # Project Task Board & Open Decisions Register (Maria Mnasra)
├── README.md                             # Project documentation, showcase & build guide (this file)
├── requirements.txt                      # Pinned Python 3.12 plotting dependencies
├── .gitignore                            # Excludes agy-multi-agent-mesh/, .mesh/, secrets, & TeX temp files
│
├── front/                                # Report Front Matter
│   ├── cover.tex                         # Page 1: Vector cover page & Team NextMind governance card
│   └── executive_summary.tex             # Page 2: Document control, executive summary & audience framing
├── sections/                             # Modular Body Chapters (Chapters 1–9)
│   ├── sec01_intro.tex                   # Ch. 1: Introduction, Business Motivation & Scope Boundaries
│   ├── sec02_users_stakeholders.tex      # Ch. 2: Market Context, Business Model, Users & Stakeholders
│   ├── sec03_requirements.tex            # Ch. 3: System Requirements Specification (FR-01–06b, NFR-01a–07b)
│   ├── sec04_architecture.tex            # Ch. 4: Preliminary System Architecture & Weighted Tech Trade-Offs
│   ├── sec05_data_protocols.tex          # Ch. 5: Data Model & Six-Interface External Integration Boundaries
│   ├── sec06_ux_ui.tex                   # Ch. 6: UX/UI Preliminary Flows, Visual Identity & WCAG 2.2 AA
│   ├── sec07_security_safety.tex         # Ch. 7: Security, Physical Safety, Privacy & Compliance
│   ├── sec08_verification_qa.tex         # Ch. 8: Planned Product Verification vs. Actual Report QA
│   └── sec09_plan_conclusions.tex        # Ch. 9: Product Delivery Plan, Risk Register, Roadmap & Conclusions
├── back/
│   └── appendices.tex                    # Appendix A (Reproducibility Guide) & Appendix B (Provenance/Acronyms)
├── bib/
│   └── references.bib                    # 27 verified IEEE bibliography entries (incl. Hebrew competitor sources)
│
├── figures/                              # Vector Diagrams (TikZ), Generated Vector Plots & Brand Logo
│   ├── fuelandgo_logo.png                # Official Fuel&Go droplet/nozzle brand mark
│   ├── cover_illustration.tex            # TikZ dual-energy forecourt cover artwork
│   ├── use_case_diagram.tex              # Fig. 2: Core Use-Case & Actor Interaction Boundary
│   ├── arch_multilayer.tex               # Fig. 3: Six-Tier Multi-Layer System Architecture
│   ├── session_fsm.tex                   # Fig. 4: Unified Fueling & EV Charging Session FSM
│   ├── sequence_auth_settlement.tex      # Fig. 5: Six-Interface Authorization & Settlement Sequence
│   ├── ux_journey_flow.tex               # Fig. 7: Dual-Energy Mobile UX & Error-Prevention Flow
│   ├── safety_trust_boundary.tex         # Fig. 8: Trust Boundaries & Autonomous Hardware Safety Isolation
│   ├── fig2_1_market_context.pdf         # Fig. 1: Reproducible Python vector plot (IEA 2025)
│   └── fig5_2_telemetry_sizing.pdf       # Fig. 6: Reproducible Python vector plot (Telemetry & Latency)
├── scripts/                              # Reproducible Python 3.12 Figure Pipeline
│   ├── generate_figures.py               # Master runner regenerating all Python vector figures
│   └── plots/
│       ├── fig2_1_market_context.py      # Generates figures/fig2_1_market_context.pdf
│       └── fig5_2_telemetry_sizing.py    # Generates figures/fig5_2_telemetry_sizing.pdf
├── data/                                 # Verified Input Datasets & Provenance Index
│   ├── README.md                         # Exact source provenance & charting rules (excludes unverified rows)
│   └── ev_market_summary_verified.csv    # IEA Global EV Outlook 2025 verified metrics
│
├── agents/                               # Multi-Agent Team Definitions & Role Skills
│   ├── team.json                         # 5-role team manifest (master, research, design, detector, fixer)
│   └── {master,research,design,detector,fixer}/{AGY.md,SKILL.md}
├── .agents/skills/                       # Workspace Skill Registry (mirrors role SKILL.md files)
│   └── {master,research,design,detector,fixer}/SKILL.md
├── config/                               # Local agymesh launch & rate-limit configuration
│   ├── setup.json
│   └── rate_limits.json
│
├── qa/                                   # Independent Read-Only QA & Red-Team Evidence
│   ├── DEFECTS.md                        # Human-readable defect register (DEF-001–DEF-015, all CLOSED)
│   ├── defects.json                      # Machine-readable defect register
│   ├── incidents/                        # Mandatory 5-part Fixer + Detector Retest records (INC-DEF-001..015)
│   └── redteam/                          # Independent Red-Team audits (incl. redteam_audit_main.md)
├── docs/                                 # Governance Docs, Research Notes & Rendered PNG Previews
│   ├── REQUIREMENTS_CHECKLIST.md         # Verified Assignment 02 mandates vs. textbook guidelines
│   ├── REPORT_OUTLINE.md                 # Provisional 25-page budget & visual brief
│   ├── RESEARCH_NOTES.md                 # Primary source & standard verification notes
│   ├── GIT_SEPARATION_GUIDE.md           # Isolation policy for external agy-multi-agent-mesh/
│   ├── LAUNCH_COMMANDS.md                # Multi-agent mesh launch & verification reference
│   ├── CHECKPOINT_CH4_6_RECOVERY.md      # Ch. 4–6 verification recovery log
│   └── previews/                         # High-res PNG previews rendered from main.pdf & figures/*.pdf
├── prompts/                              # Verbatim Prompt Archive & Shared Gemini LLM Chat Reference
│   ├── README.md                         # Prompt index & Gemini chat link (https://share.gemini.google/P61gh6SxKx7S)
│   ├── 001-team-setup.txt ... 019-add-gemini-chat-link.txt
│   ├── prompt_01_revise_prd.md           # Basmala Jamal — PRD v1.1.0 revision prompt
│   └── prompt_02_targeted_prd_corrections.md # Basmala Jamal — PRD v1.2.0 correction prompt
├── backups/                              # Preserved Baseline Backups (PRD, PLAN, TODO, README)
└── materials/fuel-and-go/PRD.md          # Historical background PRD (Assignment 01 HTML presentation)
```

---

## 👥 Deliverables & Ownership Matrix

Per the active **Team NextMind Human Work Agreement** (`PRD.md` Sec. 4.1, `PLAN.md` Sec. 3, `TODO.md`), human partners hold ultimate ownership and sign-off authority; AI agents operate strictly under scoped handoff locks and never replace human approval.

| Deliverable / Artifact | Primary Owner | Co-Review / Sign-Off | Current Status |
| :--- | :--- | :--- | :--- |
| **`PRD.md`** (`v1.2.0-draft`) — Core scope, requirements & acceptance criteria | **Basmala Jamal** | Joint approval with Maria Mnasra | File/version verified; formal content baseline sign-off pending (`TASK-P1-01`) |
| **`PLAN.md`** (`v1.1.0`) & **`TODO.md`** — Execution plan, milestones & task board | **Maria Mnasra** | Joint approval with Basmala Jamal | Active working baseline maintained on `main` |
| **`README.md`** & **Independent Report Review** — Documentation, visual showcase & partner review | **Joint (Basmala Jamal & Maria Mnasra)** *(Basmala primary author of `README.md` & independent reviewer)* | Joint final sign-off | `README.md` authored & pushed; partner review of chapters & visual sign-off (`Q-04`) pending |
| **Compiled 25-Page Report** (`main.tex`, `main.pdf`, `nextmind-pdr.cls`, `sections/`, `figures/`, `scripts/`, `bib/`) | **Maria Mnasra** *(Active Report Production Lead coordinating the 5-agent workflow)* | **Basmala Jamal** *(Independent partner review & revisions)* → Joint Sign-Off | Compiled to exact 25 pages; Detector QA `PASS` (0 open defects); Basmala review & final approval pending |
| **Individual Moodle Submissions** (`TASK-P7-04`, `TASK-P7-05`) | **Maria Mnasra** & **Basmala Jamal** *(Separate personal submissions)* | Individual responsibility | Pending final joint sign-off & release tag `v1.0.0` |

---

## ⚙️ Build & Reproduction Instructions

Both the Python figure pipeline and the 4-pass LuaLaTeX + Biber compilation run standalone on Windows from the versioned repository sources without requiring the excluded multi-agent utility.

### Prerequisites
- **TeX Distribution:** MiKTeX or TeX Live with **LuaLaTeX (`LuaHBTeX`)** and **Biber** on `PATH` (verified locally with MiKTeX LuaHBTeX `1.24.0` + `biber`).
- **Python Environment:** **Python 3.12** with pinned packages from [`requirements.txt`](requirements.txt) (`matplotlib==3.11.2`, `pandas==3.1.1`, `numpy==2.5.5`).
- **Optional PDF Inspection Tools:** `pdftoppm` and `pdfinfo` (bundled with MiKTeX / Poppler) for page-count verification and PNG rendering.

### Step 1 — Regenerate All Reproducible Python Vector Figures (PowerShell)

```powershell
# From the repository root:
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install --upgrade pip
.\.venv\Scripts\python.exe -m pip install -r requirements.txt

# Regenerate figures/fig2_1_market_context.pdf and figures/fig5_2_telemetry_sizing.pdf
.\.venv\Scripts\python.exe scripts/generate_figures.py
```

Expected output:
```text
[OK] Figure 2.1 generated: ...\figures\fig2_1_market_context.pdf
[OK] Figure 5.2 generated: ...\figures\fig5_2_telemetry_sizing.pdf
```

### Step 2 — Compile `main.tex` to `main.pdf` (4-Pass LuaLaTeX + Biber)

```powershell
# Execute clean 4-pass LuaLaTeX + Biber build (resolves ToC, cross-refs, and IEEE citations)
lualatex -interaction=nonstopmode main.tex
biber main
lualatex -interaction=nonstopmode main.tex
lualatex -interaction=nonstopmode main.tex
```

**Verified Build Acceptance Criteria:**
- Exit code `0` on all 4 passes
- Exact **25 pages** (`main.pdf`)
- `0` LaTeX errors, `0` Biber errors/warnings, `0` undefined references/citations (`??`, `[?]`)
- `0` missing glyph warnings (including Hebrew-titled competitor sources `[13]`–`[15]`) and max overfull `\hbox` ≤ `5pt` (verified at `1.60pt`)

### Step 3 — Optional: Regenerate README Preview PNGs (`docs/previews/`)

```powershell
pdftoppm -png -r 200 -singlefile figures/fig2_1_market_context.pdf docs/previews/fig2_1_market_context
pdftoppm -png -r 200 -singlefile figures/fig5_2_telemetry_sizing.pdf docs/previews/fig5_2_telemetry_sizing
pdftoppm -png -r 150 -f 1 -l 1 -singlefile main.pdf docs/previews/report_p01_cover
```

> **Note on Excluded External Utility (`agy-multi-agent-mesh/`):**
> During multi-agent production, Team NextMind ran Dr. Yoram Segal's local `agymesh` utility inside `agy-multi-agent-mesh/` (with runtime journals under `.mesh/`). Per [`docs/GIT_SEPARATION_GUIDE.md`](docs/GIT_SEPARATION_GUIDE.md) and academic hygiene rules, both `agy-multi-agent-mesh/` and `.mesh/` — along with all transient LaTeX build artifacts (`*.aux`, `*.log`, `*.bbl`, `*.bcf`, `*.out`, `*.toc`, etc.) — are strictly excluded via [`.gitignore`](.gitignore). Neither is required to compile `main.pdf` or reproduce the Python charts.

---

## 🤖 Multi-Agent Workflow & Quality Assurance Summary

### 1. The 5-Role Single-Writer Multi-Agent Architecture

To prevent concurrent edit conflicts and enforce independent verification, Team NextMind structured production around five specialized agent roles defined in [`agents/team.json`](agents/team.json) and versioned across both `agents/<role>/SKILL.md` and `.agents/skills/<role>/SKILL.md`:

| Role | Skill Profile | Core Mandate | Write Boundary / Independence Rule |
| :--- | :--- | :--- | :--- |
| **1. Master** | [`agents/master/SKILL.md`](agents/master/SKILL.md) | Coordinates phases, dispatches tasks over `agymesh`, enforces single-writer locks & gates | Delegates only; never self-drafts report chapters or bypasses Detector defects |
| **2. Research** | [`agents/research/SKILL.md`](agents/research/SKILL.md) | Surveys literature, verifies standards (OCPI, OCPP, ISO 15118, IFSF, PCI DSS, WCAG, PPL/GDPR), curates `bib/references.bib` & `data/` | Source-verification policy (no unverified citations or figures); drafts technical content only under active Research lock |
| **3. Design** | [`agents/design/SKILL.md`](agents/design/SKILL.md) | Engineers `nextmind-pdr.cls`, modular LaTeX layout, TikZ vector diagrams, and reproducible Python plots | Enforces Rule of Reproducibility (styling fixes in `.cls`, not ad-hoc chapter hacks) |
| **4. Detector** | [`agents/detector/SKILL.md`](agents/detector/SKILL.md) | Independent Red-Team & QA auditor across all QA families; logs defects & runs independent retests | **Strictly read-only** on production `.tex`/`.cls`/`.bib`/`.py` files; owns `qa/DEFECTS.md` & `qa/defects.json` |
| **5. Fixer** | [`agents/fixer/SKILL.md`](agents/fixer/SKILL.md) | Performs root-cause remediation for Detector tickets and authors Sections 1–4 of 5-part incident records | Scoped edits only to defect-referenced files; cannot self-close defects without Detector retest |

```text
[Master Dispatch] ──► [Research Lock] ──► [Design Lock] ──► [Detector Read-Only Audit] ◄──────┐
                       (Sources & Text)   (CLS/TikZ/Plots)        │                           │
                                                          PASS ◄──┴──► FAIL                   │
                                                           │            │                     │
                                                           ▼            ▼                     │
                                                   [Partner Review] [Fixer Root-Cause Lock] ──┘
                                                    (Basmala/Maria)  (5-Part INC + Retest)
```

### 2. QA Skills Suite & Dual-Track Verification

Detector audited deliverables against the **course QA Skills suite** documented in [`docs/REQUIREMENTS_CHECKLIST.md`](docs/REQUIREMENTS_CHECKLIST.md) and [`agents/detector/SKILL.md`](agents/detector/SKILL.md):
`qa-super` · `qa-cls-version` · `qa-infra` · `qa-BiDi` · `qa-table` · `qa-code` · `qa-img` · `qa-typeset` · `qa-citations`

Crucially, Chapter 8 ([`sections/sec08_verification_qa.tex`](sections/sec08_verification_qa.tex)) enforces a strict separation between:
- **Track 1 — Planned Product Verification (Conceptual / Unexecuted):** Requirements-to-architecture traceability matrix mapping `FR-01`–`FR-06b` and `NFR-01a`–`NFR-07b` to future unit, integration, simulator, OWASP pentest, PCI assessment, and certified station HIL tests.
- **Track 2 — Actual Report QA & Red-Team (Executed):** Real compilation checks, visual inspection of all 25 color + key grayscale PNG renders, citation verification, and defect closure.

### 3. Verified Defect-Remediation & Prompt Evidence

| QA Stage / Audited Artifact | Defects Logged | Outcome | Evidence Paths |
| :--- | :---: | :---: | :--- |
| **Phase 3 — Research & Bibliography** (`references.bib`, `RESEARCH_NOTES.md`, CSV) | `DEF-001`–`DEF-004` | **4 / 4 CLOSED** | [`qa/incidents/INC-DEF-001.md`](qa/incidents/INC-DEF-001.md)–[`004.md`](qa/incidents/INC-DEF-004.md) |
| **Phase 5 — Visual Design Preview** *(historical local-only `visual_preview.pdf`, not tracked)* | `DEF-005` | **1 / 1 CLOSED** | [`qa/incidents/INC-DEF-005.md`](qa/incidents/INC-DEF-005.md) |
| **Phase 4/5 — Chapters 1–3 Draft** *(historical local-only `draft_ch1_3.pdf` v1 & v2, superseded)* | `DEF-006`–`DEF-010` | **5 / 5 CLOSED** | [`qa/redteam/audit_draft_ch1_3_v2.md`](qa/redteam/audit_draft_ch1_3_v2.md), [`INC-DEF-006`](qa/incidents/INC-DEF-006.md)–[`010`](qa/incidents/INC-DEF-010.md) |
| **Phase 6 — Full 25-Page Report** (`main.pdf`, `nextmind-pdr.cls` v0.3.3) | `DEF-011`–`DEF-015` | **5 / 5 CLOSED** | [`qa/redteam/redteam_audit_main.md`](qa/redteam/redteam_audit_main.md), [`INC-DEF-011`](qa/incidents/INC-DEF-011.md)–[`015`](qa/incidents/INC-DEF-015.md) |
| **Total Independent QA Tally** | **15 Logged** | **15 / 15 PASS (0 Open)** | [`qa/DEFECTS.md`](qa/DEFECTS.md), [`qa/defects.json`](qa/defects.json) |

All 21 substantive human prompts driving setup, PRD revisions, planning, source verification, visual prototyping, drafting, full-report compilation, and repository documentation are indexed in [`prompts/README.md`](prompts/README.md) and preserved verbatim in [`prompts/`](prompts/).

- **Gemini Chat Link (For Instructor Review):** `https://share.gemini.google/P61gh6SxKx7S` — [Gemini Planning & PRD Chat — Fuel&Go EX02](https://share.gemini.google/P61gh6SxKx7S)

---

## 📋 Project Status: Completed vs. In Progress

For transparency, the checklists below distinguish **verified deliverables on disk** from **governance, review, and submission items still in progress** (tracked in [`TODO.md`](TODO.md) and [`PLAN.md`](PLAN.md)):

### ✅ Completed & Verified on Disk
- [x] **Governance Baselines:** `PRD.md` (`v1.2.0-draft`), `PLAN.md` (`v1.1.0`), `TODO.md`, and unmodified baseline backups in `backups/`.
- [x] **Source & Requirements Audit:** Verified mandates vs. textbook guidelines (`docs/REQUIREMENTS_CHECKLIST.md`) and primary source register (`docs/RESEARCH_NOTES.md`, `bib/references.bib` with 27 verified IEEE citations).
- [x] **Custom LaTeX Class & Modular Report:** `nextmind-pdr.cls` (Working `v0.3.3`), `main.tex`, `front/*.tex`, `sections/sec01..09*.tex`, `back/appendices.tex` compiled cleanly to exact 25-page `main.pdf`.
- [x] **Vector Diagrams & Reproducible Python Pipeline:** All 6 TikZ diagrams (`figures/*.tex`), cover artwork, and both Python vector scripts (`scripts/generate_figures.py` → `figures/fig2_1_market_context.pdf`, `figures/fig5_2_telemetry_sizing.pdf`).
- [x] **Independent Phase 6 QA & Red-Team Audit:** All 25 pages audited and retested `PASS` by Detector (`15 / 15` defects closed, `0` open defects, 5-part incident records `INC-DEF-001`–`015`).
- [x] **Repository Documentation & Visual Showcase:** Executive `README.md` with rendered high-res report previews (`docs/previews/*.png`), 21 verbatim prompts archived in `prompts/` (`prompts/README.md`), and shared [Gemini Planning & PRD Chat](https://share.gemini.google/P61gh6SxKx7S).
- [x] **Git Hygiene:** `.gitignore` active and verified excluding `agy-multi-agent-mesh/`, `.mesh/`, secrets, and transient TeX artifacts.

### ⏳ In Progress / Pending Final Partner Sign-Off
- [ ] **Independent Partner Review & Chapter Sign-Off (`TASK-P4-05`):** Basmala Jamal's full review and any revisions across Chapters 1–9 and working visual design `nextmind-pdr.cls` v0.3.3 (`Q-04`).
- [ ] **Formal Open-Decisions Resolution (`Q-01`–`Q-10`):** Final joint resolution of `Q-01` (25-page counting boundary confirmation with lecturer), `Q-02`/`Q-03` (title & audience framing), `Q-05` (`PRD.md` baseline & `FR-06a/b` / extension sign-off), `Q-07` (GitHub visibility/grader access), and `Q-10` (provisional NFR numeric rationales).
- [ ] **Final Release Tag & Packaging (`TASK-P7-03`):** Joint sign-off and release tag `v1.0.0` on `main`.
- [ ] **Separate Individual Moodle Submissions (`TASK-P7-04`, `TASK-P7-05`):** Independent portal submissions and confirmation archiving by both **Maria Mnasra** and **Basmala Jamal**.

---

<div align="center">
  <sub>Prepared with source verification and explicit provenance tagging by <b>Team NextMind</b> — <b>Basmala Jamal</b> &amp; <b>Maria Mnasra</b> · Bar-Ilan University · Generative AI (875523402) · November 2026</sub>
</div>
