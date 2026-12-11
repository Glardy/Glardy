<h1 align="center">Garcia YEMBE</h1>
<h3 align="center">MSc Actuarial Science & Data Science · Université de Rouen Normandie (AIMAF)<br>Life & health protection · P&C pricing · Reserving · SAS, Python, R</h3>

<p align="center">
  <a href="https://www.garciayembe.com/"><img src="https://img.shields.io/badge/Portfolio-garciayembe.com-0F766E?style=for-the-badge" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/garcia-yembe"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
</p>

> 🟢 **Open to opportunities** in life & health protection, P&C pricing, reserving and actuarial data science · Paris, France

---

### In short

- **Life & health protection**: work-study placement at Société Générale Assurances on technical assumptions (mortality, incapacity, disability), leading to an experience mortality table adopted for ALM projections, and migration of the team's SAS processes to Python.
- **Pricing and reserving**: GLMs and machine learning for pricing; Chain-Ladder, Mack and bootstrap for reserving, applied end to end in personal and group projects.
- **Working method**: every figure is sourced, every modelling choice is documented, results are checked by automated tests, and limits are stated.

---

### Experience

**Société Générale Assurances** · Protection and creditor insurance · Puteaux, France
*Work-study, 09/2025 – 09/2026 · Internship, 05/2025 – 08/2025*
- Built and validated an experience mortality table for creditor insurance, **adopted as the biometric assumption for ALM projections** (Solvency II and IFRS 17 environment): data extraction, exposure and claims bases, crude rates, graduation and validation, documented for the team.
- Data extraction in SAS, then migration of the processing to Python; reconciliation of claim amounts between accounting and management databases.
- Internship: study of biometric (mortality, incapacity, disability) and lapse assumptions; modular SAS macros for lapse calculations, preparing the move to Python.

---

### Selected projects

All projects use **synthetic, simulated or fictitious data**. Code is private; full write-ups are on my [portfolio](https://www.garciayembe.com/).

#### 🚗 Telematics pricing and motor reserving · R · individual
Does driving data improve a motor tariff, and by how much?
- GLM compared with random forest and calibrated XGBoost, explained with SHAP: telematics **cuts Tweedie deviance by 16.61 %** and lifts **AUC from 0.68 to 0.80** out of sample.
- Reserving with Chain-Ladder and Cape Cod; uncertainty via Mack and ODP bootstrap (TVaR).

#### 📊 Motor portfolio profitability diagnosis · SAS · individual
Is the portfolio profitable, and what increase does it need?
- 15,846 policies, 2,069 claims: **loss ratio 121.1 %**, **minimum increase of +23 %** on comprehensive cover, robust to capping, confidence intervals and a Poisson-Gamma GLM.
- Data-independent SAS chain (PROC SQL, macro language) **checked by 72 automated tests**.
- Data quality put to the test: 735 errors injected into simulated 2010-2013 data, cleaning rules written without seeing them, **83.9 % caught**.

#### 🏥 Health pricing, disability reserving and reinsurance · R, Excel · group project
A pricing and reserving engine the whole team could audit.
- My part: model-view-controller architecture and R engine, assumptions as validated inputs, execution log, 28-sheet Excel dashboard checked automatically against the engine.
- Health pricing on 10,000 insureds: Poisson and weighted Gamma GLMs, natural splines on age, gender removed (Test-Achats ruling).
- Disability reserving: Chain-Ladder, Bornhuetter-Ferguson, Mack; 500 k€ xs 150 k€ excess-of-loss treaty and medical inflation stress test.

---

### Tools

<p align="left">
  <img src="https://img.shields.io/badge/-SAS-0080FF?style=flat-square&logo=sas&logoColor=white" height="28" alt="SAS" />
  <img src="https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white" height="28" alt="Python" />
  <img src="https://img.shields.io/badge/-R-276DC3?style=flat-square&logo=r&logoColor=white" height="28" alt="R" />
  <img src="https://img.shields.io/badge/-SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white" height="28" alt="SQL" />
  <img src="https://img.shields.io/badge/-Excel-217346?style=flat-square&logo=microsoft-excel&logoColor=white" height="28" alt="Excel" />
  <img src="https://img.shields.io/badge/-LaTeX-008080?style=flat-square&logo=latex&logoColor=white" height="28" alt="LaTeX" />
</p>
