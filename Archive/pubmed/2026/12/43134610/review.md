## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence as presented in the abstract; no figures, methods, or supplementary materials were provided
- **Shared manuscript claim summary** The authors use coarse-grained, explicit-solvent molecular dynamics simulations to compare segmental dynamics of FUS-LC and model IDPs between dilute and dense (condensate) phases. They report that short segments relax faster in the condensate than in the dilute phase, while long segments relax more slowly, with a crossover at approximately one-seventh of the chain length. They attribute this to chain collapse in the dilute phase slowing local relaxation and neighboring chains in the condensate slowing chain-scale relaxation. They further report that dilute-phase relaxation controls the magnitude and extent of the speed-up, that slower water dynamics increase the speed-up, and that removing water eliminates it.
- **Visible evidence base** Abstract text only; no figures, tables, methods, or numerical data provided
- **Missing materials affecting confidence** Full manuscript, simulation details, force field parameters, system compositions, analysis methods, error estimates, and all quantitative results

## Reviewer
- **Overall assessment** The abstract presents a counterintuitive and potentially significant finding regarding segmental dynamics in protein condensates. The central claim, that short segments relax faster in the dense phase than in the dilute phase, challenges a simple viscosity-based expectation and could have implications for understanding the physical properties of biomolecular condensates. However, the abstract alone provides insufficient detail to evaluate the robustness of the simulations, the statistical significance of the results, or the generality of the conclusions. The mechanistic interpretation is plausible but not fully substantiated from the provided material. The finding is interesting and likely to attract attention from the condensate and IDP communities, but the evidence base is too limited to assess technical soundness.
- **Who would be interested in the results, and why** Researchers studying biomolecular condensates, intrinsically disordered proteins, and protein phase separation would be interested because the results challenge the common assumption that high viscosity in condensates uniformly slows protein dynamics. The finding that local motions are accelerated could inform models of condensate function, such as enzymatic activity or molecular recognition within condensates. Computational biophysicists and simulators of IDPs would also be interested in the methodological comparison between dilute and dense phases.
- **Major strengths** The study addresses a gap in the literature by systematically comparing segmental dynamics between dilute and dense phases. The finding of a crossover in relaxation behavior is counterintuitive and potentially important. The proposed mechanistic explanation, involving chain collapse in the dilute phase and interchain interactions in the condensate, is physically reasonable. The exploration of water dynamics as a contributing factor adds depth to the analysis.
- **Major Concerns** 
  - R1-M1
  - R1-M2
  - R1-M3
- **Minor Comments** 
  - R1-m1
  - R1-m2
  - R1-m3
- **Technical failings that need to be addressed before the case is established** R1-M1 (lack of quantitative evidence), R1-M2 (generality of the crossover), R1-M3 (mechanistic attribution)
- **Assessment against Nature-style criteria** Originality: the finding of segmental acceleration in condensates is novel and challenges prevailing assumptions, which is a strength. Scientific importance: if confirmed, the result could influence how condensate interior dynamics are understood, with potential implications for condensate function; however, the importance is not fully established from the abstract alone. Interdisciplinary readership: the topic bridges biophysics, soft matter physics, and cell biology, and the finding would be of interest across these fields. Technical soundness: cannot be assessed from the abstract; no simulation details, convergence criteria, or statistical analysis are provided. Readability for nonspecialists: the abstract is clearly written and the main finding is accessible, though some terms such as "segmental dynamics" and "chain collapse" assume familiarity with polymer physics.
- **Recommendation posture** Currently not established from the provided evidence. The finding is intriguing and warrants full evaluation, but the abstract alone does not provide sufficient quantitative or methodological detail to support the central claims. A full manuscript with detailed methods and results would be needed to assess whether the case is established.

### Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence sufficiency
- **Claim pointer** The authors claim that "short protein segments, contrary to expectation, relax faster within the condensate than in the dilute phase, whereas segments longer than about one-seventh of the chain relax more slowly."
- **Evidence pointer** Abstract only; no figures or tables provided
- **Concern** The central quantitative claim of a crossover at "about one-seventh of the chain" is presented without any numerical data, error estimates, or statistical analysis. No relaxation times, correlation functions, or comparison metrics are provided. The abstract does not indicate how many independent simulations were performed, how the crossover was determined, or whether the effect is statistically robust across replicate systems.
- **Why it matters** The crossover behavior is the primary finding of the study. Without quantitative evidence, the reader cannot assess the magnitude of the effect, the precision of the crossover location, or whether the result could arise from statistical noise or simulation artifacts. This is a blocking issue because the central claim is not verifiable from the provided material.
- **Resolution test** Provide quantitative data showing segmental relaxation times as a function of segment length for both dilute and dense phases, including error bars or confidence intervals, and a clear description of how the crossover length was determined. Statistical tests or replicate simulations should demonstrate that the speed-up for short segments and the slowdown for long segments are significant.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Generality and system scope
- **Claim pointer** The authors claim that the crossover behavior applies to "FUS-LC and compositionally similar model IDPs of different lengths."
- **Evidence pointer** Abstract only; no system details provided
- **Concern** The abstract does not specify how many different IDP sequences or lengths were simulated, what "compositionally similar" means in terms of sequence identity, or whether the crossover position and magnitude are consistent across all systems. It is unclear whether the one-seventh crossover is a universal feature or specific to certain sequences or simulation conditions. The claim of generality is therefore not supported.
- **Why it matters** If the crossover is sequence-dependent or varies with simulation parameters, the conclusion that condensates "accelerate local motions" may not be broadly applicable. The abstract implies a general principle, but the evidence base is too narrow to establish this.
- **Resolution test** Specify the number and sequences of IDPs studied, and show that the crossover behavior is consistent across systems. If variation exists, discuss the range of crossover positions and the conditions under which the effect holds.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** Yes
- **Axis** Mechanistic attribution
- **Claim pointer** The authors attribute the crossover to "chain collapse in the dilute phase slows local relaxation, whereas neighboring chains in the condensate slow chain-scale relaxation."
- **Evidence pointer** Abstract only; no mechanistic analysis provided
- **Concern** The proposed mechanism is plausible but is presented without supporting evidence. No data are shown to demonstrate that chain collapse in the dilute phase is the cause of slow local relaxation, or that interchain interactions in the condensate are responsible for the slowdown at longer segment lengths. Alternative explanations, such as differences in solvent quality, electrostatic effects, or finite-size artifacts, are not discussed.
- **Why it matters** The mechanistic interpretation is a key part of the paper's contribution. Without evidence linking the observed dynamics to the proposed physical causes, the explanation remains speculative. This weakens the conceptual advance claimed by the study.
- **Resolution test** Provide direct evidence, such as comparison of chain dimensions in dilute and dense phases, analysis of interchain contacts, or control simulations with modified interaction parameters, to support the proposed mechanism. Discuss and rule out alternative explanations.

### Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity of terminology
- **Affected element** Definition of "segmental acceleration"
- **Evidence pointer** Abstract, first paragraph
- **Issue** The term "segmental acceleration" is used in the title and abstract but is not explicitly defined. It is clear from context that it refers to faster relaxation of short segments, but the precise definition, such as the specific correlation function or relaxation time used, is not stated.
- **Required correction** Define "segmental acceleration" explicitly in terms of the measured quantity, such as the segmental relaxation time or autocorrelation function, in the abstract or introduction.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Completeness of parameter description
- **Affected element** Simulation conditions
- **Evidence pointer** Abstract, methods description
- **Issue** The abstract states that "coarse-grained, explicit-solvent molecular dynamics simulations" were used, but no details are given on the force field, temperature, salt concentration, or protein concentration in the dense phase. These parameters could affect the results.
- **Required correction** Include key simulation parameters in the abstract or refer to a methods section where they are fully specified.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Interpretation of water dynamics
- **Affected element** Claim about water dynamics
- **Evidence pointer** Abstract, final sentence
- **Issue** The statement that "slower water dynamics increase the speed-up, whereas removing water eliminates it" is intriguing but is presented without context. It is unclear whether this refers to a specific set of simulations with modified water models or to a general observation.
- **Required correction** Clarify the conditions under which water dynamics were varied and how this relates to the main finding. If this is a secondary result, consider whether it is essential to the abstract.

## Risk / unsupported claims
- The quantitative claim of a crossover at "about one-seventh of the chain" is unsupported by any numerical data in the abstract.
- The claim that the crossover arises from chain collapse in the dilute phase and interchain interactions in the condensate is unsupported by mechanistic evidence.
- The claim that the results apply to "FUS-LC and compositionally similar model IDPs of different lengths" is unsupported without specifying the number and diversity of systems studied.
- The claim that "slower water dynamics increase the speed-up, whereas removing water eliminates it" is unsupported without details on how water dynamics were modified.
- The overall conclusion that "condensates slow global protein motions but accelerate local ones" is a reasonable interpretation of the stated findings but cannot be fully evaluated without quantitative results.