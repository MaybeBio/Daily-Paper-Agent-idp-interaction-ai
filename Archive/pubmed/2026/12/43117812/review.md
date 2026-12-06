## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and conclusions as stated in the abstract, without access to methods, figures, or supporting data
- **Shared manuscript claim summary** The authors use coarse-grained molecular simulations to argue that RNA sequence and chain connectivity govern the aging of biomolecular condensates, specifically that CAG-repeat RNA condensates undergo heterogeneous aging with a solid-like core and fluid shell, driven by sequence-encoded base pairing and topological entanglement, while a scrambled sequence remains liquid-like, establishing sequence patterning as a key determinant of condensate aging.
- **Visible evidence base** Abstract text only; no figures, tables, methods, or supplementary materials provided
- **Missing materials affecting confidence** Full manuscript, simulation methodology details, force field parameters, system sizes, simulation timescales, quantitative data supporting dynamical slowing and ergodicity loss, comparison with experimental data, and any statistical analyses

## Reviewer
- **Overall assessment** The abstract presents a potentially interesting and timely hypothesis linking RNA sequence patterning to condensate aging via base pairing and topological entanglement. However, the evidence base is limited to a summary of findings without access to the underlying simulation data, methods, or quantitative analyses. The central claims, while plausible, cannot be rigorously evaluated from the supplied material. The distinction between CAG-repeat and scrambled-sequence behavior is compelling but requires verification of simulation robustness and timescale adequacy. The broader implications for disease-related RNA assemblies are intriguing but remain speculative without experimental corroboration or more detailed mechanistic evidence.

- **Who would be interested in the results, and why** Researchers in the fields of biomolecular condensates, phase separation, RNA biology, and biophysics would be interested. The work addresses a fundamental question about the molecular origins of condensate aging, which has implications for understanding neurodegenerative diseases involving repeat RNA expansions. The proposed mechanism linking sequence-encoded base pairing to topological entanglement and dynamic arrest could inform both experimental and computational studies of condensate material properties.

- **Major strengths** The abstract addresses a significant and understudied problem, namely the molecular basis of condensate aging. The proposed mechanism is mechanistically specific, invoking base pairing, chain expansion, alignment, and topological entanglement. The comparison between CAG-repeat and scrambled-sequence condensates provides a clear control that isolates the role of sequence patterning. The spatial heterogeneity of aging, with a solid-like core and fluid shell, is a notable and potentially novel prediction.

- **Major Concerns**
  - **Concern ID** R1-M1
  - **Severity** Major
  - **Blocking** Yes
  - **Axis** Technical soundness
  - **Claim pointer** The claim that condensates formed by CAG-repeat RNA undergo pronounced aging characterized by progressive dynamical slowing, loss of ergodicity, and the emergence of two distinct relaxation timescales.
  - **Evidence pointer** Abstract only; location not provided
  - **Concern** The abstract asserts specific dynamical phenomena, including loss of ergodicity and two distinct relaxation timescales, but provides no quantitative definitions, measurement protocols, or statistical validation. Without access to the simulation trajectories, autocorrelation functions, or ergodicity metrics, it is impossible to assess whether these observations are robust or artifacts of finite simulation time or system size.
  - **Why it matters** Loss of ergodicity and multi-timescale relaxation are strong claims that require careful demonstration, particularly in coarse-grained simulations where timescales may be artificially compressed or system-size effects can dominate. If these claims are not rigorously supported, the central narrative of aging collapses.
  - **Resolution test** Provide quantitative data showing time-dependent relaxation times, ergodicity measures (e.g., comparison of time and ensemble averages), and evidence that the two relaxation timescales are statistically distinct and converged over the simulation window.

  - **Concern ID** R1-M2
  - **Severity** Major
  - **Blocking** Yes
  - **Axis** Technical soundness
  - **Claim pointer** The claim that aging is driven by sequence-encoded base pairing that favors RNA expansion, alignment, and the formation of a dense interchain interaction network, leading to increased topological entanglement.
  - **Evidence pointer** Abstract only; location not provided
  - **Concern** The mechanistic chain from base pairing to topological entanglement is asserted without supporting structural or dynamical evidence. The abstract does not describe how base pairing is quantified, how entanglement is measured, or how these factors are causally linked to dynamic arrest. The role of chain connectivity versus sequence composition is also not disentangled.
  - **Why it matters** The proposed mechanism is the core explanatory framework of the paper. Without direct evidence for each step, the mechanism remains speculative. Topological entanglement is particularly difficult to quantify in simulations and requires careful definition and validation.
  - **Resolution test** Provide structural analyses showing base-pairing patterns, chain alignment metrics, interchain contact networks, and a quantitative measure of topological entanglement (e.g., knotting or linking statistics) with appropriate controls.

  - **Concern ID** R1-M3
  - **Severity** Major
  - **Blocking** Yes
  - **Axis** Technical soundness
  - **Claim pointer** The claim that a scrambled sequence with identical composition remains largely liquid-like.
  - **Evidence pointer** Abstract only; location not provided
  - **Concern** The scrambled-sequence control is presented as a striking contrast, but no details are given on how the scrambled sequence was generated, whether multiple scrambled variants were tested, or how "liquid-like" behavior was quantified. A single scrambled sequence may not be representative, and the comparison may be sensitive to the specific scrambling algorithm.
  - **Why it matters** This control is central to establishing sequence patterning as the key determinant. If the scrambled sequence behaves differently due to unintended structural features or insufficient sampling, the conclusion is weakened.
  - **Resolution test** Show results for multiple independent scrambled sequences, provide quantitative measures of fluidity (e.g., diffusion coefficients, relaxation times), and demonstrate that the liquid-like behavior is robust across sequence variants.

  - **Concern ID** R1-M4
  - **Severity** Major
  - **Blocking** No
  - **Axis** Scientific importance
  - **Claim pointer** The claim that these findings provide a molecular framework for understanding the persistence and solidification of repeat RNA assemblies observed in diseases.
  - **Evidence pointer** Abstract only; location not provided
  - **Concern** The connection to disease-related RNA assemblies is stated without any direct evidence linking the simulation observations to experimental systems. The abstract does not mention any comparison with experimental data on repeat RNA condensates or disease models.
  - **Why it matters** The broader significance of the work depends on its relevance to biological or pathological contexts. Without experimental validation or at least a detailed discussion of how the simulation predictions map onto known disease mechanisms, this claim remains speculative.
  - **Resolution test** Include a discussion of experimental evidence for solidification of repeat RNA assemblies, or provide testable predictions that could be experimentally verified, and clarify the scope and limitations of the simulation-to-disease extrapolation.

