## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Conceptual and methodological claims presented in the abstract; no access to model equations, simulation details, parameter values, or figures
- **Shared manuscript claim summary** The authors propose a reaction-diffusion model for client molecule exchange in biomolecular condensates, where clients exist in scaffold-bound and unbound states. They identify three kinetic regimes (slow, intermediate, and fast conversion) governing fluorescence recovery after photobleaching, and propose a unifying description of apparent recovery timescales across condensate sizes. They conclude that client size, client-scaffold binding, scaffold mobility, and condensate porosity are key regulators of client turnover.
- **Visible evidence base** Abstract text only; no figures, tables, equations, or supplementary materials provided
- **Missing materials affecting confidence** Full manuscript, model derivation, simulation methods, parameter ranges, validation against experimental data, and all figures and tables

## Reviewer
- **Overall assessment** The abstract presents a potentially useful theoretical framework for understanding client exchange dynamics in biomolecular condensates, a topic of growing interest in the field. The three-regime classification is conceptually appealing and could provide organizing principles for interpreting fluorescence recovery experiments. However, the abstract alone does not provide sufficient detail to evaluate the technical soundness of the model, the robustness of the regime boundaries, or the practical applicability of the proposed unifying description. The claims about key regulators are plausible but not substantiated within the provided material.
- **Who would be interested in the results, and why** Researchers studying phase separation and biomolecular condensates, particularly those using fluorescence recovery after photobleaching (FRAP) or similar techniques to probe component dynamics. The work would also interest theorists working on reaction-diffusion models in biological systems and experimentalists seeking quantitative frameworks to interpret client exchange data in multicomponent condensates.
- **Major strengths** The abstract addresses a clearly identified gap in the field, namely the role of client-scaffold interactions in determining exchange dynamics. The three-regime framework provides a conceptually clean way to organize complex kinetic behavior. The emphasis on connecting regimes through a unifying description suggests an attempt at practical utility beyond purely numerical results.
- **Major Concerns** 
  - R1-M1
  - R1-M2
  - R1-M3
- **Minor Comments** 
  - R1-m1
  - R1-m2
  - R1-m3
- **Technical failings that need to be addressed before the case is established** The abstract does not provide evidence that the model has been validated against experimental data or that the predicted regimes are observable in real systems. The claim that the unifying description captures recovery timescales "across condensate sizes" is not supported by any quantitative information in the abstract. The relationship between model parameters and experimentally measurable quantities is not stated.
- **Assessment against Nature-style criteria** Originality: The three-regime classification appears novel, though the abstract does not clearly situate it against prior theoretical work on condensate dynamics. Scientific importance: The topic is relevant, but the abstract does not demonstrate that the framework yields predictions that are testable or that it resolves existing controversies. Interdisciplinary readership: The abstract is written in a way that is accessible to physical chemists and biophysicists, but may be less accessible to cell biologists without additional context. Technical soundness: Cannot be assessed from the abstract alone; no equations, parameter values, or validation are provided. Readability for nonspecialists: The abstract is reasonably clear but uses field-specific terminology without definition.
- **Recommendation posture** Currently not established from the provided evidence. The conceptual framework is promising, but the abstract alone does not provide sufficient technical detail or validation to support the central claims. A full manuscript with model details, parameter sensitivity analysis, and experimental comparison would be required to assess whether the case is established.

### Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Technical soundness
- **Claim pointer** The authors claim that a reaction-diffusion model with two client states (bound and unbound) captures client exchange dynamics and yields three distinct kinetic regimes.
- **Evidence pointer** Abstract only; no model equations or simulation details provided
- **Concern** The abstract does not provide any mathematical formulation of the reaction-diffusion model, including the governing equations, boundary conditions, or the specific forms of the transport and conversion terms. Without this information, the technical soundness of the model cannot be evaluated. The claim that three regimes emerge is presented without any indication of the parameter ranges or dimensionless groups that define the regime boundaries.
- **Why it matters** The central contribution of the work is a theoretical model. If the model formulation is not available for scrutiny, the reader cannot assess whether the assumptions are physically reasonable, whether the results are robust to parameter choices, or whether the regime classification is an artifact of specific model choices rather than a general property of client exchange dynamics.
- **Resolution test** Provide the full model equations, a description of the numerical methods, and a parameter sensitivity analysis demonstrating that the three regimes persist across reasonable variations in model parameters.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence quality
- **Claim pointer** The authors claim that the unifying description captures apparent recovery timescales extracted from numerical solutions across condensate sizes.
- **Evidence pointer** Abstract only; no figures or quantitative results provided
- **Concern** The abstract states that a unifying description is proposed but provides no information about the form of this description, the range of condensate sizes tested, the accuracy of the fit, or the conditions under which the description breaks down. The claim that the description works "across condensate sizes" is a quantitative statement that requires quantitative support.
- **Why it matters** The unifying description is presented as a key outcome that connects the three regimes. If the description is only valid in a narrow parameter range or requires fitting parameters that are not physically meaningful, its utility is limited. Without evidence, the claim cannot be evaluated.
- **Resolution test** Provide figures showing the apparent recovery timescales from numerical solutions versus the unifying description predictions, including the range of condensate sizes and the error metrics used to assess agreement.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** Yes
- **Axis** Scientific importance
- **Claim pointer** The authors claim that client size, client-scaffold binding, scaffold mobility, and condensate porosity are key regulators of client turnover.
- **Evidence pointer** Abstract only; no experimental or systematic parameter study provided
- **Concern** The abstract lists four regulators of client turnover but does not provide any evidence, either from systematic parameter sweeps or from comparison with experimental data, that these factors indeed play the claimed regulatory roles. The relative importance of these factors, potential interactions between them, and the conditions under which each dominates are not discussed.
- **Why it matters** The claim about key regulators is likely to be the most impactful part of the work for experimentalists. If the claim is not supported by systematic analysis, it risks being an overinterpretation of limited simulations. The field needs clear guidance on which parameters matter and under what conditions.
- **Resolution test** Provide a systematic parameter study showing how each of the four factors affects recovery timescales, including the range of values tested and the conditions under which each factor has the strongest influence.

### Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Readability
- **Affected element** Terminology
- **Evidence pointer** Abstract
- **Issue** The abstract uses terms such as "scaffold-mediated transport," "pore-mediated exchange," and "bound-unbound conversion" without defining them. While these terms are likely clear to specialists, the abstract would benefit from brief operational definitions to make the framework accessible to a broader readership.
- **Required correction** Add brief parenthetical definitions or clarifying phrases when these terms are first introduced.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Completeness
- **Affected element** Experimental connection
- **Evidence pointer** Abstract
- **Issue** The abstract does not mention whether the model predictions have been compared with any experimental FRAP data, even qualitatively. A statement about the intended experimental validation or the existence of qualitative agreement would strengthen the abstract.
- **Required correction** Add a sentence indicating whether the model has been tested against experimental data or stating that experimental validation is planned.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Regime definitions
- **Evidence pointer** Abstract
- **Issue** The three regimes are described in terms of "slow," "intermediate," and "fast" conversion, but the abstract does not specify what these terms mean relative to the transport timescales. A dimensionless parameter or a clear statement of the ordering of timescales that defines each regime would improve clarity.
- **Required correction** Define the regimes in terms of the relative magnitudes of the conversion rate and the transport rates, or introduce a dimensionless number that captures this ordering.

## Risk / unsupported claims
- The claim that three kinetic regimes exist is unsupported without model equations and simulation results.
- The claim that the unifying description captures recovery timescales across condensate sizes is unsupported without quantitative evidence.
- The claim that client size, client-scaffold binding, scaffold mobility, and condensate porosity are key regulators is unsupported without a systematic parameter study.
- The general applicability of the model to real condensates is unassessable without any comparison to experimental data or discussion of model limitations.