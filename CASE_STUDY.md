# Personalised Cranial Plates: A Case Study

*MEC8051 Biomedical Additive Manufacturing and Biofabrication, MSc Biomedical Engineering. Full case study text with minor corrections (two typing errors, one figure number, one sentence in the abstract, and a redrawn Figure 7.2). A shorter summary is in the [README](README.md).*

## Abstract

The case study critically evaluates the technical feasibility, additive manufacturing needs and commercial viability of a patient-specific Ti-6Al-4V ELI cranial plate printed on a laser powder bed fusion (LPBF) machine. A weighted concept selection matrix compared LPBF titanium, three-dimensional (3D)-printed polyetheretherketone (PEEK) and moulded titanium mesh against six engineering and clinical criteria. The greatest baseline score (4.05/5) was registered with LPBF titanium, but sensitivity analysis showed that PEEK would be better when the weighting of imaging compatibility and cost competitiveness is increased. The suggested production process combines computed tomography (CT), computer-aided design (CAD), the LPBF process, and post-processing and quality control. An estimated bottom-up cost model estimated manufacturing cost at £1,416.32 per accepted implant. At a selling price of £2,200 and a fixed cost of £75,000 per annum, the break-even point is 96 implants per year, which is about 29.4% of the annualised historical titanium cranioplasty segment of all participating centres in the UK and Ireland. Control classification, biological safety, manufacturing validation and lifecycle risks were also evaluated. Despite possible benefits of LPBF in anatomical customisation and manufacturing flexibility, the comparative clinical effectiveness as well as lifecycle savings have not been proven. The proposed cranial plate is therefore not yet demonstrably commercially viable, requiring further mechanical testing, clinical evaluation, supplier cost verification and procurement evidence before adoption.

## 1. Introduction and Clinical Need

### 1.1 Background and Clinical Context

Cranioplasty is a procedure to rebuild cranial integrity after decompressive craniectomy, traumatic brain injury, tumour resection or infection. Traditional reconstruction uses autologous bone, polymethylmethacrylate (PMMA), titanium or polyetheretherketone (PEEK), have anatomical, mechanical or clinical drawbacks (Nolden et al., 2025; Di Cosmo et al., 2025). Between June and November 2019, Fountain et al. (2021) documented 255 new insertions of cranioplasty in 25 UK and Irish neurosurgical units, 163 of which were titanium reconstructions (64%). The six-month increase indicates an estimated 510 new procedures every year, provided the rate remains the same. This historical estimate implies a niche market as opposed to evaluated current demand.

**Figure 1.1 CT-based classification of craniectomy flap conditions.**

![Figure 1.1 CT-based classification of craniectomy flap conditions.](figures/fig1-1_ct_flap_classification_mee2022.png)

