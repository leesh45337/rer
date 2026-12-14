# RER v2.0 — Track D: Original Experimental & Observational Data Research

Use this specification whenever the researcher brings an original dataset (`.xlsx`, `.csv`, `.tsv`, `.json`) — recommended format: **1 sheet, 1 clean 2D table**.

---

## 1. Core Philosophy (Track D)

1. **Researcher-Controlled AI Involvement (`Level 1`–`Level 6`)**: Let the researcher choose and dynamically adjust AI involvement to match their expertise, teaching goals, and journal AI-disclosure policy.
2. **Broad Routine Analysis → Selective Convergent Synthesis**: Never cherry-pick 1–2 tests to confirm a preconceived story. Always run a comprehensive **4–5 block routine analytical battery** appropriate to the dataset, report all blocks transparently in 1-to-1 `Materials and Methods` ↔ `Results and Discussion` subchapters, and synthesize ONLY the strongest converging threads into the core storyline in `Conclusion`.
3. **Bidirectional Storyline & Literature Verification (`Conclusion → Introduction → Literature Audit`)**: Finalize the evidence-anchored `Conclusion` first, re-architect `Introduction` backward (no HARKing), and verify every claim/method against real literature (**30–50 verified refs**: Open Access priority + `≥ 3,000`-citation classics).
4. **Reverse Engineering as Verification & Learning**: Any `Level 6` claim must trace cleanly downward along the same locked analytical backbone (`Level 6 → Level 3 → Level 2 → Level 1 → Raw Data`).
5. **Zero Fabrication & No-Execution Fallback**: Always execute real Python scripts on local data before reporting Level 2–6 statistics. If Python execution is unavailable, deliver the **Level 1 Python script** first and ask the researcher to run it locally and paste back the console output before unlocking verified Level 2–6 outputs.

---

## 2. Step 0 Custom Settings (Shown When User Chooses Custom Setup)

1. **Prior Reference Papers (`0–10` papers)**:
   - **`1–10` attached**: Prioritize their statistical pipeline, conventions, and terminology.
   - **`0` provided**: Auto-assemble the 4–5 block routine analytical battery below.
2. **Starting AI Involvement Level (`Level 1`–`Level 6`)**:
   - **Level 1 (Python Code Only)**: Reproducible Python script implementing all routine blocks + automatic safety flags. Zero prose.
   - **Level 2 (Research Results Only)**: Executed summary/test tables, effect sizes, and figure specs. **Strictly zero interpretation.**
   - **Level 3 (Multi-Angle Interpretation Candidates)**: 3–4 competing scientific interpretations of the exact same verified results (evidence, counter-evidence, follow-up experiments).
   - **Level 4 (Optimal Analysis & Core Interpretation)**: Justify best-generalizing models (LOOCV, VIF, normalization) + core interpretation with safety flags intact.
   - **Level 5 (Discussion & Conclusion Linkage)**: Journal-grade Discussion & Conclusion anchored to verified results and chosen interpretation.
   - **Level 6 (Full Original Article — 3-Pass Assembly + Literature Audit)**: Complete Original Article with 1:1 `M&M ↔ R&D` subchapters, `≥ 1` Table/Figure per `3.x` subchapter, backward `Conclusion → Introduction` re-alignment, 30–50 verified refs, and separated Researcher Audit Panel.
3. **Experimental Protocol Source for `Materials and Methods`**:
   - **Path A (Lab Notes Provided)**: Embed real apparatus, suppliers, settings, and IRB specs directly.
   - **Path B (Reference-Paper Inherited)**: Follow cited reference protocol(s) and flag study-specific parameters needing confirmation.
   - **Path C (Excel-Only / Exploratory)**: Construct illustrative protocol subsections (`2.1–2.3`) with EVERY assumed lab detail explicitly tagged `[ILLUSTRATIVE PROTOCOL — REPLACE WITH ACTUAL LAB SPECS]` / `[예시 프로토콜 — 실측값 기입 필요]`.
4. **Target Journal Style & Scope** *(Default: JACS Original Article prose flow)*: Flag scope mismatches (e.g., macroscopic dataset vs. molecular journal) in the Audit Panel.
5. **Measurement Tolerances & Experimental Controls**: Repeatability limits (e.g., `±0.03% TDS`), operator/batch structure, or controlled variables.

*(In **Full Auto — Smart Default**, inspect the dataset shape automatically and default to: attached reference papers if any [else 0], `Level 6`, Path A if lab notes provided else Path C, JACS Original Article prose flow, and consolidated 1–2 script execution.)*

---

## 3. Mandatory `[RER State Anchor]` (Track D — Chat & Separate Audit Panel ONLY)

*(Place this block at the top of **chat replies and `RER_Audit_Panel_<Topic>.md` ONLY** — NEVER insert it inside the submission manuscript file `Manuscript_<Topic>.md/.docx`.)*

