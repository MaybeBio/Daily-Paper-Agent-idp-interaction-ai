## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and conclusions as stated in the abstract; no methods, figures, tables, or supplementary material were provided
- **Shared manuscript claim summary** The authors report that apo-16E6 exhibits intrinsically disordered regions (the interdomain linker E6HL and the C-terminal tail) whose dynamics are coupled to the LxxLL-binding groove geometry, based on four computational approaches (35 microseconds of all-atom MD, well-tempered metadynamics, Markov state modeling, and BioEmu ensemble generation). They further claim that a Markov state model resolves open and closed states interconverting on tens of microseconds time scales, that metadynamics samples three interdomain-separation regions extending to approximately 36 A recurring across three Q107 rotamers, and that BioEmu generates conformers from compact to highly extended. The authors conclude that coupled linker and tail fluctuations underlie a disorder-to-order transition upon partner binding and motivate ensemble-aware inhibitor discovery.
- **Visible evidence base** Abstract text only; no figures, tables, methods details, or supporting information were provided
- **Missing materials affecting confidence** Full manuscript, all figures and tables, simulation protocols, convergence criteria, force field parameters, Markov state model validation details, metadynamics bias parameters, BioEmu training details, and any experimental validation

## Reviewer
- **Overall assessment** The abstract presents a computationally intensive study of the conformational landscape of apo-16E6, a protein of clear biomedical relevance. The combination of four complementary approaches is commendable and the central claim regarding coupled dynamics of the linker and C-terminal tail with the LxxLL groove is plausible. However, the abstract alone provides insufficient detail to assess the technical rigor of the simulations, the statistical validity of the Markov state model, or the convergence of the metadynamics and BioEmu sampling. The claim of a disorder-to-order transition upon partner binding is presented as a conclusion but is not directly tested in the described work. The study is potentially of interest to the biophysics and structural biology communities, but the evidence base available for review is too limited to establish the case.
- **Who would be interested in the results, and why** Computational biophysicists studying intrinsically disordered proteins and conformational ensembles; structural biologists investigating HPV oncoproteins and protein-protein interactions; drug discovery researchers interested in ensemble-based inhibitor design targeting HPV-associated cancers. The methodological combination of MD, metadynamics, MSM, and generative models may also interest method developers.
- **Major strengths** The use of four independent computational approaches to cross-validate conformational findings is a strong design. The identification of specific disordered regions (E6HL and C-terminal tail) coupled to a functional groove provides a mechanistically plausible framework. The reported time scales (tens of microseconds) for interconversion are consistent with biologically relevant dynamics. The translational motivation toward ensemble-aware inhibitor discovery is timely and relevant.
- **Major Concerns** 
  - R1-M1
  - R1-M2
  - R1-M3
- **Minor Comments** 
  - R1-m1
  - R1-m2
  - R1-m3
  - R1-m4
- **Technical failings that need to be addressed before the case is established** R1-M1 (convergence and sampling adequacy), R1-M2 (MSM validation), R1-M3 (BioEmu reliability)
- **Assessment against Nature-style criteria** Originality: the specific application to 16E6 with a multi-method approach is novel, though the general concept of disordered regions in HPV E6 proteins has been previously discussed. Scientific importance: potentially high given the role of E6 in cervical cancer, but the abstract does not establish functional significance beyond correlation. Interdisciplinary readership: the work bridges computational biophysics and cancer biology, which could attract a broad audience if the methods are clearly explained. Technical soundness: cannot be adequately assessed from the abstract alone; critical details on convergence, validation, and force field choices are absent. Readability for nonspecialists: the abstract is reasonably accessible but uses specialized terminology (e.g., "well-tempered metadynamics," "Markov state modeling," "BioEmu") without sufficient explanation for a general scientific audience.

### Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Technical soundness
- **Claim pointer** The authors claim that "across all four approaches, the interdomain linker E6HL and the C-terminal tail emerge as intrinsically disordered regions whose dynamics are coupled with LxxLL-groove geometry."
- **Evidence pointer** Abstract only; no convergence analysis, sampling statistics, or error estimates provided
- **Concern** The abstract reports 35 microseconds of all-atom MD, but provides no information on the number of independent trajectories, the force field used, the equilibration protocol, or the statistical convergence of the observed disorder and coupling. For a protein with potential slow dynamics (tens of microseconds), a single 35 microsecond trajectory or a small number of trajectories may be insufficient to establish equilibrium sampling. Similarly, the metadynamics and BioEmu results are presented without any convergence metrics or uncertainty quantification.
- **Why it matters** The central claim that the linker and tail are intrinsically disordered and coupled to the groove geometry depends entirely on the adequacy of conformational sampling. Without demonstrated convergence, the observed disorder and coupling could be artifacts of insufficient sampling or force field bias. This is the foundational claim on which all subsequent conclusions rest.
- **Resolution test** Provide convergence analysis (e.g., time-dependent free energy estimates, block error analysis, or multiple independent seeds), specify the force field and its validation for disordered proteins, and report the number of independent trajectories and total aggregate sampling. For metadynamics, provide free energy convergence plots and error bars. For BioEmu, provide calibration metrics against the MD data.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Technical soundness
- **Claim pointer** The authors claim that "A Markov state model resolves open and closed conformational states that differ in E6HL helicity, C-terminal tail extension and groove aperture, interconverting on time scales of at least tens of microseconds."
- **Evidence pointer** Abstract only; no MSM validation details, implied time scale estimates, or state population statistics provided
- **Concern** The abstract does not report the number of microstates or macrostates, the lag time used for the MSM, the validation of the Markovian assumption (e.g., Chapman-Kolmogorov tests), or the statistical uncertainties in the implied time scales. The claim of "at least tens of microseconds" for interconversion is presented without confidence intervals or a clear definition of how this time scale was extracted from the model.
- **Why it matters** Markov state models are powerful but can produce misleading results if the discretization is poor, the lag time is too short, or the model is not validated. The specific claim about interconversion time scales is a quantitative result that requires statistical rigor. If the MSM is not properly validated, the open and closed states and their dynamics may not be physically meaningful.
- **Resolution test** Provide the number of states, the lag time selection procedure, Chapman-Kolmogorov validation plots, implied time scale plots with uncertainties, and bootstrapped confidence intervals for the interconversion time scales. Show that the identified states are robust to changes in featurization and clustering parameters.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** Yes
- **Axis** Technical soundness
- **Claim pointer** The authors claim that "BioEmu generates conformers from compact to highly extended" and that these results are "consistent with coupled linker and tail fluctuations underlying a disorder-to-order transition upon partner binding."
- **Evidence pointer** Abstract only; no BioEmu training details, validation against MD, or comparison with experimental data provided
- **Concern** BioEmu is a generative model whose reliability depends on its training data and architecture. The abstract does not specify how BioEmu was validated against the MD simulations or whether the generated ensemble reproduces known experimental observables (e.g., SAXS, FRET, or NMR chemical shifts). Furthermore, the claim of a "disorder-to-order transition upon partner binding" is presented as a conclusion, but the abstract describes no simulations or experiments with a binding partner. This appears to be an extrapolation beyond the presented data.
- **Why it matters** Generative models can produce plausible but incorrect ensembles if not properly calibrated. The claim about a disorder-to-order transition is a functional inference that goes beyond the apo-state characterization described. If this claim is to be made, it requires either direct simulation of the bound state or experimental evidence of ordering upon binding.
- **Resolution test** Provide BioEmu validation metrics against the MD ensemble (e.g., distribution overlap, Jensen-Shannon divergence) and against any available experimental data for apo-16E6. Either add direct simulations of 16E6 with a peptide partner to test the disorder-to-order hypothesis, or explicitly reframe the claim as a hypothesis rather than a conclusion.

### Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Readability
- **Affected element** Abstract terminology
- **Evidence pointer** Abstract, first sentence of methods description
- **Issue** The abstract uses specialized terms (well-tempered metadynamics, Markov state modeling, BioEmu) without brief explanations, which may limit accessibility for readers outside computational biophysics.
- **Required correction** Add brief parenthetical explanations for each method, e.g., "well-tempered metadynamics (an enhanced sampling technique)" and "BioEmu (a deep generative model for protein ensembles)."

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Scientific importance
- **Affected element** Translational claim
- **Evidence pointer** Abstract, final sentence
- **Issue** The statement that the results "motivate ensemble-aware inhibitor discovery" is reasonable but lacks specificity about how the identified conformational states could inform inhibitor design.
- **Required correction** Provide one concrete example of how the open and closed states or the interdomain separation regions could be targeted, or soften the claim to "may inform future ensemble-aware inhibitor discovery efforts."

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Technical soundness
- **Affected element** Interdomain separation value
- **Evidence pointer** Abstract, metadynamics results sentence
- **Issue** The value "approximately 36 A" is reported without context. It is unclear whether this is a maximum, a peak in the free energy surface, or a range boundary.
- **Required correction** Clarify the meaning of the 36 A value, e.g., "extending to a maximum interdomain separation of approximately 36 A" or "with three distinct regions spanning separations up to approximately 36 A."

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** Interdisciplinary readership
- **Affected element** Biological context
- **Evidence pointer** Abstract, opening sentence
- **Issue** The abstract assumes reader familiarity with the LxxLL-binding groove and its functional significance. A brief statement of why this groove matters for oncogenesis would improve accessibility.
- **Required correction** Add a short clause, e.g., "the LxxLL-binding groove, which mediates interactions with key host tumor suppressor proteins."

## Risk / unsupported claims
- The claim that "the interdomain linker E6HL and the C-terminal tail emerge as intrinsically disordered regions whose dynamics are coupled with LxxLL-groove geometry" is presented as established across all four methods, but the abstract provides no quantitative evidence of coupling (e.g., correlation coefficients or mutual information) and no convergence assessment. This claim is currently unsupported from the supplied material.
- The claim that open and closed states "interconvert on time scales of at least tens of microseconds" is a quantitative statement without reported uncertainties or validation. This is not assessable from the abstract.
- The claim that the results are "consistent with coupled linker and tail fluctuations underlying a disorder-to-order transition upon partner binding" is an extrapolation beyond the apo-state data presented. No bound-state simulations or experiments are described. This claim is unsupported from the supplied material.
- The claim that the findings "motivate ensemble-aware inhibitor discovery" is a reasonable suggestion but is not substantiated by any demonstrated link between the identified states and druggable features. This is a weak claim from the supplied material.
- The overall consistency of the four methods is asserted but not demonstrated with any comparative metrics or cross-validation statistics. This is not assessable from the abstract.