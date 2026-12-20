## Review setup
- **Input scope** Full manuscript text (abstract, introduction, results, discussion, perspective, methods) as provided
- **Assessment boundary** Scientific claims, methodological soundness, evidence quality, and presentation as they appear in the supplied text; no external data or unpublished materials were consulted
- **Shared manuscript claim summary** The authors present MuLAN, a deep learning framework trained on mutation-induced binding affinity changes (ΔΔG), and claim that its attention mechanism provides a residue-level signal for identifying molecular interaction sites directly from protein sequence, generalizing across interaction types (protein-protein, protein-nucleic acid, protein-small molecule) and evolutionary timescales, and enabling proteome-scale annotation.
- **Visible evidence base** Benchmark evaluations on SKEMPI-derived datasets (S1102, S1131, S2003, S1400); PDB-wide analysis of 224,888 protein chains; CAID Binding-IDR evaluation; case studies (BPTI, MeFV, thioredoxin); isoform analyses; computational runtime claims
- **Missing materials affecting confidence** Figures and tables referenced but not provided (Fig 1-7, Fig A-E in S1 Text, Tables 1-2, Table A-B in S1 Text); no code or model weights were available for inspection; no detailed statistical analysis or error bars; no comparison of computational cost against baseline methods; no access to the precomputed resource files

## Reviewer
- **Overall assessment** The manuscript presents an interesting and potentially valuable approach to extracting interaction-site information from sequence using a mutation-informed training objective. The core idea, that supervision on ΔΔG can produce transferable residue-level interaction signals, is conceptually appealing and the scale of the PDB-wide analysis is commendable. However, the evidence as presented is incomplete in several critical respects. The main quantitative results are not visible in the supplied text, making it impossible to assess the actual performance claims. The interpretation of attention weights as interaction signals requires more rigorous validation, particularly given known limitations of attention-based interpretability. The evolutionary stability claims rest on analyses that are described but not shown. The case studies, while illustrative, do not provide quantitative benchmarks against existing methods. The manuscript would benefit from clearer articulation of what is novel relative to existing sequence-based interaction predictors, and from more careful treatment of potential confounders in the PDB-wide analysis.

- **Who would be interested in the results, and why** Computational biologists working on protein interaction prediction, protein language model applications, and functional annotation of proteomes would find this work relevant. Researchers studying mutation effects on binding, particularly in the context of disease variants, may also be interested. The proteome-scale resource could be useful for those needing fast, structure-free interaction site annotations. However, the broader impact will depend on whether the attention-based signal is convincingly shown to be competitive with or complementary to existing methods.

- **Major strengths**
  1. The conceptual framing, using mutation-induced binding affinity changes as a supervisory signal for learning interaction-relevant sequence features, is original and potentially powerful.
  2. The scale of the analysis, covering the entire PDB and human proteome, is ambitious and could provide a valuable community resource.
  3. The demonstration that the approach works across diverse interaction types (proteins, nucleic acids, small molecules) suggests a generalizable principle.
  4. The computational efficiency claims, if substantiated, would make the method practically useful for large-scale applications.
  5. The inclusion of case studies spanning different biological contexts (protease inhibitors, disease mutations, redox regulation) adds biological relevance.

- **Major Concerns**

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence completeness
- **Claim pointer** The manuscript claims state-of-the-art or comparable performance on ΔΔG prediction benchmarks and strong interaction-site prediction accuracy across the PDB.
- **Evidence pointer** Tables 1-2, Fig 2, Fig A in S1 Text (referenced but not provided)
- **Concern** The central quantitative results are not visible in the supplied text. All performance claims, including the AUROC values for interaction-site prediction, the PCC/RMSE values for ΔΔG prediction, and the comparisons with other methods, are presented only through references to tables and figures that were not included. Without these data, the core claims cannot be evaluated.
- **Why it matters** The manuscript's primary contribution is empirical: demonstrating that a mutation-informed training objective yields useful interaction-site predictions. Without the actual numbers, statistical significance, and comparisons, the reader cannot assess whether the method works as claimed.
- **Resolution test** Provide the full tables and figures with all performance metrics, including confidence intervals, statistical tests, and clear comparisons with baseline methods.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Interpretability validation
- **Claim pointer** The manuscript claims that attention weights from the ΔΔG-trained model identify interaction-relevant residues and that this signal reflects "deeply conserved rules of molecular recognition."
- **Evidence pointer** Fig 2, Fig 3, Fig 5, Fig 6, Fig 7 (referenced but not provided)
- **Concern** The interpretation of attention weights as interaction-site predictions requires careful validation. Attention weights in transformer models are known to be sensitive to training dynamics and may not directly correspond to biological relevance. The manuscript does not provide evidence that the attention-based signal is more informative than simpler sequence features (e.g., conservation, hydrophobicity) or that it captures interaction sites specifically rather than general functional or structural constraints. The claim that the signal reflects "deeply conserved rules" needs a more rigorous definition and test.
- **Why it matters** The central interpretability claim, that attention weights provide a meaningful interaction-site signal, is the foundation for the proteome-scale resource. If this interpretation is not robustly validated, the resource's utility is questionable.
- **Resolution test** Provide ablation studies comparing attention-based predictions to simpler baselines (e.g., sequence conservation, predicted disorder, amino acid composition). Show that attention scores are specifically enriched for interaction sites beyond what would be expected from general functional constraints. Include permutation tests or other statistical controls.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** Yes
- **Axis** Generalization claims
- **Claim pointer** The manuscript claims that interaction-site prediction accuracy is "stable over vast evolutionary distances" and that the signal is preserved across bacteria, archaea, eukaryotes, and viruses.
- **Evidence pointer** Fig 3 (referenced but not provided)
- **Concern** The evolutionary analysis, as described, appears to plot mean AUROC against divergence time. However, this analysis may be confounded by several factors: (i) the PDB is heavily biased toward a small number of well-studied organisms; (ii) interaction-site annotation quality varies across taxa; (iii) the number of chains per taxon varies enormously, and the reported correlation with sample size (r=0.004) does not rule out other confounders. The claim of "no systematic decrease" needs statistical testing, not just visual inspection.
- **Why it matters** The evolutionary stability claim is used to argue that the learned signal reflects deep biophysical constraints. If the analysis is confounded, this interpretation is weakened.
- **Resolution test** Provide statistical models that account for phylogenetic relatedness, annotation quality, and sample size. Show that the stability holds within taxonomic groups and is not driven by a few well-represented species.

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** No
- **Axis** Novelty and comparison
- **Claim pointer** The manuscript positions MuLAN as a novel framework that connects mutation-informed learning to interaction-site prediction.
- **Evidence pointer** Introduction, Discussion
- **Concern** The novelty relative to existing sequence-based interaction predictors (e.g., those using language model embeddings for binding site prediction) is not clearly articulated. The manuscript does not systematically compare against state-of-the-art interaction-site prediction methods that do not require mutation data. The claim that this is a "post-genomic framework" needs to be situated in the context of existing tools.
- **Why it matters** Without clear differentiation from existing methods, the incremental contribution is unclear.
- **Resolution test** Provide a systematic comparison against at least 2-3 existing sequence-based interaction-site predictors on the same benchmarks, including runtime and accuracy.

