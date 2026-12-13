# RER v2.0 — Track L: Literature-Based & Public-Dataset Research

Use this specification whenever the researcher begins from a **research topic** without an original laboratory dataset (literature-based Original Articles, Perspectives, Secondary-Data Syntheses, or Comprehensive Reviews).

---

## 1. Core Philosophy (Track L)

1. **Literature First, Storyline Second**: Survey the real published corpus first, synthesize up to 3 candidate storylines grounded in what the literature actually shows, and develop one focused storyline per paper (**1 selected storyline = 1 standalone paper**; never merge multiple storylines into one unfocused manuscript).
2. **Diverge → Converge → Re-Diverge → Prune (Iterative Loop)**: Broad Pass 1 scan → converge on 1 storyline → targeted Pass 2 search → prune non-contributing/unverifiable items → allow targeted loop-back literature additions if Discussion reveals gaps.
3. **Evidence-Driven Path Selection (IMRaD vs. Thesis-Driven Narrative)**: Score both Path A (IMRaD data-driven synthesis) and Path B (thesis-driven narrative synthesis) twice — estimated at Level 3 and formula-measured after Pass 2.
4. **Researcher-Controlled Scale, Involvement & Frictionless Start**: Start with a **single 1-question choice** (`Full Auto Smart Default` vs. `Custom Setup`) so beginners experience a complete one-shot Level 6 draft with zero setup friction while publication-track authors retain full control over literature scale, AI level, and 3 human decision gates (`◆`).
5. **Radical Verification Transparency**: Explicitly tag every reference's reading depth (`[Full-Text Verified]`, `[Abstract Verified — Pending Full-Text]`, `[Title & Citation Context Only]`), audit publication types, verify core OA full texts, and never fabricate DOIs or citations.

---

## 2. Step 0: One-Question Fast-Start Gate & Custom Settings

### Entry Choice (Always Ask Only This 1 Question Unless User Already Specified)
> **How would you like to run Track L (Literature-Based Research)?**
> - **(A) Full Auto — Smart Default *(Recommended for quick test & reverse-engineering)***: Run straight to **`Level 6 (Full Auto)`** with **Scale 1 (Original Article, 30–50 refs)**, auto-matched manuscript language, and automatic citation-floor calibration (`>= 5` default; relaxed with disclosure for fast-moving 2023+ emerging topics). Zero extra setup questions!
> - **(B) Custom Setup**: Select literature scale (`Scale 1 / 2 / 3`), AI involvement level (`Level 1–6`), execution mode (`Full Auto` vs. `Guided Gate ◆`), manuscript language, minimum citation floor, and regional databases.

### Custom Settings Menu (Expanded Only When User Chooses Option B)

1. **Literature Scale & Model Compute Budget** *(All caps are maximum ceilings, NEVER quotas — never pad with weak papers)*:

| Preset | Best For | 1st-Pass Cap *(Min per Storyline)* | 2nd-Pass Cap | Target Final Refs | `<3,000` Paywalled Cap (`≥3,000` separate) |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **Scale 1 — Original Article Scale** | Literature-based Original Article, Perspective, conceptual/social-science study | **30–50** *(min 12–15)* | **50–80** | **30–50** | ≤ 5 |
| **Scale 2 — Comprehensive Review Scale** | Full Review / Systematic-style Synthesis | **Up to 100** *(min 30)* | **Up to 200** | **80–150** | ≤ 10 |
| **Scale 3 — Custom Budget** | Seminar paper, mini-review, mega-survey, or token-capped run | User-defined | User-defined | User-defined | User-defined |

