# RER — Reverse Engineering Research (v2.0.1)

**English** | **[한국어 (Korean)](README_KO.md)**

> **An open dual-track scientific research workflow (`Track D`: Original Data + `Track L`: Literature-Based Research) where researchers control AI involvement across `Level 1`–`Level 6` and reverse-trace any AI-drafted claim back to competing interpretations or storylines, verified tables, executable code or search queries, and primary sources.**

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25160426.svg)](https://doi.org/10.5281/zenodo.25160426)
[![License: Apache-2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
[![Format: Dual (Agent Skill + Web Prompts)](https://img.shields.io/badge/Format-SKILL.md_%2B_Web_Prompts-brightgreen.svg)](#quick-start-dual-format)
[![Citation: CFF](https://img.shields.io/badge/Citation-CITATION.cff-orange.svg)](CITATION.cff)

---

## The 3-Second Hook: Why Reverse Engineering Research?

Most AI research tools force a binary choice: write nothing, or auto-generate an opaque manuscript you cannot verify. **RER v2.0** turns that upside down across **both experimental/observational research (`Track D`) and literature-based research (`Track L`)**:

```text
  [Track D: Original Data]                        [Track L: Literature-Based (New in v2.0)]
  Your Excel/CSV + 3-5 Reference PDFs             A Single Research Topic (No Lab Data Needed)
                  │                                               │
                  ▼                                               ▼
  [Level 6] Full Original Article                 [Level 6] Full Literature / Review Article
     3-Pass assembly + 30–50 verified refs           Scale 1 (30–50) / Scale 2 (80–150) / Custom
                  │  "Step down"                                  │  "Step down"
                  ▼                                               ▼
  [Level 3] 3–4 Competing Interpretations         [Level 3] 3 Scored Storyline Candidates
     Same verified stats, different framings         100-pt rubric + Est. IMRaD vs. Narrative fit
                  │  "Step down"                                  │  "Step down"
                  ▼                                               ▼
  [Level 2] Verified Statistical Tables           [Level 2] Survey Table & Issue-Evidence Matrix
     Zero narrative spin                             Zero spin + Formula-measured path fitness
                  │  "Step down"                                  │  "Step down"
                  ▼                                               ▼
  [Level 1] Executable Python Code + Raw Data     [Level 1] Search Queries & Scholarly API Code
     Run locally on your own dataset                 Reproducible OpenAlex / Semantic Scholar / KCI
```

Whether you are a **senior investigator** who only wants reproducible Level 1 code or search queries, or an **early-career researcher** who starts at Level 6 to see how a complete scientific argument hangs together and then steps backward to learn *why* every claim holds (or fails), RER puts **you** in control.

### Why We Open-Sourced RER
Scholarly publishing currently sits in an uneasy split: a small group of AI-literate researchers can already generate manuscripts rapidly while hiding AI use, whereas many traditional researchers still assume AI cannot write rigorous papers and continue judging careers by publication volume. We open-sourced RER—not to promote opaque paper generation, but to:
1. **Bring reality into the open** by transparently demonstrating what modern prompts and agentic workflows can already achieve for both experimental data (`Track D`) and literature synthesis (`Track L`), confronting the limits of publication-count rankings;
2. **Equip early-career researchers** with a reverse-engineering scaffold (`Level 6 → Level 3 → Level 2 → Level 1`) to practice human judgment, full-text verification, and scientific reflection; and
3. **Shift research governance** from unenforceable bans toward graduated involvement, auditable provenance, and human epistemic accountability.

---

## Dual-Track Architecture (Track D + Track L)

```mermaid
flowchart TD
    START["User Input<br/>Track D: Real Excel/CSV (+ 0-10 refs)<br/>Track L: Research Topic (No Lab Data)"] --> GATE["Step 0: 1-Question Fast-Start Gate<br/>(A) Full Auto Smart Default  |  (B) Custom Setup"]
    GATE -->|"Option A (0 extra questions)"| L6["Level 6: Full Audited Manuscript<br/>Track D: 3-Pass + 30-50 refs<br/>Track L: Full Auto (Scale 1: 30-50 refs)"]
    GATE -->|"Option B (Custom Menu)"| CUSTOM["Choose Track Options & Level 1-6<br/>Track D: Prior Refs, Protocol A/B/C, Journal<br/>Track L: Scale 1/2/3, Full Auto vs Guided Gate, Lang, Min Cites"]

    CUSTOM --> L1["Level 1: Executable Python / API Search Code"]
    CUSTOM --> L2["Level 2: Pure Stats Tables / Issue-Evidence Matrix"]
    CUSTOM --> L3["Level 3: 3-4 Competing Interpretations / 3 Storylines"]
    CUSTOM --> L4["Level 4: Optimal Model / Audited Outline & Full Texts"]
    CUSTOM --> L5["Level 5: Bounded Discussion & Conclusion"]
    CUSTOM --> L6

    L1 --> SE["Step End: Fixed Transition Prompt<br/>Same Locked State Anchor & Verified Evidence"]
    L2 --> SE
    L3 --> SE
    L4 --> SE
    L5 --> SE
    L6 --> SE

    SE -->|"Step Down (Reverse Engineering)"| L3
    SE -->|"Audit Code / Queries"| L1
    SE -->|"Step Up (Synthesize)"| L6
    SE -->|"Pivot Framing / Storyline"| L3
```

### Step 0: One-Question Fast-Start Gate (Zero Setup Friction)
When you start any RER v2.0 session, AI does **not** bombard you with a long questionnaire. It asks **only one opening question**:
- **(A) Full Auto — Smart Default *(Recommended for quick start & reverse-engineering)***: Skip detailed setup questions and run straight to **`Level 6 (Full Auto)`** with sensible defaults (Track D: 4–5 block routine analysis + 30–50 verified refs + Path C tags if no lab notes; Track L: **Scale 1 Original Article 30–50 refs** + auto-detected language + emerging-topic citation adjustment).
- **(B) Custom Setup *(Full Researcher Control)***: Expands the full parameter menu for your active track:
  - **Track D (Original Data)**: Prior papers (`0–10`), AI level (`1–6`), `Materials and Methods` protocol source (**Path A**: real lab notes provided / **Path B**: reference-paper inherited / **Path C**: Excel-only illustrative protocol tagged `[ILLUSTRATIVE PROTOCOL — REPLACE WITH ACTUAL LAB SPECS]`), target journal style (default: JACS Original Article prose), and measurement tolerances/controls.
  - **Track L (Literature-Based)**:
    1. **Literature Scale & Model Budget** *(upper bounds, never quotas — never pad with weak papers)*:
       - **Scale 1 — Original Article Scale**: Pass 1 cap `30–50` → Pass 2 cap `50–80` → Final target **`30–50` refs** (`<3,000` paywalled cap `≤ 5`).
       - **Scale 2 — Comprehensive Review Scale**: Pass 1 cap `100` → Pass 2 cap `200` → Final target **`80–150` refs** (`<3,000` paywalled cap `≤ 10`).
       - **Scale 3 — Custom Budget**: Specify exact Pass 1, Pass 2, final target, and paywalled caps to control token/model usage.
    2. **AI Level (`1–6`) & Level 6 Execution Mode**: **`Full Auto`** (one-shot reverse-engineering) vs. **`Guided Gate`** (pauses at 3 mandatory human decision checkpoints `◆`: Storyline selection → Path A/B & paywalled exceptions → Outline/Analysis approval).
    3. **Language, Citation Floor & Regional DBs**: Manuscript language (English + optional Korean summary appendix / Korean), minimum citation floor (default `≥ 5`; adjustable for fast-moving 2023+ topics), and regional DBs (e.g., `KCI`, `RISS`, `DBpia` alongside `OpenAlex`, `Semantic Scholar`, `Europe PMC`, `arXiv`).

---

### The 6 Levels of AI Involvement (Both Tracks Side-by-Side)

| Level | **Track D — Original Data (`RER-Data`)** | **Track L — Literature-Based (`RER-Lit`)** | Safeguard / Exclusion |
| :---: | :--- | :--- | :--- |
| **1** | **Python Code Only**: Reproducible 4–5 block analysis script + automatic safety flags | **Search Strategy & API Code Only**: Synonym keywords, inclusion/exclusion rules, OpenAlex/Semantic Scholar/regional DB scripts | Zero fabricated numbers or DOIs; zero narrative claims |
| **2** | **Verified Statistical Tables Only**: Exact descriptive/inferential stats, effect sizes, figure specs | **Objective Survey & Issue-Evidence Tables Only**: Literature table (type, OA, cites, verification level), Category Matrix, Issue-Evidence Matrix, formula-measured Path A/B fitness | **Strictly zero interpretation or narrative spin** |
| **3** | **3–4 Competing Interpretations**: Distinct scientific framings of the exact same verified results | **Up to 3 Scored Storylines**: 100-pt rubric (1-line rationale each) + estimated IMRaD vs. Narrative fitness (`1 storyline = 1 standalone paper`) | Never forces a single narrative |
| **4** | **Optimal Analysis & Core Interpretation**: Model selection rationale (LOOCV, VIF, normalization) + core findings | **Precision Corpus, Outline / Analysis Design & Full-Text Audit**: Pass 2 search, pruning, Path B outline or Path A extraction/analyses (up to 10), core full-text discrepancy audit | Mandatory `[RESEARCHER CHECK REQUIRED]` & verification tags |
| **5** | **Discussion & Conclusion**: Journal-grade Discussion & Conclusion linked to verified results | **Body Synthesis, Critical Discussion & Conclusion**: Path A (1 Table/Figure per subchapter) or Path B (3–5 thematic argument sections) + lab-concentration & limitations | Explicit limitations, zero overclaiming |
| **6** | **Full Original Article (3-Pass)**: Convergent `Conclusion` → backward `Conclusion → Introduction` → `30–50` live-verified OA / `≥3,000` refs | **Full Literature / Review Article (3-Pass)**: Convergent `Conclusion` → backward `Conclusion → Introduction` → `{ID}` first-appearance compiler, verified Reference List, Download Manifest TSV (`Full Auto` or `Guided Gate ◆`) | Clean academic prose, zero fabricated DOIs, separated **`[RER Researcher Audit Panel]`** |

---

### Built-In Human Epistemic Safeguards (Both Tracks)

Across Levels 2–6, RER locks an **`[RER State Anchor]`** block across turns, isolates all audit metadata outside manuscript prose inside an external **`[RER Researcher Audit Panel]`**, and enforces track-specific safeguards:

- **Track D (Original Data — 8 Triggers)**:
  1. Borderline significance ($0.04 \le p \le 0.10$),
  2. Small sample size ($n < 5$ in any group/cell),
  3. Measurement error boundary (differences near instrument repeatability),
  4. Unobserved data-gap optimum ($x^*$ inside an unmeasured factor gap),
  5. Multicollinearity ($\text{VIF} > 10$) or bivariate-vs-partial OLS sign-flip → triggers Ridge/PCR follow-up,
  6. Operator/batch confounding or zero-inflation distorting PCA/clustering,
  7. No direct chemical/biological assay → forbids claiming mechanisms are *"proven"* from macroscopic correlations alone,
  8. Public open-dataset redundancy warning (e.g., NHANES, UK Biobank, FAERS, MIMIC) + self-disclosure rule.
- **Track L (Literature-Based — 9 Safeguards)**:
  1. **3-Tier Verification Tagging**: `[Full-Text Verified]` / `[Abstract Verified — Pending Full-Text]` / `[Title & Citation Context Only — No Result Claims]`,
  2. **Publication-Type Gate**: Classifies `Original Article / Review / Book / Book Review / Thesis / Preprint / Software` so book reviews are never mistaken for primary monographs,
  3. **Measured-vs-Mentioned Tagging**: Tags constructs only when actually measured/tested,
  4. **Core Full-Text Discrepancy Audit**: Inspects legal OA full texts (Europe PMC XML, arXiv HTML) to catch abstract oversimplifications, parameter ranges, opposite effects, or linked critiques,
  5. **Research-Group Concentration Audit**: Flags claims dominated by 1–2 overlapping labs,
  6. **Legal OA Priority + Citation-Frequency Mining & Double Pruning**: Mines `referenced_works` for essential paywalled classics (`≥ 3,000` unlimited; `< 3,000` capped/segregated; zero piracy sites),
  7. **Stable Survey IDs (`L/N/P/F`) & Automated Appearance-Order Compiler (`\{([A-Z]\d{2,3})\}`)**: 100% body-to-reference match (`0 unreferenced, 0 unknown IDs`) + `Old # → New #` remap table,
  8. **Self-Disclosure & Public-Dataset Redundancy Guard**: Transparently discloses any author-affiliated framework/tool as an illustrative case rather than independent validation,
  9. **Consolidated Agent Execution & Legal Access Hygiene**: Bundles tasks into 1–2 scripts (minimizing terminal approvals) with parallel 6-worker full-text checks and zero CAPTCHA/Cloudflare/paywall bypassing.

### Step End: The Reverse-Tracing Loop
Every output ends with the fixed transition question:
> *"Would you like to inspect another AI involvement level based on the same analytical/search framework and verified results?"*

- **Step Down (`L6 → L4 → L3 → L2 → L1`)** · **Step Up (`L1/L2 → L3–L6`)** · **Pivot (`Level 3` alternative framing or unselected storyline)**

---

## Quick Start (Dual Format)

### Option A — Web Chat (ChatGPT, Gemini, Claude — Zero Installation)
1. Pick your track prompt and copy the English (or Korean) Master Prompt block:
   - **Track D (Original Data)**: [`prompts/rer_data_prompt.md`](prompts/rer_data_prompt.md)
   - **Track L (Literature-Based)**: [`prompts/rer_literature_prompt.md`](prompts/rer_literature_prompt.md)
2. Paste it into your chat alongside your real experimental `.xlsx`/`.csv` + `3–5` reference PDFs (Track D), or simply enter your research topic (Track L).
3. Select **(A) Full Auto — Smart Default** for immediate one-shot `Level 6` execution, or **(B) Custom Setup** to control every parameter.

### Option B — Agent & CLI Environments (Antigravity, Claude Code, Codex, Cursor, Gemini CLI) *(Strongly Recommended for Full Level 6)*
1. Copy `skills/rer/` (containing `SKILL.md` + `references/track_data.md` + `references/track_lit.md`) into your agent's skills directory.
2. Provide either your local dataset (Track D) or a research topic (Track L) — the unified router activates the right track automatically, runs local Python/API pipelines, audits full texts in parallel, and generates Excel workbooks, high-DPI figures, and `.docx` manuscripts with zero output-length truncation.

---

## Quick Practice Tests: Experience Full Level 6 Across Both Tracks

### Test 1 — Track D (Original Experimental Data → Level 6)
**Prepare (Provided by You)**:
1. **Your own real experimental `.xlsx` or `.csv` file** (1 sheet, 1 clean 2D table).
2. **`3–5` reference PDFs reflecting your intended direction *(User-Supplied — Not Included in This Repo)*** *(optional; `0` papers still triggers the 4–5 block routine battery)*.

> **Note on [`examples/sample_experiment_data.csv`](examples/sample_experiment_data.csv)**: This file is an artificially generated **mock dataset** and cannot yield real scientific insights. It is **not recommended** for evaluating RER's real analytical power — use it only as a last-resort dry run if you currently have zero real data on hand.

**Copy-Paste Prompt (Attach Your Real Dataset + 3–5 Reference PDFs)**:
```text
Start Track D RER using my attached real experimental dataset and the 3–5 attached
reference papers reflecting my intended research direction.
Choose (A) Full Auto — Smart Default (Level 6, 4–5 block Python verification,
30–50 verified references, default JACS Original Article prose) so I can inspect
the complete draft and reverse-trace Level 6 -> Level 3 -> Level 2 -> Level 1.
(In web chat: split into Turn 1 [Stats + Intro–Results] and Turn 2 [Conclusion + Verified Refs + Audit Panel].)
```

### Test 2 — Track L (Literature-Based Research — No Lab Data Needed → Level 6)
**Prepare**: **Just 1 research topic sentence** (no dataset or PDFs required!).

**Copy-Paste Prompt — 1-Click Full Auto (`Scale 1: 30–50 refs`)**:
```text
Start Track L (Literature-Based) RER on the topic: "[Your research topic]".
Choose (A) Full Auto — Smart Default (Scale 1 Original Article 30–50 refs +
Level 6 Full Auto) and run straight through so I can inspect the complete manuscript
and reverse-trace Level 6 -> Level 3 (unselected storylines) -> Level 2 -> Level 1.
```

**Copy-Paste Prompt — Custom Review Paper (`Scale 2: 80–150 refs` + `Guided Gate ◆`)**:
```text
Start Track L (Literature-Based) RER on the topic: "[Your review paper topic]".
Choose (B) Custom Setup: Scale 2 (Comprehensive Review: Pass 1 up to 100 -> Pass 2 up to 200
-> Final 80–150 refs), Level 6 Guided Gate (pause at all 3 human checkpoints ◆),
English manuscript + Korean section summary appendix, minimum citation floor >= 5.
```

---

## Recommended Environments, Models & Thinking Levels for Full Level 6 (Big 3 Comparison)

While `Level 1–4` works smoothly in standard web chats, unlocking **full `Level 6`** across both Track D (local 4–5 block Python + `.docx`/plots) and Track L (live OpenAlex/Europe PMC/arXiv APIs + parallel full-text auditing + formula-linked Excel + `.docx`/plots) works **dramatically better in a local Agent / IDE environment** (e.g., **Google Antigravity** over plain Gemini web, **OpenAI Codex** over ChatGPT web, **Claude Code** over Claude web).

| Provider | Best Environment *(Full Level 6 — Both Tracks)* | Web Chat Alternative *(Split-Turn Level 6)* | Minimum Model Tier *(Recommended Flagship)* | Minimum Reasoning / Thinking Level | Required Capabilities |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Google (Gemini)** | **Google Antigravity** *(or Gemini CLI)* + `SKILL.md` | Gemini web (`gemini.google.com`) + Track D/L Prompt | **Gemini Pro / Thinking tier** *(Antigravity recommended: **Gemini 4 Carbon**, **Neon**, or **Orchestrator**)* | **`High` minimum** *(Pass 6A–6C recommended: **`xHigh`**)* | Local Python / Code Execution + live Web / OpenAlex API |
| **OpenAI (ChatGPT)** | **OpenAI Codex** *(CLI / IDE / Cloud)* + `SKILL.md` | ChatGPT web (`chatgpt.com`, Work / Chat) + Track D/L Prompt | **GPT-6 Sol** minimum *(Recommended: **GPT-6 Astra / Pro**)* | **Reasoning Effort `high` minimum** *(Pass 6A–6C recommended: **`xhigh` / `max`**)* | Python (Data Analysis) + Web Search |
| **Anthropic (Claude)** | **Claude Code** *(CLI / IDE)* + `SKILL.md` | Claude web/desktop (`claude.ai`) + Track D/L Prompt | **Claude Sonnet** minimum *(Recommended: **Claude Opus**, e.g., 5.5 family)* | **Extended / Adaptive Thinking ON + `/effort high` minimum** *(Recommended: **`xhigh` / `max`**)* | Code Execution (Analysis Tool) + Web Search |

> **Practical Notes for Reliable Level 6 Results**
> - **Avoid lightweight or non-thinking tiers for Level 6**: Flash-only, Instant, Luna/Terra, Haiku, or `none`/`low` reasoning frequently truncate multi-block statistics or literature verification.
> - **Scale 2 (`80–150` refs) in Track L**: Strongly requires an Agent/IDE environment (`Antigravity`, `Codex`, `Claude Code`) with disk state persistence; for web chats, prefer **Scale 1 (`30–50` refs)** split across 2–3 turns.
> - **Smooth Full Auto in Antigravity**: Under `Settings → Permissions → This computer`, switching from `Request Review` to `Turbo` (or using a project-scoped allowlist) lets `Level 6 Full Auto` complete end-to-end without repeated terminal approval popups.

---

## Repository Structure

```text
rer/
├── README.md                          # English overview (this file)
├── README_KO.md                       # Korean overview
├── LICENSE                            # Apache-2.0 License
├── CITATION.cff                       # Academic citation metadata (with ORCID & Zenodo DOI)
├── skills/
│   └── rer/
│       ├── SKILL.md                   # v2.0 Dual-Track Agent Skill router
│       └── references/
│           ├── track_data.md          # Track D: Original Experimental/Observational Data
│           └── track_lit.md           # Track L: Literature-Based & Public-Dataset Research
├── prompts/
│   ├── rer_data_prompt.md             # Copy-paste web prompt — Track D (EN + KO)
│   └── rer_literature_prompt.md       # Copy-paste web prompt — Track L (EN + KO)
└── examples/
    ├── sample_experiment_data.csv     # Synthetic mock dataset (last-resort dry run only)
    └── walkthrough_L6_to_L1.md        # Condensed Track D structural walkthrough (L6 → L3 → L2 → L1)
```

---

## Read the Structural Walkthrough (Condensed Track D Demo)

Click [`examples/walkthrough_L6_to_L1.md`](examples/walkthrough_L6_to_L1.md) to read a compact, numerically verified walkthrough on synthetic mock data ([`examples/sample_experiment_data.csv`](examples/sample_experiment_data.csv)) illustrating how the reverse-tracing loop works (`Level 6 → Level 3 → Level 2 → Level 1`).

> **Important**: `walkthrough_L6_to_L1.md` is intentionally **condensed** (`Condensed` sections, 3 example refs) on synthetic mock data just to illustrate reverse-tracing on one page. **Actual `RER v2.0 Level 6` output is NOT condensed** — it generates a full Original or Literature Review Article (`3,500–5,000+` words of continuous academic prose, verified tables & figures, 30–50 or 80–150 live-verified references, and a separated Audit Panel). To experience RER's real scientific power, **run Track D directly on your own experimental dataset or Track L on a real research topic you know well**.

---

## Roadmap

- **v1.0.0**: Core 6-level Track D workflow, reverse-tracing loop, dual format (`SKILL.md` + web prompt), verified structural walkthrough.
- **v1.1.0–v1.1.1**: Track D battle-tested upgrades from peer-review simulation & real published GC/MS validation — JACS Original Article prose rules, 1:1 `M&M ↔ R&D` subchapters, 4–5 block routine analysis → selective `Conclusion`, Level 6 3-Pass, Big 3 model/environment specs, and official Zenodo DOI.
- **v2.0.0**: **Dual-Track Expansion (`Track D` + `Track L: Literature-Based Research`)** — adds topic-to-manuscript literature workflow without original lab data, symmetrical `rer_data_prompt.md` & `rer_literature_prompt.md`, 1-Question Fast-Start Gate (`Full Auto Smart Default` vs. `Custom Setup`), literature scale presets (`Scale 1: 30–50`, `Scale 2: 80–150`, `Scale 3: Custom`), formula-measured IMRaD vs. Thesis-Driven Narrative fitness scoring, `Full Auto` vs. `Guided Gate ◆`, 9 literature epistemic safeguards (parallel full-text discrepancy audit, publication-type gate, self-disclosure, public-dataset redundancy warning), consolidated agent execution, and ORCID metadata.
- **v2.0.1 (Current)**: **Manuscript Clean-Room & Standard Academic Translation** — enforces zero leaked RER/workflow jargon (`RER`, `Reverse-Engineered`, `Level 1–6`, `Scale 1–3`, `Path A/B scores`, `Safeguard #N`, `Survey IDs`) inside domain manuscripts, translates literature search/selection into paper-specific standard journal methodology prose, adds scale-adaptive per-paper selection & utilization mapping (`Table 1`: in Methods for `Scale 1 <= 50` refs; compact summary + `Supplementary Table S1` for `Scale 2 > 50` refs), physically separates clean `Manuscript` from `RER_Audit_Panel`, and enforces API HTML-entity decoding (`html.unescape()`) & backtick-free inline prose numbers.
- **Upcoming**: Publication and archival (with official DOIs) of companion meta-research and methodological papers examining AI-assisted scientific writing, submission growth, and reverse-engineerable governance (including transparent JAIGP / open-archive releases), alongside community-driven refinements to Track D and Track L.

---

## Author, Affiliation & Citation

- **Author**: Seung-Hun Lee — **Science Coffee Institute (SCI)** (*과학커피연구소*) | **ORCID**: [0000-0001-7811-0523](https://orcid.org/0000-0001-7811-0523)
- **YouTube**: [@sciencecoffeeinstitute](https://www.youtube.com/@sciencecoffeeinstitute)
- **Repository**: [github.com/leesh45337/rer](https://github.com/leesh45337/rer)
- **DOI**: [10.5281/zenodo.25160426](https://doi.org/10.5281/zenodo.25160426)
- **License**: Released under the [Apache License 2.0](LICENSE).
- **Citation**: If RER helps your research, coursework, or lab training, please cite this repository using its DOI ([`10.5281/zenodo.25160426`](https://doi.org/10.5281/zenodo.25160426)), GitHub's **"Cite this repository"** button, or the copy-paste formats below:

**APA**
```text
Lee, S.-H. (2026). RER: Reverse Engineering Research — An Open Dual-Track 6-Level AI-Assisted Scientific Research Workflow (Version 2.0.0). Science Coffee Institute (SCI). https://doi.org/10.5281/zenodo.25160426
```

**BibTeX**
```bibtex
@software{lee_2026_rer,
  author       = {Lee, Seung-Hun},
  title        = {{RER: Reverse Engineering Research — An Open Dual-Track 6-Level AI-Assisted Scientific Research Workflow}},
  year         = 2026,
  publisher    = {Zenodo},
  version      = {2.0.0},
  doi          = {10.5281/zenodo.25160426},
  url          = {https://doi.org/10.5281/zenodo.25160426}
}
```
