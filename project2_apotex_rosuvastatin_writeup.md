# Apo-Rosuvastatin (Rosuvastatin Calcium 5/10/20/40mg) Dyslipidemia — SPC Analytics
**Employer:** Apotex Canada | **Role:** Healthcare IT / Data Analytics
**Product:** Apo-Rosuvastatin (Rosuvastatin Calcium 5mg, 10mg, 20mg, 40mg film-coated tablets) — high-intensity statin for dyslipidemia, mixed dyslipidemia, and cardiovascular risk reduction

## Business Context
Apo-Rosuvastatin is a key Apotex generic product targeting the high-volume statin market following patent expiry of Crestor (brand rosuvastatin). As a preferred high-intensity statin per CCS Dyslipidemia Guidelines, rosuvastatin has broad formulary access across provincial drug benefit programs. Monitoring active patient volumes (n=200/month for a larger cohort) and LDL-C response rates (defined as ≥50% LDL-C reduction from baseline) enables Apotex analytics teams to track generic substitution rates, payer uptake, and clinical effectiveness across cardiology, internal medicine, and primary care channels.

## Analytic Approach
Applied SPC using an XmR chart for active patient counts and a p-chart for LDL-C response rates across 24 months.

**XmR Chart — Active Patients:**
- Centre line (mean): 184.2 patients/month
- Control limits via moving range: UCL and LCL at ±3σ (σ = MR̄/1.128)
- OOC signals at months 4, 13, and 21 (OOC values: 264.2, 124.2, 264.8)

**p-Chart — LDL-C Response Rate:**
- Baseline proportion: p̄ = 0.684 (68.4% LDL-C responders), n = 200 evaluable patients/month
- σ_p = √(p̄(1−p̄)/n); UCL/LCL at p̄ ± 3σ_p
- OOC events at months 5, 14, and 22

## Key Findings
- Larger cohort (n=200) produces tighter p-chart limits, enabling detection of genuine shifts in LDL-C response rates
- Month 4 volume surge reflects patent expiry generic formulary substitution acceleration and provincial reimbursement tier reclassification
- Month 13 volume drop reflects COVID cardiology clinic closures, lipid panel monitoring deferrals, and statin adherence disruptions during pandemic
- Month 21 recovery driven by post-COVID cardiovascular risk management re-engagement, atherosclerotic CVD prevention, and CCS guidelines reinforcing high-intensity statin targets
- SPC monitoring supports Apotex commercial team in linking formulary access initiatives to patient-level outcomes trends

## Tools & Methods
Python (NumPy, Matplotlib), XmR control chart, p-chart, SPC methodology, seed 271