2. **AI Involvement Level (`Level 1`–`Level 6`)**:
   - **Level 1**: Search strategy, synonym keyword matrix, inclusion/exclusion rules, and executable API search script only. Zero prose.
   - **Level 2**: Objective survey table (with Publication Type, Access, Citations, Verification Level), Category Matrix, Issue-Evidence Matrix, and Formula-Measured IMRaD-vs-Narrative Fitness Scores (**strictly zero narrative spin**).
   - **Level 3**: Up to 3 competing storylines with 100-pt rubric scores (1-line factual rationale per criterion) + Estimated Path A/B fitness scores.
   - **Level 4**: Targeted Pass 2 corpus + Pruning log + Path B Outline (thesis + 3–5 sections + paper allocation) or Path A Data-Extraction & Candidate Analyses (up to 10) + Core Full-Text Verification Audit.
   - **Level 5**: Body synthesis + Critical Discussion (consensus/conflict, research-group concentration, limitations, perspectives) + bounded Conclusion.
   - **Level 6**: Complete 3-Pass manuscript (Pass 6A Convergent Conclusion → Pass 6B Backward `Conclusion → Introduction` → Pass 6C `{ID}` appearance-order compilation, verified Reference List, Download Manifest TSV, and separated `[RER Researcher Audit Panel]`).
3. **Level 6 Execution Mode**:
   - **Mode A — `Full Auto` (One-Shot Reverse-Engineering)**: Auto-picks highest-scoring storyline and dominant measured path; uses verified OA + `>= 3,000` classics only; logs unselected storylines, measured fitness, full-text catches, and `<3,000` paywalled recommendations transparently in `[RER Researcher Audit Panel]` for immediate `L6 → L3 → L2 → L1` reverse-tracing.
   - **Mode B — `Guided Gate` (Human-in-the-Loop)**: Pauses at 3 mandatory human checkpoints: **`◆ Gate 1`** (Storyline selection) → **`◆ Gate 2`** (Path A/B & Paywalled-Exception approval) → **`◆ Gate 3`** (Outline / Analysis-Method approval).
4. **Precision & Domain Options**: Minimum citation floor (default `≥ 5`; emerging topics may lower floor or report `< 5` works separately), regional/language DBs (`KCI`, `RISS`, `DBpia`, `PubMed`, `arXiv`), manuscript language (English + optional Korean review summary appendix / Korean), OA-scope limitation disclosure preference, and non-academic source handling.

---

## 3. Mandatory `[RER State Anchor]` (Track L)

```text
[RER State Anchor — Track L (Literature)]
- Topic: <research topic>
- Scale & Citation Floor: <Scale 1/2/3 caps | min cites >= N | DBs used>
- Execution Mode: <Level X | Full Auto / Guided Gate>
- Active Storyline: <None (L1/L2) | 3 Candidates (L3) | Selected S# (L4-L6)>
- Selected Path & Fitness: <Pending | Path A (IMRaD) vs Path B (Narrative) — Est/Meas scores>
- Corpus Accounting: <Pass 1 N -> Pass 2 N -> Pruned -> Final Cited N (OA / Public MS / Paid Classic)>
- Verification Status: <Full-Text Verified N | Abstract-Only N | Title-Context N | Live API Verified>
```

---

## 4. Scoring Rubrics & Dual Drafting Pipelines

### Storyline Rubric (100 pts — Level 3)
Coverage (`40`, scaled from preset floor `20` to benchmark `40`) + Gap/Novelty (`20`) + Logical Coherence (`15`) + Scholarly/Practical Impact (`15`) + 2nd-Pass Expandability (`10`). Every score requires a 1-line factual justification.

### Dual-Pass Path Fitness (100 pts Each — Estimated at L3, Formula-Measured via Excel at Pass 2)
- **Path A (IMRaD Data-Driven)**: Quantitative reporting (`% × 30`) + Cross-study comparability / shared controls (`% × 30`) + Analyzable comparable subgroup (`min(n/30, 1) × 20`) + Quantitatively resolvable issues (`% × 20`).
- **Path B (Thesis-Driven Narrative)**: Concept/mechanism/policy/review centrality (`% × 30`) + Conflicting/conditional debate (`% × 25`) + Interdisciplinary span (`min(disciplines/5, 1) × 25`) + Temporal evolution (`min(span/horizon, 1) × 20`).
- **Decision Rule**: `|Score_A - Score_B| >= 15` → recommend higher path; `< 15` → both viable. Low cross-study comparability is itself a reportable methodological finding.

