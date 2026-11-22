## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence as presented in the abstract; no methods, figures, tables, or supplementary material were provided
- **Shared manuscript claim summary** The authors compare predicted intrinsic disorder and liquid-liquid phase separation (LLPS) propensity across 13 parasite/pathogen proteomes and two non-parasitic reference proteomes spanning six eukaryotic lineages. They report that predicted disorder is widespread but variable, that specific functional domains are enriched in different disorder/LLPS categories, and that exported P. falciparum proteins have higher median disorder fraction than non-exported proteins. They conclude that disorder and LLPS propensity are widespread but variable features, and call for experimental validation.
- **Visible evidence base** Abstract text only; no figures, tables, methods details, or statistical outputs were provided
- **Missing materials affecting confidence** Full methods, all figures and tables, statistical test details, proteome selection criteria, species list, sequence filtering parameters, software versions, and any validation or sensitivity analyses

## Reviewer
- **Overall assessment** The abstract presents a potentially useful comparative bioinformatics survey of predicted intrinsic disorder and LLPS propensity across parasite proteomes. The topic is of interest to the parasitology and protein biophysics communities. However, the abstract alone provides insufficient detail to evaluate the technical soundness of the analyses, the statistical robustness of the enrichment claims, or the biological significance of the findings. Several claims are stated without supporting quantitative information, and the absence of methods details precludes assessment of reproducibility. The work appears to be a descriptive computational screen rather than a mechanistic study, and the authors appropriately acknowledge the need for experimental follow-up.
- **Who would be interested in the results, and why** Researchers studying parasite biology, particularly Plasmodium falciparum and other apicomplexans, will be interested in the candidate proteins and domain enrichments identified. The protein biophysics community, especially those working on intrinsic disorder and phase separation, may find the comparative proteome-level perspective useful. Computational biologists developing or applying disorder and LLPS prediction tools may also be interested in the cross-lineage comparison.
- **Major strengths** The comparative design across 13 parasite proteomes and two non-parasitic references spanning six eukaryotic lineages is a reasonable approach to test whether disorder and LLPS propensity are uniformly associated with parasitism. The distinction between three protein categories (disordered only, LLPS-prone only, both) is a useful analytical framework. The identification of RRM_1 enrichment across 13 of 15 proteomes is a specific and potentially robust finding. The focus on exported P. falciparum proteins connects the analysis to a biologically relevant functional class.
- **Major Concerns** 
  - R1-M1
  - R1-M2
  - R1-M3
  - R1-M4
- **Minor Comments** 
  - R1-m1
  - R1-m2
  - R1-m3
  - R1-m4
  - R1-m5
- **Technical failings that need to be addressed before the case is established** R1-M1 (statistical support for enrichment claims), R1-M2 (proteome selection and reference adequacy), R1-M3 (prediction tool limitations and validation), R1-M4 (exported versus non-exported comparison)
- **Assessment against Nature-style criteria** Originality: moderate. Comparative surveys of disorder and LLPS across parasite proteomes are not common, but the approach is largely derivative of existing bioinformatics pipelines. Scientific importance: moderate. The findings are descriptive and hypothesis-generating rather than mechanistically decisive. Interdisciplinary readership: limited. The work will primarily appeal to parasitologists and computational biologists, with less immediate relevance to a broad biophysics or cell biology audience. Technical soundness: not assessable from the abstract alone. Key methodological details and statistical validations are absent. Readability for nonspecialists: the abstract is generally clear, though terms such as CH-CDF analysis and specific domain names may require background knowledge.
- **Recommendation posture** Currently not established from the provided evidence. The abstract describes a plausible and potentially useful computational survey, but the absence of methods details, statistical support, and validation analyses means the core claims cannot be evaluated. A revised submission with full methods, figures, and statistical reporting could be supportive if the technical concerns are resolved.

### Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Statistical support
- **Claim pointer** The abstract claims significant enrichment of specific domains in each protein category, including RRM_1 in 13 of 15 proteomes and Duffy-binding, PfEMP1, and EBA-175 domains in P. falciparum.
- **Evidence pointer** Abstract text; location not provided
- **Concern** The abstract reports enrichment results without any statistical metrics, effect sizes, or correction for multiple testing. The claim that RRM_1 is enriched in 13 of 15 proteomes is presented as a headline finding, but no P values, false discovery rates, or confidence intervals are given. Similarly, the category-specific enrichments for DNA-binding, Ras, WD40, proteasome, dynein, and ABC transporter domains are stated without quantitative support.
- **Why it matters** Enrichment analyses across 15 proteomes and multiple domain families involve a large number of comparisons. Without appropriate multiple testing correction and effect size reporting, the reported enrichments may reflect chance associations or background domain frequencies rather than biologically meaningful patterns. The central conclusion of the paper depends on the reliability of these enrichment calls.
- **Resolution test** Provide the full enrichment results including P values or false discovery rates, effect sizes, background frequencies, and the multiple testing correction method. For the RRM_1 claim, report the statistical significance in each of the 15 proteomes and the magnitude of enrichment.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Study design and reference adequacy
- **Claim pointer** The abstract claims that predicted disorder varies among proteomes consistent with evolutionary lineage and organismal biology rather than a uniform association with parasitism.
- **Evidence pointer** Abstract text; location not provided
- **Concern** The abstract does not specify which organisms were included, how the two non-parasitic reference proteomes were chosen, or whether they are appropriate comparators for the parasite lineages. Parasite proteomes span six major eukaryotic lineages, which introduces substantial phylogenetic diversity. Without controlling for phylogenetic relatedness or evolutionary distance, the observed variation in disorder could be driven by lineage-specific factors unrelated to parasitism. The choice of only two reference proteomes may be insufficient to support the claim that parasitism is not uniformly associated with disorder.
- **Why it matters** The central comparative claim of the abstract is that disorder is not uniformly associated with parasitism. This claim requires a reference set that adequately represents non-parasitic diversity across the same eukaryotic lineages. If the references are phylogenetically distant or few in number, the comparison may be biased and the conclusion unsupported.
- **Resolution test** Provide the full species list, the rationale for reference proteome selection, and a phylogenetic framework or statistical control for lineage effects. Demonstrate that the two reference proteomes are sufficient to support the claim about parasitism versus lineage effects.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** Yes
- **Axis** Methodological validation
- **Claim pointer** The abstract states that protein sequences were analyzed using RIDAO and ESpritz, with disorder further evaluated using CH-CDF analysis, and that Gene Ontology and Pfam enrichment were assessed using protti and eggNOG-mapper.
- **Evidence pointer** Abstract text; location not provided
- **Concern** The abstract provides no information on prediction thresholds, sequence filtering, isoform handling, or agreement between the two disorder prediction tools. RIDAO and ESpritz may produce discordant predictions, and the abstract does not state how such discordance was resolved. Similarly, the LLPS prediction method is not named, and no validation or benchmarking against experimental data is described. The choice of prediction tools and parameters can substantially affect the results.
- **Why it matters** The entire study is computational and depends on the reliability of the prediction tools. Without details on thresholds, tool agreement, and validation, the results cannot be reproduced or assessed for robustness. The biological conclusions rest entirely on these predictions, so methodological transparency is essential.
- **Resolution test** Provide full methods including tool versions, prediction thresholds, handling of discordant predictions, the specific LLPS prediction algorithm used, and any benchmarking against experimentally validated disordered or phase-separating proteins.

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** Yes
- **Axis** Statistical support for the exported protein claim
- **Claim pointer** The abstract claims that exported P. falciparum proteins have a higher median disorder fraction than non-exported proteins.
- **Evidence pointer** Abstract text; location not provided
- **Concern** This is a specific quantitative claim, but no statistical test, sample size, effect size, or confidence interval is reported. The abstract does not state how exported proteins were defined, how many proteins were in each group, or whether the difference was tested for significance.
- **Why it matters** This claim is one of the few biologically specific findings in the abstract. Without statistical support, it is unclear whether the observed difference is robust or could arise from chance or from the specific definition of exported proteins.
- **Resolution test** Report the number of exported and non-exported proteins, the median disorder fractions, the statistical test used, and the resulting P value or confidence interval. Specify the export prediction method or annotation source.

### Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity of terminology
- **Affected element** The phrase "predicted highly disordered proteins without LLPS propensity"
- **Evidence pointer** Abstract text; location not provided
- **Issue** The threshold for "highly disordered" is not defined in the abstract. It is unclear whether this refers to a specific fraction of disordered residues or a binary classification from CH-CDF analysis.
- **Required correction** Define the threshold or classification criteria for "highly disordered" in the abstract or methods.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Completeness of reporting
- **Affected element** The statement that Duffy-binding, PfEMP1, and EBA-175 domains were enriched only in P. falciparum
- **Evidence pointer** Abstract text; location not provided
- **Concern** It is unclear whether these domains were tested in all 15 proteomes or only in P. falciparum. If tested elsewhere, the absence of enrichment should be stated with the same statistical rigor as the positive finding.
- **Required correction** Clarify whether these domains were assessed across all proteomes and report the statistical results for non-significant comparisons.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Scope of conclusions
- **Affected element** The concluding statement that the results "highlight the need for experimental studies"
- **Evidence pointer** Abstract text; location not provided
- **Issue** This is a reasonable caveat, but the abstract does not specify which candidate proteins or domains are most promising for experimental follow-up, limiting the actionable value of the findings.
- **Required correction** Identify a small number of specific candidate proteins or domains that the authors consider highest priority for experimental validation.

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** Reproducibility
- **Affected element** The use of RIDAO, ESpritz, protti, and eggNOG-mapper
- **Evidence pointer** Abstract text; location not provided
- **Issue** No version numbers or access dates are provided for the software and databases used. This limits reproducibility.
- **Required correction** Provide software versions, database versions, and access dates in the methods.

- **Concern ID** R1-m5
- **Severity** Minor
- **Axis** Presentation of quantitative results
- **Affected element** The overall claim that disorder is "widespread but varied substantially among proteomes"
- **Evidence pointer** Abstract text; location not provided
- **Issue** No quantitative summary of the range of disorder across proteomes is given, such as minimum and maximum median disorder fractions. This makes the claim difficult to interpret.
- **Required correction** Report the range or distribution of disorder values across the 15 proteomes.

## Risk / unsupported claims
- The claim that RRM_1 is significantly enriched in 13 of 15 proteomes is unsupported without statistical metrics and multiple testing correction.
- The claim that disorder varies consistent with evolutionary lineage rather than parasitism is unsupported without a phylogenetic framework or adequate reference proteome selection.
- The claim that exported P. falciparum proteins have higher median disorder fraction is unsupported without statistical testing and group size reporting.
- The category-specific domain enrichments (DNA-binding, Ras, WD40, proteasome, dynein, ABC transporter) are unsupported without effect sizes and significance values.
- The overall conclusion that disorder and LLPS propensity are "widespread but variable features" is only partially supported; the variability claim requires the phylogenetic control noted above.
- The biological relevance of the identified candidate proteins cannot be assessed from the abstract alone.