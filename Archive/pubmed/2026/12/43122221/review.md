## Review setup
- **Input scope** Full manuscript text (abstract, introduction, results, discussion, materials and methods) without figures, tables, or supplementary material
- **Assessment boundary** Scientific claims, methodological soundness, and evidentiary support as presented in the text; figure content and supplementary data are referenced but not directly assessable
- **Shared manuscript claim summary** The authors present a Martini3-IDP coarse-grained molecular dynamics simulation of a multicomponent P-body condensate containing six scaffold proteins and two RNA client mimics, reporting heterogeneous internal solvent organization with water cavities, component-specific conformational behavior of terminal IDRs, and length-dependent client partitioning with two distinct client states for short RNA mimics
- **Visible evidence base** Text descriptions of results, methods, and figure references; no actual figures, tables, or supplementary data were provided for direct inspection
- **Missing materials affecting confidence** All figures, tables, and supplementary information; numerical values for key observables (e.g., diffusion coefficients, KL divergences, entropies) are stated in text but without error bars or statistical context; simulation convergence data referenced but not visible

## Reviewer

- **Overall assessment** This manuscript addresses an important and timely question in the field of biomolecular condensates: how does compositional complexity shape internal structure and dynamics? The authors employ a state-of-the-art coarse-grained model to simulate a multicomponent P-body condensate with realistic stoichiometry, which represents a significant step beyond the simplified single- or few-component systems studied previously. The reported findings on solvent heterogeneity, component-specific conformational behavior, and length-dependent client partitioning are potentially interesting and could advance the field. However, the assessment is substantially limited by the absence of figures and supplementary data, which are essential for evaluating the robustness of the claims. Several methodological choices require clarification, particularly the use of polyaspartate homopolymers as RNA mimics and the interpretation of two client states given the limited sampling. The manuscript is well-written and logically structured, but the evidentiary support for some central claims cannot be fully verified from the provided text alone.

- **Who would be interested in the results, and why** Researchers studying biomolecular condensates, phase separation, and intracellular organization would find this work relevant. The application of Martini3-IDP to a multicomponent system with realistic composition addresses a gap between simplified model systems and endogenous condensates. The findings on solvent cavities and their potential role in small-molecule transport could interest those working on condensate function and drug delivery. Computational biophysicists developing and applying coarse-grained models for IDPs and condensates would also be engaged by the methodological approach and its limitations.

- **Major strengths** The study tackles a biologically important problem with a computationally ambitious approach. The use of a realistic multicomponent composition based on quantitative experimental data is a clear advance over prior work. The identification of solvent cavities and their enhanced mobility is a novel observation that could have functional implications. The component-specific conformational analysis provides a nuanced view of how different proteins couple to the condensate environment. The length-dependent client partitioning and the identification of two client states for short RNA mimics are potentially significant findings that connect to experimental observations.

