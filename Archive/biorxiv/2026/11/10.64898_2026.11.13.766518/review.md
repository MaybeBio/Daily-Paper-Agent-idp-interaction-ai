## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence as presented in the abstract; no figures, methods, or supplementary material provided
- **Shared manuscript claim summary** The authors report enhanced-sampling molecular dynamics simulations of the intrinsically disordered region of FCP1 phosphatase binding to the folded transcription factor Rap74. They claim a multimodal binding landscape with native, flipped, and disordered-bound states; hydrophobic contacts as early association determinants; a characteristic circuit-topology transition accompanying helix formation; and a new thermodynamic decomposition method ("Divide et impera") that yields absolute binding free energies in close agreement with experiment.
- **Visible evidence base** Abstract text only; no numerical data, simulation details, or experimental comparisons are provided
- **Missing materials affecting confidence** Full manuscript, all figures, simulation protocols, force-field parameters, convergence criteria, experimental binding free-energy values and their sources, and any statistical or error analysis

## Reviewer
- **Overall assessment** The abstract presents an ambitious and potentially valuable framework for dissecting coupled folding and binding in intrinsically disordered proteins. The conceptual advance, particularly the "Divide et impera" thermodynamic decomposition, is intriguing. However, the abstract alone provides insufficient detail to assess the validity of the simulation results, the robustness of the thermodynamic method, or the strength of the agreement with experiment. The claims are plausible but currently not verifiable from the supplied material.
- **Who would be interested in the results, and why** Researchers in biophysics, computational chemistry, and molecular biology studying intrinsically disordered proteins, protein-protein interactions, and transcription regulation. The thermodynamic decomposition method could interest method developers in free-energy calculations. The potential therapeutic applications for peptide design would appeal to drug-discovery audiences.
- **Major strengths** The study addresses a challenging and biologically important problem. The combination of enhanced-sampling simulations with a novel thermodynamic decomposition is conceptually creative. The identification of multiple bound states and a topological transition adds mechanistic depth. The stated agreement with experimental binding free energies, if robust, would be a significant validation.
- **Major Concerns**  
  - R1-M1  
  - R1-M2  
  - R1-M3
- **Minor Comments**  
  - R1-m1  
  - R1-m2  
  - R1-m3
- **Technical failings that need to be addressed before the case is established** R1-M1 (simulation validity), R1-M2 (thermodynamic method validation), R1-M3 (experimental agreement)
- **Assessment against Nature-style criteria**  
  - Originality: High. The "Divide et impera" approach appears novel, and the multimodal landscape description goes beyond typical two-state models.  
  - Scientific importance: Potentially high, given the centrality of coupled folding and binding in cellular regulation and disease.  
  - Interdisciplinary readership: Broad appeal across biophysics, structural biology, and computational chemistry, but the abstract's technical density may limit accessibility.  
  - Technical soundness: Not assessable from the abstract alone. The simulation methodology, convergence, and error analysis are not described.  
  - Readability for nonspecialists: The abstract is dense and assumes familiarity with enhanced-sampling methods, circuit topology, and free-energy decomposition. Terms such as "OneOPES" and "Divide et impera" are introduced without sufficient context.
- **Recommendation posture** Currently not established from the provided evidence. The abstract is promising, but the core claims require full manuscript scrutiny. I would be supportive if the technical concerns are resolved in the full paper.

### Major Concerns

- **Concern ID** R1-M1  
- **Severity** Major  
- **Blocking** Yes  
- **Axis** Technical soundness  
- **Claim pointer** "OneOPES enhanced sampling simulations reveal a multimodal binding landscape comprising native, flipped and disordered-bound states, and identify hydrophobic contacts as early determinants of association followed by progressive helix formation."  
- **Evidence pointer** Abstract only; location not provided  
- **Concern** The abstract provides no details on the simulation system, force field, sampling time, convergence criteria, or how the three bound states were defined and distinguished. Without these, the existence and stability of the "flipped" and "disordered-bound" states cannot be evaluated.  
- **Why it matters** The central mechanistic claims depend entirely on the reliability of the simulations. If the sampling is insufficient or the state definitions are arbitrary, the multimodal landscape and the proposed sequence of events (hydrophobic contacts first, then helix formation) may be artifacts.  
- **Resolution test** In the full manuscript, provide convergence metrics (e.g., free-energy differences between independent runs), a clear operational definition of each bound state, and validation that the observed states are reproducible across multiple initial conditions and force fields.

