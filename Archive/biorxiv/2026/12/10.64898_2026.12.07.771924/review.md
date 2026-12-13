## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and conclusions as presented in the abstract and significance statement
- **Shared manuscript claim summary** The authors report residue-level NMR measurements of two oppositely charged disordered proteins (H1.0 and prothymosin α) in coexisting dilute and dense phases of a complex coacervate. They observe more extensive inter-protein interactions and slowed backbone dynamics in the dense phase, corroborated by all-atom MD simulations. ICP-MS reveals protein-associated counterions and differential ion partitioning between phases, which influences ionic strength and phase populations. The work is presented as a multiscale, residue-resolved characterization bridging molecular dynamics, chain behaviour, and mesoscale condensate properties.
- **Visible evidence base** Abstract text and significance statement only. No figures, tables, methods, or supplementary materials were provided.
- **Missing materials affecting confidence** Full manuscript, all figures and tables, experimental methods, simulation parameters, force field details, NMR assignment and analysis protocols, ICP-MS methodology, statistical analyses, and any control experiments.

## Reviewer
- **Overall assessment** The abstract describes a technically ambitious and potentially valuable study that addresses an important question in the field of biomolecular condensates: how do proteins behave at residue resolution within dense phases, and how does phase separation reshape the ionic environment? The combination of NMR, all-atom MD, and ICP-MS is well chosen and complementary. However, the abstract alone provides insufficient detail to evaluate the validity of the key claims. The central assertion that dense-phase proteins interact across more extensive regions and show slowed backbone dynamics is plausible but cannot be assessed without the underlying spectra, relaxation data, and simulation comparisons. The ICP-MS finding of differential ion partitioning is interesting but requires methodological scrutiny. The claim of a "stringent benchmark of the force field" is strong and would need quantitative agreement metrics to support it. Overall, the study appears potentially significant, but the evidence base provided is too limited to establish the case.
- **Who would be interested in the results, and why** Researchers studying biomolecular condensates, phase separation, and intrinsically disordered proteins would be the primary audience. The work is also relevant to those interested in the physical chemistry of complex coacervation, NMR methodology for dense-phase systems, and force field benchmarking for disordered proteins. The finding that condensate formation alters ion partitioning has implications for understanding the biochemical environment inside condensates, which could interest cell biologists studying how condensates modulate reaction rates and specificity.
- **Major strengths** The combination of three complementary techniques (NMR, MD, ICP-MS) to address a single system at multiple scales is a clear strength. The use of differential translational diffusivity to selectively probe dense-phase proteins in a biphasic sample is an elegant methodological approach. The study addresses a biologically important system (H1.0 and prothymosin α) that has been previously characterized, allowing for integration with existing knowledge. The residue-resolved nature of the NMR data, if properly validated, would represent a significant advance over ensemble-level measurements.
- **Major Concerns**
  - **Concern ID** R1-M1
  - **Severity** Major
  - **Blocking** Yes
  - **Axis** Technical soundness
  - **Claim pointer** "proteins in the dense phase interact across more extensive regions than those in the dilute phase, resulting in slowed backbone dynamics"
  - **Evidence pointer** Location not provided (abstract only)
  - **Concern** The claim of more extensive interaction regions and slowed backbone dynamics in the dense phase is presented without any quantitative data. No chemical shift perturbations, relaxation rates, or comparison metrics are shown. The abstract does not indicate how "extensive regions" were defined or quantified, nor what magnitude of dynamic slowing was observed.
  - **Why it matters** This is the central structural claim of the study. Without quantitative NMR parameters and appropriate controls (e.g., concentration-matched dilute samples, correction for viscosity effects on relaxation), the interpretation of slowed dynamics as arising specifically from increased inter-protein contacts rather than from increased solution viscosity or crowding cannot be evaluated.
  - **Resolution test** Provide chemical shift perturbation data mapped onto the protein sequences, quantitative relaxation parameters (e.g., R1, R2, heteronuclear NOE) for both phases, and a clear demonstration that observed differences are not simply attributable to bulk viscosity changes. Show statistical significance and effect sizes.
  - **Concern ID** R1-M2
  - **Severity** Major
  - **Blocking** Yes
  - **Axis** Technical soundness
  - **Claim pointer** "All-atom molecular dynamics simulations are in good overall agreement with the NMR data, providing a stringent benchmark of the force field at a residue-resolved level"
  - **Evidence pointer** Location not provided (abstract only)
  - **Concern** The claim of "good overall agreement" and "stringent benchmark" is a strong assertion that requires quantitative comparison metrics. The abstract provides no information on which simulation parameters were compared to which NMR observables, over what timescales, or with what tolerance for agreement. Force field benchmarking is notoriously sensitive to system setup, salt concentration, and simulation length.
  - **Why it matters** The MD simulations are presented as corroborating evidence for the NMR findings. If the agreement is not rigorously quantified, the benchmarking claim is overstated. Moreover, if the force field was not tested against independent observables, the "benchmark" label may be misleading.
  - **Resolution test** Specify which NMR observables were compared to simulation (e.g., chemical shifts, scalar couplings, relaxation-derived order parameters), provide quantitative agreement metrics (e.g., RMSD, correlation coefficients), and state the simulation length and force field version. Ideally, show that the force field reproduces both dilute and dense phase properties without reparameterization.
  - **Concern ID** R1-M3
  - **Severity** Major
  - **Blocking** Yes
  - **Axis** Technical soundness
  - **Claim pointer** "inductively coupled plasma mass spectrometry reveals the presence of protein-associated counterions and differential ion partitioning between the coexisting phases, with the former influencing ionic strength and thus phase populations"
  - **Evidence pointer** Location not provided (abstract only)
  - **Concern** The ICP-MS results are used to support a mechanistic claim that counterion association influences ionic strength and thereby phase populations. However, the abstract does not specify which ions were measured, how "protein-associated" counterions were distinguished from bulk ions, or how the inferred ionic strength changes were quantitatively linked to phase population changes.
  - **Why it matters** The claim that condensate formation impacts the ionic environment is potentially important for understanding the biochemical properties of condensates. However, ICP-MS measures total elemental composition, not ion association states. The interpretation of "protein-associated" counterions requires additional evidence (e.g., from NMR or other methods) to distinguish bound from free ions.
  - **Resolution test** Specify the ions measured, provide control experiments showing that the measured ion concentrations are not simply due to bulk solvent entrapment in the dense phase, and demonstrate a quantitative relationship between measured ion partitioning and phase behavior (e.g., through titration experiments or thermodynamic modeling).
