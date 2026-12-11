<h1 align="center">Garcia YEMBE</h1>
<h3 align="center">MSc Actuarial Science & Data Science (AIMAF, Université de Rouen Normandie, 2026)<br>Life & health protection assumptions · P&C pricing · Reserving · Data science</h3>

<p align="center">
  <a href="https://www.garciayembe.com/"><img src="https://img.shields.io/badge/Portfolio-garciayembe.com-0F766E?style=for-the-badge" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/garcia-yembe"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
</p>

---

### About

I recently completed a Master's degree in actuarial science and data science, including a 16-month work-study placement at Société Générale Assurances in protection and creditor insurance. My work there focused on biometric assumptions and led to an experience mortality table adopted for ALM projections. Alongside, I built non-life pricing, reserving and data science projects.

Three principles run through my work: every figure has a source, every modelling choice is a written decision, every result is checked by automated tests, and the limits are stated.

> 🟢 **Open to opportunities** in life & health protection, P&C pricing, reserving and actuarial data science (Paris, France).

---

### Experience

**Société Générale Assurances** · ALM Protection & P&C team · Puteaux, France
*Work-study, 09/2025 – 09/2026 · Internship, 05/2025 – 08/2025*
- Built and validated an experience mortality table for creditor insurance, **adopted as the biometric assumption for ALM projections** (Solvency II and IFRS 17 environment), end to end: data extraction, exposure and claims bases, crude rates (Hoem estimator), graduation (Whittaker-Henderson, Makeham) and extension to extreme ages with a Brass relational model on the TH/TF 00-02 tables.
- Validation with chi-square and sign tests, documented for the team: over the calibration period, **observed deaths 0.61 % above expected**.
- Data extraction in SAS, then migration of the processing to Python; reconciliation of claim amounts between accounting and management databases: **0.13 % gap**.
- Internship: study of biometric (mortality, incapacity/disability) and lapse assumptions; modular SAS macros for lapse calculations in creditor insurance, preparing the migration to Python.

---

### Selected projects

All three projects use **synthetic, simulated or fictitious data**; none relies on real insurer data. Source code is kept private; full write-ups are on my [portfolio](https://www.garciayembe.com/).

**🚗 Telematics pricing and motor reserving (R)** · 2026 · individual project
- Frequency and severity modelling: GLM compared with random forest and calibrated XGBoost, explained with SHAP.
- Out-of-sample gain from telematics: Tweedie deviance −16.61 %, AUC 0.68 → 0.80; gender removed with no loss of performance.
- Reserving: Chain-Ladder and Cape Cod, uncertainty via Mack and ODP bootstrap (TVaR).

**📊 Motor portfolio profitability diagnosis (SAS)** · 2026 · individual project
- Diagnosis of 15,846 policies and 2,069 claims: loss ratio 121.1 %, minimum required increase of +23 % on comprehensive cover, confirmed by capping, confidence intervals and a Poisson-Gamma GLM.
- Data-independent SAS chain (PROC SQL, macro language) checked by 72 automated tests.
- 2010-2013 monitoring on simulated data with 735 injected errors: blind-designed cleaning detected 83.9 % of them.

**🏥 Health pricing, disability reserving and reinsurance (R, Excel)** · 2026 · group project (4 students)
- My part: architecture (model-view-controller) and R engine, with all assumptions as validated inputs, an execution log and a 28-sheet Excel dashboard checked automatically against the engine.
- Health pricing on 10,000 insureds: Poisson and weighted Gamma GLMs, age smoothed with natural splines, gender removed (Test-Achats ruling).
- Disability reserving: Chain-Ladder, Bornhuetter-Ferguson for the latest year, Mack prediction error; 500 k€ xs 150 k€ excess-of-loss treaty and medical inflation stress test.

---

### Tools

<p align="left">
  <img src="https://img.shields.io/badge/-SAS-0080FF?style=flat-square&logo=sas&logoColor=white" height="28" alt="SAS" />
  <img src="https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white" height="28" alt="Python" />
  <img src="https://img.shields.io/badge/-R-276DC3?style=flat-square&logo=r&logoColor=white" height="28" alt="R" />
  <img src="https://img.shields.io/badge/-SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white" height="28" alt="SQL" />
  <img src="https://img.shields.io/badge/-XGBoost-1E8C38?style=flat-square" height="28" alt="XGBoost" />
  <img src="https://img.shields.io/badge/-Excel-217346?style=flat-square&logo=microsoft-excel&logoColor=white" height="28" alt="Excel" />
  <img src="https://img.shields.io/badge/-LaTeX-008080?style=flat-square&logo=latex&logoColor=white" height="28" alt="LaTeX" />
</p>
