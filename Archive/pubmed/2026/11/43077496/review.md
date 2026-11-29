## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence as presented in the abstract; no methods, figures, tables, or supplementary materials were provided
- **Shared manuscript claim summary** The authors propose a domain decomposition method (DDM) to quantify mixing and demixing of intrinsically disordered proteins in molecular dynamics simulations, claiming high accuracy against established methods, broad applicability to binary mixtures, and predictive power relative to experimental networks
- **Visible evidence base** Abstract text only; no numerical data, methodological details, or experimental comparisons are accessible
- **Missing materials affecting confidence** Full manuscript, methods section, all figures and tables, simulation parameters, force field details, statistical analyses, and experimental datasets referenced in the abstract

## Reviewer
- **Overall assessment** The abstract presents a potentially valuable methodological advance for quantifying phase behavior in multicomponent IDR systems. The proposed DDM appears conceptually sound and the reported performance metrics are impressive. However, the abstract alone provides insufficient detail to evaluate the robustness, generalizability, or statistical validity of the claims. The predictive comparison with experimental networks is intriguing but under-specified. The work could be of interest to the biomolecular condensate community, but the current evidence base does not allow a full assessment of technical soundness or reproducibility.

- **Who would be interested in the results, and why** Researchers studying biomolecular condensates, phase separation, intrinsically disordered proteins, and multicomponent mixture behavior. The method could be useful for computational biologists and biophysicists seeking quantitative metrics for condensate composition and organization. Experimentalists working on IDR interactomes and colocalization may also find the predictive framework relevant.

- **Major strengths** The proposed DDM addresses a clear gap in the field by providing a metric that does not require interface identification. The reported accuracy of within 1% agreement against established methods across 399 simulations is compelling. The application to 2,068 binary mixtures of 32 IDRs represents a substantial dataset. The ability to distinguish different spatial organizations (homogeneous mixing, surface enrichment, core-shell, segregation) is a notable advance. The comparison with experimental networks, despite limitations, suggests practical utility.

- **Major Concerns**  
  - **R1-M1**  
    - **Severity** Major  
    - **Blocking** Yes  
    - **Axis** Technical soundness  
    - **Claim pointer** The DDM recovers dense- and dilute-phase concentrations within 1% agreement of established surface-based methods when tested against 399 IDR simulations  
    - **Evidence pointer** Abstract; location not provided  
    - **Concern** The abstract provides no information on the statistical treatment of the 1% agreement claim. It is unclear whether this is a mean error, maximum error, or confidence interval. No information is given on the distribution of errors across the 399 simulations, the range of system sizes, or the diversity of IDR sequences tested. The choice of "established surface-based methods" as a benchmark is not justified, and potential biases in those methods are not discussed.  
    - **Why it matters** A 1% agreement claim is only meaningful if the error metric is clearly defined and if the benchmark methods are appropriate and unbiased. Without this information, the accuracy claim cannot be independently verified or compared with alternative approaches.  
    - **Resolution test** Provide a clear definition of the error metric, report error distributions (e.g., mean, median, percentiles), describe the range of simulation conditions and IDR sequences, and justify the choice of benchmark methods with appropriate citations.

  - **R1-M2**  
    - **Severity** Major  
    - **Blocking** Yes  
    - **Axis** Reproducibility  
    - **Claim pointer** Applying this continuous metric to 2,068 binary mixtures of 32 distinct IDRs, we demonstrate that physicochemical similarity strongly promotes mixing  
    - **Evidence pointer** Abstract; location not provided  
    - **Concern** The abstract does not specify the simulation protocol, force field, temperature, salt concentration, or system size used for the 2,068 binary mixtures. The definition of "physicochemical similarity" is not provided, and the metric used to quantify similarity is not described. The statistical significance of the observed correlation between similarity and mixing is not reported.  
    - **Why it matters** Without detailed simulation parameters and a clear definition of the similarity metric, the results cannot be reproduced or compared with other studies. The claim that similarity promotes mixing is central to the paper's conclusions and requires robust statistical support.  
    - **Resolution test** Provide full simulation details, define the physicochemical similarity metric, report correlation coefficients and significance levels, and include error bars or confidence intervals for the mixing measurements.

  - **R1-M3**  
    - **Severity** Major  
    - **Blocking** Yes  
    - **Axis** Evidence sufficiency  
    - **Claim pointer** Compared with experimental networks, our IDR-only simulations predicted the partitioning preferences for 10 of 13 proteins, with discrepancies accurately isolating cases where colocalization strictly requires RNA or folded domains  
    - **Evidence pointer** Abstract; location not provided  
    - **Concern** The abstract does not describe the experimental network used for comparison, the criteria for defining "predicted correctly," or the statistical framework for assessing prediction accuracy. The claim that discrepancies "accurately isolate" cases requiring RNA or folded domains is strong and requires validation that is not described. The number of proteins (13) is small, and the selection criteria for these proteins are not stated.  
    - **Why it matters** The predictive comparison with experiments is a key selling point of the work. Without details on the experimental dataset, prediction criteria, and statistical assessment, the claim of 10 out of 13 accuracy cannot be evaluated. The interpretation of discrepancies as isolating RNA- or domain-dependent cases is a strong conclusion that needs explicit support.  
    - **Resolution test** Describe the experimental network, define prediction success criteria, provide a confusion matrix or equivalent, and show that the three discrepancies are indeed explained by RNA or folded domain requirements with direct evidence.

