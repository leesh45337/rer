# RER — Reverse Engineering Research

**English** | **[한국어 (Korean)](README_KO.md)**

> **An open dual-track scientific research workflow (`Track D`: Original Data + `Track L`: Literature-Based Research) where researchers control AI involvement across `Level 1`–`Level 6` and reverse-trace any AI-drafted claim back to competing interpretations/storylines, verified tables, executable code/queries, and primary sources.**

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24977075.svg)](https://doi.org/10.5281/zenodo.24977075)
[![License: Apache-2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
[![Format: Dual (Agent Skill + Web Prompt)](https://img.shields.io/badge/Format-SKILL.md_%2B_Web_Prompt-brightgreen.svg)](#quick-start-dual-format)
[![Citation: CFF](https://img.shields.io/badge/Citation-CITATION.cff-orange.svg)](CITATION.cff)

---

## The 3-Second Hook: Why Reverse Engineering Research?

Most AI research tools force a binary choice: write nothing, or auto-generate an opaque manuscript you cannot verify. **RER** turns that upside down:

```text
  [Level 6] Full Paper Draft
     "Medium roast (Agtron 59.0) maximizes sensory quality (R² = 0.946),
      while Ultra_Light remains inconclusive [RESEARCHER CHECK REQUIRED]..."
            │
            ▼  "Step down to Level 3"  (same dataset, same analytical thread)
  [Level 3] 3 Competing Scientific Interpretations
     • Candidate A: Extraction-Window Optimum (EY ~19.8–20.8%)
     • Candidate B: Maillard–Pyrolysis Chemical Balance (Agtron R² = 0.946 > EY R² = 0.720)
     • Candidate C: Statistical Caution (n = 3 pilot, p = 0.0763; ΔTDS = 0.03% ≈ instrument error)
            │
            ▼  "Step down to Level 2"
  [Level 2] Verified Statistical Tables Only (Zero Narrative Spin)
     ANOVA F(3,17) = 80.97, p < 0.001 | Welch Ultra_Light vs Light: p = 0.0763 [CHECK]
            │
            ▼  "Step down to Level 1"
  [Level 1] Executable Python Code + Raw CSV Data
     sample_experiment_data.csv  →  pandas / scipy / matplotlib script you run locally
```

Whether you are a **senior investigator** who only wants reproducible Level 1 Python/query scripts, or an **early-career researcher** who starts at Level 6 to see how a paper hangs together and then steps backward to learn *why* every claim holds (or fails), RER puts **you** in control.

### Why Make RER Public?
Today, scholarly publishing sits in an uneasy split: a small group of AI-literate researchers can already generate manuscripts rapidly while hiding AI use, whereas many traditional researchers still assume AI cannot write rigorous papers and continue judging careers by publication volume. RER brings this reality into the open—not to promote opaque paper generation, but to:
1. **Confront the limits of publication-count rankings** by showing what modern prompts and agentic workflows can already accomplish transparently,
2. **Equip early-career researchers** with a reverse-engineering scaffold (`Level 6 → Level 3 → Level 2 → Level 1`) to practice human judgment, full-text verification, and scientific reflection, and
3. **Shift the conversation** from unenforceable bans toward graduated involvement, auditable provenance, and human epistemic accountability.

---

## Dual-Track Architecture (New in v2.0)

RER v2.0 supports **both** experimental/observational research and literature-based research under one unified workflow—starting with a **single 1-question Fast-Start Gate**: choose **(A) Full Auto (Smart Default)** to jump straight into `Level 6` with zero setup friction, or **(B) Custom Setup** to configure scale, AI level, execution mode, language, and citation thresholds yourself.

| Feature | **Track D — Original Data (`RER-Data`)** | **Track L — Literature-Based (`RER-Lit`, New in v2.0)** |
| :--- | :--- | :--- |
| **Starting Input** | Researcher's own 2D experimental/observational dataset (`.xlsx`/`.csv`) + optional `0–10` prior papers | **A single research topic** *(no original laboratory dataset required)* |
| **Scale & Budget Control** | `30–50` verified refs (4–5 block statistical/multivariate Python battery) | **Scale 1 (Original Article: `30–50` refs)** / **Scale 2 (Review Paper: `80–150` refs)** / **Scale 3 (Custom budget)** |
| **Level 6 Modes** | 3-Pass assembly + live literature audit | **Mode A: `Full Auto`** (one-shot reverse-engineering) or **Mode B: `Guided Gate`** (pauses at 3 human decision checkpoints `◆`) |
| **Drafting Paths** | JACS Original Article prose + 1:1 `M&M ↔ R&D` subchapters | Formula-measured **Path A (IMRaD Data-Driven)** vs. **Path B (Thesis-Driven Narrative)** (`Δ ≥ 15` recommendation) |
| **Reverse-Tracing Loop** | `L6 → L3 (interpretations) → L2 (stats tables) → L1 (Python code)` | `L6 → L4 (outline/full-text audit) → L3 (3 storylines) → L2 (issue-evidence matrix) → L1 (search queries & API code)` |
| **Web Copy-Paste Prompt** | [`prompts/rer_master_prompt.md`](prompts/rer_master_prompt.md) | [`prompts/rer_literature_prompt.md`](prompts/rer_literature_prompt.md) |

---

## How the Workflow Works

```mermaid
flowchart TD
    S0["Step 0: Start Configuration Gate<br/>1) Prior Papers: 0 or 1-10<br/>2) Starting Level: Level 1 - 6"] --> L1
    S0 --> L2
    S0 --> L3
    S0 --> L4
    S0 --> L5
    S0 --> L6

    L1["Level 1: Python Code Only<br/>Executable analysis script"]
    L2["Level 2: Research Results Only<br/>Tables, exact stats, plots (no interpretation)"]
    L3["Level 3: Interpretation Candidates<br/>3-4 competing scientific framings"]
    L4["Level 4: Optimal Analysis & Core Interpretation<br/>Best-fit method + flagged core findings"]
    L5["Level 5: Discussion & Conclusion<br/>Anchored narrative + limitations"]
    L6["Level 6: Full Paper & References<br/>End-to-end draft + provenance-tagged refs"]

    L1 --> SE["Step End: Fixed Transition Prompt<br/>Same analytical direction & verified results"]
    L2 --> SE
    L3 --> SE
    L4 --> SE
    L5 --> SE
    L6 --> SE

    SE -->|"Step Down (Reverse Engineering)"| L3
    SE -->|"Audit Code & Data"| L1
    SE -->|"Step Up (Synthesize)"| L6
    SE -->|"Pivot Framing"| L3
```

### Step 0: Start Configuration Gate (Before Any Writing)
When you attach your dataset (recommended: a clean **1-sheet, 1-2D-table** `.xlsx`/`.csv`) and optional papers, RER never rushes to write prose. It confirms your settings first:
1. **Prior Reference Papers (`0–10`)**:
   - **`1–10` papers attached**: Prioritizes the statistical tests, experimental conventions, and terminology of your reference literature.
   - **`0` papers attached**: Automatically designs a **4–5 block routine analytical battery** (variance/kinetics, global correlation & normalization, unsupervised PCA/clustering, cross-validated linear vs. non-linear modeling, and FDR/VIF/Ridge multivariate diagnostics).
2. **Target AI Involvement Level (`Level 1` – `Level 6`)**: Choose how deeply AI should participate right now.
3. **Experimental Protocol Source for `Materials and Methods` *(Optional)***:
   - **Path A**: Researcher supplies lab notes (apparatus, suppliers, settings, IRB) alongside the Excel/CSV.
   - **Path B**: Inherit protocols from specified reference paper(s).
   - **Path C (Excel-Only)**: Generate illustrative protocol subsections (`2.1–2.3`) with every assumed lab detail explicitly tagged `[ILLUSTRATIVE PROTOCOL — REPLACE WITH ACTUAL LAB SPECS]`.
4. **Target Journal Style *(Optional — default: JACS Original Article narrative flow)***: Enforces genuine academic prose (no `H1/H2/H3` bullet lists, no raw `snake_case` variable names, strict `M&M ↔ R&D` 1:1 subchapters with ≥1 Table/Figure each) and flags journal scope mismatches in the Audit Panel.
5. **Measurement Error & Experimental Controls *(Optional)***: Share instrument repeatability limits (e.g., `±0.03% TDS`) or operator/batch confounders.

### The 6 Levels of AI Involvement

| Level | Name | What You Get | What Is Excluded / Safeguarded |
| :---: | :--- | :--- | :--- |
| **1** | **Python Code Only** | Reproducible Python script tailored to your dataset & methods | No fabricated numbers, no narrative claims |
| **2** | **Research Results Only** | Exact descriptive & inferential tables, effect sizes, visualization specs | **Strictly zero interpretation** |
| **3** | **Interpretation Candidates** | 3–4 distinct scientific interpretations for the researcher to pick, merge, or revise | Never forces a single narrative |
| **4** | **Optimal Analysis & Core Interpretation** | Method selection rationale + core findings & focused interpretation | Mandatory `[RESEARCHER CHECK REQUIRED]` flags |
| **5** | **Discussion & Conclusion** | Structured Discussion & Conclusion linked directly to verified results | Explicit limitations, no overclaiming |
| **6** | **Full Original Article (3-Pass Assembly & Literature Audit)** | **Pass 6A** selective convergent `Conclusion` → **Pass 6B** backward `Conclusion → Introduction` funnel re-alignment → **Pass 6C** live literature verification (**30–50 verified refs**: Open Access priority + ≥3,000-citation classics only, 100% body audit) | Anti-AI-slop JACS prose, zero fabricated DOIs, separated Researcher Audit Panel & Reverse-Traceability Map |

### Built-In Human Epistemic Safeguards (7 Triggers)
Across Levels 2–6, RER locks an **`[RER State Anchor]`** block at the top of every output (preventing statistical drift during multi-turn level switching), separates all audit metadata into an external **Researcher Audit Panel** for Level 5–6 manuscripts, and automatically flags **`[RESEARCHER CHECK REQUIRED]`** whenever it encounters:
- **Borderline significance**: $0.04 \le p \le 0.10$
- **Small sample size**: $n < 5$ in any group or cell
- **Measurement error boundary**: Differences close to or within instrument repeatability tolerance
- **Unobserved data-gap optimum**: Predicted non-linear peak ($x^*$) inside an unmeasured gap between levels
- **Collinearity / suppressor sign-flip**: $\text{VIF} > 10$ or opposite bivariate vs. partial OLS signs → triggers normalized / LOOCV Ridge follow-up
- **Batch / operator confounding & zero-inflation**: Systematic recovery offsets or repeated non-detects (`0`) dominating PCA/clustering
- **No direct assay → no causal overclaim**: Forbids claiming molecular mechanisms are *"proven"* from collinear macroscopic data alone
- **No-execution / no-search fallbacks**: Never fabricates statistics (delivers Level 1 script first) or DOIs (emits `[Literature Verification Query Needed]` slots when web search is unavailable).

### Step End: The Reverse-Tracing Loop
Every single output ends with the same transition question:
> *"Would you like to inspect another AI involvement level based on the same analytical direction and results?"*

- **Step Down (`L6 → L3 → L2 → L1`)**: Audit how a manuscript claim maps to competing interpretations, exact tables, and Python code.
- **Step Up (`L1/L2 → L3/L5/L6`)**: Expand verified results into interpretations, discussion, or a full structured draft.
- **Pivot (`Level 3`)**: Switch or blend scientific framings without redoing your underlying analysis from scratch.

---

## Quick Start (Dual Format)

RER ships in **two synchronized formats** so both non-coding researchers and agent/CLI power users get the exact same workflow:

### Option A — Web Chat (ChatGPT, Gemini, Claude, etc.)
No installation or coding environment required.
1. Open [`prompts/rer_master_prompt.md`](prompts/rer_master_prompt.md) (**Track D: Original Data**) or [`prompts/rer_literature_prompt.md`](prompts/rer_literature_prompt.md) (**Track L: Literature-Based Research**) and copy the English (or Korean) Master Prompt block.
2. Paste it into your web chat alongside your real `.csv`/`.xlsx` dataset + `3–5` reference PDFs (Track D), or simply enter your research topic (Track L).
3. Choose **(A) Full Auto (Smart Default)** for an immediate one-shot `Level 6` run, or **(B) Custom Setup** to select exact scale, level (`1–6`), and human checkpoints.

### Option B — Agent & CLI Environments (Antigravity, Claude Code, Codex, Cursor, Gemini CLI) *(Strongly Recommended for Full Level 6)*
Use the standard Agent Skill in [`skills/rer/SKILL.md`](skills/rer/SKILL.md):
1. Copy `skills/rer/` into your agent's skills directory (or install this repository as a skill source).
2. Point your agent to **your own real experimental dataset** and `3–5` reference PDFs reflecting your intended research direction, then invoke RER.
3. Because the agent executes Python locally, queries OpenAlex/academic search live to audit 30–50 references, and renders high-DPI figures + `.docx` manuscripts directly, you get the full end-to-end **Level 6** pipeline without web-chat output cutoffs.

---

## Quick Practice Test: Experience Full Level 6 Right Away

The best way to experience RER at full strength is to feed in **your own real experimental dataset** together with **`3–5` reference papers that reflect the analytical direction and framing you want to pursue**, start at **`Level 6`**, and then step backward (`Level 6 → Level 3 → Level 2 → Level 1`) using the fixed transition prompt at the end of the output.

### 1) What to Prepare (Provided by You)
1. **RER Workflow**: Load [`skills/rer/SKILL.md`](skills/rer/SKILL.md) in an agent/IDE, or copy the English Master Prompt from [`prompts/rer_master_prompt.md`](prompts/rer_master_prompt.md) into a web chat.
2. **Your Own Real Experimental Dataset (1 file)**: An `.xlsx` or `.csv` file from your own experiment formatted as a **1-sheet, 1-2D-table** dataset.
3. **3–5 Reference Papers Reflecting Your Intended Direction *(User-Supplied — Not Included in This Repo)***: This repository does **not** bundle reference paper PDFs. Please attach `3–5` peer-reviewed PDFs from your own field whose statistical methods, framing, and journal style match the direction you want to take *(if none are attached, RER automatically builds a 4–5 block routine analytical battery from `0` papers)*.

> **Note on the Synthetic Sample File (`examples/sample_experiment_data.csv`)**:
> [`examples/sample_experiment_data.csv`](examples/sample_experiment_data.csv) is an artificially generated **mock dataset** and cannot yield real scientific insights. It is **not recommended** for evaluating RER's real analytical power — use it only as a last-resort dry run if you currently have zero experimental data on hand and simply want to see how the workflow steps operate.

### 2) Copy-Paste Practice Prompt (Attach Your Own Experimental File + 3–5 Reference PDFs)
```text
Start the RER workflow using my attached real experimental dataset and the 3–5 attached
reference papers that reflect the research direction and analytical framing I want to pursue.

- Prior Reference Papers: Prioritize the statistical methods, narrative framing, and terminology of my 3–5 attached papers.
- Starting Level: Level 6 (Full Original Article — 3-Pass assembly + 30–50 verified references).
- Experimental Protocol Source: Path C (Excel-only test; mark assumed lab specs with illustrative tags — switch to Path A if you also attach your real lab protocol notes).
- Target Journal Style: Default (JACS Original Article narrative prose).

(Optional tip for web chat to prevent output-length truncation:
Output Part 1 [verified Python statistics + tables/figure specs + Introduction–Results] first,
then continue in Part 2 with [Conclusion + 30–50 verified references + Researcher Audit Panel].)
```

> **Try Reverse Tracing Immediately After**: Once the `Level 6` manuscript finishes, reply to the transition prompt with **`"Step down to Level 3 and show 3 competing interpretations of the same verified results"`** or **`"Step down to Level 1 and show the exact Python script"`**. You will see how every manuscript claim traces cleanly back to statistics and executable code.

---

## Recommended Environments, Models & Thinking Levels for Full Level 6 (Big 3 Comparison)

While `Level 1–4` works smoothly in standard web chats, unlocking the **full `Level 6` pipeline** (local 4–5 block Python execution + live OpenAlex/web verification of 30–50 DOIs & OA status + high-DPI figures + `.docx` manuscript export) works **dramatically better in an agentic/IDE environment** (e.g., **Google Antigravity** over plain Gemini web chat, **OpenAI Codex** over standard ChatGPT web, and **Claude Code** over plain Claude web).

| Provider | Best Environment *(Full Level 6)* | Web Chat Alternative *(Split / Lighter Level 6)* | Minimum Model Tier *(Recommended Flagship)* | Minimum Reasoning / Thinking Level | Required Capabilities |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Google (Gemini)** | **Google Antigravity** *(or Gemini CLI)* + `SKILL.md` | Gemini web (`gemini.google.com`) + Master Prompt | **Gemini Pro / Thinking tier** *(Antigravity recommended: **Gemini 4 Carbon** or **Orchestrator / Argon**)* | **`High` minimum** *(Pass 6A–6C recommended: **`xHigh`**)* | Local Python / Code Execution + live Web / OpenAlex search |
| **OpenAI (ChatGPT)** | **OpenAI Codex** *(CLI / IDE / Cloud)* + `SKILL.md` | ChatGPT web (`chatgpt.com`, Work / Chat) + Master Prompt | **GPT-6 Sol** minimum *(Recommended: **GPT-6 Astra / Pro**)* | **Reasoning Effort `high` minimum** *(Pass 6A–6C recommended: **`xhigh` / `max`**)* | Python (Data Analysis) + Web Search |
| **Anthropic (Claude)** | **Claude Code** *(CLI / IDE)* + `SKILL.md` | Claude web/desktop (`claude.ai`) + Master Prompt | **Claude Sonnet** minimum *(Recommended: **Claude Opus**, e.g., 5.5 family)* | **Extended / Adaptive Thinking ON + `/effort high` minimum** *(Recommended: **`xhigh` / `max`**)* | Code Execution (Analysis Tool) + Web Search |

> **Practical Notes for Reliable Level 6 Results**
> - **Avoid lightweight or non-thinking modes for Level 6**: Fast/lightweight tiers (Flash-only, Instant, Luna/Terra, Haiku) or `none`/`low` reasoning effort frequently truncate the 4–5 block multivariate battery, skip VIF/Ridge collinearity follow-ups, or drop citations during `Pass 6C`. Always use a **flagship/upper reasoning tier with `High`+ thinking effort** for Level 6.
> - **Splitting turns in Web Chat**: Standard web chats often enforce per-message output limits; asking for `Level 6` in 2–3 consecutive turns preserves full analytical depth and citation auditing.
> - **What changes between Agent/IDE vs. Web Chat**:
>   - **Agent / IDE (`Antigravity`, `Codex`, `Claude Code`)**: Full local Python computation on your Excel/CSV + live OpenAlex/API auditing of 30–50 references + publication-grade PNG figures + formatted `.docx` manuscript in one workspace.
>   - **Web Chat (`Gemini`, `ChatGPT`, `Claude` web)**: Markdown manuscript with verified Python tables and ~10–25 live-checked references (when web search is disabled, RER never fabricates DOIs and emits explicit `[Literature Verification Query Needed]` slots instead).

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
│   ├── rer_master_prompt.md           # Copy-paste web prompt — Track D (EN + KO)
│   └── rer_literature_prompt.md       # Copy-paste web prompt — Track L (EN + KO)
└── examples/
    ├── sample_experiment_data.csv     # Synthetic mock dataset (last-resort dry run only)
    └── walkthrough_L6_to_L1.md        # Condensed structural walkthrough (L6 → L3 → L2 → L1)
```

---

## Read the Structural Walkthrough (Condensed Demo)

Click [`examples/walkthrough_L6_to_L1.md`](examples/walkthrough_L6_to_L1.md) to read a compact, numerically verified walkthrough on synthetic mock data ([`examples/sample_experiment_data.csv`](examples/sample_experiment_data.csv)) illustrating how the reverse-tracing loop works:
- How a borderline linear correlation (`ey_pct` vs. sensory, $r = -0.426, p = 0.0542$) hides a strong quadratic optimum ($R^2 = 0.720$),
- How `[RESEARCHER CHECK REQUIRED]` catches an underpowered pilot group (`Ultra_Light`, $n = 3, p = 0.0763$) and a TDS difference at the refractometer error floor ($\Delta = 0.030\%$),
- How Level 6 claims trace cleanly down to Level 3 competing hypotheses, Level 2 tables, and Level 1 Python code.

> **Important**: `walkthrough_L6_to_L1.md` is intentionally **condensed** (`Condensed` sections, 3 example refs) on synthetic mock data just to keep the reverse-tracing mechanics easy to read on one page. **Actual `RER v1.1.0 Level 6` output is NOT condensed** — it generates a full Original Article (3,500–5,000 words of continuous prose, 1:1 `M&M ↔ R&D` subchapters with tables/figures, 30–50 live-verified references, and a separated Audit Panel). To experience RER's real scientific power, **run it directly on your own real experimental dataset** with `3–5` reference papers matching your research direction — your results will be substantially stronger and more meaningful than any mock-data demo.

---

## Roadmap

- **v1.0.0**: Core 6-level workflow, reverse-tracing loop, dual format (`SKILL.md` + web master prompt), verified coffee-science walkthrough.
- **v1.1.0–v1.1.1**: Battle-tested Track D upgrades from peer-review simulation & real published GC/MS validation — JACS Original Article prose rules, 1:1 `M&M ↔ R&D` subchapters, 4–5 block routine analysis → selective `Conclusion`, Level 6 3-Pass (`Conclusion → Introduction` + 30–50 verified OA / ≥3,000-citation refs), Big 3 model/environment specs, and official Zenodo DOI.
- **v2.0.0 (Current)**: **Dual-Track Expansion (`Track D` + `Track L: Literature-Based Research`)** — adds topic-to-manuscript literature workflow without original lab data, 1-Question Fast-Start Gate (`Full Auto Smart Default` vs. `Custom Setup`), researcher-controlled literature scale presets (`Scale 1: 30–50`, `Scale 2: 80–150`, `Scale 3: Custom`), formula-measured IMRaD vs. Thesis-Driven Narrative fitness scoring, `Full Auto` vs. `Guided Gate ◆`, 9 literature epistemic safeguards (full-text discrepancy audit, publication-type gate, self-disclosure, open-dataset redundancy warning), and consolidated agent execution to minimize terminal approval friction.
- **v2.1 (Planned)**: Domain-specific statistical & ML/DL method-mapping templates and one-click `.docx`/PDF + publication-figure export utilities.

---

## Author, Affiliation & Citation

- **Author**: Seung-Hun Lee — **Science Coffee Institute (SCI)** (*과학커피연구소*) | **ORCID**: [0000-0001-7811-0523](https://orcid.org/0000-0001-7811-0523)
- **YouTube**: [@sciencecoffeeinstitute](https://www.youtube.com/@sciencecoffeeinstitute)
- **Repository**: [github.com/leesh45337/rer](https://github.com/leesh45337/rer)
- **DOI**: [10.5281/zenodo.24977075](https://doi.org/10.5281/zenodo.24977075)
- **License**: Released under the [Apache License 2.0](LICENSE).
- **Citation**: If RER helps your research, coursework, or lab training, please cite this repository using its DOI ([`10.5281/zenodo.24977075`](https://doi.org/10.5281/zenodo.24977075)), GitHub's **"Cite this repository"** button, or the copy-paste formats below:

**APA**
```text
Lee, S.-H. (2026). RER: Reverse Engineering Research — An Open Dual-Track 6-Level AI-Assisted Scientific Research Workflow (Version 2.0.0). Science Coffee Institute (SCI). https://doi.org/10.5281/zenodo.24977075
```

**BibTeX**
```bibtex
@software{lee_2026_rer,
  author       = {Lee, Seung-Hun},
  title        = {{RER: Reverse Engineering Research — An Open Dual-Track 6-Level AI-Assisted Scientific Research Workflow}},
  year         = 2026,
  publisher    = {Zenodo},
  version      = {2.0.0},
  doi          = {10.5281/zenodo.24977075},
  url          = {https://doi.org/10.5281/zenodo.24977075}
}
```
