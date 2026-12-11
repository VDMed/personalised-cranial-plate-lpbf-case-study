# Personalised Cranial Plates: Design, Additive Manufacturing and Commercial Feasibility

**An engineering and commercial feasibility case study of a patient-specific Ti-6Al-4V ELI cranial plate made by laser powder bed fusion (LPBF): from concept selection and manufacturing workflow to cost modelling, regulation and break-even analysis.**

📖 **[Read the full case study →](CASE_STUDY.md)**

---

## At a glance

| | |
|---|---|
| **Question** | Is a 3D-printed, patient-specific titanium cranial plate technically justified and commercially viable in the UK? |
| **Concepts compared** | A: LPBF Ti-6Al-4V ELI · B: 3D-printed PEEK · C: titanium mesh shaped on a 3D-printed mould |
| **Selected concept** | LPBF titanium, scoring **4.05 / 5** against PEEK (4.00) and moulded mesh (3.55) |
| **Unit manufacturing cost** | **£1,416.32** per accepted implant (bottom-up model) |
| **Break-even** | **96 implants per year** at a £2,200 selling price and £75,000 annual fixed cost |
| **Market share needed** | **≈ 29.4%** of the annualised UK and Ireland titanium cranioplasty segment |
| **Regulation** | UK MDR 2002: Class IIb, or **Class III** if in direct contact with the central nervous system; ISO 13485, ISO 14971, ISO 10993-1, ISO/ASTM 52904 |
| **Conclusion** | Technically feasible, but **not yet proven commercially viable** |

### Skills demonstrated

Additive manufacturing (LPBF) process planning · patient-specific implant design workflow (CT → CAD → AM) · biomaterials selection (Ti-6Al-4V ELI vs PEEK) · weighted decision matrix and sensitivity analysis · bottom-up cost modelling · break-even and market analysis · UK medical device regulation (MDR 2002, ISO 13485, ISO 14971, ISO 10993-1) · risk assessment · patent landscape review · technical writing

---

## 1. The clinical and engineering problem

Cranioplasty rebuilds the skull after decompressive craniectomy, traumatic brain injury, tumour removal or infection. A UK and Ireland registry recorded **255 cranioplasties in 25 neurosurgical units over six months in 2019, 163 of them (64%) titanium** (Fountain et al., 2021).

Patient-specific implants use CT scans and CAD to match each patient's defect. The engineering challenge is to make them **accurate, strong, imaging-compatible, sterilisable, reproducible and affordable**, while still offering enough value to be adopted in a relatively small clinical market.

---

## 2. Concept selection

Three manufacturing concepts were scored against six weighted clinical and engineering criteria (1 = poor, 5 = excellent):

![Weighted concept selection matrix](figures/fig3-2_weighted_concept_matrix.png)

$$S_{j} = \sum_{i=1}^{n} w_{i}\, r_{ij}$$

**Sensitivity analysis:** when the combined weight of imaging compatibility and cost competitiveness rises from 20% to 45%, **PEEK becomes the preferred concept (3.85)**, ahead of moulded mesh (3.55) and LPBF titanium (3.50). The choice therefore depends on clinical and economic priorities, and mechanical, imaging and cost evidence is needed before a final decision.

![Baseline versus alternative weighting](figures/fig3-3_weighting_sensitivity.png)

---

## 3. Design requirements

![Design and manufacturing requirements](figures/fig3-1_design_specifications.png)

Key targets include **≤ 0.5 mm anatomical deviation**, **2–3 mm plate thickness**, and a **100 N distributed load with no yielding (preliminary safety factor ≥ 2)**. All are preliminary and must be verified.

---

## 4. Design and manufacturing workflow

**Digital design:** CT acquisition → segmentation → skull reconstruction (mirroring) → patient-specific CAD → design verification → manufacturing release.

![Patient-specific design workflow](figures/fig4-1_design_workflow.png)

**Manufacturing (8 stages):** build preparation, LPBF printing in Ti-6Al-4V ELI, stress-relief heat treatment, support removal and finishing, inspection, then validated cleaning, sterilisation and packaging.

![LPBF manufacturing workflow](figures/fig5-1_manufacturing_workflow.png)

---

## 5. Cost model

A bottom-up model estimates the cost of one accepted implant, including design labour, machine time, titanium powder, post-processing, inspection and release, plus 15% overhead and a 5% rejection rate.

![Estimated manufacturing cost per plate](figures/fig5-2_cost_table.png)

