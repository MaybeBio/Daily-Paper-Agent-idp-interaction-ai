## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence presented in the abstract; no access to full text, figures, tables, or supplementary materials
- **Shared manuscript claim summary** The authors report using AlphaFold2 (AF2) combined with all-atom molecular dynamics (MD) simulations, including discrete MD and classical MD, to model hetero-tetramer complexes of the ordered scaffold protein 14-3-3 with three disease-associated intrinsically disordered partners (SARS-CoV-2 nucleocapsid protein, pyrin, and p53). They claim that MD refinement significantly enhanced structural accuracy and stability, and that distinct interaction dynamics were revealed between 14-3-3 and its disordered partners.
- **Visible evidence base** Abstract text only; no quantitative results, structural metrics, simulation parameters, or validation data are provided
- **Missing materials affecting confidence** Full manuscript, all figures and tables, simulation protocols, force field parameters, convergence criteria, validation metrics (e.g., RMSD, RMSF, binding free energies), and any comparison with experimental data

## Reviewer
- **Overall assessment** The abstract presents a plausible computational workflow combining AlphaFold2 with MD refinement to study challenging IDP-mediated interactions. The biological question is relevant and the choice of disease-associated partners is well motivated. However, the abstract lacks quantitative evidence to support the central claims of improved accuracy and stability, and the methodological novelty relative to existing AF2-MD pipelines is not articulated. The current evidence base is insufficient to evaluate the technical soundness or the significance of the findings.
- **Who would be interested in the results, and why** Structural biologists and computational biophysicists studying IDP interactions, researchers in the 14-3-3 signaling field, and drug discovery groups targeting protein-protein interactions involving disordered regions. The SARS-CoV-2 N protein connection may also attract virology-oriented audiences.
- **Major strengths** The study addresses a genuinely challenging problem, namely the structural modeling of complexes involving intrinsically disordered regions. The selection of three disease-relevant partners provides biological context. The combination of AF2 with both discrete and classical MD is a sensible strategy for refining initial models of IDP-containing complexes.
- **Major Concerns**  
  - R1-M1  
  - R1-M2  
  - R1-M3
- **Minor Comments**  
  - R1-m1  
  - R1-m2  
  - R1-m3
- **Technical failings that need to be addressed before the case is established** R1-M1 (no quantitative validation), R1-M2 (no methodological novelty demonstrated), R1-M3 (no experimental benchmarking)
- **Assessment against Nature-style criteria**  
  Originality: The combination of AF2 and MD is not new, and the abstract does not articulate a novel methodological contribution. The application to 14-3-3 with three specific partners is useful but incremental.  
  Scientific importance: The biological questions are relevant, but the abstract does not demonstrate that the findings advance fundamental understanding of IDP interactions beyond what is already known.  
  Interdisciplinary readership: The work sits at the interface of AI-based structure prediction, MD simulation, and molecular biology, which could appeal to a broad readership if the results are convincingly validated.  
  Technical soundness: Cannot be assessed from the abstract alone. No simulation details, convergence criteria, or validation metrics are provided.  
  Readability for nonspecialists: The abstract is clearly written and accessible, with appropriate context for the biological problem.
- **Recommendation posture** Currently not established from the provided evidence. The abstract describes a reasonable workflow, but the central claims of enhanced accuracy and stability are unsupported by quantitative data. A supportive posture would require full manuscript evidence.

### Major Concerns

- **Concern ID** R1-M1  
- **Severity** Major  
- **Blocking** Yes  
- **Axis** Evidence sufficiency  
- **Claim pointer** The authors claim that MD refinement "significantly enhanced the structural accuracy and stability of the complexes."  
- **Evidence pointer** Abstract only; location not provided  
- **Concern** The abstract provides no quantitative metrics to support the claim of enhanced accuracy or stability. No RMSD, RMSF, binding free energy, contact maps, or comparison to experimental structures are reported. The term "significantly" implies statistical or quantitative support, but none is visible.  
- **Why it matters** The central contribution of the paper rests on the assertion that MD refinement improves upon AF2 initial models. Without quantitative evidence, the reader cannot assess whether the refinement was meaningful or merely cosmetic. This is the core claim of the study.  
- **Resolution test** Provide quantitative validation metrics in the full manuscript, such as RMSD to known experimental structures (if available), stability trajectories over simulation time, and comparison of AF2-only versus AF2-plus-MD models. Statistical significance should be demonstrated where "significant" is claimed.

