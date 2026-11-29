## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and conclusions as presented in the abstract; no methods, figures, or supplementary data were available for evaluation
- **Shared manuscript claim summary** The authors report that the conserved Prp40 WW domains promote splicing of non-canonical introns in budding yeast by enhancing stable U1 snRNP and BBP (Msl5) recruitment. Re-analysis of a published U1 snRNP cryo-EM map with an AlphaFold-generated model suggests a flexible linker connecting the WW and FF domains, which may allow the WW domains to sample positions near the 5'SS or BS. Deletion of this linker impairs splicing of introns with non-canonical splice sites. The authors propose that Prp40 WW domains may have evolved to accommodate greater splice-site degeneracy in higher eukaryotes.
- **Visible evidence base** Abstract text only; no figures, tables, methods, or supplementary materials provided
- **Missing materials affecting confidence** Full manuscript, all figures and tables, experimental methods, statistical analyses, strain construction details, splicing assays, cryo-EM re-analysis methodology, AlphaFold model generation and validation, and any control experiments

## Reviewer
- **Overall assessment** The abstract presents a potentially interesting and mechanistically plausible model linking Prp40 WW domain flexibility to non-canonical intron recognition in yeast. However, the evidence base available for review is limited to the abstract, which precludes rigorous evaluation of the experimental support for the central claims. The conceptual advance is moderate, building on prior knowledge of Prp40 function in spliceosomal assembly, but the evolutionary speculation regarding higher eukaryotes is not supported by data presented in the abstract. The work may be of interest to the splicing and RNA biology community, but the strength of the conclusions cannot be assessed from the supplied material.
- **Who would be interested in the results, and why** Researchers studying pre-mRNA splicing mechanisms, particularly those focused on splice-site recognition, U1 snRNP function, and the role of WW domain-containing proteins in RNA processing. The work may also interest investigators studying the evolution of splicing regulation and the molecular basis of splice-site degeneracy. The proposed flexible linker mechanism could be relevant to those studying conformational dynamics in spliceosomal proteins.
- **Major strengths** The abstract addresses a genuine gap in understanding how non-canonical introns are efficiently recognized in yeast, where approximately 40% of introns deviate from consensus sequences. The proposed mechanism linking a flexible linker to WW domain sampling near the 5'SS or BS is conceptually interesting and testable. The use of re-analysis of published cryo-EM data with AlphaFold models represents a potentially valuable integrative approach.
- **Major Concerns** 
  - **Concern ID** R1-M1
  - **Severity** Major
  - **Blocking** Yes
  - **Axis** Evidence sufficiency
  - **Claim pointer** The claim that Prp40 WW domains promote non-canonical intron splicing by enhancing stable U1 snRNP and BBP recruitment
  - **Evidence pointer** Abstract; location not provided
  - **Concern** The abstract states that the WW domains promote non-canonical intron splicing by enhancing stable U1 snRNP and BBP recruitment, but no experimental data are presented to support this mechanistic conclusion. It is unclear whether the effect on U1 snRNP and BBP recruitment is direct or indirect, whether the WW domains physically interact with these components, or whether the observed recruitment changes are a consequence rather than a cause of altered splicing.
  - **Why it matters** The central mechanistic claim of the paper rests on this recruitment model. Without evidence demonstrating a causal relationship between WW domain function, U1 snRNP/BBP recruitment, and non-canonical intron splicing, the proposed mechanism remains speculative.
  - **Resolution test** Provide experimental evidence such as RNA immunoprecipitation, crosslinking, or in vitro binding assays demonstrating that WW domains directly or indirectly enhance U1 snRNP and BBP recruitment to non-canonical introns, and that this recruitment is required for splicing of these introns.
  
  - **Concern ID** R1-M2
  - **Severity** Major
  - **Blocking** Yes
  - **Axis** Structural interpretation
  - **Claim pointer** The claim that re-examination of a published U1 snRNP cryo-EM map using an AlphaFold-generated model suggests a conserved flexible linker connecting the WW and FF domains
  - **Evidence pointer** Abstract; location not provided
  - **Concern** The abstract does not describe how the AlphaFold model was generated, validated, or fitted to the cryo-EM map. It is unclear whether the proposed flexible linker is supported by density in the cryo-EM map or is inferred solely from the AlphaFold prediction. The term "suggests" indicates uncertainty, but the degree of confidence in this structural interpretation is not stated.
  - **Why it matters** The flexible linker is a key structural element of the proposed mechanism. If the linker assignment is not well-supported by the cryo-EM density or lacks independent validation, the entire model becomes uncertain.
  - **Resolution test** Provide details of the AlphaFold model generation, confidence scores, fitting procedure to the cryo-EM map, and any validation of the linker region. If possible, show density for the linker or provide complementary evidence such as crosslinking mass spectrometry or NMR.
  
  - **Concern ID** R1-M3
  - **Severity** Major
  - **Blocking** Yes
  - **Axis** Functional evidence
  - **Claim pointer** The claim that deleting the linker impairs splicing of introns with non-canonical splice sites
  - **Evidence pointer** Abstract; location not provided
  - **Concern** The abstract states that linker deletion impairs splicing of non-canonical introns, but no data are shown regarding the magnitude of the effect, the number of introns affected, the specificity for non-canonical versus canonical introns, or whether the deletion affects protein stability or overall Prp40 function.
  - **Why it matters** The functional consequence of linker deletion is the primary experimental evidence linking the structural model to splicing outcomes. Without quantitative data and appropriate controls, it is impossible to determine whether the effect is specific to non-canonical introns or reflects a general perturbation of Prp40 function.
  - **Resolution test** Provide splicing assays showing quantitative effects on a panel of canonical and non-canonical introns, with appropriate controls for protein expression and stability, and statistical analysis demonstrating specificity for non-canonical introns.
  
  - **Concern ID** R1-M4
  - **Severity** Major
  - **Blocking** No
  - **Axis** Evolutionary inference
  - **Claim pointer** The claim that Prp40 WW domains may have evolved to accommodate the greater splice-site degeneracy and splicing complexity of higher eukaryotes
  - **Evidence pointer** Abstract; location not provided
  - **Concern** The evolutionary speculation is presented without supporting comparative data. No evidence is provided regarding the conservation of the linker across species, the relationship between linker presence and splice-site degeneracy in different organisms, or any phylogenetic analysis.
  - **Why it matters** While presented as a suggestion, this claim extends the findings beyond the yeast system and implies a broader evolutionary significance. Without comparative data, this remains an untested hypothesis.
  - **Resolution test** Provide comparative sequence analysis of Prp40 orthologs, phylogenetic correlation between linker conservation and splice-site degeneracy, or functional experiments in higher eukaryotic systems.