- **Minor Comments**
  - **Concern ID** R1-m1
  - **Severity** Minor
  - **Axis** Readability for nonspecialists
  - **Affected element** Abstract
  - **Evidence pointer** Abstract text
  - **Issue** The abstract uses specialized terminology (e.g., "complex coacervate," "translational diffusivity") without brief contextual explanation. The significance statement helps, but the abstract itself may be challenging for readers outside the biophysics community.
  - **Required correction** Add brief parenthetical explanations for key technical terms or rephrase to make the abstract more accessible while maintaining precision.
  - **Concern ID** R1-m2
  - **Severity** Minor
  - **Axis** Clarity of claims
  - **Affected element** Significance statement
  - **Evidence pointer** Significance statement
  - **Issue** The statement "Condensate formation affects the ionic environment through differential ion partitioning between the phases" is presented as a definitive conclusion, but the abstract does not indicate the magnitude or direction of this partitioning, nor its potential biological consequences.
  - **Required correction** Provide a quantitative statement about the observed partitioning (e.g., which ions are enriched or depleted in which phase) and briefly note the potential functional implications.
  - **Concern ID** R1-m3
  - **Severity** Minor
  - **Axis** Completeness of reporting
  - **Affected element** Abstract
  - **Evidence pointer** Abstract text
  - **Issue** The abstract mentions "previously characterized molecular and mesoscale condensate properties" but does not specify what these are or how the current results integrate with them.
  - **Required correction** Briefly state which previous findings are being integrated (e.g., macroscopic viscosity, molecular dynamics from prior studies) to help readers place the new results in context.

## Risk / unsupported claims
- The claim that dense-phase proteins interact across "more extensive regions" than in the dilute phase is unsupported without quantitative interaction maps or comparison metrics.
- The claim of "good overall agreement" between MD simulations and NMR data is unsupported without specific comparison statistics.
- The characterization of the MD work as a "stringent benchmark of the force field" is not assessable from the abstract alone and may be overstated without independent validation.
- The interpretation that protein-associated counterions "influenc[e] ionic strength and thus phase populations" is a causal claim that requires experimental support beyond correlative ICP-MS measurements.
- The statement that the results "reveal how condensate formation impacts the ionic environment" is presented as established but the abstract provides no quantitative ion partitioning data.
- The claim that the combined methods "provide a multiscale understanding" and reveal "properties that may support efficient biological reactions" is speculative and not directly supported by the data described in the abstract.

## Assessment against Nature-style criteria
- **Originality** The combination of residue-resolved NMR in dense phases with all-atom MD and ICP-MS for a complex coacervate system is novel. While individual techniques have been applied to condensates before, the integrated approach and the specific system (H1.0/prothymosin α) offer a potentially original contribution.
- **Scientific importance** The question of how proteins behave at residue resolution inside condensates and how phase separation alters the ionic environment is of broad importance to the condensate field. If the claims are substantiated, the work could influence understanding of condensate biochemistry and function.
- **Interdisciplinary readership** The work bridges biophysics, structural biology, physical chemistry, and cell biology. The findings on ion partitioning could attract interest from cell biologists, while the NMR methodology and force field benchmarking would appeal to biophysicists and computational chemists.
- **Technical soundness** Cannot be assessed from the abstract alone. The key claims require detailed examination of NMR data quality, simulation convergence, and ICP-MS controls. The technical approach is reasonable in principle, but the evidence presented is insufficient to evaluate rigor.
- **Readability for nonspecialists** The abstract is moderately accessible but uses field-specific terminology without sufficient context. The significance statement improves accessibility but could be more quantitative.

## Recommendation posture
Currently not established from the provided evidence. The study addresses an important question with a promising methodological combination, and the abstract suggests potentially significant findings. However, the evidence base provided (abstract only) is insufficient to evaluate the validity of the central claims regarding interaction extent, dynamic changes, force field benchmarking, and ion partitioning. A full assessment requires the complete manuscript with all figures, methods, and supporting data. If the full manuscript substantiates the claims with rigorous quantitative analysis, this could become a strong contribution to the condensate field.