*(Source: Mee et al., 2022). Reproduced from an open-access article in Frontiers in Surgery under the Creative Commons Attribution (CC BY 4.0) licence: [doi:10.3389/fsurg.2022.864385](https://doi.org/10.3389/fsurg.2022.864385).*

### 1.2 Clinical Need and Engineering Problem

Patient-specific cranial implants use computed tomography (CT) and computer-aided design (CAD) to reproduce defect geometry and plan fixation before surgery. Digitally assisted reconstruction is shown to be possible in clinical practice (Ebel et al., 2023; Korhonen et al., 2025). However, anatomical accuracy needs to be traded off with mechanical integrity, image compatibility, sterilisation, reproducibility in manufacturing quality and cost. The task of the engineer is thus to design a repeatable implant which satisfies quantifiable safety and performance criteria and provides enough value to be worth adopting into a comparatively small clinical market.

### 1.3 Aim and Scope of the Case Study

This case study aims to critically evaluate the design, additive manufacturing and commercial feasibility of a patient-specific Ti-6Al-4V ELI cranial plate manufactured using laser powder bed fusion (LPBF). This study compares alternative materials and production methods, preliminary engineering specifications and studies the production demands. It then compares the costs of manufacturing, regulatory requirements, lifecycle risks and commercial competitiveness. Particular focus is given to determining whether the suggested implant is technically justified in comparison to the current way of reconstruction without creating imbalanced costs of manufacturing and patient-safety issues (Ekşi Altan et al., 2025; ASTM International, 2021).

## 2. State of the art and clinical evidence

### 2.1 Existing Cranioplasty Treatments and Clinical Limitations

Autologous bone is biologically compatible, although it can be resorbed, whereas synthetic materials vary in terms of anatomical conformity, imaging features, mechanical strength and price (Mee et al., 2022; Peng et al., 2024). Evidence provided by Nolden et al. (2025) and Di Cosmo et al. (2025) can be applicable to patient-specific reconstruction, but the study design and the clinical population vary, which does not allow making direct comparisons. Selection of implants should thus consider a balance between surgical needs, risk of complications and cost of life cycle instead of presuming that personalised titanium is clinically superior (Flores-Sanchez et al. 2025).

**Figure 2.1 Comparative assessment of existing cranioplasty solutions**

![Figure 2.1 Comparative assessment of existing cranioplasty solutions](figures/fig2-1_existing_solutions.png)

*Source: Author-developed synthesis based on Nolden et al. (2025), Peng et al. (2024), Ashraf et al. (2022) and Di Cosmo et al. (2025).*

### 2.2 Patient-Specific Implants and Additive Manufacturing

Patient-specific cranioplasty combines CT segmentation, computer-aided design (CAD) and digital manufacturing to recreate the cranial geometry and plan fixation prior to surgery. Ebel et al. (2023) review clinical outcomes related to digitally assisted reconstruction, but individual studies are unable to determine dominance in relation to implant materials.

Alternative approaches include 3D-printed PMMA moulds and patient-specific templates for shaping titanium mesh (Ashraf et al., 2022; Kinsman et al., 2020). It is also shown by commercial cranial reconstruction systems that personalised implants already compete in an established specialist market; therefore, anatomical customisation in itself is not a unique commercial benefit.

Direct production of complex Ti-6Al-4V geometries is made possible through laser powder bed fusion (LPBF). Ekşi Altan et al. (2025) research customised porous titanium implants, whereas Korhonen et al. (2025) study titanium powder-bed-fusion reconstruction procedures. However, the potential benefits should be weighed against the residual stress, surface finish, inspection needs, imaging artefacts and manufacturing expenses.

### 2.3 Patent Landscape and Unmet Engineering Need

Preliminary examination of the intellectual property was done using Google Patents to find intellectual property concerning patient-specific cranial implants, anatomical modelling and fixation. Two pertinent patent publications were reviewed. The University of Cincinnati (2023) US20230414367A1 outlines automated design of implants by DICOM imaging, skull mirroring and mould generation. EP1806113B1 by Lerch (2013) deals with personalised cranial implants and fixation with titanium. These technologies indicate the presence of intellectual property in digital reconstruction and design of implants.

**Table 2.1 Preliminary Patent Search and Relevant Publications**

| Search focus | Patent publication | Verified numerical findings | Reported status |
|---|---|---|---|
| Patient-specific cranial implant design | US20230414367A1 | 20 claims examined | Pending (subject to current legal-status verification) |
| Customised cranial implants and titanium fixation | EP1806113B1 | 5 claims; 2 publication versions | Expired (subject to jurisdictional verification) |
| Total relevant patent publications reviewed | 2 | 25 claims across both publications | Mixed |

Source: Author's analysis of patent publications US20230414367A1 (2023) and EP1806113B1 (2013), retrieved through Google Patents.

Even though EP1806113B1 is mentioned as expired, US20230414367A1 is pending. Both records do not in and of themselves determine whether the proposed LPBF titanium plate infringes enforceable claims. To operate freely thus necessitates jurisdiction-based evaluation of active patent families, claims and manufacturing procedures prior to commercialisation.

### 2.4 NICE Guidance and Clinical Evidence Gaps

NICE (2013) offers advice on tailor-made titanium implants in orofacial reconstruction (HTG307), although this does not directly determine the safety or efficacy of LPBF cranial plates. NICE (2023) NG232 focuses on the evaluation and initial treatment of head injuries, along with CT scans, but not the choice of cranioplasty implants. Clinical evidence is also to be treated with caution as the nature of implant materials, patient characteristics and outcome measures vary across studies (Di Cosmo et al., 2025; Nolden et al., 2025). The proposed implant should be compared further with infection and revision rates, long-term durability and lifecycle costs before it can be suggested for adoption in routine clinical practice.

## 3. Product requirements and concept selection

### 3.1 Engineering Design Requirements

The proposed cranial plate should be able to provide an anatomical shape and mechanical stability, be biologically safe and be compatible with clinical imaging. The CT data will be converted into patient-specific geometry, and fixation sites will be approved during surgical planning. Preliminary implant deformation and stress distribution may be assessed with the help of finite element analysis (FEA) (Huys et al., 2021). Figure 3.1 sets quantifiable engineering objectives based on risk-based device development and material standards. They are tentative values that must be verified with design-specific values in clinical use (ASTM International, 2021; ISO, 2019).

**Figure 3.1. Preliminary engineering design specifications for the proposed cranial plate**

![Figure 3.1. Preliminary engineering design specifications for the proposed cranial plate](figures/fig3-1_design_specifications.png)

*Source: Author-developed preliminary requirements informed by Huys et al. (2021), ASTM International (2021), ISO (2019) and ISO (2025).*

### 3.2 Alternative Design Concepts

Three manufacturing concepts are evaluated. Concept A uses laser powder bed fusion (LPBF) to create a personalised Ti-6Al-4V ELI implant. It offers geometric flexibility but requires stringent process control and post-processing (Ekşi Altan et al., 2025).

Concept B uses a patient-specific PEEK implant being produced via an appropriate polymer processing pathway. PEEK is radiolucent and can be anatomically customised, whereas its mechanical behaviour, manufacturing specifications and clinical performance vary from titanium (Peng et al., 2024).

Concept C uses a patient-specific mould made of 3D-printed material to shape traditional titanium mesh. This avoids direct metal printing but depends on forming accuracy and subsequent dimensional inspection (Kinsman et al., 2020).

### 3.3 Weighted Concept Evaluation and Selection

A weighted decision matrix is used to compare the three concepts to six clinical and engineering criteria. The rating is between 1 (poor) and 5 (excellent) and the total of criterion weights is 100%. Scores are evidence-based engineering judgements at an early stage and not experimental performance. A sensitivity analysis is conducted on how the relative importance of imaging and cost to concept selection varies:

$$S_{j} = \sum_{i=1}^{n} w_{i}\, r_{ij}$$

where $w_i$ is the criterion weight expressed as a decimal and $r_{ij}$ is the rating of concept j against criterion i.

**Figure 3.2 Weighted Concept Selection Matrix**

![Figure 3.2 Weighted Concept Selection Matrix](figures/fig3-2_weighted_concept_matrix.png)

*Source: Author-developed preliminary scoring informed by Huys et al. (2021), Ekşi Altan et al. (2025), Peng et al. (2024), Kinsman et al. (2020) and Zhang et al. (2023).*

The cited studies inform the criteria, but do not directly validate every numerical rating. In particular, the cost and manufacturing-feasibility scores require supplier evidence.

**Figure 3.3 Sensitivity of Concept Selection to Alternative Weightings**

![Figure 3.3 Sensitivity of Concept Selection to Alternative Weightings](figures/fig3-3_weighting_sensitivity.png)

*(Self-developed)*

LPBF titanium is leading under the conditions of baseline weights (4.05/5), with 3D-printed PEEK (4.00/5) and moulded titanium mesh (3.55/5) directly behind it. However, increasing the combined weighting of imaging compatibility and cost competitiveness from 20% to 45% changes the preferred concept to PEEK (3.85/5), compared with titanium (3.50/5) and moulded mesh (3.55/5). This shows that there is sensitivity of concept selection to clinical and economic priorities. Mechanical validation, imaging evaluation and confirmed manufacturing costs is therefore necessary to be made before final selection.

## 4. Product design and AM process justification

### 4.1 Patient-Specific Digital Design Workflow

Patient-specific cranial plate development begins with computed tomography (CT) imaging, followed by DICOM data segmentation to isolate the skull and identify the defect boundaries. Mirroring is used to provide an initial surface of reconstruction to be refined with computer-aided design (CAD) where the contralateral anatomy is appropriate. The implant geometry would then be adjusted to match anatomically, peripheral fixation and the suggested 2-3 mm thickness. The design must be reviewed by the clinicians and be dimensionally checked against the reconstructed skull model before it is manufactured. This workflow is capable of assisting with individualised geometry and is not used to remove segmentation errors or ensure surgical fit (Ebel et al., 2023; Korhonen et al., 2025).

**Figure 4.1 Proposed patient-specific cranial implant design workflow**

![Figure 4.1 Proposed patient-specific cranial implant design workflow](figures/fig4-1_design_workflow.png)

*(Source: Author-developed)*

### 4.2 Material Selection and Implant Geometry

Ti-6Al-4V ELI is selected for the proposed LPBF cranial plate because of its high mechanical strength, corrosion resistance and established use in medical implants. Nevertheless, its elastic modulus is much greater than that of the cranial bone, which may cause stiffness mismatch. PEEK is directly 3D-printable to offer a lower-modulus counterpart with effective imaging properties, but mechanical performance is conditional on processing conditions (Zhang et al., 2023; Fuckner et al., 2024). Indicative material properties are compared in Figure 4.2. The implant proposed has a solid 2-3 mm plate on the periphery with fixation properties; porous titanium is a possible future design and not a presumed characteristic of the original product.

**Figure 4.2 Indicative Material Properties Relevant to Cranial Implant Selection**

![Figure 4.2 Indicative Material Properties Relevant to Cranial Implant Selection](figures/fig4-2_material_properties.png)

*(Sources: Li et al., 2014; FW Metals, 2025; Zhang et al., 2023).*

These are not design-allowable but indicative values. Specifically, titanium characteristics are reliant on LPBF processing and post-processing, whereas printed PEEK characteristics are reliant on print orientation and control. The ultimate material choice thus necessitates implant-specific mechanical testing instead of the choice made according to the published bulk-material properties (Fuckner et al., 2024).

**Figure 4.3 Conceptual patient-specific LPBF titanium cranial plate showing the proposed solid geometry and peripheral fixation features**

![Figure 4.3 Conceptual patient-specific LPBF titanium cranial plate showing the proposed solid geometry and peripheral fixation features](figures/fig4-3_conceptual_plate_geometry.png)

*(Source: Author-developed)*

### 4.3 LPBF Manufacturing Strategy

The patient-specific Ti-6Al-4V ELI cranial plate is manufactured using laser powder bed fusion (LPBF). The orientation of the building and the placement of support should reduce distortion, shield the anatomical contact surface and ensure access for support removal. Laser power, scanning speed, hatch spacing and thickness of the layer must be set using a qualified machine-specific process instead of being considered to be universal settings.

After printing, the implant is also subjected to a qualified heat treatment for stress relief to minimise remaining stresses prior to support removal and finishing. Hot isostatic pressing (HIP) needs to be considered for internal porosity or fatigue demands warranting extra treatment, but its use must be supported by validation. Finishing operations involve surface finishing, removal of powder, dimensional inspection and cleaning. The entire production path should not lose the desired geometry and display consistent material quality (ASTM International, 2021; ISO, 2023).

### 4.4 Engineering Verification and Quality Assurance

The proposed ≤0.5 mm anatomical deviation should be measured by three-dimensional scanning, and the 2-3 mm plate thickness should be verified by calibration measurements. The proposed 100 N loading case will first be tested by the use of finite element analysis (FEA), then the deformation, stress resistance and fixation integrity will be physically tested. This load case is an initial supposition that needs to be clinically justified.

Powder traceability, records on the process, material testing, surface inspection and confirmation of powder removal should be part of the quality control of LPBF, which is consistent with ASTM F3001 and ISO/ASTM 52904:2024. Magnetic resonance safety and imaging artefacts should be evaluated individually, whereas sterilisation should be based on a validated procedure. These engineering tests would aid in design verification, but would not solely indicate long-term clinical safety or effectiveness (ASTM International, 2021; ISO/ASTM, 2024).

## 5. Manufacturing workflow and cost estimation

### 5.1 Manufacturing Workflow

The manufacturing of the proposed patient-specific Ti-6Al-4V ELI cranial plate will necessitate a digital manufacturing and quality-assurance workflow. A biomedical design engineer will divide CT data, recreate the cranial defect and create a patient-specific CAD model to be reviewed by the clinical authorities and approved. The approved design then becomes a manufacturing file. Korhonen et al. (2025) review titanium powder-bed fusion cranial reconstruction, and Jeyaraj and Yadav (2025) write about the topicality of patient-specific digital planning.

The implant is then placed in the LPBF build chamber, and supports are fitted to reduce distortion and remove them easily. Printing involves using qualified Ti-6Al-4V ELI powder and regulated machine parameters in accordance with ASTM International (2021). After the first loose-powder recovery, the implant is subjected to qualified heat stress relief treatment followed by removal of the support and finalisation.

**Figure 5.1 Proposed eight-stage LPBF cranial implant manufacturing workflow, from CT-based planning to inspection, validated cleaning, sterilisation and final release.**

![Figure 5.1 Proposed eight-stage LPBF cranial implant manufacturing workflow, from CT-based planning to inspection, validated cleaning, sterilisation and final release.](figures/fig5-1_manufacturing_workflow.png)

*(Source: Author-developed)*

### 5.2 Stagewise Manufacturing Cost Estimation

A bottom-up cost model approximates the manufacturing cost of a single patient-specific LPBF cranial plate, including design labour, machine operation, titanium powder, post-processing, inspection and device release. Since the UK supplier quotations are not directly comparable, the values in Figure 5.2 are illustrative engineering assumptions in GBP.

**Figure 5.2 Estimated Manufacturing Cost per Patient-Specific LPBF Cranial Plate**

![Figure 5.2 Estimated Manufacturing Cost per Patient-Specific LPBF Cranial Plate](figures/fig5-2_cost_table.png)

*(Source: Author-developed Assumptions)*

The total expected manufacturing cost is calculated as:

$$C_{\text{unit}} = \frac{C_{\text{direct}}\,(1 + r_{\text{overhead}})}{1 - r_{\text{reject}}}$$

$$C_{\text{unit}} = \frac{1170 \times 1.15}{0.95} = \text{£}1{,}416.32$$

The cost of £1,416.32 is an estimated cost of manufacturing expenditure in relation to accepted implants, plus a 15% overhead allocation and a 5% rejection rate. It does not cover the initial product development, regulatory approval, clinical evaluation, distribution and hospital treatment costs. As a result, the estimate cannot be construed as a proven business quote or the overall cost of cranioplasty.

### 5.3 Manufacturing Feasibility and Sensitivity Analysis

The cost model assumes a £45/hour LPBF machine rate and a 5% rejection rate, both requiring supplier validation. The main cost drivers are shown in Figure 5.2, and the unit cost could change depending on the variation in machine utilisation, the duration of building and the amount of money spent on post processing. Despite the technical feasibility of the manufacturing route of LPBF, commercial feasibility requires demonstrated process parameters, uniform production quality and supplier quotation reliability. Reductions in costs should not be at the expense of inspection, traceability or quality assurance requirements of long-term implantable devices (ISO, 2016; ISO/ASTM, 2024).

**Figure 5.3 Illustrative manufacturing cost breakdown per accepted patient-specific LPBF titanium cranial plate**

![Figure 5.3 Illustrative manufacturing cost breakdown per accepted patient-specific LPBF titanium cranial plate](figures/fig5-3_cost_breakdown.png)

*(Source: Author-developed)*

### 5.4 Manufacturing Scalability and Cost Limitations

Despite LPBF allowing patient-specific cranial implants involving complex geometries, scalability in manufacturing is limited by the availability of machines, preparation of the build, and post-processing and quality-assurance needs. The batch manufacturing might help better utilise equipment and minimise costs of machines per implant, but the present model presupposes a single implant in one build, and 10 machine hours on one plate. Hence, the estimated cost per accepted implant (£1416.32) does not include potential savings on batching.

## 6. Product lifecycle, regulation and risk management

### 6.1 Product Development and Lifecycle Management

The proposed titanium cranial plate with patient specifications must have a managed development lifecycle that includes the design of the plate and its clinical implementation and monitoring in the market. After anatomical reconstruction using CT, prototype implants need to be verified in terms of dimensions, finite element analysis (FEA) and mechanical testing to determine their compliance with established engineering requirements. Huys et al. (2021) emphasise the use of computational assessment during the design of implants in patients, but the simulation cannot be used as a determinant of clinical safety. A typical commercial life cycle includes development and regulatory preparation (Years 0-2), introduction (Years 2-3), growth (Years 3-5) and maturity or redesign (Years 5-10). These periods are planning assumptions and not the long-term service life of the implant. Improvements should be informed by post-market surveillance, investigation and corrective actions regarding complaints (ISO, 2016; ISO, 2019). Future porous titanium designs may reduce effective structural stiffness and improve stiffness matching with cranial bone. However, their mechanical strength, fatigue resistance and clinical performance require further validation (Ekşi Altan et al., 2025).

### 6.2 Regulatory and Quality-Management Requirements

The proposed titanium cranial plate must adhere to the UK Medical Devices Regulations 2002. Schedule 9, Rule 8, long-term implantable devices are normally considered as Class IIb. However, Class III is applied to those devices that come in direct contact with the central nervous system. Since the area of contact of the cranial plate can be the dura mater, the outer meningeal covering, Class III should be taken into account. The intended anatomical contact must be confirmed prior to commercialisation to ensure final classification, the design of the device and the regulatory interpretation (MHRA, 2026).

The quality-management framework is offered by ISO 13485:2016, and the systematic risk management is assisted by ISO 14971:2019. ISO 10993-1 guides biological evaluation, and ISO/ASTM 52904:2024 addresses metal powder-bed fusion process controls (ISO, 2016; ISO, 2025; ISO, 2019; ISO/ASTM, 2024). Prior to entering the market, the manufacturer is required to set out the relevant conformity-assessment route and show relevant design validation, manufacturing validation, sterilisation assurance and post-market surveillance.

### 6.3 Risk Assessment and Future Development

The potential risks include anatomical incompatibility, mechanical failure, contamination, infection and improper identification of implants. These hazards demand preventive engineering controls that are backed up by recorded verification procedures. The ISO/TR 24971 offers suggestions on how the principles of risk management can be used when developing medical equipment (ISO, 2020).

**Table 6.1 Preliminary risk assessment for the proposed patient-specific titanium cranial plate**

| Risk | Likelihood | Impact | Proposed mitigation |
|---|---|---|---|
| LPBF defects and residual stresses | Medium | High | Qualified process parameters, stress-relief treatment and defect inspection |
| Anatomical misfit | Medium | High | Clinical CAD approval and 3D dimensional verification |
| Mechanical or fixation failure | Low | High | FEA, physical load testing and fixation-strength assessment |
| Infection or contamination | Medium | High | Validated powder removal, cleaning and sterilisation |
| Regulatory approval delays | Medium | High | Early device classification, technical documentation and conformity-assessment planning |
| Manufacturing cost overruns | Medium | Medium | Supplier quotations, production trials and rejection-rate monitoring |

Source: Author-developed preliminary assessment informed by ISO 14971:2019 (ISO, 2019).

The proposed controls should be confirmed with the help of documented testing, process qualification and continuous monitoring. The residual risks are to be evaluated after any changes in design, manufacturing variations and post-market responses, according to ISO 14971:2019 (ISO, 2019).

## 7. Commercial Benchmarking and Viability

### 7.1 Benchmarking Against Existing Cranioplasty Solutions

Prices of published cranioplasty differ significantly across the implant material, procurement method and healthcare environment. Nolden et al. (2025) reported titanium patient-specific implant prices of US$5,627–7,858, compared with US$14,414–27,902 for PEEK and US$398–5,565 for PMMA. Converted into GBP using the stated exchange-rate assumptions, titanium implants cost approximately £4,222–5,896, PEEK £10,816–20,936 and PMMA £299–4,176. A study by Binhammer et al. (2020) indicated the average Canadian hospital expenses of CAD$31,956 on custom titanium and CAD$18,335 on manually shaped titanium, which equates to around £17,144 and £9,836, respectively. These numbers are not directly comparable as the prices of the implants do not take into account the broader hospital spending, and the Canadian costs are those of a different healthcare environment.

Clinical outcomes also influence lifecycle costs. Korhonen et al. (2025) researched 107 titanium cranioplasties involving LPBF and reported 10% implant removal and 12% surgical-site infection. These are seen complication rates, not proven to be lower than conventional implants. Even though Nolden et al. (2025) found out that there are positive trends in the time of operations and explantation of patient-specific implants, the data were mostly observational. This means that the proposed selling price of £2,200 cannot as yet be asserted to provide overall healthcare savings without similar UK data on time spent in the theatre, complications and revision expenses.

The possible lifecycle advantage can be determined as net saving per patient = (theatre time saved × theatre cost per hour) + (absolute decrease in the probability of revision × revision cost) - extra cost of obtaining implants. To give an example, price premium of £1,000 would entail either £1,000 in savings in theatre time or 10-percentage point in savings in revisions in case each saved £10,000. These values are hypothetical thresholds, not clinical savings measured. Hence, lifecycle cost-effectiveness cannot be proven until comparative UK cost and outcome data are available.

**Figure 7.1: Comparative Cranioplasty Cost Evidence**

![Figure 7.1: Comparative Cranioplasty Cost Evidence](figures/fig7-1_cost_benchmarking.png)

*(Sources: Nolden et al. (2025); Binhammer et al. (2020); Korhonen et al. (2025); author calculations)*

### 7.2 Commercial Feasibility and Break-Even Analysis

Assuming a selling price of £2,200 and a cost of manufacture of £1,416.32 per implant of the accepted implants and a fixed cost of £75,000 per annum, the contribution margin is £783.68 per implant. The break-even point is 96 implants per year.

The contribution per implant is:

$$\text{£}2{,}200 - \text{£}1{,}416.32 = \text{£}783.68$$

The annual break-even quantity is:

$$Q_{BE} = \frac{\text{£}75{,}000}{\text{£}783.68} = 95.70 \approx 96 \text{ implants per year}$$

Fountain et al. (2021) reported 163 titanium cranioplasties across participating UK and Irish neurosurgical centres during six months in 2019. Annualising this figure produces approximately 326 titanium procedures. Therefore, achieving the projected break-even volume of 96 implants annually would require approximately 29.4% of this historical segment (96 ÷ 326 × 100). This represents a substantial market penetration requirement, particularly given established competitors and uncertain hospital procurement demand. However, the estimate is based on historical participating-centre data rather than a verified current national market size.

**Figure 7.2 Break-Even Analysis of the Proposed Patient-Specific Titanium Cranial Plate**

![Figure 7.2 Break-Even Analysis of the Proposed Patient-Specific Titanium Cranial Plate](figures/fig7-2_break_even.png)

*(Author-developed; redrawn for this repository from the same values)*

### 7.3 Commercial Viability, Sensitivity and Adoption Barriers

At 100 annual sales, the proposed model generates an illustrative operating surplus of £3,368, excluding initial development, regulatory assessment, clinical testing and distribution expenses. The cost of manufacturing and pricing assumptions are still sensitive to commercial performance. A 15% rise in the cost of manufacture would raise the break-even point from 96 to 132 implants/year, and a 10% decrease in selling price would raise it to 134 implants. Such situations indicate the narrow financial cushion in unfavourable working conditions.

Other obstacles are hospital purchasing mandates, a lack of comparative clinical data and competition with existing PEEK and titanium mesh products (Binhammer et al., 2020; Di Cosmo et al., 2025). The ability to win the necessary volume of sales is also based on the ability to obtain hospital procurement contracts and prove clinical and economic benefits over the available implants. Hence, the suggested LPBF cranial plate is not yet proven to be commercially viable, because the break-even point of the proposed plate means significant market penetration, and the clinical cost savings, procurement demand, and entire commercialisation spend are not yet proven.

## 8. Conclusion

This case study considered the use of laser powder bed fusion (LPBF) to create patient-specific Ti-6Al-4V ELI cranial plates. The method proposed provides anatomical customisation, dimensional control and a digitally integrated workflow of manufacture, but has not demonstrated clinical superiority to the current cranioplasty solutions. The estimated manufacturing cost is £1,416.32 per accepted implant, with a break-even requirement of 96 annual sales, equivalent to approximately 29.4% of the annualised historical titanium cranioplasty segment. The proposed LPBF cranial plate is still not commercially viable as break-even will only be achieved when the market penetration is very high, and cost savings in the clinical environment, procurement requirements, and overall commercialisation cost are not yet established. Mechanical and fatigue testing, biocompatibility testing, regulatory classification, comparative clinical validation and supplier cost verification should be given priority in future development before commercial adoption.

## References

- Ashraf, M., Choudhary, N., Kamboh, U.A., Raza, M.A., Sultan, K.A., Ghulam, N., Hussain, S.S. and Ashraf, N. (2022) “Early experience with patient-specific low-cost 3D-printed polymethylmethacrylate cranioplasty implants in a lower-middle-income country: Technical note and economic analysis,” Surgical Neurology International, 13, p. 270. Available at: https://doi.org/10.25259/sni_250_2022.
- ASTM International (2021) ASTM F3001-14(2021): Standard Specification for Additive Manufacturing Titanium-6 Aluminum-4 Vanadium ELI (Extra Low Interstitial) with Powder Bed Fusion. Available at: https://store.astm.org/standards/f3001 (Accessed: October 23, 2026).
- Binhammer, A., Jakubowski, J., Antonyshyn, O. and Binhammer, P. (2020) ‘Comparative cost-effectiveness of cranioplasty implants’, Plastic Surgery, 28(1), pp. 29–39. Available at: https://doi.org/10.1177/2292550319880922.
- Di Cosmo, L., Pellicanò, F., Choueiri, J. El, Schifino, E., Stefini, R. and Cannizzaro, D. (2025) “Meta-analyses of the surgical outcomes using personalized 3D-printed titanium and PEEK vs. standard implants in cranial reconstruction in patients undergoing craniectomy,” Neurosurgical Review, 48(1). Available at: https://doi.org/10.1007/s10143-025-03470-9.
- Ebel, F., Schön, S., Sharma, N., Guzman, R., Mariani, L., Thieringer, F.M. and Soleman, J. (2023) ‘Clinical and patient-reported outcome after patient-specific 3D printer-assisted cranioplasty’, Neurosurgical Review, 46, Article 93. Available at: https://doi.org/10.1007/s10143-023-02000-9.
- Ekşi Altan, M., Acar, A., Özen, S., Güldorum, Y., Külle, E., Apaydınlı, B., Günay, A. and Eryildiz, M. (2025) “Development of porous customized Ti-6Al-4V cranial implant manufactured by laser beam powder bed fusion,” Proceedings of the Institution of Mechanical Engineers, Part H: Journal of Engineering in Medicine, 239(8), pp. 736–745. Available at: https://doi.org/10.1177/09544119251351733.
- Flores-Sanchez, J.D., Perez Chadid, D.A., Azmi, A., Sánchez, J.P. and Ramirez, A. (2025) “Cost-effectiveness of cranioplasty with polymethylmethacrylate using a customized 3D mold: A pediatric first experience in Peru,” World Neurosurgery, 193, pp. 202–208. Available at: https://doi.org/10.1016/j.wneu.2024.10.139.
- Fountain, D.M., Henry, J., Honeyman, S., O’Connor, P., Sekhon, P., Piper, R.J., Edlmann, E., Martin, M., Whiting, G., Turner, C., Mee, H., Joannides, A.J., Kolias, A.G., Hutchinson, P.J., Williams, A., Sinha, A., Leggate, A., Belli, A., Bahl, A., McMahon, C., Tolias, C., Holsgrove, D., O’Brien, D., Bulters, D., George, E.S., Critchley, G., James, G., Akram, H., Pollock, J., Prasad, M., Ganau, M., Wilson, M., Hossain-Ibrahim, M., Bodkin, P., Whitfield, P., Mathew, R.K., Joshi, S., Achawal, S., Harrisson, S., Smith, S., Lawrence, T., Al-Tamimi, Y., Committee, S., Bell, A., Shaw, S., Brennan, P.M., Anderson, I., Jamjoom, A.A.B., Shoakazemi, A., Khan, A., Kadhim, A., Edwards-Bailey, A., Bjornson, A., Roylance, A., Zafar, A., Nabi, A., Baig Mirza, A., Chari, A., Yannoulias, B., Burford, C., Akhunbay-Fudge, C., Millward, C.P., Hill, C., Barone, D., Stastna, D., Hajra, D., Dasgupta, D., Ferguson, D., Viaroli, E., Toman, E., Solomou, G., Jung, J., Ekert, J., Yakoub, K.M., Nozad, L., Haley, M., Petric, M., Khan, M., Akhbari, M., Amoo, M., Hollingworth, M., Naushahi, M., Fadelalla, M., Waqar, M., Khan, M., El Sheikh, M., Abdulla, M., McNulty, N., Ghimire, P., Moon, R., Venturini, S., Lammy, S., Bandyopadhyay, S., Karavasili, V., SinghAlg, V., Raptopoulos, V., Soon, W.C. and Singleton, W. (2021) “First report of a multicenter prospective registry of cranioplasty in the United Kingdom and Ireland,” Neurosurgery, 89(3), pp. 518–526. Available at: https://doi.org/10.1093/neuros/nyab220.
- Fuckner, J., Mueller, K.M.A., Bruyas, A. and Mela, P. (2024) “Extrusion‐based additive manufacturing of cranial implants using high‐performance polymers: A comparative study on mechanical performance and dimensional accuracy,” Advanced Engineering Materials, 26(23). Available at: https://doi.org/10.1002/adem.202401520.
- FW Metals (2025) Ti 6Al-4V ELI alloyed titanium, Fwmetals.com. Available at: https://fwmetals.com/what-we-do/materials/titanium/ti-6al-4v-eli-alloyed-titanium (Accessed: October 27, 2026).
- Huys, S.E.F., Gysel, A. Van, Mommaerts, M.Y. and Sloten, J.V. (2021) “Evaluation of patient-specific cranial implant design using finite element analysis,” World Neurosurgery, 148, pp. 198–204. Available at: https://doi.org/10.1016/j.wneu.2021.01.102.
- ISO (2016) ISO 13485:2016: Medical devices — Quality management systems — Requirements for regulatory purposes. ISO. Available at: https://committee.iso.org/standard/59752.html (Accessed: October 23, 2026).
- ISO (2019) ISO 14971:2019: Medical devices — Application of risk management to medical devices. ISO. Available at: https://www.iso.org/standard/72704.html (Accessed: October 23, 2026).
- International Organization for Standardization (ISO) (2020) ISO/TR 24971:2020: Medical devices — Guidance on the application of ISO 14971. Geneva: ISO. Available at: https://www.iso.org/standard/24971 (Accessed: 29 October 2026).
- ISO (2023) ISO/TC 261 - additive manufacturing, Iso.org. Available at: https://www.iso.org/committee/629086.html (Accessed: October 23, 2026).
- ISO (2025) ISO 10993-1:2025: Biological evaluation of medical devices — Part 1: Requirements and general principles for the evaluation of biological safety within a risk management process. ISO. Available at: https://www.iso.org/ics/11.100.20/x/ (Accessed: October 23, 2026).
- ISO/ASTM (2024) ISO/ASTM 52904:2024: Additive manufacturing of metals — Process characteristics and performance — Metal powder bed fusion process to meet critical applications. Available at: https://www.iso.org/standard/82919.html (Accessed: October 23, 2026).
- Jeyaraj, B.P. and Yadav, P.K. (2025) “Cutting edge era of additively manufactured patient specific titanium implants for expeditious extensive cranioplasties,” Journal of Maxillofacial and Oral Surgery, 24(5), pp. 1278–1288. Available at: https://doi.org/10.1007/s12663-025-02496-2.
- Kinsman, M., Aljuboori, Z., Ball, T., Nauta, H. and Boakye, M. (2020) “Rapid high-fidelity contour shaping of titanium mesh implants for cranioplasty defects using patient-specific molds created with low-cost 3D printing: A case series,” Surgical neurology international, 11, p. 288. Available at: https://doi.org/10.25259/SNI_482_2020.
- Korhonen, T.K., Timofeev, I., Mee, H., Whiting, G., Oliver, G., Snell, B., Wescott, F., Collins, B., Viaroli, E., Owen, N., Grieve, K., Kolias, A., Hutchinson, P.J. and Helmy, A. (2025) ‘Outcomes and workflow in a titanium powder bed fusion cranial reparation surgery service’, 3D Printing and Additive Manufacturing, 12(5), pp. 542–552. Available at: https://doi.org/10.1089/3dp.2023.0321.
- Lerch, K.-D. (2013) “Method of forming customized cranial implants and cranial implant.” Available at: https://patents.google.com/patent/EP1806113B1/en (Accessed: October 27, 2026).
- Li, Y., Yang, C., Zhao, H., Qu, S., Li, X. and Li, Y. (2014) “New developments of TI-based alloys for biomedical applications,” Materials, 7(3), pp. 1709–1800. Available at: https://doi.org/10.3390/ma7031709.
- Mee, H., Anwar, F., Timofeev, I., Owens, N., Grieve, K., Whiting, G., Alexander, K., Kendrick, K., Helmy, A., Hutchinson, P. and Kolias, A. (2022) “Cranioplasty: A multidisciplinary approach,” Frontiers in Surgery, 9. Available at: https://doi.org/10.3389/fsurg.2022.864385.
- MHRA (2026) Custom-made devices in Great Britain, GOV.UK. Medicines and Healthcare products Regulatory Agency. Available at: https://www.gov.uk/government/publications/custom-made-medical-devices/custom-made-devices-in-great-britain (Accessed: October 23, 2026).
- National Institute for Health and Care Excellence (NICE) (2013) Insertion of customised titanium implants, with soft tissue cover, for orofacial reconstruction, HealthTech guidance HTG307. Available at: https://www.nice.org.uk/guidance/htg307 (Accessed: October 23, 2026).
- National Institute for Health and Care Excellence (NICE) (2023) Head injury: Assessment and early management, NICE guideline NG232. National Institute for Health and Care Excellence (NICE). Available at: https://www.nice.org.uk/guidance/ng232 (Accessed: October 27, 2026).
- Nolden, E.-L., Guimarães Carvalho, B.K., Barkovskij-Jakobsen, K.S., Wenning, A.S., Szentes, B.L., Agócs, G., Németh, Z., Kivovics, M., Hegyi, P., Köles, L. and Vaszilkó, M. (2025) “Comparative safety and efficacy of patient-specific versus hand-molded implants in cranioplasty: A systematic review and meta-analysis,” Journal of Clinical Medicine, 14(24), p. 8655. Available at: https://doi.org/10.3390/jcm14248655.
- Peng, Y.-N., Liu, Z.-Z. and Qiao, L. (2024) “The applicability of polyetheretherketone and titanium mesh in cranioplasty: A retrospective comparative analysis,” Journal of Craniofacial Surgery, 35(6), pp. 1809–1813. Available at: https://doi.org/10.1097/SCS.0000000000010432.
- University of Cincinnati (2023) “Method of designing patient-specific cranioplasty implants.” Available at: https://patents.google.com/patent/US20230414367A1/en (Accessed: October 27, 2026).
- Zhang, J., Su, Y., Rao, X., Pang, H., Zhu, H., Liu, L., Chen, L., Li, D., He, J., Peng, J. and Jiang, Y. (2023) “Additively manufactured polyether ether ketone (PEEK) skull implant as an alternative to titanium mesh in cranioplasty,” International Journal of Bioprinting, 9(1). Available at: https://doi.org/10.18063/ijb.v9i1.634.
