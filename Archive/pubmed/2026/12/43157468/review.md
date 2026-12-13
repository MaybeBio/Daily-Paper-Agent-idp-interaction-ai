## Review setup

- **Input scope** Abstract only
- **Assessment boundary** Conceptual and theoretical claims presented in the abstract, without access to the full text, figures, or experimental and computational details
- **Shared manuscript claim summary** The Account proposes theoretical frameworks for phase-separation propensities, material states, and material properties of biomolecular condensates, linking threshold concentration to excess chemical potential in the dense phase, categorizing material states based on spinodal decomposition outcomes, and relating viscosity to stress relaxation time and bond lifetime
- **Visible evidence base** Abstract text only; no figures, tables, methods, or data are provided
- **Missing materials affecting confidence** Full text, all figures and tables, experimental protocols, computational methods, simulation parameters, and the primary data supporting the proposed correlations

## Reviewer

- **Overall assessment** This Account presents a broad and ambitious theoretical synthesis aimed at unifying observations on biomolecular condensates. The abstract outlines several potentially valuable conceptual frameworks, particularly the relation between threshold concentration and excess chemical potential, and the proposed correlation between zero-shear viscosity and stress relaxation time. However, the abstract alone provides insufficient detail to evaluate the rigor of the derivations, the quality of the supporting data, or the novelty of the conclusions relative to existing literature. The claims are plausible but currently not verifiable from the supplied material. The manuscript may be of interest to the condensate community, but the case for its theoretical contributions is not established at this stage.

- **Who would be interested in the results, and why** Researchers in the biomolecular condensate field, including experimentalists studying phase separation of proteins and nucleic acids, computational scientists performing molecular dynamics simulations, and theorists working on polymer physics and soft matter. The proposed frameworks could interest materials scientists who study phase transitions and viscoelasticity, as well as cell biologists investigating the functional roles of condensates. The potential to bridge simulation and experiment, and to connect physical principles to cellular functions, broadens the appeal.

- **Major strengths** The abstract identifies a clear gap in the field, namely the lack of rigorous theoretical underpinning for many empirical observations on condensates. The proposed frameworks are conceptually integrative, connecting thermodynamic quantities (excess chemical potential) to observable properties (threshold concentration, viscosity, surface tension). The categorization of material states into distinct kinetic outcomes of spinodal decomposition offers a potentially useful organizing principle. The emphasis on stress relaxation time as a central determinant of material properties is a promising direction that could unify diverse experimental observations.

- **Major Concerns**

    - **Concern ID** R1-M1
    - **Severity** Major
    - **Blocking** Yes
    - **Axis** Technical soundness
    - **Claim pointer** The abstract claims a direct relation between threshold concentration (Cth) and excess chemical potential in the dense phase (muexII), and states that this relation readily rationalizes effects of amino-acid composition and solvent conditions
    - **Evidence pointer** Abstract only; location not provided
    - **Concern** The derivation of the relation between Cth and muexII is not shown. The abstract asserts this relation without presenting the underlying thermodynamic model, assumptions, or approximations. It is unclear whether this relation is derived from first principles, from a specific model system, or from empirical fitting. The claim that it "readily rationalizes" multiple experimental observations requires demonstration, not assertion.
    - **Why it matters** The proposed relation is foundational to the entire Account. If the derivation is flawed or relies on overly restrictive assumptions, the subsequent rationalizations of experimental data would be compromised. Without access to the derivation, the validity of this central claim cannot be assessed.
    - **Resolution test** Provide the full derivation of the Cth-muexII relation, including all assumptions and approximations. Show quantitative comparisons between predicted and measured Cth values across a range of amino-acid compositions and solvent conditions. Demonstrate that the relation holds beyond the specific systems studied.

    - **Concern ID** R1-M2
    - **Severity** Major
    - **Blocking** Yes
    - **Axis** Technical soundness
    - **Claim pointer** The abstract posits that liquid droplets represent completion of phase separation, while amorphous dense liquids, reversible aggregates, and gels arise from premature termination of spinodal decomposition
    - **Evidence pointer** Abstract only; location not provided
    - **Concern** This categorization is presented as a theoretical framework, but the abstract does not provide the kinetic or thermodynamic criteria that distinguish "completion" from "premature termination" of spinodal decomposition. The distinctions among amorphous dense liquids, gels, and aggregates are described phenomenologically, but the underlying mechanisms are not quantitatively defined. It is unclear how these states are identified experimentally or computationally, and whether the categorization is mutually exclusive or exhaustive.
    - **Why it matters** The material state framework is a major component of the Account. If the criteria for assigning condensates to different states are not rigorously defined, the framework cannot be tested or applied by other researchers. The distinction between "completion" and "premature termination" may be difficult to operationalize without clear kinetic signatures.
    - **Resolution test** Provide quantitative definitions of each material state, including order parameters, kinetic criteria, or phase diagram boundaries. Show experimental or computational examples where the assignment of a condensate to a specific state is unambiguous and reproducible. Demonstrate that the framework can predict the material state of a condensate from molecular properties.

    - **Concern ID** R1-M3
    - **Severity** Major
    - **Blocking** Yes
    - **Axis** Technical soundness
    - **Claim pointer** The abstract proposes a correlation between zero-shear viscosity (etaz) and stress relaxation time (tau1), stated to be supported by available data
    - **Evidence pointer** Abstract only; location not provided
    - **Concern** The proposed correlation between etaz and tau1 is a strong quantitative claim, but the abstract provides no information on the range of systems tested, the quality of the fit, the scatter in the data, or the theoretical basis for expecting a universal correlation. The relationship between viscosity and relaxation time is system-dependent in polymer physics, and it is unclear whether the proposed correlation holds across different protein sequences, concentrations, and solvent conditions.
    - **Why it matters** If the correlation is not universal, its predictive power is limited. The claim that it is "supported by available data" requires presentation of the data, the correlation coefficient, and the statistical significance. Without this, the claim is unverifiable.
    - **Resolution test** Present the full dataset used to establish the correlation, including the range of etaz and tau1 values, the number of systems, and the statistical measures of fit. Provide a theoretical justification for why a universal correlation should exist. Test the correlation on independent systems not used in its derivation.

    - **Concern ID** R1-M4
    - **Severity** Major
    - **Blocking** No
    - **Axis** Originality
    - **Claim pointer** The abstract claims to draw "novel, unifying conclusions" by synthesizing recent studies with prior literature
    - **Evidence pointer** Abstract only; location not provided
    - **Concern** The abstract does not specify which conclusions are novel relative to existing theoretical frameworks in the field. The relation between chemical potential and phase separation is a standard result in thermodynamics, and the role of bond lifetime in viscoelasticity is well established in polymer physics. The novelty may lie in the specific application to biomolecular condensates, but this is not articulated.
    - **Why it matters** For an Account, novelty is a key criterion. If the frameworks are largely re-statements of known principles in a new context, the contribution is incremental. The authors need to clearly delineate what is new and what is synthesis.
    - **Resolution test** Explicitly state which conclusions are new, and contrast them with existing theoretical treatments in the condensate literature. Provide a table or section that maps prior work to the proposed frameworks, highlighting the novel elements.