- **Concern ID** R1-M2  
- **Severity** Major  
- **Blocking** Yes  
- **Axis** Originality and methodological advance  
- **Claim pointer** The authors state that "by integrating AI-based modeling with MD refinements, our approach advances the understanding of the structural and functional roles of IDRs."  
- **Evidence pointer** Abstract only; location not provided  
- **Concern** The combination of AlphaFold2 with MD refinement is a well-established pipeline in the structural biology community. The abstract does not articulate what is methodologically new or different about this implementation, such as the use of discrete MD prior to classical MD, specific sampling strategies, or novel scoring functions. Without a clear statement of novelty, the advance claimed is not evident.  
- **Why it matters** For a computational methods-oriented paper, the methodological contribution must be explicit. If the pipeline is standard, the value must come from the biological insights, which are not detailed in the abstract. The claim of "advances" is therefore unsupported.  
- **Resolution test** In the full manuscript, clearly state the methodological innovations relative to existing AF2-MD workflows. If the novelty is in the application, specify what new biological insights were obtained that could not be derived from prior approaches.

- **Concern ID** R1-M3  
- **Severity** Major  
- **Blocking** Yes  
- **Axis** External validation  
- **Claim pointer** The authors imply that the modeled complexes are accurate representations of the 14-3-3 interactions with the three IDR partners.  
- **Evidence pointer** Abstract only; location not provided  
- **Concern** No experimental validation or benchmarking against known structures or binding data is mentioned. For IDP-containing complexes, where AF2 confidence is often low, external validation is critical. The abstract does not indicate whether any of the three complexes have experimental reference structures or binding affinity data that could be used for comparison.  
- **Why it matters** Without external validation, the biological relevance of the models remains uncertain. The abstract claims these are "complete structures" of the complexes, which is a strong statement that requires support beyond computational self-consistency.  
- **Resolution test** Provide comparison with any available experimental structures, cross-linking mass spectrometry data, mutagenesis data, or binding affinity measurements. If no experimental data exist, state this limitation explicitly and discuss the confidence levels of the models.

### Minor Comments

- **Concern ID** R1-m1  
- **Severity** Minor  
- **Axis** Clarity of terminology  
- **Affected element** "hetero-tetramer complexes"  
- **Evidence pointer** Abstract; location not provided  
- **Issue** The term "hetero-tetramer" is used without specifying the stoichiometry. It is unclear whether the complexes are 14-3-3 dimers with two IDP partners, or a different arrangement. This ambiguity affects the reader's understanding of the system.  
- **Required correction** Clarify the stoichiometry of the complexes, for example, whether the 14-3-3 dimer binds two copies of each IDP partner or one copy of each in a tetrameric assembly.

- **Concern ID** R1-m2  
- **Severity** Minor  
- **Axis** Completeness of methods description  
- **Affected element** Simulation protocol  
- **Evidence pointer** Abstract; location not provided  
- **Issue** The abstract mentions "discrete MD and classical MD" but provides no details on force fields, simulation lengths, temperature coupling, or equilibration protocols. While such details are typically in the methods section, the abstract should at least indicate the scale of the simulations.  
- **Required correction** Add a brief statement on simulation length and force field used, or ensure the full manuscript provides these details prominently.

- **Concern ID** R1-m3  
- **Severity** Minor  
- **Axis** Interpretation of disorder  
- **Affected element** "distinct interaction dynamics"  
- **Evidence pointer** Abstract; location not provided  
- **Issue** The claim of "distinct interaction dynamics" between 14-3-3 and the three disordered partners is vague. It is unclear what distinguishes these dynamics from each other or from typical ordered protein interactions.  
- **Required correction** Specify what was observed that was distinct, such as differences in binding interfaces, conformational sampling, or stability profiles, and relate these to the functional roles of the partners.

## Risk / unsupported claims
- The claim that MD refinement "significantly enhanced the structural accuracy and stability" is unsupported by any quantitative data in the abstract.
- The claim that the approach "advances the understanding" of IDR roles is not substantiated with specific findings.
- The assertion that "complete structures" of the three complexes were modeled cannot be evaluated without confidence metrics or validation.
- The biological relevance of the models is not established without experimental benchmarking or comparison to known functional data.