# Apo-Metformin (Metformin HCl 500/850/1000mg) Type 2 Diabetes — SPC Analytics
**Employer:** Apotex Canada | **Role:** Healthcare IT / Data Analytics
**Product:** Apo-Metformin (Metformin HCl 500mg, 850mg, 1000mg film-coated tablets) — first-line oral biguanide antidiabetic for type 2 diabetes mellitus

## Business Context
Apotex is Canada's largest generic pharmaceutical company, headquartered in North York, Toronto. Apo-Metformin is one of Apotex's flagship generic products, providing affordable first-line metformin therapy to Canada's growing type 2 diabetes population. Monitoring active patient volumes and HbA1c response rates (defined as HbA1c reduction ≥0.5% from baseline at 3 months) enables the commercial analytics team to track generic penetration, formulary positioning, and clinical outcomes across primary care and diabetes clinic networks.

## Analytic Approach
Applied Statistical Process Control (SPC) using an XmR chart for active patient counts and a p-chart for HbA1c response rates across 24 monthly periods.

**XmR Chart — Active Patients:**
- Centre line (mean): 84.2 patients/month
- Control limits calculated via moving range: UCL and LCL at ±3σ (σ = MR̄/1.128)
- Three out-of-control (OOC) signals at months 4, 13, and 21

**p-Chart — HbA1c Response Rate:**
- Baseline proportion: p̄ = 0.724 (72.4% HbA1c responders), n = 100 evaluable patients/month
- σ_p = √(p̄(1−p̄)/n); UCL/LCL at p̄ ± 3σ_p
- OOC events at months 5, 14, and 22

## Key Findings
- Active patient volume OOC surge (month 4) correlates with expanded provincial formulary listing and primary care channel activation following CDA/Diabetes Canada T2DM first-line guideline reinforcement
- Volume drop below LCL (month 13) reflects COVID-19 primary care clinic disruption and diabetes monitoring deferral
- Post-COVID recovery (month 21) driven by T2DM management backlog, obesity-T2DM comorbidity burden, and expanded pharmacy dispensing
- HbA1c response rate OOC events provide diabetes care teams with signals for patient adherence and dose-titration intervention
- SPC framework enables Apotex field analytics team to distinguish common-cause from special-cause variation in generic penetration metrics

## Tools & Methods
Python (NumPy, Matplotlib), XmR control chart, p-chart, SPC methodology (Wheeler & Chambers), seed 270