- **Minor Comments**  
  - **R1-m1**  
    - **Severity** Minor  
    - **Axis** Clarity  
    - **Affected element** Title and terminology  
    - **Evidence pointer** Abstract title  
    - **Issue** The term "(de)mixing" is unconventional and may confuse readers unfamiliar with the notation.  
    - **Required correction** Consider using "mixing and demixing" in the title for clarity.

  - **R1-m2**  
    - **Severity** Minor  
    - **Axis** Completeness  
    - **Affected element** Method description  
    - **Evidence pointer** Abstract; location not provided  
    - **Issue** The abstract does not explain how the DDM handles systems with more than two phases or complex geometries.  
    - **Required correction** Add a sentence in the abstract or methods indicating the method's applicability to multiphase systems.

  - **R1-m3**  
    - **Severity** Minor  
    - **Axis** Interpretation  
    - **Affected element** Hydrophobic IDR claim  
    - **Evidence pointer** Abstract; location not provided  
    - **Issue** The claim that hydrophobic IDRs "mixed promiscuously across all partner chemistries" is stated without qualification. It is unclear whether this holds across all 32 IDRs or only a subset.  
    - **Required correction** Specify the range of hydrophobic IDRs tested and any exceptions to the promiscuous mixing behavior.

  - **R1-m4**  
    - **Severity** Minor  
    - **Axis** Statistical reporting  
    - **Affected element** Charged sequence claim  
    - **Evidence pointer** Abstract; location not provided  
    - **Issue** The statement that charged sequences formed "the most stable condensates as net charge approached zero" lacks quantitative support.  
    - **Required correction** Report the range of net charges tested and the quantitative relationship between net charge and condensate stability.

- **Technical failings that need to be addressed before the case is established** R1-M1, R1-M2, R1-M3

- **Assessment against Nature-style criteria**  
  - **Originality** The DDM appears to offer a novel approach to quantifying mixing in multicomponent IDR systems, which is a recognized gap in the field. The originality is plausible but cannot be fully assessed without the full manuscript.  
  - **Scientific importance** The ability to predict IDR mixing behavior and compare with experimental networks has clear importance for understanding condensate biology. The potential to predict IDR interactomes is significant.  
  - **Interdisciplinary readership** The work bridges computational biophysics, cell biology, and biochemistry. The abstract is written in a way that is accessible to a broad audience, though some terms may require familiarity with the condensate field.  
  - **Technical soundness** Cannot be adequately assessed from the abstract alone. The accuracy claims and predictive results require detailed methodological and statistical scrutiny.  
  - **Readability for nonspecialists** The abstract is generally clear, but the term "(de)mixing" and the rapid succession of quantitative claims may challenge nonspecialists. The core message is understandable.

- **Recommendation posture** Currently not established from the provided evidence. The abstract presents an interesting and potentially impactful method, but the lack of methodological detail, statistical reporting, and experimental comparison specifics prevents a full evaluation. The authors should be encouraged to provide the full manuscript for a complete review. If the full manuscript addresses the concerns raised, the work could be supportive.

## Risk / unsupported claims
- The 1% agreement with established methods is unverifiable without error metric definitions and benchmark details.
- The correlation between physicochemical similarity and mixing is unsupported without a defined similarity metric and statistical analysis.
- The prediction of 10 of 13 proteins against experimental networks is unsupported without description of the experimental dataset and prediction criteria.
- The claim that discrepancies isolate RNA- or domain-dependent colocalization is unsupported without direct evidence.
- The statement that hydrophobic IDRs mix promiscuously across all partner chemistries is unqualified and lacks supporting data.
- The relationship between net charge and condensate stability for charged sequences is stated without quantitative support.