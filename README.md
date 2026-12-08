# RER — Reverse Engineering Research

**English** | **[한국어 (Korean)](README_KO.md)**

> **Trace any AI-drafted scientific claim all the way back to competing interpretations, exact statistical tables, executable Python code, and raw data — while choosing your exact AI involvement level (`Level 1`–`Level 6`).**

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

Whether you are a **senior investigator** who only wants reproducible Level 1 Python code, or an **early-career researcher** who starts at Level 6 to see how a paper hangs together and then steps backward to learn *why* every claim holds (or fails), RER puts **you** in control.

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
1. Open [`prompts/rer_master_prompt.md`](prompts/rer_master_prompt.md) and copy the English (or Korean) Master Prompt block.
2. Paste it into your web chat alongside your `.csv` / `.xlsx` dataset (and optionally `1–10` reference PDFs).
3. Answer **Step 0** (Prior papers + Starting Level 1–6) and explore up or down the loop.

### Option B — Agent & CLI Environments (Antigravity, Claude Code, Codex, Cursor, Gemini CLI)
Use the standard Agent Skill in [`skills/rer/SKILL.md`](skills/rer/SKILL.md):
1. Copy `skills/rer/` into your agent's skills directory (or install this repository as a skill source).
2. Point your agent to your local dataset (e.g., `examples/sample_experiment_data.csv`) and invoke RER.
3. Because the agent can execute Python locally, every Level 2–6 statistic is computed directly from your raw data with zero manual copy-paste.

---

## Repository Structure

```text
rer/
├── README.md                          # English overview (this file)
├── README_KO.md                       # Korean overview
├── LICENSE                            # Apache-2.0 License
├── CITATION.cff                       # Academic citation metadata
├── skills/
│   └── rer/
│       └── SKILL.md                   # Agent Skills standard format
├── prompts/
│   └── rer_master_prompt.md           # Copy-paste master prompt for web chat (EN + KO)
└── examples/
    ├── sample_experiment_data.csv     # Coffee roast (Agtron), TDS, EY & sensory dataset (N=21)
    └── walkthrough_L6_to_L1.md        # End-to-end Level 6 → Level 3 → Level 2 → Level 1 demo
```

---

## Try the Included Example

Read [`examples/walkthrough_L6_to_L1.md`](examples/walkthrough_L6_to_L1.md) to see a complete, numerically verified demonstration on [`examples/sample_experiment_data.csv`](examples/sample_experiment_data.csv) showing:
- How a borderline linear correlation (`ey_pct` vs. sensory, $r = -0.426, p = 0.0542$) hides a strong quadratic optimum ($R^2 = 0.720$),
- How `[RESEARCHER CHECK REQUIRED]` catches an underpowered pilot group (`Ultra_Light`, $n = 3, p = 0.0763$) and a TDS difference at the refractometer error floor ($\Delta = 0.030\%$),
- How Level 6 claims trace cleanly down to Level 3 competing hypotheses, Level 2 tables, and Level 1 Python code.

---

## Roadmap

- **v1.0.0**: Core 6-level workflow, reverse-tracing loop, dual format (`SKILL.md` + web master prompt), verified coffee-science walkthrough.
- **v1.1.0 (Current)**: Battle-tested upgrades from peer-review simulation & real published GC/MS validation — JACS Original Article prose rules, 1:1 `M&M ↔ R&D` subchapters, broad 4–5 block routine analysis → selective `Conclusion`, Level 6 3-Pass (`Conclusion → Introduction` backward re-alignment + 30–50 verified Open Access / ≥3,000-citation literature audit), and 7 epistemic safeguards.
- **v1.2 (Planned)**: Domain-specific statistical & ML/DL method-mapping templates (wet-lab biology, food/analytical chemistry, clinical/observational, social sciences) and automated `.docx` + publication-figure export scripts.

---

## Author, Affiliation & Citation

- **Author**: Seung-Hun Lee — **Science Coffee Institute (SCI)** (*과학커피연구소*)
- **YouTube**: [@sciencecoffeeinstitute](https://www.youtube.com/@sciencecoffeeinstitute)
- **Repository**: [github.com/leesh45337/rer](https://github.com/leesh45337/rer)
- **License**: Released under the [Apache License 2.0](LICENSE).
- **Citation**: If RER helps your research, coursework, or lab training, please cite this repository using GitHub's **"Cite this repository"** button or [`CITATION.cff`](CITATION.cff).