- **Minor Comments**
  - **Concern ID** R1-m1
  - **Severity** Minor
  - **Axis** Readability for nonspecialists
  - **Affected element** Abstract text
  - **Evidence pointer** Abstract; location not provided
  - **Issue** The abstract uses terms such as "loss of ergodicity" and "topological entanglement" without brief definitions or context, which may hinder accessibility for readers outside the simulation or polymer physics community.
  - **Required correction** Add brief explanatory phrases, for example, "loss of ergodicity, meaning the system fails to explore all accessible configurations" and "topological entanglement, referring to chain threading and knot-like constraints."

  - **Concern ID** R1-m2
  - **Severity** Minor
  - **Axis** Technical soundness
  - **Affected element** Simulation methodology description
  - **Evidence pointer** Abstract; location not provided
  - **Issue** The abstract does not specify the coarse-grained model resolution, the simulation length, or the number of independent replicates, which are essential for assessing the reliability of the aging observations.
  - **Required correction** Include in the abstract or methods a statement on model resolution, simulation timescales, and replicate numbers.

  - **Concern ID** R1-m3
  - **Severity** Minor
  - **Axis** Scientific importance
  - **Affected element** Generalizability claim
  - **Evidence pointer** Abstract; location not provided
  - **Issue** The abstract claims general principles for entangled polymer networks driving aging in biomolecular condensates, but the study is limited to RNA with a specific repeat sequence. The generality of the proposed principles is not demonstrated.
  - **Required correction** Soften the claim or provide evidence that the mechanism applies to other RNA sequences or polymer types.

- **Technical failings that need to be addressed before the case is established** R1-M1, R1-M2, R1-M3. These concerns relate to the lack of quantitative evidence for the central dynamical and mechanistic claims, and the insufficient characterization of the control condition. Without addressing these, the case for sequence-patterned aging is not established.

- **Assessment against Nature-style criteria** 
  - Originality: The concept of sequence-dependent aging in RNA condensates is novel and extends beyond standard phase-separation studies. However, the originality cannot be fully assessed without seeing how it builds on and differentiates from prior work on condensate maturation and aging.
  - Scientific importance: The topic is significant given the central role of condensates in cellular organization and disease. The potential link to repeat RNA disorders adds importance, but the disease connection is not yet substantiated.
  - Interdisciplinary readership: The work bridges RNA biology, biophysics, and polymer physics, which could attract a broad audience. However, the abstract may be too specialized in its current form for nonspecialists.
  - Technical soundness: Not assessable from the abstract alone. The claims require detailed methodological scrutiny, particularly regarding simulation timescales, ergodicity measurements, and entanglement quantification.
  - Readability for nonspecialists: The abstract is generally clear but uses technical jargon without explanation, which may limit accessibility.

- **Recommendation posture** Currently not established from the provided evidence. The abstract presents a plausible and interesting hypothesis, but the lack of access to methods, quantitative data, and controls prevents a rigorous evaluation. A decision would require the full manuscript and, likely, additional analyses to substantiate the central claims.