- **Minor Comments**

    - **Concern ID** R1-m1
    - **Severity** Minor
    - **Axis** Readability for nonspecialists
    - **Affected element** Terminology
    - **Evidence pointer** Abstract; location not provided
    - **Issue** The abstract uses specialized terms such as "excess chemical potential," "spinodal decomposition," and "stress relaxation time" without brief definitions. While these are standard in the field, the Account may attract readers from cell biology who are less familiar with these concepts.
    - **Required correction** Add brief parenthetical explanations or a glossary for key physical chemistry terms.

    - **Concern ID** R1-m2
    - **Severity** Minor
    - **Axis** Clarity of claims
    - **Affected element** Material state categorization
    - **Evidence pointer** Abstract; location not provided
    - **Issue** The distinction between "amorphous dense liquids" and "liquid droplets" is not immediately clear. Both terms suggest liquid-like states, and the abstract does not explain the operational difference.
    - **Required correction** Clarify the physical or kinetic distinction between these two states, possibly with a schematic or a defining experimental observable.

    - **Concern ID** R1-m3
    - **Severity** Minor
    - **Axis** Completeness
    - **Affected element** Future directions
    - **Evidence pointer** Abstract; location not provided
    - **Issue** The future directions section mentions bridging simulation and experiment via deep learning, but does not specify what specific challenges deep learning would address or how it would extend the size and time limits of MD simulations.
    - **Required correction** Provide one or two concrete examples of how deep learning would be applied, such as learning coarse-grained potentials or accelerating sampling of rare events.

- **Technical failings that need to be addressed before the case is established** R1-M1, R1-M2, R1-M3. The central theoretical relations and categorizations are asserted without derivations or quantitative evidence. The proposed correlation between etaz and tau1 requires presentation of the supporting data. The material state framework requires operational definitions.

## Risk / unsupported claims

- The direct relation between Cth and muexII is stated without derivation or quantitative validation; currently unsupported.
- The categorization of material states as arising from premature termination of spinodal decomposition is presented without kinetic or thermodynamic criteria; currently unsupported.
- The proposed correlation between etaz and tau1 is claimed to be supported by data, but the data are not shown; currently unverifiable.
- The claim that the inverse fusion speed can be used as an indicator of viscosity is stated without theoretical justification or experimental evidence; currently unsupported.
- The theoretical model explaining the relative constancy of surface tension is mentioned but not described; currently unverifiable.
- The claim that the frameworks "readily rationalize" effects of amino-acid composition and solvent conditions is not demonstrated with specific examples; currently unsupported.

## Assessment against Nature-style criteria

- **Originality** The abstract suggests a synthesis of existing principles applied to biomolecular condensates, but the novelty is not clearly articulated. The relation between chemical potential and phase separation is standard, and the role of bond lifetime in viscoelasticity is known. The originality may lie in the specific integration and the categorization of material states, but this is not evident from the abstract alone. Assessment: potentially original but not demonstrated.
- **Scientific importance** The questions addressed are of high importance to the condensate field, which lacks unifying theoretical frameworks. If the proposed frameworks are rigorous and validated, they could significantly advance the field. Assessment: high importance, conditional on validity.
- **Interdisciplinary readership** The topic bridges physical chemistry, materials science, and cell biology. The abstract is written in a way that is accessible to physical scientists, but may be less so to cell biologists. The potential for broad readership is present. Assessment: moderate to high, with readability improvements needed.
- **Technical soundness** The abstract does not provide sufficient technical detail to assess soundness. The derivations, data, and methods are not shown. The proposed correlations and categorizations are plausible but unverified. Assessment: currently not assessable.
- **Readability for nonspecialists** The abstract is concise and logically structured, but uses specialized terminology without explanation. The conceptual flow is clear, but the lack of definitions may hinder nonspecialist readers. Assessment: adequate for specialists, needs improvement for broader audience.

## Recommendation posture

Currently not established from the provided evidence. The abstract presents a promising theoretical agenda, but the central claims are not supported by derivations or data within the supplied material. The manuscript may become publishable if the full text provides rigorous derivations, quantitative validations, and clear operational definitions of the proposed frameworks. I am supportive of the overall direction but cannot endorse the claims based on the abstract alone.