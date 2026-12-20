## Review setup
- **Input scope** Full manuscript text, including abstract, introduction, results, discussion, methods, and figure legends.
- **Assessment boundary** Scientific content, methodological rigor, validity of claims, and presentation quality. Editorial or formatting issues are noted only where they affect scientific clarity.
- **Shared manuscript claim summary** The authors present HTRG4-SELEX, a high-throughput SELEX platform, to profile RNA G-quadruplex (rG4) binding proteins. They screen 267 human RNA-binding proteins, identify 92 high-confidence rG4 binders, characterize shared structural preferences, discover a novel motif (motif 6), and develop a CNN-based predictor (DeepScan-rG4BP). They further demonstrate that rG4 structures modulate TIA1 phase separation and stress granule formation.
- **Visible evidence base** Main figures 1-3, supplementary figures 1-4, supplementary data S1-S10, and methods section.
- **Missing materials affecting confidence** Raw sequencing data, model training and validation code, detailed statistical outputs, and full uncropped blots are not provided in the manuscript text. The manuscript states that scripts are "available upon request," which limits reproducibility assessment.

## Reviewer
- **Overall assessment** This manuscript presents a substantial and potentially valuable resource for the RNA G-quadruplex field. The HTRG4-SELEX platform is a methodological advance that addresses a clear gap in the field, namely the limited characterization of rG4-protein interactions at scale. The identification of 92 high-confidence rG4-binding proteins, the shared structural preferences, and the novel motif 6 are all potentially important contributions. The integration of experimental screening with deep learning prediction is a forward-looking approach. However, several technical concerns must be addressed before the conclusions are fully supported. These include the lack of a defined threshold for classifying rG4 binders, the absence of a rigorous negative control set for the deep learning model, the limited validation of the in vivo relevance of the identified interactions, and the incomplete description of the phase separation experiments. The claim that rG4 structures act as "dynamic regulators" of TIA1 phase separation is not fully supported by the data presented, which show a stabilising or enhancing effect rather than a dynamic regulatory role. The manuscript is well-written and the figures are generally clear, but the statistical reporting and some methodological details require improvement.
- **Who would be interested in the results, and why** Researchers studying RNA G-quadruplex biology, RNA-binding proteins, post-transcriptional gene regulation, and phase separation. The resource of 92 rG4-binding proteins and the DeepScan-rG4BP predictor will be of broad utility to the community. The findings linking rG4s to stress granule dynamics may also interest researchers studying neurodegeneration and cellular stress responses.
- **Major strengths**
  1. The HTRG4-SELEX platform is a novel and scalable approach that addresses the limitations of existing methods for studying rG4-protein interactions.
  2. The study provides a substantial resource of 92 high-confidence rG4-binding proteins, expanding the known repertoire.
  3. The identification of shared structural preferences across many rG4-binding proteins is a conceptually important finding.
  4. The integration of experimental data with a deep learning model for cross-species prediction is innovative and practically useful.
  5. The functional validation of T1A1, linking rG4 binding to phase separation, provides a compelling biological context.