- **Concern ID** R1-M5
- **Severity** Major
- **Blocking** No
- **Axis** Case study rigor
- **Claim pointer** The case studies (BPTI, MeFV, thioredoxin) are presented as demonstrating the biological utility of MuLAN.
- **Evidence pointer** Fig 5, Fig 6, Fig 7 (referenced but not provided)
- **Concern** The case studies appear to be qualitative illustrations rather than quantitative validations. For BPTI, the authors acknowledge that the predicted mutational landscapes "do not fully capture the experimentally observed affinity differences." For MeFV, the comparison with other methods is incomplete (no false-positive rate assessment). The thioredoxin case study relies on a single experimental validation from a previous study.
- **Why it matters** Case studies are used to argue for biological relevance, but without quantitative benchmarks, they remain anecdotal.
- **Resolution test** Provide quantitative metrics for each case study (e.g., enrichment of known interaction sites, correlation with experimental mutagenesis data, comparison against null models).

- **Minor Comments**

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Abstract
- **Evidence pointer** Abstract
- **Issue** The abstract claims "stable interface-prediction accuracy over vast evolutionary distances" but does not provide any numerical values or context for what "stable" means.
- **Required correction** Include representative AUROC values and a brief statement of the range across taxa.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Methodology
- **Affected element** Methods, "PLMs fine-tuning"
- **Evidence pointer** Methods section
- **Issue** The description of the "supervised fine-tuning" strategy is incomplete. It is unclear what labels are used (interface residues from which source?) and how this differs from the main training objective.
- **Required correction** Clarify the labeling source and the exact training procedure.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Statistical reporting
- **Affected element** Results, "Mutation-informed attention predicts interaction sites"
- **Evidence pointer** Fig 2 (referenced but not provided)
- **Issue** The manuscript reports AUROC values but does not mention confidence intervals or statistical significance tests for differences between conditions (e.g., with vs. without smoothing).
- **Required correction** Add confidence intervals and appropriate statistical tests.

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** Resource availability
- **Affected element** Resource availability section
- **Evidence pointer** Not provided in the supplied text
- **Issue** The manuscript mentions releasing precomputed scores but does not specify the format, license, or access mechanism.
- **Required correction** Provide details on data format, license, and how to access the resource.

- **Concern ID** R1-m5
- **Severity** Minor
- **Axis** Terminology
- **Affected element** Results, "activome" analysis
- **Evidence pointer** Results section
- **Issue** The term "activome" is used without a clear definition. It appears to refer to small-molecule binding sites, but the relationship to "activity" is unclear.
- **Required correction** Define the term explicitly and justify its use.

- **Concern ID** R1-m6
- **Severity** Minor
- **Axis** Reproducibility
- **Affected element** Methods, "Datasets"
- **Evidence pointer** Methods section
- **Issue** The description of the PDB dataset construction mentions filtering by the Boltz-1 authors but does not provide the exact filtering criteria or version.
- **Required correction** Provide the exact filtering criteria or a reference to the Boltz-1 data preparation protocol.

## Risk / unsupported claims
- The claim that MuLAN captures "deeply conserved rules of molecular recognition" is not directly supported by the evidence described; the evolutionary analysis is correlational and potentially confounded.
- The claim that attention scores identify "molecular interaction sites directly from sequence" is presented as a general capability, but the precision and recall across different interaction types are not reported in the supplied text.
- The claim that MuLAN "reconstructs partner-specific mutational landscapes" is not validated against experimental deep mutational scanning data beyond the BPTI case, where the authors acknowledge incomplete agreement.
- The claim that the method operates at "proteome scale within minutes to under an hour" is based on a single GPU configuration and does not account for the time required for embedding generation, which is acknowledged to be the bottleneck.
- The claim that "ΔΔG supervision substantially enhances" the interaction signal relative to the pretrained model is based on a single comparison (AUROC 0.642 vs. 0.579) without statistical testing or error bars.
- The claim that the model "captures the evolutionary consequences of alternative splicing" is based on five protein examples, which is a very small sample for a general claim.