$$C_{\text{unit}} = \frac{C_{\text{direct}}\,(1 + r_{\text{overhead}})}{1 - r_{\text{reject}}} = \frac{1170 \times 1.15}{0.95} = \text{£}1{,}416.32$$

LPBF printing and titanium powder (£550) are the largest cost driver. All values are illustrative engineering assumptions that require supplier quotations.

![Manufacturing cost breakdown](figures/fig5-3_cost_breakdown.png)

---

## 6. Commercial feasibility

![Break-even analysis](figures/fig7-2_break_even.png)

- **Contribution margin:** £2,200 − £1,416.32 = **£783.68** per implant
- **Break-even:** £75,000 ÷ £783.68 = 95.7, so **96 implants per year**
- **Market share needed:** 96 ÷ 326 annualised titanium procedures ≈ **29.4%**, a substantial penetration against established competitors
- **Sensitivity:** a 15% rise in manufacturing cost raises break-even to **132**; a 10% price cut raises it to **134**

The comparison with published prices is shown below. Implant prices, hospital costs and this manufacturing estimate are different cost categories and should not be compared directly.

![Comparative cranioplasty cost evidence](figures/fig7-1_cost_benchmarking.png)

---

## 7. Regulation and risk

- **UK Medical Devices Regulations 2002:** long-term implantable devices are normally **Class IIb**. Devices in direct contact with the central nervous system are **Class III**, so dural contact must be assessed.
- **Quality and risk:** ISO 13485:2016 (quality management), ISO 14971:2019 (risk management), ISO 10993-1 (biological evaluation), ISO/ASTM 52904:2024 and ASTM F3001 (metal powder bed fusion).
- **Main risks** (from the preliminary risk assessment): LPBF defects and residual stress, anatomical misfit, mechanical or fixation failure, infection or contamination, regulatory delays, and cost overruns.
- **IP:** a preliminary patent search reviewed US20230414367A1 (pending) and EP1806113B1 (expired). A full freedom-to-operate review would be needed before commercialisation.

---

## 8. Conclusion

LPBF offers anatomical customisation and a digitally integrated workflow, but the plate has **not shown clinical superiority** over existing solutions. Because break-even needs **high market penetration**, and clinical savings, procurement demand and total commercialisation costs are unproven, the plate is **not yet commercially viable**.

**Recommended next steps:** mechanical and fatigue testing, biocompatibility testing, confirmation of regulatory classification, comparative clinical validation, and supplier cost verification.

---

## Repository contents

```
personalised-cranial-plate-lpbf-case-study/
├── README.md        ← this summary
├── CASE_STUDY.md    ← full case study text, figures and references
├── LICENSE          ← CC BY 4.0 for my written work and figures
└── figures/         ← 13 figures from the case study
```

*Figure 1.1 (CT-based flap classification) is reproduced from Mee et al. (2022), an open-access article in Frontiers in Surgery, under CC BY 4.0. All other figures are author-developed; Figure 7.2 was redrawn for this repository from the same values.*

---

## Key references

- Fountain, D.M. *et al.* (2021). First report of a multicenter prospective registry of cranioplasty in the United Kingdom and Ireland. *Neurosurgery*, 89(3), 518–526. [doi:10.1093/neuros/nyab220](https://doi.org/10.1093/neuros/nyab220)
- Korhonen, T.K. *et al.* (2025). Outcomes and workflow in a titanium powder bed fusion cranial reparation surgery service. *3D Printing and Additive Manufacturing*, 12(5), 542–552. [doi:10.1089/3dp.2023.0321](https://doi.org/10.1089/3dp.2023.0321)
- Nolden, E.-L. *et al.* (2025). Comparative safety and efficacy of patient-specific versus hand-molded implants in cranioplasty: a systematic review and meta-analysis. *Journal of Clinical Medicine*, 14(24), 8655. [doi:10.3390/jcm14248655](https://doi.org/10.3390/jcm14248655)
- Mee, H. *et al.* (2022). Cranioplasty: A multidisciplinary approach. *Frontiers in Surgery*, 9. [doi:10.3389/fsurg.2022.864385](https://doi.org/10.3389/fsurg.2022.864385)

The full list of 30 references is in [CASE_STUDY.md](CASE_STUDY.md#references).

---

## Author

**Vishnu D A**, MSc Biomedical Engineering (Biomaterials), Newcastle University. Module: MEC8051 Biomedical Additive Manufacturing and Biofabrication.
