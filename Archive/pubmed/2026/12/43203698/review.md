## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence as presented in the abstract; no access to full text, figures, tables, or supplementary materials
- **Shared manuscript claim summary** The authors report that the troponin T linker region is intrinsically disordered and dynamic in both isolated troponin and the fully regulated thin filament, undergoes polyampholyte expansion under high salt, shows distinct conformational changes during complex assembly, and that the DeltaE160 hypertrophic cardiomyopathy mutation allosterically alters intermolecular interactions and rewires linker-thin filament interactions, contributing to molecular hypercontractility. They conclude that structure-only interpretation of variants in disordered regions is insufficient.
- **Visible evidence base** Single-molecule FRET, molecular dynamics simulations, and functional reconstitution assays, as stated in the abstract. No quantitative data, methodological details, or statistical analyses are provided.
- **Missing materials affecting confidence** Full manuscript text, all figures and tables, detailed methods, simulation parameters, FRET constructs and labeling schemes, functional assay protocols, statistical analyses, and any control experiments. These are essential to evaluate technical soundness and support the mechanistic claims.

## Reviewer
- **Overall assessment** The abstract presents a potentially important finding that the troponin T linker is intrinsically disordered and dynamic in the thin filament, with implications for interpreting cardiomyopathy variants. The combination of single-molecule FRET, simulations, and functional assays is appropriate and potentially powerful. However, the abstract alone provides insufficient detail to assess the rigor of the methods, the robustness of the conclusions, or the strength of the causal link between the DeltaE160 mutation and hypercontractility. The claim that the linker remains disordered in the thin filament is central and would require careful validation given the complexity of the system. The broader conclusion about moving away from a structure-only viewpoint is reasonable but requires stronger evidence than what is visible here.
- **Who would be interested in the results, and why** Researchers in cardiac muscle physiology, troponin structure-function, intrinsically disordered proteins, and cardiomyopathy genetics would be interested. The work could inform variant interpretation in clinical genetics and provide a framework for studying disordered regions in macromolecular complexes. The methodological combination may also appeal to biophysicists studying protein dynamics in situ.
- **Major strengths** The study addresses a previously untested hypothesis about the disordered nature of the troponin T linker in a physiologically relevant context. The use of multiple orthogonal techniques (FRET, simulations, functional assays) is a strength. The focus on a cardiomyopathy hotspot mutation adds translational relevance. The conclusion that disordered regions require different interpretive tools is conceptually important.
- **Major Concerns** 
  - R1-M1
  - R1-M2
  - R1-M3
- **Minor Comments** 
  - R1-m1
  - R1-m2
  - R1-m3
- **Technical failings that need to be addressed before the case is established** The abstract does not provide evidence that the FRET measurements are calibrated to report on disorder versus order, that the simulations are validated against experimental data, or that the functional assays isolate the effect of the DeltaE160 mutation from other perturbations. Without these, the central claims are not fully established.
- **Assessment against Nature-style criteria** 
  - Originality: The work appears original in testing the disorder hypothesis for the troponin T linker in the thin filament, but the abstract does not clarify how this extends beyond prior predictions.
  - Scientific importance: Potentially high, given the link to cardiomyopathy variants, but the importance depends on the robustness of the evidence.
  - Interdisciplinary readership: The topic bridges biophysics, structural biology, and cardiology, which could attract a broad audience.
  - Technical soundness: Cannot be assessed from the abstract alone; the methods are named but not described in sufficient detail.
  - Readability for nonspecialists: The abstract is generally clear, but terms like "polyampholyte expansion" and "molecular hypercontractility" may need more context for a general audience.
- **Recommendation posture** Supportive if technical concerns are resolved. The conceptual advance is promising, but the evidence base visible in the abstract is insufficient to fully establish the claims. A full review of the manuscript would be needed to determine whether the data support the conclusions.

### Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence sufficiency
- **Claim pointer** The linker behaves as a dynamic, intrinsically disordered region in the context of both isolated troponin and the fully regulated thin filament.
- **Evidence pointer** Abstract, methods described as single-molecule FRET and molecular dynamics simulations; specific data not provided
- **Concern** The abstract states that the linker is disordered and dynamic in the thin filament, but no quantitative data are shown to support this. It is unclear how disorder is defined and measured in the FRET experiments, and whether the simulations are consistent with the experimental observations. The thin filament is a complex, multi-protein assembly, and demonstrating that a specific region remains disordered in that context requires careful controls and validation.
- **Why it matters** This is the central claim of the paper. If the linker is not convincingly shown to be disordered in the thin filament, the entire premise of the study, and the conclusion about variant interpretation, is weakened.
- **Resolution test** Provide FRET efficiency distributions or derived distance distributions that distinguish disorder from order, with appropriate controls (e.g., folded vs. unfolded standards). Show that simulations reproduce the experimental observables and that the disorder conclusion is robust to model assumptions.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Causal inference
- **Claim pointer** The DeltaE160 mutation allosterically alters intermolecular interactions between troponin complex subunits and rewires interactions between the linker and the thin filament, contributing to molecular hypercontractility.
- **Evidence pointer** Abstract, functional reconstitution assays; specific data not provided
- **Concern** The abstract claims a causal chain from a single mutation to altered interactions and hypercontractility, but no data are shown to support the allosteric mechanism or the link to hypercontractility. It is not clear how the functional assays measure contractility, whether the effect is specific to DeltaE160, or whether other mutations were tested as controls.
- **Why it matters** The clinical relevance of the study depends on this claim. Without evidence that the mutation specifically causes the observed changes and that these changes lead to hypercontractility, the conclusion is speculative.
- **Resolution test** Show functional assay data (e.g., force or ATPase measurements) comparing wild-type and DeltaE160, with statistical analysis. Provide evidence for the allosteric mechanism, such as FRET or crosslinking data showing altered subunit interactions, and demonstrate specificity by testing other linker mutations.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** No
- **Axis** Generalizability
- **Claim pointer** The results highlight the need to move away from a structure-only viewpoint when interpreting variants in troponin's disordered regions.
- **Evidence pointer** Abstract, conclusion
- **Concern** The conclusion is broad and may be appropriate, but it is based on a single mutation and a single linker region. It is not clear whether the findings can be generalized to other disordered regions in troponin or to other variants.
- **Why it matters** The paper's broader impact depends on the generalizability of the conclusion. If the effect is specific to DeltaE160, the recommendation to change variant interpretation practices may be overstated.
- **Resolution test** Discuss the generalizability in the full manuscript, ideally with additional data on other variants or regions, or clearly state the limitations of the current study.

### Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Abstract, description of methods
- **Evidence pointer** Abstract, methods section
- **Issue** The abstract lists three methods but does not explain how they are integrated. For example, it is unclear whether the simulations are used to interpret the FRET data or to make predictions that are then tested.
- **Required correction** Briefly state the role of each method in the abstract, such as "FRET to measure distances, simulations to model conformations, and functional assays to test physiological effects."

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Terminology
- **Affected element** Abstract, "polyampholyte expansion"
- **Evidence pointer** Abstract, results
- **Issue** The term "polyampholyte expansion" is used without definition, which may be unclear to readers outside the intrinsically disordered protein field.
- **Required correction** Provide a brief explanation, such as "expansion due to electrostatic interactions between charged residues," or use a more accessible term.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Context
- **Affected element** Abstract, background
- **Evidence pointer** Abstract, first sentence
- **Issue** The abstract mentions that the linker is a hotspot for cardiomyopathy mutations but does not specify how many mutations or their known effects, which would help frame the importance.
- **Required correction** Add a brief statement, such as "with multiple disease-associated variants identified," to strengthen the motivation.

## Risk / unsupported claims
- The claim that the linker is intrinsically disordered in the thin filament is unsupported by the abstract alone, as no data are shown.
- The claim that DeltaE160 causes hypercontractility via an allosteric mechanism is unsupported, as no functional or mechanistic data are provided.
- The claim that the results necessitate a move away from structure-only variant interpretation is a reasonable inference but is not directly supported by the visible evidence.
- The generalizability of the findings to other disordered regions or mutations is not assessable from the abstract.