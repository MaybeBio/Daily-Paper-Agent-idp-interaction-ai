## Review setup

- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence as presented in the abstract; no full text, figures, tables, or supplementary materials were provided
- **Shared manuscript claim summary** The authors propose that effective concentration (Ceff) of native disordered linkers in two physiological systems, the MLL-Menin-LEDGF ternary complex and the calcineurin (CaN) autoinhibitory system, is governed primarily by polymer physics but requires amendments including volume exclusion from the scaffold protein and specific interactions arising from tethered motif size or linker-folded domain contacts
- **Visible evidence base** Abstract text only; no quantitative data, simulation details, experimental protocols, or statistical analyses are visible
- **Missing materials affecting confidence** Full manuscript, all figures, tables, simulation methods, experimental assay descriptions, quantitative Ceff values, error estimates, and statistical analyses

## Reviewer

- **Overall assessment** The abstract presents a potentially important refinement to the polymer physics framework for effective concentration in disordered linkers, using two biologically relevant systems. The claim that polymer physics remains the primary framework but requires amendments is plausible and of interest to the biophysics and cell signaling communities. However, the abstract alone provides insufficient quantitative detail to evaluate the strength of the evidence. Key terms such as E_tether are introduced without definition, and no numerical results are presented. The distinction between "largely described by polymer physics" and the magnitude of the proposed corrections is not assessable from the supplied material. The work may be significant if the evidence is robust, but the current abstract does not allow verification of the central claims.

- **Who would be interested in the results, and why** Researchers studying intrinsically disordered proteins, multidomain protein assembly, transcriptional regulation (MLL complex), calcium signaling (calcineurin), and those developing quantitative models of macromolecular interactions. The work bridges polymer physics and cellular signaling, making it relevant to both biophysicists seeking to test theoretical frameworks in native systems and cell biologists interested in the mechanistic basis of linker-mediated binding enhancement.

- **Major strengths** The study addresses a genuine gap in the field, namely whether polymer physics models derived from synthetic systems apply to native linkers in physiological contexts. The choice of two distinct systems with different linker compositions provides a comparative design that could strengthen generalizability. The identification of volume exclusion and specific interactions as amendments to the basic model offers a nuanced picture that goes beyond simple polymer scaling.

- **Major Concerns**

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence sufficiency
- **Claim pointer** "the simulation-based E_tether is largely described by polymer physics, despite the dramatic difference in linker amino acid composition between the systems"
- **Evidence pointer** Abstract; location not provided
- **Concern** The abstract states that E_tether is "largely described by polymer physics" but provides no quantitative measure of how well polymer physics describes the data. No correlation coefficients, goodness-of-fit statistics, or comparisons between predicted and observed values are given. The term E_tether is not defined, and its relationship to Ceff is unclear.
- **Why it matters** The central claim of the paper is that polymer physics is the primary framework but requires amendments. Without quantitative evidence of the degree to which polymer physics captures the observed behavior, the reader cannot judge whether the amendments are minor refinements or substantial corrections. This distinction is critical for the paper's contribution to the field.
- **Resolution test** Provide quantitative metrics such as R-squared values, root-mean-square deviations, or similar statistics comparing polymer physics predictions to simulation results for both systems. Define E_tether explicitly and show its relationship to Ceff.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence sufficiency
- **Claim pointer** "we identify the volume-exclusion effect imposed by the scaffold protein as an indispensable correction to the basic model, and determine the magnitude of this effect"
- **Evidence pointer** Abstract; location not provided
- **Concern** The claim that volume exclusion is "indispensable" is strong, but no quantitative magnitude is reported in the abstract. The reader cannot assess whether this correction is large enough to be biologically meaningful or within the range of experimental uncertainty.
- **Why it matters** The word "indispensable" implies that without this correction the model fails. This is a strong claim that requires quantitative support showing the model's predictive failure in the absence of the correction and the degree of improvement when it is included.
- **Resolution test** Report the magnitude of the volume-exclusion correction for both systems, with error estimates. Show model predictions with and without the correction against experimental or simulation data to demonstrate indispensability.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence sufficiency
- **Claim pointer** "specific interactions arising either from the large size of the tethered motif (in the MLL system) or from interactions between the folded domain and the linker (in the CaN system) are additional amendments for describing Ceff of native linkers"
- **Evidence pointer** Abstract; location not provided
- **Concern** The abstract attributes specific interaction effects to two different mechanisms in the two systems, but no evidence is presented to support these mechanistic interpretations. No data showing how the size of the tethered motif or linker-folded domain interactions were varied or tested is visible.
- **Why it matters** These mechanistic claims go beyond describing deviations from polymer physics and propose physical origins for those deviations. Without experimental or simulation evidence that isolates these specific effects, the mechanistic interpretations remain speculative.
- **Resolution test** Describe the experiments or simulations that test the role of tethered motif size and linker-folded domain interactions. Show control conditions where these effects are removed or altered and demonstrate the resulting change in Ceff.

- **Minor Comments**

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Definition of E_tether
- **Evidence pointer** Abstract; location not provided
- **Issue** The term E_tether is used without definition. It is unclear whether this is a free energy, an effective concentration, or another quantity.
- **Required correction** Define E_tether at first use and state its relationship to Ceff.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Completeness
- **Affected element** Experimental validation description
- **Evidence pointer** Abstract; location not provided
- **Issue** The abstract mentions "experimental assays" but does not specify what was measured or how the experimental results compare to simulations.
- **Required correction** Briefly state the type of experimental assays used and whether the experimental data support or contradict the simulation-based conclusions.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Generalizability
- **Affected element** Scope of conclusions
- **Evidence pointer** Abstract; location not provided
- **Issue** The abstract claims to provide "an updated picture of linker-Ceff diagram for real physiological systems" based on two systems. The generalizability of this claim is unclear given the limited number of systems studied.
- **Required correction** Qualify the claim by noting that the updated picture is based on two specific systems and that broader generalization requires further testing.

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** Reproducibility
- **Affected element** Simulation and experimental methods
- **Evidence pointer** Abstract; location not provided
- **Issue** No information is provided about the simulation methods, force fields, or experimental conditions used.
- **Required correction** Include brief method descriptions in the abstract or indicate where full methods are available.

## Risk / unsupported claims

- The claim that polymer physics "largely" describes E_tether is unsupported without quantitative goodness-of-fit measures.
- The claim that volume exclusion is "indispensable" is unsupported without showing model failure in its absence.
- The mechanistic attribution of specific interactions to tethered motif size (MLL) and linker-folded domain contacts (CaN) is unsupported without direct experimental or simulation evidence.
- The claim of providing "an updated picture of linker-Ceff diagram for real physiological systems" is overgeneralized from two systems.
- The relationship between simulation-based E_tether and experimentally measured Ceff is not established in the abstract.
- All quantitative results, including the magnitude of the volume-exclusion effect and the specific interaction contributions, are not assessable from the supplied material.