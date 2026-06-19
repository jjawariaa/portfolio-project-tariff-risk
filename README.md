# Tariff Wars & Financial Exposure
### A Geopolitical Risk Model for US Insurance & Financial Services Firms

**Author:** Jawaria Jaleel · Sewanee: The University of the South, Class of 2027  
**Majors:** Econometrics · Philosophy, Politics & Economics  
**Minor:** Data Science & Business Studies  
**Tools:** Python · STATA · JavaScript  
**Model Version:** v3.0 · June 2026  
**Portfolio Project:** 1 of 12

---

## What This Project Does

This project builds a **Business Risk Exposure (BRE) composite index** that scores 11 key markets on the combined risk they pose to US insurance and financial services firms during a tariff escalation cycle.

It answers three questions:
1. Which markets carry the highest geopolitical + tariff risk for US financial firms right now?
2. Are those rankings *robust* — do they hold across different weight assumptions, or are they artifacts of modeling choices?
3. Does treating the EU as a single exposure bloc misrepresent risk?

**Key finding:** China, Pakistan, and Vietnam rank HIGH under all three weight scenarios tested (Balanced, Tariff-Heavy, Stability-Heavy). These are designated *Robust HIGH*. The EU, previously a single $180B entry, splits into EU-Core (LOW, $130B) and EU-Periphery (MEDIUM, $50B).

---

## Five-Component BRE Formula

```
BRE = 0.30(Tariff Pressure) + 0.25(Political Instability) + 0.20(FX Volatility)
    + 0.15(FinServ Market Closedness) + 0.10(WTO Dispute Penalty)
```

All components are min-max normalized to a 0–100 scale before aggregation. Weights are researcher-assigned, informed by the ICRG composite political risk framework. A three-scenario sensitivity analysis validates that HIGH-tier rankings are robust to weight perturbation.

---

## Data Sources

All values are verified against primary sources. Tariff data is baseline January 2025 (pre-IEEPA escalation).

| Variable | Source | Notes |
|---|---|---|
| Political Stability | World Bank WGI 2024 | Verified via theglobaleconomy.com |
| US Tariff Rate | PIIE tracker + USTR Section 301 | Jan 2025 baseline |
| FX Volatility | IMF International Financial Statistics | Annualized std dev vs USD |
| FinServ Openness | OECD FDI Restrictiveness Index (inverted) | Broad proxy; limitation disclosed |
| US Financial Exposure | BEA DICI 2024 | Indicative estimates only; BEA does not publish bilateral insurance-specific FDI |
| WTO Dispute Active | WTO DS Database (ds.wto.org) | Binary; Appellate Body non-functional since 2019 |
| GDP Forecast 2025 | IMF WEO January 2025 | |

---

## File Structure

```
portfolio-project-1/
│
├── README.md                      ← this file
│
├── analysis/
│   ├── P1_v2_notebook.ipynb       ← PRIMARY: full Python analysis (v2, verified data)
│   └── P1_tariff_risk_model.ipynb ← v1 notebook (baseline)
│
├── stata/
│   ├── P1_v2_stata.do             ← PRIMARY: STATA replication + OLS regression
│   └── P1_tariff_risk_model.do    ← v1 STATA file
│
├── dashboard/
│   ├── P1_v2_dashboard.html       ← PRIMARY: interactive JS dashboard (open in browser)
│   └── P1_dashboard.html          ← v1 dashboard
│
├── charts/
│   ├── P1_chart1_bre_v2.png       ← BRE score bar chart (v2, EU split)
│   ├── P1_chart1_bre_scores.png   ← BRE score bar chart (v1)
│   ├── P1_chart2_bubble.png       ← Tariff rate vs political stability bubble chart
│   ├── P1_chart3_timeline.png     ← Tariff escalation timeline 2017–2025
│   ├── P1_chart4_scatter.png      ← Financial exposure vs BRE scatter
│   ├── P1_chart5_sensitivity.png  ← Sensitivity analysis grouped bar chart
│   └── P1_chart6_eu_split.png     ← EU decomposition chart
│
└── docs/
    ├── P1_Project_Brief.pdf       ← Full 12-section technical brief (submit this)
    ├── P1_Project_Brief.docx      ← Word version of the brief
    ├── P1_Guidebook.pdf           ← Plain-language explainer for non-technical readers
    └── P1_Guidebook.docx          ← Word version of the guidebook
```

---

## How to Run

**Python notebook:**
```bash
pip install pandas numpy matplotlib jupyter
jupyter notebook analysis/P1_v2_notebook.ipynb
```

**STATA:**
Open `stata/P1_v2_stata.do` in STATA and run. No external packages required.

**Dashboard:**
Open `dashboard/P1_v2_dashboard.html` directly in any browser. No server needed.

---

## Version History

| Version | What Changed |
|---|---|
| v1.0 | Baseline model: 10 countries (single EU entry), 4 charts, STATA replication, v1 dashboard |
| v2.0 | EU decomposition (Core vs Periphery), 3-scenario sensitivity analysis, 2 new charts, expanded legal analysis tab |
| v3.0 | Full data verification: all 9 WGI values confirmed against World Bank WGI 2024 primary source; tariff baseline date-stamped Jan 2025; BEA and OECD proxy limitations disclosed; WTO DS543 panel date corrected to Sept 2020 |

---

## Key Limitations

- FX volatility is backward-looking (understates tail risk in managed-rate economies)
- BEA financial exposure figures are indicative estimates, not bilateral insurance-specific data
- OECD FDI index covers all sectors, not insurance specifically
- Weights are researcher-assigned, not empirically optimized
- South Korea 2024 WGI value is estimated (2024 WGI release pending at time of writing)
- WTO dispute flag signals bilateral tension only — the Appellate Body has been non-functional since 2019, making adverse rulings unenforceable

---

## References

Full APA 7th edition reference list with 33 verified sources is in `docs/P1_Project_Brief.pdf` (Section 12).

Key sources: World Bank WGI 2024 · IMF WEO Jan 2025 · PIIE Tariff Tracker · BEA DICI 2024 · OECD FDIRI · WTO DS Database · Bown (2021) · Fajgelbaum et al. (2020) · Bekaert et al. (2014) · Kaufmann & Kraay (2024)

---

*Part of a 12-project analytical portfolio targeting policy analysis, geopolitical risk, and financial strategy roles.*