- **Major Concerns**

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence sufficiency
- **Claim pointer** The manuscript claims the existence of two distinct client states for short RNA mimics, characterized by different exchange behavior between the dilute and condensate phase, with 59/90 (polyD)10 clients undergoing repeated exchange and 29/90 residing stably within the condensate.
- **Evidence pointer** Results section, "Length-Dependent Client Partitioning and Two-State Client Exchange Dynamics"; Figure 4 (referenced but not provided)
- **Concern** The claim of two distinct client states is based on a binary classification of exchange behavior over a 30 μs production simulation. The text does not provide information on the distribution of exchange frequencies, the criteria used to distinguish "exchanging" from "residing" states, or whether this classification is robust to the simulation length. The observation that 2 out of 90 clients are unaccounted for (59 + 29 = 88) is not explained. More critically, the text does not demonstrate that the two populations represent genuinely distinct thermodynamic states rather than a continuum of exchange kinetics that would eventually converge given longer simulation times.
- **Why it matters** The two-state claim is a central finding of the paper and is presented as a mechanistic insight into client recruitment. If the classification is arbitrary or an artifact of finite sampling, the conclusion that "binding alone is insufficient for stable client retention" would be weakened. The missing 2 clients also raise questions about the completeness of the analysis.
- **Resolution test** Provide the full distribution of exchange events per client, define the operational criteria for state classification, and demonstrate that the bimodality is statistically significant and robust to simulation length. Address the fate of all 90 clients explicitly.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Model validity
- **Claim pointer** The manuscript states that polyaspartate homopolymers, (polyD)10 and (polyD)60, were used as mimics of short and long RNA clients, respectively, to mimic the high linear negative charge density of RNA.
- **Evidence pointer** Results section, "Multicomponent P-Body Condensate Construction with Quantitative Compositional Fidelity"; Materials and Methods, "System Setup"
- **Concern** The use of polyaspartate as an RNA mimic is a significant approximation. RNA is not merely a polyanion; it has specific base chemistry, secondary structure potential, and interactions with proteins that go beyond electrostatics. The manuscript acknowledges the lack of a validated RNA model in Martini 3 but does not discuss how the absence of RNA-specific features (e.g., base stacking, hydrogen bonding, sequence-specific recognition) might affect the conclusions. The claim that this approach "captures some primary RNA physical properties" is reasonable, but the extent to which the findings on client partitioning and two-state behavior would hold for real RNA is unclear.
- **Why it matters** The central claims about client dynamics and partitioning are made using polyD as a proxy for RNA. If the polyD model does not faithfully represent RNA behavior in condensates, the biological relevance of the findings is compromised. The manuscript should more thoroughly discuss the limitations of this approximation and ideally provide some validation or comparison with experimental data.
- **Resolution test** Provide a more detailed justification for polyD as an RNA mimic, including a discussion of which RNA properties are captured and which are not. If possible, include a comparison with experimental partitioning data or a discussion of how the findings might differ for real RNA.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** No
- **Axis** Technical soundness
- **Claim pointer** The manuscript reports water diffusion coefficients of D = 18.2 ± 4.4 m² s⁻¹ and 4.8 ± 0.7 × 10⁻¹¹ m² s⁻¹ for water within solvent cavities and elsewhere in the bulk condensate, respectively, and states that water in cavities exhibits approximately 4-fold faster diffusion.
- **Evidence pointer** Results section, "Mesoscale Solvent Heterogeneity and Internal Water Cavities"; Figure S5 (referenced but not provided)
- **Concern** The reported diffusion coefficient for water in cavities, 18.2 ± 4.4 m² s⁻¹, is physically implausible. This value is approximately 10 orders of magnitude larger than the diffusion coefficient of bulk water at room temperature (approximately 2.3 × 10⁻⁹ m² s⁻¹). Even accounting for the coarse-grained nature of the model where one water bead represents four water molecules, this value is unphysical. The text likely contains a typographical error or a misstatement of units, but as written, this undermines confidence in the quantitative claims.
- **Why it matters** The claim of enhanced water mobility in cavities is a key finding. If the reported diffusion coefficient is erroneous, the magnitude of the enhancement (4-fold) and its interpretation may also be incorrect. This error needs to be corrected and the values verified.
- **Resolution test** Correct the reported diffusion coefficient values and units. Verify the calculations and ensure that the stated enhancement factor is consistent with the corrected values.

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** No
- **Axis** Evidence sufficiency
- **Claim pointer** The manuscript claims that the condensate has a net charge of −2024e (−19.8e per condensate molecule), which is "largely compensated by the adsorbed cations."
- **Evidence pointer** Results section, "Multicomponent P-Body Condensate Construction with Quantitative Compositional Fidelity"; Figure 1D (referenced but not provided)
- **Concern** The manuscript reports a substantial net negative charge within the condensate but does not provide a detailed charge balance analysis. The claim that cations compensate this charge is qualitative. The text does not specify how the net charge was calculated, whether it includes all charged species (proteins, polyD, ions), or how the compensation by cations was quantified. The presence of a large net charge could have significant implications for condensate stability and ion partitioning, and this deserves more rigorous treatment.
- **Why it matters** The electrostatic environment within the condensate is likely to influence protein and RNA behavior. A net charge of −2024e is substantial and could affect the interpretation of the observed dynamics and partitioning. The manuscript should provide a more complete charge balance analysis.
- **Resolution test** Provide a detailed charge balance calculation, including contributions from all components, and quantify the extent of cation compensation. Discuss the implications of the net charge for condensate properties.

- **Concern ID** R1-M5
- **Severity** Major
- **Blocking** No
- **Axis** Technical soundness
- **Claim pointer** The manuscript describes a simulated annealing protocol consisting of 21 μs at 333 K followed by 9 μs of annealing cycles alternating between 363 and 333 K, followed by a 30 μs production simulation at 303 K.
- **Evidence pointer** Materials and Methods, "Simulation Protocol"
- **Concern** The equilibration protocol involves elevated temperatures (333 K and 363 K) that are significantly above the physiological temperature of 303 K used for production. The text does not discuss whether the high-temperature equilibration could introduce artifacts or whether the system properly re-equilibrates at 303 K. The manuscript states that the condensate SASA progressively decreased during equilibration, but it is unclear whether the system reached a stable state before production began. The convergence analysis referenced in Figures S15-S19 is not visible.
- **Why it matters** If the system has not fully equilibrated at 303 K, the production simulation may not be representative of the steady-state condensate. The high-temperature steps could also alter the structure or interactions in ways that persist into the production phase.
- **Resolution test** Provide evidence that the system reached equilibrium at 303 K before production, such as time series of key observables showing stabilization. Discuss the potential effects of the high-temperature equilibration on the final condensate structure.

