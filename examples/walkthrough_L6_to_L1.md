# RER Walkthrough: Reverse-Tracing from Level 6 → Level 3 → Level 2 → Level 1

> [!NOTE]
> **Important Notice — Condensed Structural Demo Only (Not Actual Full Level 6 Output)**
> - This document intentionally shows a **condensed excerpt** (`Introduction`, `Materials & Methods`, and `Discussion & Conclusion` shortened to a few sentences each) using an **artificially generated mock dataset** ([`sample_experiment_data.csv`](./sample_experiment_data.csv)) solely to illustrate how RER's reverse-tracing loop (`Level 6 → Level 3 → Level 2 → Level 1`) works on a single page.
> - **Actual `RER v1.1.0 Level 6` output is NOT condensed**: when run in an agent/IDE environment (e.g., Antigravity, Codex, Claude Code), it produces a full publication-grade Original Article (**3,500–5,000 words** of continuous JACS-style academic prose, 1:1 `M&M ↔ R&D` subchapters with verified tables/figures, backward `Conclusion → Introduction` re-alignment, **30–50 live-verified Open Access / ≥3,000-citation references**, and a separated `[RER Researcher Audit Panel]`).
> - Because synthetic mock data lacks genuine scientific depth, **running RER directly on your own real experimental dataset together with 3–5 reference papers reflecting your intended direction will produce far richer, more accurate, and scientifically meaningful results** than this brief structural demo.

This walkthrough demonstrates the core reverse-tracing mechanics of **RER (Reverse Engineering Research)** on the included synthetic coffee roasting & extraction dataset ([`sample_experiment_data.csv`](./sample_experiment_data.csv), $N = 21$ brews across 4 roast levels: `Ultra_Light` $n = 3$, `Light` $n = 6$, `Medium` $n = 6$, `Dark` $n = 6$).

Every single statistic reported below was computed directly from `sample_experiment_data.csv` via Python. Notice how a researcher can start with a **Level 6 manuscript excerpt**, immediately spot **`[RESEARCHER CHECK REQUIRED]`** flags, and step backward along the **exact same analytical thread** to dissect competing interpretations (**Level 3**), audit the raw result tables (**Level 2**), and inspect the reproducible Python code (**Level 1**).

---

## Step 0: Start Configuration Gate

**User Input**:
- Data attached: `examples/sample_experiment_data.csv` (`agtron_ground`, `brew_temp_c`, `tds_pct`, `ey_pct`, `acidity_score`, `sweetness_score`, `bitterness_score`, `overall_sensory_score`)
- **Prior Reference Papers**: `0` (None — auto-explore appropriate methods)
- **Starting AI Involvement Level**: **`Level 6`** (Full Paper Restructuring & Reference Enrichment)

---

## Level 6 Output: Full Paper Draft & Reverse-Traceability Map

### Title
**Non-Linear Sensory Response to Roast Degree and Extraction Yield in Filter-Brewed Coffee: Evidence for an Intermediate Roast Optimum**