- **Major Concerns**

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Technical soundness
- **Claim pointer** The manuscript claims that 92 proteins are "high-confidence rG4-binding proteins" based on an rG4 Binding Score exceeding a negative control cutoff.
- **Evidence pointer** Results section "HTRG4-SELEX systematically characterized rG4BPs", Figure 1c, Supplementary Data S2.
- **Concern** The definition of the "rG4 Binding Score" and the threshold for classifying a protein as a high-confidence rG4 binder are not rigorously defined. The text states that 92 proteins had scores "larger than the negative control," but the statistical significance of this difference is not reported. It is unclear if this is a fold-change over the control, a z-score, or a p-value threshold. The lack of a clear, statistically justified cutoff undermines the confidence in the core list of 92 proteins.
- **Why it matters** The central resource of this manuscript is the list of 92 rG4-binding proteins. If the classification threshold is arbitrary or not statistically robust, the list may contain false positives or miss true binders, compromising the validity of all downstream analyses, including the motif discovery and the deep learning model training.
- **Resolution test** The authors should provide a clear, quantitative definition of the rG4 Binding Score and the cutoff used. They should report the distribution of scores for all 232 proteins and the negative control, and justify the chosen threshold with appropriate statistical tests (e.g., a false discovery rate analysis). Ideally, they would also validate a random subset of proteins above and below the threshold using an orthogonal method.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Technical soundness
- **Claim pointer** The manuscript claims that the deep learning model DeepScan-rG4BP can "prioritize putative rG4BPs from amino acid sequences" and that it shows "high sensitivity to motif mutations."
- **Evidence pointer** Results section "HTRG4-SELEX data empowered a deep-learning model to predict rG4BPs across species", Figure 2d-e, Supplementary Figure 3a-c, Methods "Construction of DeepScan-rG4BP model".
- **Concern** The training and validation of the deep learning model are inadequately described. The positive training set is defined by an arbitrary score threshold ("6600"), and the negative set is defined as proteins with the "lowest" scores. This creates a biased training setup that may not reflect a true binary classification problem. The model's performance is only reported on a random 9:1 split of this biased dataset, which is not a rigorous test of generalization. The claim of "high sensitivity to motif mutations" is based on a single example (RBM19) and a predicted probability decrease of ~10%, which is not validated experimentally.
- **Why it matters** The deep learning model is a key deliverable of the manuscript. If the model is trained on a biased dataset and its performance is not rigorously evaluated, its utility for predicting novel rG4-binding proteins across species is questionable. The lack of independent validation undermines the claim that it is a reliable tool.
- **Resolution test** The authors should provide a more detailed description of the model architecture, training procedure, and hyperparameter tuning. They should use a more robust approach for defining positive and negative sets, perhaps using a continuous score or a more balanced classification scheme. The model's performance should be evaluated on an independent, experimentally validated test set. The effect of motif 6 mutation should be validated experimentally, for example by showing that the mutant protein has reduced rG4 binding in a quantitative assay.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** Yes
- **Axis** Scientific importance
- **Claim pointer** The manuscript claims that "rG4 acts as a dynamic regulator of TIA1 phase separation in vitro" and that rG4 structures play a role in stress granule formation.
- **Evidence pointer** Results section "RNA G-quadruplex played a role in membraneless organelle formation", Figure 3b-d, Supplementary Figure 4.
- **Concern** The functional data show that rG4 RNA enhances TIA1 phase separation, increasing droplet number and size, and that prolonged incubation leads to aggregate formation. However, the claim that rG4 acts as a "dynamic regulator" is an overstatement. The data demonstrate a concentration- and time-dependent enhancement of phase separation, but do not show dynamic regulation, such as reversible modulation of phase separation in response to changing rG4 levels or competitive binding. The in vivo relevance is also limited, as the cellular experiments rely on overexpression of TIA1 and the use of PDS, a G4-stabilizing drug, which may have off-target effects.
- **Why it matters** The link between rG4s and phase separation is a potentially important finding with implications for understanding cellular organization and disease. However, overstating the conclusions from the current data could mislead the field. A more nuanced interpretation, supported by additional experiments, is needed to establish the physiological role of rG4s in this process.
- **Resolution test** The authors should temper their claims and describe the effect as "enhancing" or "stabilizing" rather than "dynamically regulating." To strengthen the in vivo relevance, they could perform experiments with endogenous TIA1, use a more specific approach to modulate rG4 levels (e.g., antisense oligonucleotides or CRISPR-based approaches), and examine the effects on endogenous stress granules without PDS treatment.

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** No
- **Axis** Technical soundness
- **Claim pointer** The manuscript claims that the identified motif 6 is a "previously uncharacterized amino acid motif that contributes to rG4-binding specificity."
- **Evidence pointer** Results section "Discovery of key features in rG4BP-rG4 interactions", Figure 2b-c, Supplementary Data S4.
- **Concern** The validation of motif 6 is performed only in the context of RBM19. While the mutagenesis data are convincing, the generalizability of this motif to other rG4-binding proteins is not demonstrated. It is unclear whether motif 6 is a general rG4-binding motif or specific to RBM19. The manuscript does not show whether other proteins containing motif 6 also depend on it for rG4 binding.
- **Why it matters** The discovery of a new rG4-binding motif would be a significant contribution. However, if the motif is only relevant for one protein, its broader significance is limited. Demonstrating its general role would strengthen the claim and increase the impact of the finding.
- **Resolution test** The authors should test the role of motif 6 in at least one or two other proteins that contain it. This could be done by mutating the motif in those proteins and assessing their rG4 binding affinity. Alternatively, a more comprehensive bioinformatic analysis could be performed to show that motif 6 is enriched in rG4-binding proteins and predictive of rG4 binding.