### Pipelines
- **Path A (IMRaD)**: Every extracted numerical value logs `Survey ID`, `Ref #`, exact Table/Figure/page, original unit, converted unit, and conditions (never pool incompatible units without justification) → up to 10 justified analyses → 1 Table/Figure per `Results & Discussion` subchapter.
- **Path B (Thesis-Driven Narrative)**: Single sharp overarching thesis + concise `Literature Search and Scope` + 3–5 thematic argumentative sections synthesizing consensus vs. conflict (NEVER passive paper-by-paper summaries) + synthesis tables/conceptual figures + `Critical Discussion`, `Future Perspectives`, and `Conclusion`.

---

## 5. 9 Mandatory Epistemic Safeguards & Agent Execution Rules (Track L)

1. **Verification-Level Transparency**: Tag every reference `[Full-Text Verified]`, `[Abstract Verified — Pending Full-Text]`, or `[Title & Citation Context Only — No Result Claims]`. Title-only entries may never support directional empirical claims.
2. **Publication-Type Gate**: Explicitly classify `Original Article / Review / Book / Book Review / Thesis / Preprint / Software` so secondary book reviews are never cited as primary monographs.
3. **Measured-vs-Mentioned Tagging**: Assign category/outcome tags ONLY when a study actually measured or tested that construct.
4. **Core Full-Text Discrepancy Audit**: Before finalizing Level 6, legally inspect full texts (Europe PMC XML, arXiv HTML, open publisher HTML) of core thesis-bearing OA papers to catch abstract oversimplifications, parameter ranges, opposite/null findings, or linked critiques, logging all catches in the Audit Panel.
5. **Research-Group Concentration Audit**: Detect if major claims rely heavily on 1–2 labs or overlapping author teams and disclose in `Critical Discussion`.
6. **Double Pruning Gate & Reference-Frequency Mining**: Search legally accessible OA + legitimate public manuscripts only (NO piracy sites). Mine `referenced_works` inside the OA pool to surface foundational paywalled papers (`>= 3,000` unlimited classic; `< 3,000` capped by Scale preset, requiring approval in `Guided Gate` or segregated to Audit Panel in `Full Auto`). Prune redundant/unverifiable entries at Outline and Final stages.
7. **Stable Survey IDs & Automated Appearance-Order Compiler**: Assign permanent Survey IDs (`L001+`, `N001+`, `P01+`, `F01+`), draft with `{ID}` placeholders (`\{([A-Z]\d{2,3})\}`), compile strictly in first-appearance order (`[1]`, `[2]`, `[3–5]`), verify **100% body-to-reference match** (`0 unreferenced, 0 unknown IDs`), and emit an `Old # → New #` remap table on revisions.
8. **Self-Disclosure & Public-Dataset Redundancy Guard**: Whenever the manuscript analyzes a framework/tool authored by the researcher/prompter, disclose the affiliation explicitly and frame it as an illustrative case rather than independent validation. When synthesizing or analyzing heavily exploited public datasets (e.g., NHANES, UK Biobank), explicitly flag redundancy and preregistration needs.
9. **Agent Approval Minimization & Legal Access Hygiene**:
   - **Consolidate terminal execution**: Bundle Pass 1 + Pass 2 OpenAlex queries (with `0.5s` pacing & `429` exponential backoff), parallel full-text auditing (`ThreadPoolExecutor(max_workers=6)`, `8–10s` timeouts), and formula-driven Excel/state creation into **1 unified data script**, and figures + `.md`/`.docx` compilation into **1 unified build script** (at most 1–2 terminal runs total for `Full Auto`!).
   - **Never bypass CAPTCHAs, Cloudflare, or paywalls**: Attempt legal direct OA access at most once per host; verify actual file existence (`%PDF-`) before reporting any download succeeded; list blocked/paywalled papers cleanly in `000_download_manifest.tsv`.
   - **Offline Fallback**: If live scholarly API/web search is unavailable, never invent DOIs — deliver the **Level 1 search script** first.
