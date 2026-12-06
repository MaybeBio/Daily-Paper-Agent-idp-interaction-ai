## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence presented within the supplied abstract text
- **Shared manuscript claim summary** The authors propose that ApoE isoforms (specifically ApoE3 and ApoE4) modulate the formation, stability, and molecular organization of Aβ42 condensates at lipid interfaces, with preliminary computational evidence suggesting isoform-specific interfaces and electrostatic complementarity that may favor liquid-liquid phase separation (LLPS).
- **Visible evidence base** Methods section describing multiscale molecular dynamics simulations (coarse-grained, all-atom, metadynamics); Results section reporting two preferential ApoE-Aβ42 interfaces and stronger electrostatic complementarity for ApoE4
- **Missing materials affecting confidence** Full manuscript, experimental data, simulation parameters, quantitative results, figures, statistical analyses, and any validation of computational predictions

## Reviewer
- **Overall assessment** This abstract presents a plausible and timely hypothesis linking ApoE isoform-specific effects to Aβ42 phase separation, a mechanism that could have relevance for Alzheimer's disease pathogenesis. However, the evidence base is extremely limited, consisting only of preliminary simulation results described qualitatively. The abstract does not provide sufficient quantitative data, experimental validation, or mechanistic detail to support the stated conclusions. The work is at a very early stage, and the claims currently exceed what the visible evidence can support.
- **Who would be interested in the results, and why** Researchers studying amyloid aggregation mechanisms, liquid-liquid phase separation in neurodegeneration, ApoE biology in Alzheimer's disease, and those interested in the molecular basis of ApoE4-associated risk. The topic bridges biophysics, cell biology, and neurobiology, and would appeal to investigators seeking early molecular events preceding fibril formation.
- **Major strengths** The hypothesis is well-motivated by existing literature on Aβ42 LLPS and ApoE4 effects on fibrillation. The focus on isoform-specific differences is clinically relevant. The combination of computational approaches is appropriate for probing molecular interfaces. The abstract clearly identifies a knowledge gap and proposes a mechanistic framework.
- **Major Concerns** The results are described only qualitatively with no quantitative metrics, no simulation details, and no experimental confirmation. The conclusion that ApoE isoforms "may modulate" LLPS is speculative given the preliminary nature of the data. The abstract does not demonstrate that the observed interfaces actually influence condensate formation or stability.
- **Minor Comments** The background is somewhat lengthy relative to the results. The methods section is vague regarding specific simulation protocols. The abstract would benefit from stating the specific lipid compositions tested and the time scales of simulations.
- **Technical failings that need to be addressed before the case is established** No quantitative results are provided. No experimental validation is described. The link between computational interface predictions and actual LLPS behavior is not established.
- **Assessment against Nature-style criteria** Originality: moderate, as the intersection of ApoE isoforms and Aβ42 LLPS is relatively unexplored. Scientific importance: potentially high if the mechanism is confirmed, given ApoE4's established role in AD risk. Interdisciplinary readership: the topic could attract biophysicists, neurobiologists, and clinical researchers, but the current abstract is too preliminary to generate broad interest. Technical soundness: cannot be assessed from the abstract alone, as no quantitative data or methodological details are provided. Readability for nonspecialists: the abstract is generally clear but uses specialized terminology without sufficient context for a broad audience.
- **Recommendation posture** Currently not established from the provided evidence. The abstract describes work in progress with no quantitative support for the central claims. A revised version with actual data, experimental validation, and specific results would be needed to assess the case.

### Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence sufficiency
- **Claim pointer** The abstract claims that "Preliminary simulations reveal two preferential ApoE-Aβ42 interfaces" and that "ApoE4 displays stronger electrostatic complementarity to the Aβ42 C-terminus."
- **Evidence pointer** Results section, location not provided
- **Concern** The results are described entirely in qualitative terms. No numerical data, statistical measures, or simulation parameters are provided to support the existence of "preferential interfaces" or "stronger electrostatic complementarity." The reader cannot evaluate the robustness, significance, or reproducibility of these findings.
- **Why it matters** The central mechanistic claim of the abstract rests on these simulation results. Without quantitative evidence, the claim is unverifiable and the proposed framework cannot be assessed.
- **Resolution test** Provide quantitative metrics such as binding free energies, contact probabilities, or interaction energies with associated uncertainties, along with details of simulation protocols and convergence criteria.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Claim-conclusion alignment
- **Claim pointer** The conclusion states that "This work provides an initial mechanistic framework for how ApoE isoforms may influence Aβ42 LLPS at membrane surfaces."
- **Evidence pointer** Conclusion section, location not provided
- **Concern** The abstract reports only computational predictions of protein-protein interfaces. No data are presented demonstrating that these interfaces actually affect condensate formation, stability, or LLPS behavior. The leap from interface prediction to a "mechanistic framework" for LLPS modulation is not supported by the visible evidence.
- **Why it matters** The stated conclusion overreaches the evidence. A mechanistic framework requires demonstration of functional consequences, not just structural predictions.
- **Resolution test** Include experimental data (e.g., turbidity assays, fluorescence microscopy, or FRAP) showing that ApoE isoforms alter Aβ42 condensate properties, or clearly reframe the conclusion as a hypothesis-generating observation.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** Yes
- **Axis** Experimental validation
- **Claim pointer** The methods state that the authors "combine exploratory computational and experimental strategies," implying experimental work was performed.
- **Evidence pointer** Methods section, location not provided
- **Concern** No experimental results are presented in the abstract. If experiments were performed, their outcomes are not reported. If not, the methods description is misleading.
- **Why it matters** Computational predictions alone, especially at a preliminary stage, are insufficient to establish the claims. Experimental validation is essential to demonstrate that the predicted interfaces have biological relevance.
- **Resolution test** Present experimental data in the abstract or clearly state that the work is purely computational and adjust the claims accordingly.

### Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Methods section
- **Evidence pointer** Methods section, location not provided
- **Issue** The description of simulation methods is vague. Terms like "multiscale," "coarse-grained," "all-atom," and "metadynamics" are listed without specifying which systems were studied with which method, or how they were integrated.
- **Required correction** Specify which simulations were performed for which conditions, including system composition, force fields, simulation lengths, and how the multiscale approach was coordinated.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Specificity
- **Affected element** Results section
- **Evidence pointer** Results section, location not provided
- **Issue** The abstract mentions "variable lipid compositions" in the methods but does not specify which lipid compositions were tested or whether lipid composition affected the observed interfaces.
- **Required correction** State the lipid compositions used and whether the ApoE-Aβ42 interfaces were lipid-dependent.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Scope
- **Affected element** Background section
- **Evidence pointer** Background section, location not provided
- **Issue** The background is disproportionately long relative to the results, and some statements (e.g., "may precede fibril formation") are presented without citation or context.
- **Required correction** Condense the background and add citations for key claims about Aβ42 LLPS and its relationship to fibrillation.

## Risk / unsupported claims
- The claim that ApoE4 displays "stronger electrostatic complementarity" is unsupported without quantitative data.
- The claim that the identified interfaces "may modulate multivalency and local enrichment, favoring LLPS" is speculative and not demonstrated.
- The conclusion that the work provides a "mechanistic framework" is unsupported by the visible evidence.
- The implication that experimental strategies were combined with computational approaches is unverifiable, as no experimental results are reported.
- The relevance of the findings to "ApoE4-associated vulnerability in AD" is asserted without any data linking the simulations to disease mechanisms.