## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence presented in the abstract; no methods, figures, tables, or supplementary material provided
- **Shared manuscript claim summary** The authors employ a pretrained machine-learned force field (MLFF) to simulate nine cationic Gly-x-Gly tripeptides in water, compare resulting conformational ensembles against experimental NMR scalar J-couplings, and develop hybrid ML/MM protocols as computationally tractable alternatives. They report that mechanical-embedding ML/MM is insufficient, while an adaptive ML/MM scheme incorporating the immediate solvation environment recovers near-full-ML accuracy at reduced computational cost.
- **Visible evidence base** Abstract text only; no quantitative results, methodological details, or experimental comparisons are provided
- **Missing materials affecting confidence** Full manuscript, methods section, all figures and tables, quantitative accuracy metrics, computational cost benchmarks, and details of the adaptive scheme implementation

## Reviewer
- **Overall assessment** The abstract presents a potentially valuable methodological advance in hybrid ML/MM simulation for intrinsically disordered protein conformational sampling. The central claim, that an adaptive hydration-shell ML/MM scheme recovers near-full-ML accuracy, is scientifically interesting and could be of broad utility. However, the abstract provides no quantitative evidence to support this claim, and the comparison against experimental NMR data is mentioned but not substantiated. The work cannot be evaluated for technical soundness or reproducibility from the supplied material.
- **Who would be interested in the results, and why** Researchers in computational chemistry and biophysics, particularly those working on intrinsically disordered proteins, force field development, and hybrid quantum/classical simulation methods. The adaptive ML/MM approach could also interest method developers in the machine-learned potential community seeking efficient solvation treatments.
- **Major strengths** The problem addressed is well-motivated, as classical force fields are known to struggle with environment-dependent many-body interactions in disordered proteins. The systematic comparison of mechanical-embedding versus adaptive ML/MM schemes is a sensible methodological progression. The use of experimental NMR J-couplings as a benchmark is appropriate and strengthens the relevance of the work.
- **Major Concerns** The abstract lacks all quantitative results, making the central claims unverifiable. No accuracy metrics, computational cost comparisons, or statistical measures are provided. The experimental comparison is mentioned but no agreement or discrepancy is reported.
- **Minor Comments** The title claims "Full ML Accuracy" but the abstract states "near-full-ML accuracy," which is an inconsistency. The abstract does not specify which MLFF was used, the simulation length, or the number of replicas. The term "adaptive" is not defined in terms of update frequency or criteria.
- **Technical failings that need to be addressed before the case is established** R1-M1, R1-M2, R1-M3
- **Assessment against Nature-style criteria** Originality: The adaptive hydration-shell ML/MM concept is a reasonable incremental advance, though similar adaptive QM/MM schemes exist in the literature. Scientific importance: Potentially high for the IDP simulation community, but the significance cannot be assessed without quantitative results. Interdisciplinary readership: The work bridges machine learning, physical chemistry, and biophysics, which could attract broad interest. Technical soundness: Cannot be evaluated from the abstract alone. Readability for nonspecialists: The abstract is generally clear, though terms like "mechanical-embedding" and "adaptive ML/MM" may require prior knowledge.
- **Recommendation posture** Currently not established from the provided evidence. The abstract promises significant results but provides no data to support them. A full manuscript with quantitative comparisons is required for any supportive assessment.

### Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence sufficiency
- **Claim pointer** The adaptive ML/MM scheme "recovers near-full-ML accuracy at a reduced computational cost."
- **Evidence pointer** Abstract, location not provided
- **Concern** The central claim of the work, that the adaptive scheme recovers near-full-ML accuracy, is presented without any quantitative accuracy metric or computational cost comparison. No numerical values, statistical errors, or convergence measures are given.
- **Why it matters** Without quantitative evidence, the reader cannot judge whether the accuracy recovery is meaningful, whether the computational savings are substantial, or whether the method is practically useful. This claim is the core contribution of the work.
- **Resolution test** Provide quantitative accuracy metrics (e.g., RMSD of J-couplings, ensemble overlap measures) comparing full ML, mechanical-embedding ML/MM, and adaptive ML/MM, along with wall-clock time or CPU-hour comparisons.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence sufficiency
- **Claim pointer** The conformational ensembles from simulations are compared against experimental NMR scalar J-couplings.
- **Evidence pointer** Abstract, location not provided
- **Concern** The abstract states that comparisons were made but reports no results of these comparisons. It is unclear whether the MLFF reproduces the experimental data, whether the adaptive scheme maintains this agreement, or whether discrepancies exist.
- **Why it matters** The experimental benchmark is the primary validation of the method. Without reporting agreement or disagreement, the reader cannot assess whether the simulations are physically accurate or whether the adaptive scheme preserves experimental fidelity.
- **Resolution test** Report quantitative J-coupling agreement (e.g., mean absolute error, correlation coefficients) for full ML, mechanical-embedding ML/MM, and adaptive ML/MM against the experimental values for all nine tripeptides.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** Yes
- **Axis** Reproducibility
- **Claim pointer** The adaptive ML/MM scheme "incorporates the immediate solvation environment into the ML description."
- **Evidence pointer** Abstract, location not provided
- **Concern** The abstract provides no details on how the adaptive scheme is implemented, including the criteria for selecting which water molecules enter the ML region, the update frequency, the buffer size, or the treatment of boundaries. The term "adaptive" is ambiguous.
- **Why it matters** Reproducibility is a fundamental requirement for computational method papers. Without implementation details, other researchers cannot implement or benchmark the method, and the technical soundness of the approach cannot be evaluated.
- **Resolution test** Provide a detailed methods section describing the adaptive scheme, including pseudocode or algorithmic steps, selection criteria, and parameters, in the full manuscript.

### Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Internal consistency
- **Affected element** Title versus abstract claim
- **Evidence pointer** Title and abstract, location not provided
- **Issue** The title claims "Full ML Accuracy" while the abstract states "near-full-ML accuracy." This discrepancy could mislead readers about the degree of accuracy recovery.
- **Required correction** Align the title with the abstract claim, or provide quantitative evidence that the accuracy is statistically indistinguishable from full ML to justify the stronger title.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Completeness
- **Affected element** Method specification
- **Evidence pointer** Abstract, location not provided
- **Issue** The abstract does not identify which pretrained MLFF was used, the simulation length, temperature, or the number of independent simulations. These details are essential for contextualizing the results.
- **Required correction** Include the MLFF name and version, simulation parameters, and sampling protocol in the abstract or full manuscript.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Terminology
- **Evidence pointer** Abstract, location not provided
- **Issue** The term "mechanical-embedding ML/MM" is used without definition. While familiar to some readers, it may confuse nonspecialists.
- **Required correction** Briefly define mechanical embedding in the abstract or introduce the term with a parenthetical explanation.

## Risk / unsupported claims
- The claim that adaptive ML/MM "recovers near-full-ML accuracy" is unsupported by any quantitative data in the provided material.
- The claim that mechanical-embedding ML/MM "fails to adequately represent solvation effects" is stated without supporting evidence or comparison data.
- The claim of "reduced computational cost" is unquantified and cannot be evaluated.
- The comparison against experimental NMR J-couplings is mentioned but no results are reported, making the validation claim unassessable.
- The general statement that MLFFs "provide a systematic alternative to classical parametrizations" is a broad assertion that is not substantiated within the abstract.