- **Minor Comments**

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Readability for nonspecialists
- **Affected element** Abstract and Introduction
- **Evidence pointer** Abstract, Introduction
- **Issue** The abstract and introduction are dense and assume significant prior knowledge of SELEX, G-quadruplex structure, and phase separation. A brief explanation of the HTR-SELEX method and the significance of rG4 structural heterogeneity for a general reader would improve accessibility.
- **Required correction** Add one or two sentences in the introduction to briefly explain the SELEX principle and why studying rG4-protein interactions is important beyond the specialist community.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Technical soundness
- **Affected element** Methods, "HTRG4-SELEX data analysis"
- **Evidence pointer** Methods, "HTRG4-SELEX data analysis"
- **Concern** The description of the "rG4 Binding Score" calculation is incomplete. It is not clear how the number of PQS per million reads is normalized across different libraries with potentially different sequencing depths and PCR amplification efficiencies.
- **Required correction** Provide a more detailed formula or description of the normalization procedure, including how library size and amplification bias are accounted for.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Technical soundness
- **Affected element** Methods, "Construction of DeepScan-rG4BP model"
- **Evidence pointer** Methods, "Construction of DeepScan-rG4BP model"
- **Concern** The threshold of "6600" for defining positive training samples is stated to be "selected based on internal validation performance," but no details are given on how this was done. This is a critical parameter that should be justified.
- **Required correction** Describe the procedure for selecting this threshold, including the range of values tested and the performance metrics used for selection.

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** Scientific importance
- **Affected element** Discussion
- **Evidence pointer** Discussion
- **Concern** The discussion of the potential therapeutic implications is speculative and not well-supported by the data. The link between rG4-binding proteins and diseases such as ALS is mentioned, but the specific contribution of this study to therapeutic development is not clearly articulated.
- **Required correction** Focus the discussion on the immediate implications of the findings for understanding rG4 biology and provide a more measured outlook on therapeutic potential.

- **Concern ID** R1-m5
- **Severity** Minor
- **Axis** Readability for nonspecialists
- **Affected element** Figure 1
- **Evidence pointer** Figure 1
- **Concern** The figure is complex and contains many panels. The inset in panel c is very small and difficult to read.
- **Required correction** Consider enlarging the inset or presenting the zoomed view as a separate panel. Ensure all text within the figure is legible at the final publication size.

- **Concern ID** R1-m6
- **Severity** Minor
- **Axis** Technical soundness
- **Affected element** Methods, "Phase separation assays"
- **Evidence pointer** Methods, "Phase separation assays"
- **Concern** The methods for the phase separation assays are brief. The concentrations of protein and RNA used, the buffer conditions, and the method of droplet imaging and quantification are not fully described.
- **Required correction** Provide more detail on the experimental conditions, including the range of protein and RNA concentrations tested, and the image analysis pipeline used for droplet quantification.

- **Technical failings that need to be addressed before the case is established**
  - R1-M1: Lack of a statistically justified threshold for defining high-confidence rG4 binders.
  - R1-M2: Inadequate description and validation of the deep learning model, including biased training data and lack of independent testing.
  - R1-M3: Overstatement of the role of rG4 in "dynamically regulating" phase separation, which is not supported by the data.
  - R1-M4: Limited generalizability of the motif 6 finding, which is only validated in one protein.

- **Assessment against Nature-style criteria**
  - **Originality:** The HTRG4-SELEX platform is a novel methodological contribution. While individual rG4-binding proteins have been studied, the systematic, high-throughput approach presented here is original and addresses a clear gap in the field.
  - **Scientific importance:** The resource of 92 rG4-binding proteins and the characterization of their shared structural preferences are potentially important contributions. The link to phase separation adds biological significance. However, the importance is somewhat tempered by the technical concerns outlined above, which need to be resolved to fully establish the validity of the findings.
  - **Interdisciplinary readership:** The findings will be of interest to researchers in RNA biology, structural biology, bioinformatics, and cell biology. The deep learning component may also appeal to computational biologists. The topic is of broad relevance, but the presentation is currently geared towards specialists.
  - **Technical soundness:** The core SELEX methodology appears sound, but the data analysis and validation of the computational model have significant gaps. The statistical rigor of the classification of rG4 binders is insufficient. The functional assays are well-executed but the interpretation is overstated.
  - **Readability for nonspecialists:** The manuscript is clearly written but assumes significant background knowledge. The abstract and introduction could be more accessible. The figures are generally clear but some are complex.

- **Recommendation posture** Supportive if technical concerns are resolved. The manuscript presents a valuable resource and a potentially important methodological advance. However, the major concerns regarding the statistical definition of the core dataset, the validation of the deep learning model, and the overinterpretation of the phase separation data must be addressed before the conclusions are fully supported. The authors should be encouraged to revise the manuscript to address these issues.