- **Concern ID** R1-M2  
- **Severity** Major  
- **Blocking** Yes  
- **Axis** Technical soundness  
- **Claim pointer** "We introduce Divide et impera, a thermodynamic decomposition that separates the free-energy cost of folding from the binding free energy of the folded conformation. This approach reduces the conformational complexity of individual calculations while preserving the thermodynamic connection between unbound and bound states."  
- **Evidence pointer** Abstract only; location not provided  
- **Concern** The abstract does not explain the mathematical formulation of the decomposition, the assumptions underlying it, or how the "thermodynamic connection" is maintained. It is unclear whether the method introduces systematic biases or relies on approximations that could compromise the absolute free-energy values.  
- **Why it matters** The method is a key claimed innovation. If the decomposition is not rigorously derived or if it relies on untested assumptions, the resulting free energies may be inaccurate despite apparent agreement with experiment.  
- **Resolution test** Provide a full derivation of the decomposition, state all assumptions, and demonstrate on a test system with known free energies that the method reproduces reference values within statistical error.

- **Concern ID** R1-M3  
- **Severity** Major  
- **Blocking** Yes  
- **Axis** Evidence quality  
- **Claim pointer** "Enabling the calculation of absolute binding free energies in close agreement with experiment."  
- **Evidence pointer** Abstract only; location not provided  
- **Concern** No experimental values are cited, and the margin of agreement is not quantified. "Close agreement" is undefined. Without specific numbers, error bars, and the experimental method used for comparison, this claim cannot be assessed.  
- **Why it matters** Agreement with experiment is the primary validation of the entire computational framework. If the comparison is selective or the error bars are large, the claim loses significance.  
- **Resolution test** In the full manuscript, report the computed and experimental free energies with uncertainties, specify the experimental technique and conditions, and discuss any discrepancies.

### Minor Comments

- **Concern ID** R1-m1  
- **Severity** Minor  
- **Axis** Readability  
- **Affected element** Abstract terminology  
- **Evidence pointer** Abstract; location not provided  
- **Issue** The terms "OneOPES" and "Divide et impera" are introduced without explanation. Nonspecialist readers will not know what these methods entail.  
- **Required correction** Briefly define or contextualize these methods in the abstract, or use more descriptive phrasing.

- **Concern ID** R1-m2  
- **Severity** Minor  
- **Axis** Completeness  
- **Affected element** Biological context  
- **Evidence pointer** Abstract; location not provided  
- **Issue** The abstract states that FCP1-Rap74 binding "modulates the activity of RNA polymerase II" but does not explain why this modulation is biologically significant or how the findings might inform therapeutic design.  
- **Required correction** Add one sentence on the functional consequences of this interaction and the specific relevance to peptide therapeutics.

- **Concern ID** R1-m3  
- **Severity** Minor  
- **Axis** Clarity  
- **Affected element** Mechanistic sequence  
- **Evidence pointer** Abstract; location not provided  
- **Issue** The claim that "hydrophobic contacts are early determinants followed by progressive helix formation" implies a temporal ordering, but the abstract does not specify how this ordering was established (e.g., time-resolved analysis, transition path sampling).  
- **Required correction** Clarify the basis for the proposed sequence, or soften the language to indicate correlation rather than causation.

## Risk / unsupported claims
- The existence and stability of the "flipped" and "disordered-bound" states are unsupported without simulation details.
- The "close agreement" with experimental binding free energies is unquantified and unverifiable from the abstract.
- The "Divide et impera" method's validity and general applicability are not assessable without a derivation and benchmark tests.
- The claim that hydrophobic contacts precede helix formation is presented as a finding but lacks supporting temporal evidence in the abstract.
- The potential for "rational design and development of peptide therapeutics" is speculative and not substantiated by any data in the abstract.