### Abstract
Roast degree strongly modulates coffee bean porosity, soluble extraction, and sensory balance. Across 21 filter-brewed coffee samples spanning four roast categories (`Ultra_Light` to `Dark`, ground Agtron 38.9–85.6; constant brew temperature $93.0^\circ\text{C}$), one-way ANOVA confirmed significant roast-level effects on extraction yield ($F(3, 17) = 90.92, p < 0.001, \eta^2 = 0.941$), total dissolved solids ($F(3, 17) = 79.72, p < 0.001, \eta^2 = 0.934$), and overall sensory score ($F(3, 17) = 80.97, p < 0.001, \eta^2 = 0.935$). Darker roasts monotonically increased extraction yield ($r = -0.963, p < 0.001$) and bitterness ($r = -0.965, p < 0.001$) while reducing acidity ($r = 0.964, p < 0.001$). However, overall sensory quality followed a pronounced inverted-U trajectory best captured by a quadratic model of ground Agtron ($R^2 = 0.946$, predicted peak at Agtron $65.8$) rather than a linear trend ($r = 0.594$), peaking in `Medium` ($86.67 \pm 0.57$) and `Light` ($85.63 \pm 0.57$) roasts and declining sharply in `Dark` roasts ($81.20 \pm 0.72$). Findings for the `Ultra_Light` pilot cohort ($84.27 \pm 0.80$) remain preliminary due to small sample size and borderline significance relative to `Light` roasts (`[RESEARCHER CHECK REQUIRED]`: $n = 3$, Welch's $t(3.05) = -2.64, p = 0.0763$).

### Introduction (Condensed)
Specialty coffee brewing balances physicochemical extraction metrics—Total Dissolved Solids (TDS) and Extraction Yield (EY)—against sensory perception of acidity, sweetness, and bitterness. While darker roasting increases cellular porosity and soluble yield, excessive pyrolysis elevates bitter compounds and degrades organic acids. This study quantifies how ground Agtron color governs TDS, EY, and sensory profiles under fixed thermal conditions ($93.0^\circ\text{C}$) and tests whether overall cup quality follows a linear or non-linear optimum.

### Materials & Methods (Condensed)
Twenty-one filter brews (`Ultra_Light` $n = 3$, `Light` $n = 6$, `Medium` $n = 6$, `Dark` $n = 6$) were evaluated for ground Agtron, TDS (%), EY (%), acidity, sweetness, bitterness, and overall sensory score at $93.0^\circ\text{C}$. Group differences were evaluated with one-way ANOVA ($\eta^2$ effect size) and pairwise Welch's $t$-tests. Linear (Pearson $r$) and second-order polynomial (quadratic $R^2$) models were compared for continuous predictors (`agtron_ground`, `ey_pct`). Epistemic safety flags were applied automatically for $0.04 \le p \le 0.10$, $n < 5$, and differences near typical refractometer repeatability ($\pm 0.02\text{–}0.03\%$ TDS).

### Results (Key Highlights)
1. **Strong monotonic physicochemical shifts**: Ground Agtron correlated strongly negatively with EY ($r = -0.963, p < 0.001$) and TDS ($r = -0.941, p < 0.001$), strongly positively with acidity ($r = 0.964, p < 0.001$), and strongly negatively with bitterness ($r = -0.965, p < 0.001$).
2. **Non-linear sensory optimum**: Overall sensory quality differed strongly across roast groups ($F(3, 17) = 80.97, p < 0.001, \eta^2 = 0.935$), with `Medium` ($86.67 \pm 0.57$) outperforming `Light` ($85.63 \pm 0.57$; Welch's $t(10.00) = -3.15, p = 0.0103$) and `Dark` ($81.20 \pm 0.72$). A quadratic Agtron model explained $94.6\%$ of variance ($R^2 = 0.946$, optimum Agtron $\approx 65.8$).
3. **Flagged Boundary Findings**:
   - **`[RESEARCHER CHECK REQUIRED]` (Small-$n$ + Borderline $p$)**: `Ultra_Light` ($n = 3$, $84.27 \pm 0.80$) vs. `Light` ($n = 6$, $85.63 \pm 0.57$) yielded Welch's $t(3.05) = -2.64, p = 0.0763$. Do not claim `Ultra_Light` is definitively inferior without expanding replicate size ($n \ge 6$).
   - **`[RESEARCHER CHECK REQUIRED]` (Borderline Linear Correlation Masking Curvature)**: Linear Pearson correlation between `ey_pct` and `overall_sensory_score` was borderline ($r = -0.426, p = 0.0542$), whereas quadratic EY regression achieved $R^2 = 0.720$ (predicted peak EY $\approx 19.83\%$).
   - **`[RESEARCHER CHECK REQUIRED]` (Measurement Error Boundary)**: `Light` vs. `Medium` TDS differed by $+0.030\%$ ($1.345\%$ vs. $1.375\%$, $p = 0.0195$), which sits right at typical handheld digital coffee refractometer repeatability ($\pm 0.02\text{–}0.03\%$ TDS). Verify instrument calibration before emphasizing TDS alone over EY ($+1.033\%, p = 0.0001$).

### Discussion & Conclusion (Condensed)
Intermediate roast development (`Medium` to `Light`, Agtron ≈ 59–75; EY ≈ 19.7–20.8%) maximizes perceived sweetness and acidity while containing bitterness, supporting a quadratic optimum rather than a monotonic "higher extraction is better" or "lighter is always better" rule. Future trials should replicate the `Ultra_Light` cohort to $n \ge 6$, randomize brew order to rule out panel drift, and measure refractometer replicate variance explicitly.

### References (Provenance-Tagged)
- `[Suggested Reference — Verify Full Text Before Citation]` Specialty Coffee Association (SCA). *Coffee Brewing Control Chart & Gold Cup Standards* (optimal EY 18–22%, TDS 1.15–1.45%).
- `[Suggested Reference — Verify Full Text Before Citation]` Batali, M. E., Ristenpart, W. D., & Guinard, J.-X. (2020). Brew temperature, at fixed brew strength and extraction, has little impact on the sensory profile of drip brew coffee. *Scientific Reports*. *(Verify full text & exact methodology before citing.)*
- `[Suggested Reference — Verify Full Text Before Citation]` Frost, S. C., Ristenpart, W. D., & Guinard, J.-X. (2020). Effects of brew strength, brew yield, and roast on the sensory quality of drip brewed coffee. *Journal of Food Science*. *(Verify full text before citing.)*

### Reverse-Traceability Map
| Level 6 Claim | Verified Statistic | Traceable Source |
| :--- | :--- | :--- |
| Roast level alters sensory score | $F(3, 17) = 80.97, p < 0.001, \eta^2 = 0.935$ | Level 2 Table 2 / Level 1 Block 3 |
| Inverted-U Agtron optimum | Quadratic $R^2 = 0.946$, peak Agtron $65.8$ | Level 2 Table 4 / Level 1 Block 5 |
| `Ultra_Light` vs. `Light` inconclusive | $n = 3$, $t(3.05) = -2.64, p = 0.0763$ | Level 2 Table 3 / Level 1 Block 4 |
| `Light` vs. `Medium` TDS near error floor | $\Delta = +0.030\%$ TDS, $p = 0.0195$ | Level 2 Table 3 / Level 1 Block 4 |

> **Step End Prompt**: *"Would you like to inspect another AI involvement level based on the same analytical direction and results?"*
> - **Step Down**: Level 3 (interpretations) / Level 2 (tables) / Level 1 (Python code)
> - **Pivot Interpretation**: Level 3

---

## Reverse-Tracing Step 1: User Steps Down `Level 6 → Level 3`

> **User**: *"Step down to Level 3. Before I commit to the Level 6 narrative, show me alternative scientific interpretations for these exact same numbers."*

### Level 3 Output: Multi-Angle Interpretation Candidates (Same Verified Data)

#### Candidate A — Extraction-Window & Solubility Optimization Framing *(Used in Level 6 above)*
- **Core Claim**: Roast degree shifts bean porosity, moving brews across a classic extraction window where EY $\approx 19.8\text{–}20.8\%$ maximizes balance (`Medium` $86.67$, `Light` $85.63$) while over-extraction (`Dark`, EY $21.67\%$) drives excessive bitterness ($7.73$).
- **Supporting Evidence**: Quadratic EY fit $R^2 = 0.720$ (peak $19.83\%$); Agtron–EY $r = -0.963$.
- **Limitations / Flagged Risks**: Cannot separate *roast chemistry* from *extraction yield* because brew recipe/grind was held fixed while roast changed EY monotonically.
- **Follow-Up Experiment**: Adjust grind size per roast level to hold EY constant at $20.0\%$ across all four roasts.

#### Candidate B — Pyrolysis & Sweetness–Bitterness Chemical Balance Framing
- **Core Claim**: Sensory quality is governed directly by roast-induced chemical reactions (Maillard/caramelization peaking in `Medium` sweetness $= 8.65$ vs. thermal degradation & chlorogenic acid lactones/phenylindanes driving `Dark` bitterness $= 7.73$), rather than extraction yield per se.
- **Supporting Evidence**: Quadratic Agtron explains substantially more sensory variance ($R^2 = 0.946$) than quadratic EY ($R^2 = 0.720$); `Medium` achieves peak sweetness ($8.65 \pm 0.19$) while `Dark` collapses in both acidity ($5.75$) and sweetness ($7.02$).
- **Limitations / Flagged Risks**: No direct chemical assay (HPLC/GC-MS) was collected; inference relies solely on sensory descriptors and Agtron color.
- **Follow-Up Experiment**: Quantify organic acids, sucrose, and bitter lactones alongside sensory cupping.

#### Candidate C — Methodological & Statistical Caution Framing (Underpowered Pilot + Instrument Floor)
- **Core Claim**: While `Dark` roast degradation is unmistakable ($p < 0.001$), the apparent superiority of `Medium` over `Light` and `Ultra_Light` could be sensitive to sensory panel preference bias, small pilot sample size (`Ultra_Light` $n = 3$, $p = 0.0763$), and negligible TDS separation between `Light` and `Medium` ($\Delta = 0.030\%$ TDS, near $\pm 0.03\%$ refractometer error).
- **Supporting Evidence**: All three `[RESEARCHER CHECK REQUIRED]` triggers fire specifically at the `Ultra_Light`/`Light`/`Medium` boundary, whereas `Dark` is separated by $>4.4$ sensory points.
- **Limitations / Flagged Risks**: Conservative framing may understate real sweetness gains between `Light` and `Medium` ($+0.50, p = 0.0009$).
- **Follow-Up Experiment**: Run a blinded triangle test between `Light` and `Medium` with $n \ge 12$ replicates and replicate refractometer readings per cup.

> **Step End Prompt**: *"Would you like to inspect another AI involvement level based on the same analytical direction and results?"*

---

## Reverse-Tracing Step 2: User Steps Down `Level 3 → Level 2`

> **User**: *"Step down to Level 2. Show me only the exact verified tables without any narrative interpretation."*

### Level 2 Output: Research Results Only (No Interpretation)

#### Table 1 — Group Descriptive Summary (Mean ± SD)
| Roast Level | $n$ | Agtron (Ground) | TDS (%) | EY (%) | Acidity | Sweetness | Bitterness | Overall Sensory | Flag |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| `Ultra_Light` | **3** | $84.30 \pm 1.25$ | $1.240 \pm 0.030$ | $18.43 \pm 0.35$ | $8.90 \pm 0.20$ | $7.60 \pm 0.20$ | $2.80 \pm 0.20$ | $84.27 \pm 0.80$ | `[RESEARCHER CHECK REQUIRED: n < 5]` |
| `Light` | 6 | $75.03 \pm 1.40$ | $1.345 \pm 0.019$ | $19.72 \pm 0.31$ | $8.65 \pm 0.19$ | $8.15 \pm 0.19$ | $3.35 \pm 0.19$ | $85.63 \pm 0.57$ | — |
| `Medium` | 6 | $59.03 \pm 1.42$ | $1.375 \pm 0.019$ | $20.75 \pm 0.27$ | $7.85 \pm 0.19$ | $8.65 \pm 0.19$ | $4.45 \pm 0.19$ | $86.67 \pm 0.57$ | — |
| `Dark` | 6 | $40.80 \pm 1.49$ | $1.468 \pm 0.023$ | $21.67 \pm 0.30$ | $5.75 \pm 0.27$ | $7.02 \pm 0.23$ | $7.73 \pm 0.33$ | $81.20 \pm 0.72$ | — |

#### Table 2 — One-Way ANOVA Across Roast Levels ($df_1 = 3, df_2 = 17$)
| Variable | $F(3, 17)$ | Exact $p$-value | $\eta^2$ |
| :--- | :---: | :---: | :---: |
| `agtron_ground` | 874.01 | $8.15 \times 10^{-19}$ | 0.994 |
| `tds_pct` | 79.72 | $3.23 \times 10^{-10}$ | 0.934 |
| `ey_pct` | 90.92 | $1.14 \times 10^{-10}$ | 0.941 |
| `acidity_score` | 229.33 | $6.03 \times 10^{-14}$ | 0.976 |
| `sweetness_score` | 70.59 | $8.40 \times 10^{-10}$ | 0.926 |
| `bitterness_score` | 443.42 | $2.46 \times 10^{-16}$ | 0.987 |
| `overall_sensory_score` | 80.97 | $2.85 \times 10^{-10}$ | 0.935 |

#### Table 3 — Key Pairwise Welch's $t$-Tests
| Comparison | Metric | $\Delta$ (B − A) | Welch $t$ ($df$) | $p$-value | Flag |
| :--- | :--- | :---: | :---: | :---: | :--- |
| `Light` vs. `Medium` | `tds_pct` | $+0.030\%$ | $-2.777\ (10.00)$ | `0.0195` | `[RESEARCHER CHECK REQUIRED: Δ ≈ ±0.03% instrument error]` |
| `Light` vs. `Medium` | `ey_pct` | $+1.033\%$ | $-6.163\ (9.88)$ | `0.0001` | — |
| `Light` vs. `Medium` | `overall_sensory_score` | $+1.033$ | $-3.151\ (10.00)$ | `0.0103` | — |
| `Ultra_Light` vs. `Light` | `overall_sensory_score` | $+1.367$ | $-2.639\ (3.05)$ | **`0.0763`** | `[RESEARCHER CHECK REQUIRED: n < 5 & 0.04 <= p <= 0.10]` |

#### Table 4 — Linear vs. Quadratic Association with `overall_sensory_score`
| Predictor | Linear Pearson $r$ ($p$-value) | Linear $R^2$ | Quadratic $R^2$ | Predicted Peak $x$ | Flag |
| :--- | :---: | :---: | :---: | :---: | :--- |
| `agtron_ground` | $r = 0.594\ (p = 0.0045)$ | 0.353 | **0.946** | $65.76$ | Non-linear fit strongly outperforms linear |
| `ey_pct` | $r = -0.426\ (p = \mathbf{0.0542})$ | 0.181 | **0.720** | $19.83\%$ | `[RESEARCHER CHECK REQUIRED: borderline linear p & non-linearity]` |

> **Step End Prompt**: *"Would you like to inspect another AI involvement level based on the same analytical direction and results?"*

---

## Reverse-Tracing Step 3: User Steps Down `Level 2 → Level 1`

> **User**: *"Step down to Level 1. Give me the exact reproducible Python script so I can verify every number locally."*

### Level 1 Output: Executable Python Code Only

```python
"""
RER Level 1 — Reproducible Statistical Analysis Script
Dataset: examples/sample_experiment_data.csv
Requirements: pandas, numpy, scipy, matplotlib
"""

import numpy as np
import pandas as pd
from scipy import stats
import matplotlib.pyplot as plt

# 1. Load dataset & verify schema
df = pd.read_csv("examples/sample_experiment_data.csv")
order = ["Ultra_Light", "Light", "Medium", "Dark"]
metrics = [
    "agtron_ground", "tds_pct", "ey_pct",
    "acidity_score", "sweetness_score", "bitterness_score",
    "overall_sensory_score",
]

# 2. Group descriptive summary + small-n safety check (n < 5)
print("=== GROUP SUMMARY ===")
for g in order:
    sub = df[df["roast_level"] == g]
    n = len(sub)
    flag = " [RESEARCHER CHECK REQUIRED: n < 5]" if n < 5 else ""
    print(f"\n{g} (n={n}){flag}")
    for m in metrics:
        print(f"  {m:22s}: {sub[m].mean():.3f} ± {sub[m].std(ddof=1):.3f}")

# 3. One-way ANOVA & eta-squared across all roast groups
print("\n=== ONE-WAY ANOVA ===")
for m in metrics:
    groups = [df.loc[df["roast_level"] == g, m].values for g in order]
    f_stat, p_val = stats.f_oneway(*groups)
    grand_mean = df[m].mean()
    ssb = sum(len(v) * (v.mean() - grand_mean) ** 2 for v in groups)
    sst = ((df[m] - grand_mean) ** 2).sum()
    eta2 = ssb / sst
    flag = " [RESEARCHER CHECK REQUIRED: 0.04 <= p <= 0.10]" if 0.04 <= p_val <= 0.10 else ""
    print(f"  {m:22s}: F(3,{len(df)-len(order)})={f_stat:.2f}, p={p_val:.4g}, eta2={eta2:.3f}{flag}")

# 4. Pairwise Welch's t-tests with automatic borderline-p and error-floor checks
print("\n=== PAIRWISE WELCH T-TESTS ===")
comparisons = [
    ("Light", "Medium", "tds_pct", 0.03),
    ("Light", "Medium", "ey_pct", None),
    ("Light", "Medium", "overall_sensory_score", None),
    ("Ultra_Light", "Light", "overall_sensory_score", None),
]
for g1, g2, col, err_floor in comparisons:
    x1 = df.loc[df["roast_level"] == g1, col].values
    x2 = df.loc[df["roast_level"] == g2, col].values
    res = stats.ttest_ind(x1, x2, equal_var=False)
    diff = x2.mean() - x1.mean()
    flags = []
    if len(x1) < 5 or len(x2) < 5:
        flags.append("n < 5")
    if 0.04 <= res.pvalue <= 0.10:
        flags.append("0.04 <= p <= 0.10")
    if err_floor is not None and abs(diff) <= err_floor + 1e-9:
        flags.append(f"|Δ| <= measurement error ({err_floor})")
    flag_str = f" [RESEARCHER CHECK REQUIRED: {', '.join(flags)}]" if flags else ""
    print(f"  {g1} vs {g2} ({col}): Δ={diff:+.3f}, t={res.statistic:.3f}, p={res.pvalue:.4f}{flag_str}")

# 5. Linear vs. Quadratic regression for overall_sensory_score
print("\n=== LINEAR VS QUADRATIC FIT ===")
for pred in ["agtron_ground", "ey_pct"]:
    x = df[pred].values
    y = df["overall_sensory_score"].values
    r, p = stats.pearsonr(x, y)
    coeffs = np.polyfit(x, y, 2)  # [b2, b1, b0]
    y_hat = np.polyval(coeffs, x)
    r2_quad = 1 - np.sum((y - y_hat) ** 2) / np.sum((y - y.mean()) ** 2)
    peak_x = -coeffs[1] / (2 * coeffs[0])
    flag = " [RESEARCHER CHECK REQUIRED: 0.04 <= p <= 0.10]" if 0.04 <= p <= 0.10 else ""
    print(f"  {pred:14s}: linear r={r:.3f} (p={p:.4f}), quad R^2={r2_quad:.3f}, peak={peak_x:.2f}{flag}")

# 6. Visualization: Inverted-U Sensory Response to Agtron
fig, ax = plt.subplots(figsize=(7, 4.5))
for g in order:
    sub = df[df["roast_level"] == g]
    ax.scatter(sub["agtron_ground"], sub["overall_sensory_score"], label=f"{g} (n={len(sub)})", s=60)
x_grid = np.linspace(df["agtron_ground"].min(), df["agtron_ground"].max(), 200)
ax.plot(x_grid, np.polyval(np.polyfit(df["agtron_ground"], df["overall_sensory_score"], 2), x_grid),
        linestyle="--", color="black", label="Quadratic fit (R² = 0.946)")
ax.set_xlabel("Ground Agtron Color")
ax.set_ylabel("Overall Sensory Score")
ax.set_title("Roast Degree vs. Overall Sensory Score (RER Level 1 Verification)")
ax.legend()
plt.tight_layout()
plt.savefig("rer_agtron_sensory_curve.png", dpi=300)
```

> **Step End Prompt**: *"Would you like to inspect another AI involvement level based on the same analytical direction and results?"*
> - **Step Up**: Return to Level 2 (tables), Level 3 (competing interpretations), Level 5 (Discussion/Conclusion), or Level 6 (full manuscript)
> - **Pivot Interpretation**: Switch to Candidate B or Candidate C at Level 3 and regenerate Level 5/6 accordingly.