- **Minor Comments** 
  - **Concern ID** R1-m1
  - **Severity** Minor
  - **Axis** Clarity
  - **Affected element** Abstract wording
  - **Evidence pointer** Abstract; location not provided
  - **Issue** The phrase "approximately 40% of the yeast introns deviate from canonical sequences" is vague regarding what constitutes "canonical" and the degree of deviation.
  - **Required correction** Specify the definition of canonical sequences used and the criteria for deviation.
  
  - **Concern ID** R1-m2
  - **Severity** Minor
  - **Axis** Terminology
  - **Affected element** "tryptophan-tryptophan (WW) domains"
  - **Evidence pointer** Abstract; location not provided
  - **Issue** The abstract uses the full name and abbreviation for WW domains but does not define FF domains when first introduced.
  - **Required correction** Define FF domains (phenylalanine-phenylalanine) at first mention.
  
  - **Concern ID** R1-m3
  - **Severity** Minor
  - **Axis** Completeness
  - **Affected element** Abstract
  - **Evidence pointer** Abstract; location not provided
  - **Issue** The abstract does not mention whether the linker deletion affects cell growth or viability, which would be relevant context for interpreting splicing defects.
  - **Required correction** Include growth phenotype data or state that no growth defect was observed.
  
  - **Concern ID** R1-m4
  - **Severity** Minor
  - **Axis** Statistical reporting
  - **Affected element** Abstract
  - **Evidence pointer** Abstract; location not provided
  - **Issue** No statistical information is provided for any of the reported effects.
  - **Required correction** Include measures of variability and statistical significance for key quantitative claims.
- **Technical failings that need to be addressed before the case is established** R1-M1 (causal relationship between WW domains and U1 snRNP/BBP recruitment), R1-M2 (structural interpretation of the flexible linker), R1-M3 (specificity and magnitude of linker deletion effects on non-canonical intron splicing)
- **Assessment against Nature-style criteria** 
  - Originality: Moderate. The concept of a flexible linker enabling domain sampling is not entirely novel in the context of multi-domain proteins, but its application to Prp40 and non-canonical intron recognition provides a fresh perspective.
  - Scientific importance: Moderate. The work addresses a relevant gap in understanding non-canonical intron recognition, but the broader significance depends on the strength of the evolutionary claims, which are not supported by the abstract.
  - Interdisciplinary readership: Limited. The topic is primarily of interest to the RNA splicing and gene expression community; the broader cell biology or genomics audience may find the work less accessible.
  - Technical soundness: Not assessable from the abstract. The absence of methods and data prevents evaluation of experimental rigor.
  - Readability for nonspecialists: The abstract is reasonably clear but assumes familiarity with splicing terminology and the Prp40 system.
- **Recommendation posture** Currently not established from the provided evidence. The abstract presents an interesting hypothesis, but the evidence base is insufficient to evaluate the central claims. A full manuscript with detailed methods, quantitative data, and appropriate controls would be required to assess whether the proposed mechanism is supported.

## Risk / unsupported claims
- The claim that WW domains enhance "stable" U1 snRNP and BBP recruitment is not supported by any data in the abstract; the term "stable" implies kinetic or thermodynamic measurements that are not described.
- The claim that the linker "may allow" the WW domains to sample positions near the 5'SS or BS is speculative and not directly tested.
- The evolutionary claim regarding higher eukaryotes is entirely unsupported by comparative data.
- The statement that deleting the linker "impairs splicing" lacks quantitative context, including the number of introns affected and the magnitude of the effect.
- The re-analysis of the cryo-EM map is described only as "suggesting" a linker, with no information on the confidence or validation of this interpretation.