- **Minor Comments**

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Abstract and Results
- **Evidence pointer** Abstract; Results section, "Mesoscale Solvent Heterogeneity and Internal Water Cavities"
- **Issue** The abstract states that the condensate features "local solvent cavities with enhanced mobility" but does not provide quantitative context. The Results section reports that water in cavities has approximately 4-fold faster diffusion, but the absolute values are not given in the abstract.
- **Required correction** Consider including a quantitative statement in the abstract, such as the magnitude of the diffusion enhancement, to better convey the significance of the finding.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Completeness
- **Affected element** Results section, "Distinct Modes of Component Participation Shape Component-Specific Conformation Landscapes"
- **Evidence pointer** Results section, "Distinct Modes of Component Participation Shape Component-Specific Conformation Landscapes"
- **Issue** The text states that the average inter-monomer Rg KL divergence was 1.40 for Xrn1 C-terminal IDR and 1.63 for (polyD)60, with entropy values of 2.59 and 2.26, respectively. However, no error estimates or statistical significance tests are provided for these values.
- **Required correction** Provide error bars or confidence intervals for the KL divergence and entropy values, and state whether the differences between components are statistically significant.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Results section, "Length-Dependent Client Partitioning and Two-State Client Exchange Dynamics"
- **Evidence pointer** Results section, "Length-Dependent Client Partitioning and Two-State Client Exchange Dynamics"
- **Issue** The text mentions "59/90" and "29/90" of (polyD)10 clients but does not explain the fate of the remaining 2 clients. This is a minor inconsistency that could confuse readers.
- **Required correction** Clarify the classification of all 90 clients, or explain why 2 clients are not accounted for.

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** Technical detail
- **Affected element** Materials and Methods, "Simulation Protocol"
- **Evidence pointer** Materials and Methods, "Simulation Protocol"
- **Issue** The text states that the box was expanded to 45 nm prior to solvation, but the initial box size is given as 37 nm. The rationale for this expansion is not explained.
- **Required correction** Briefly explain why the box was expanded and whether this affects the initial conditions or equilibration.

- **Concern ID** R1-m5
- **Severity** Minor
- **Axis** Completeness
- **Affected element** Discussion
- **Evidence pointer** Discussion
- **Issue** The Discussion mentions that the slowed internal dynamics and finite simulation time scales pose challenges, but it does not provide a quantitative estimate of the timescales that would be needed for full convergence or how the current simulation length compares.
- **Required correction** Provide a more quantitative discussion of the convergence limitations and how they might affect the conclusions.

- **Technical failings that need to be addressed before the case is established** The physically implausible water diffusion coefficient reported in the Results section (R1-M3) is a technical error that must be corrected. The lack of visible figures and supplementary data prevents verification of the central claims, and the authors should ensure that all referenced data are available for review. The classification of two client states (R1-M1) requires more rigorous statistical support. The charge balance analysis (R1-M4) needs to be completed. The equilibration protocol (R1-M5) requires evidence of convergence at the production temperature.

- **Assessment against Nature-style criteria** 
  - Originality: The application of Martini3-IDP to a multicomponent condensate with realistic composition is a novel contribution. The identification of solvent cavities and component-specific conformational behavior extends prior work on simpler systems. However, the conceptual framework of heterogeneous condensate structure is not entirely new, and the originality lies primarily in the specific system and findings.
  - Scientific importance: The question of how compositional complexity shapes condensate internal structure and dynamics is of high importance to the field. The findings on solvent heterogeneity and client partitioning could have implications for understanding condensate function. However, the use of polyD as an RNA mimic limits the direct biological relevance of the client-related findings.
  - Interdisciplinary readership: The work bridges computational biophysics, cell biology, and RNA biology. The findings on solvent cavities and their potential role in small-molecule transport could appeal to a broad audience. However, the technical nature of the coarse-grained simulations may limit accessibility to non-specialists.
  - Technical soundness: The simulation methodology is state-of-the-art and the use of multiple replicas is commendable. However, the physically implausible diffusion coefficient and the lack of visible convergence data raise concerns about the technical rigor. The equilibration protocol requires further justification.
  - Readability for nonspecialists: The manuscript is generally well-written and logically structured. The abstract and introduction are accessible. However, the Results section contains technical details that may be challenging for non-specialists, and the absence of figures makes it difficult to follow the narrative.

- **Recommendation posture** Supportive if technical concerns are resolved. The manuscript addresses an important question with a sophisticated computational approach, and the findings are potentially significant. However, the physically implausible diffusion coefficient must be corrected, the two-state client classification requires more rigorous support, and the charge balance analysis needs to be completed. The absence of figures and supplementary data in the review package limits the ability to fully assess the claims, and the authors should ensure that all referenced data are available for review.

## Risk / unsupported claims
- The claim of two distinct client states for (polyD)10 is not fully supported by the text alone; the classification criteria and statistical significance are not provided.
- The reported water diffusion coefficient of 18.2 ± 4.4 m² s⁻¹ is physically implausible and likely erroneous.
- The net charge of −2024e and its compensation by cations is stated without a detailed charge balance analysis.
- The claim that the condensate structure and dynamics are representative of endogenous P-bodies is not directly verifiable given the use of polyD as an RNA mimic and the simplified system composition.
- The convergence of the simulations is referenced but not demonstrated in the visible text.
- The robustness of the findings to the choice of analysis parameters (e.g., voxel size, contact cutoff) is stated to be tested but the results are not visible.