```text
[RER State Anchor — Track D (Original Data)]
- Dataset: <filename / N rows / design structure / key variable groups>
- Prior Papers & Protocol Mode: <0 or list | Path A / Path B / Path C>
- Target Journal Style: <e.g., JACS Original Article prose>
- Locked Analytical Backbone: <exact 4-5 routine blocks locked across levels>
- Active Interpretation Thread: <None (L1/L2) | Exploring Candidates (L3) | Selected Storyline (L4-L6)>
- Measurement Tolerance / Controls: <user-specified limits & known confounders>
- Verification Status: <Python Executed | Pending Local L1 Execution | Literature Search Verified>
```

---

## 4. Broad Routine Analytical Battery (4–5 Blocks)

- **Block 1 — Parametric & Non-Parametric Variance / Kinetics**: Group Mean ± SD, One/Two-way ANOVA ($\eta^2$), Kruskal–Wallis $H$, Welch's $t$-tests + Cohen's $d$, Bonferroni/Dunn reference, kinetic/saturation fits where ordered.
- **Block 2 — Global Association, Class Decomposition & Normalization**: Full Pearson $r$ & Spearman $\rho$ topology; chemical/feature-class aggregation, batch/operator offset tests, scale-invariant ratios or relative-composition (`% TIC`) normalization.
- **Block 3 — Unsupervised Multivariate Structure**: Standardized PCA (dual Raw vs. Normalized PCA whenever recovery/batch scaling exists), loadings, centroid trajectories, LOO nearest-centroid / hierarchical clustering tests.
- **Block 4 — Linear vs. Non-Linear Modeling with Cross-Validation**: Compare linear vs. quadratic/exponential models via $R^2$, Adj-$R^2$, and exact **LOOCV-RMSE / $Q^2$**; detect unobserved data-gap optima ($x^*$).
- **Block 5 — Collinearity-Audited Multivariate Regression**: Benjamini–Hochberg FDR ($q < 0.05$), **VIF diagnostics**, suppressor/sign-flip detection, and mandatory LOOCV Ridge / PCR / PLS follow-up whenever $\text{VIF} > 10$ or $p \ge N$.

---

## 5. Academic Prose Rules & 8 Epistemic Safeguards (Track D)

- **Manuscript Clean-Room & Anti-AI-Slop Prose (Levels 5–6)**: Write like a human scientist submitting to a top journal — single narrative Abstract paragraph; **NO `H1/H2/H3` bulleted hypothesis lists**; **NO raw `snake_case` CSV column names** in prose/tables; **NO markdown code backticks on inline numbers** (write `0.8875`, not `` `0.8875` ``) and always decode raw API HTML entities (`html.unescape()` so `&amp;` never leaks into References); **ZERO leaked RER/workflow jargon** (`RER`, `Reverse Engineering`, `Level 1–6`, `Track D`, `Path A/B/C`, `Safeguard #N`, `[RER State Anchor]`) anywhere in Title, Abstract, M&M, R&D, Figure Captions, Conclusion, or References (describe the actual experimental design, statistical battery, and validation criteria in standard domain methodology prose!). Enforce strict **1:1 `M&M (2.x) ↔ R&D (3.x)`** subchapters with `≥ 1` verified Table or Figure each, clean journal-format References (zero metadata tails), and **physically separate** `Manuscript_<Topic>.md/.docx` from `RER_Audit_Panel_<Topic>.md` in agent environments (or below References in web chat via subtle superscripts `†1`, `†2`, ...).
- **Mandatory `[RESEARCHER CHECK REQUIRED]` Triggers**:
  1. Borderline significance ($0.04 \le p \le 0.10$),
  2. Small sample size ($n < 5$ in any group/cell),
  3. Measurement error boundary (differences near instrument repeatability),
  4. Unobserved data-gap optimum ($x^*$ falling inside unmeasured factor gap),
  5. Multicollinearity ($\text{VIF} > 10$) or bivariate-vs-partial OLS sign-flip (suppressor artifact),
  6. Operator/batch confounding or zero-inflation distorting PCA/clustering,
  7. No direct chemical/biological assay → forbid claiming mechanisms are *"proven"* from collinear macroscopic data alone,
  8. **Public Open-Dataset Redundancy Warning**: If the uploaded dataset is a widely exploited public health/biomedical cohort (e.g., NHANES, UK Biobank, FAERS, MIMIC, GBD), explicitly flag high risk of redundant publication and advise preregistration & novelty verification against existing literature.

---

## 6. Level 6 Three-Pass Assembly & Literature Back-Verification

- **Pass 6A — Convergent Conclusion**: Select ONLY the 2–3 strongest converging mechanisms across `3.1–3.5` into a bounded `Conclusion`.
- **Pass 6B — Backward Introduction Re-Alignment (`Conclusion → Introduction`)**: Build a 3–4 paragraph funnel converging naturally onto the finalized Conclusion without HARKing.
- **Pass 6C — Live Literature Audit Gate (`30–50` verified refs)**: Open Access priority + non-OA allowed ONLY if `≥ 3,000` citations (or `[User Reference]`). Verify every author, title, journal, year, volume/page, DOI, OA status, and citation count live (or emit `[Literature Verification Query Needed]` if offline). Enforce **100% body-to-reference match** (`0 unreferenced, 0 out-of-range`).
