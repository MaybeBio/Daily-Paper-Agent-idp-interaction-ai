## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence presented in the abstract; no full text, figures, tables, or supplementary materials were provided
- **Shared manuscript claim summary** The authors benchmark four Martini 3 force field variations for intrinsically disordered proteins (IDPs) up to 809 amino acids in length. They report that modifications limited to bonded parameters produce overly compact conformations that fail to match experimental radius of gyration for large IDPs, whereas general rescaling of interaction parameters, including electrostatic tuning for highly charged long IDPs, achieves acceptable compaction across all tested length scales.
- **Visible evidence base** Abstract text only; no quantitative data, simulation details, or experimental comparisons are visible
- **Missing materials affecting confidence** Full manuscript, simulation protocols, force field parameter details, all figures and tables, statistical analyses, and experimental reference data

## Reviewer
- **Overall assessment** The abstract addresses a timely and practically important question in the coarse-grained simulation of long IDPs, namely the transferability of Martini 3 variants beyond the short IDP regime. The central finding, that bonded-only modifications fail while general interaction rescaling succeeds, is potentially useful for the simulation community. However, the abstract alone provides insufficient quantitative detail to evaluate the robustness of the benchmark, the statistical significance of the comparisons, or the generality of the conclusions across sequence compositions. The claim of "acceptable levels of compaction" is not supported by any numerical threshold or error analysis in the visible material.
- **Who would be interested in the results, and why** Researchers in computational biophysics and molecular simulation, particularly those using coarse-grained models for IDPs or studying phase separation and cellular crowding phenomena. The results would also interest developers of force fields for disordered proteins and experimentalists seeking validated simulation approaches for large IDPs.
- **Major strengths** The study addresses a clear gap in the literature, as prior benchmarks of Martini 3 variants for IDPs have been limited to shorter sequences. The inclusion of IDPs up to 809 amino acids is a meaningful extension. The comparison of four well-known Martini 3 variations under a common benchmark framework is a useful contribution. The distinction between bonded-only modifications and general interaction rescaling provides a conceptually clear axis of comparison.
- **Major Concerns** 
  - R1-M1
  - R1-M2
  - R1-M3
- **Minor Comments** 
  - R1-m1
  - R1-m2
  - R1-m3
- **Technical failings that need to be addressed before the case is established** The abstract does not report any quantitative metrics, such as radius of gyration values, deviations from experimental data, or statistical uncertainties. Without these, the central claim of "acceptable" versus "excessively compact" behavior cannot be independently assessed. The criteria for "acceptable" are not defined.
- **Assessment against Nature-style criteria** Originality: moderate to high, as the length scale extension is novel. Scientific importance: moderate, as the findings are relevant to a specialized but active community. Interdisciplinary readership: limited, as the topic is specific to computational biophysics. Technical soundness: not assessable from the abstract alone, as no methodological or statistical details are visible. Readability for nonspecialists: the abstract is clear and accessible, though technical terms such as "bonded parameters" and "interaction rescaling" assume some familiarity with coarse-grained force fields.
- **Recommendation posture** Currently not established from the provided evidence. The abstract presents a plausible and potentially valuable finding, but the absence of quantitative results and methodological detail prevents a definitive assessment. A supportive posture would require the full manuscript to demonstrate robust statistical comparisons and clear criteria for success.

### Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence sufficiency
- **Claim pointer** The authors claim that bonded-only modifications "result in excessively compact conformations, thereby failing to reproduce the experimental radius of gyration observed for the large IDPs."
- **Evidence pointer** Abstract; location not provided
- **Concern** The abstract provides no numerical data, such as radius of gyration values, percent deviations from experimental measurements, or comparisons across the four force field variants. The term "excessively compact" is qualitative and cannot be evaluated without a defined threshold or statistical context.
- **Why it matters** The central conclusion of the paper rests on the ability to distinguish between force field variants based on their reproduction of experimental observables. Without quantitative evidence, the reader cannot determine whether the differences are biologically or practically significant, or whether they fall within typical simulation uncertainty.
- **Resolution test** The full manuscript must report radius of gyration values for each force field variant and each IDP, with uncertainties, and compare them to experimental references using a defined acceptance criterion, such as a percentage error threshold or a statistical test.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Generalizability
- **Claim pointer** The authors claim that "general rescaling of interaction parameters, including tuning electrostatic interactions in the case of highly charged long IDPs, yields acceptable levels of compaction at all tested length scales."
- **Evidence pointer** Abstract; location not provided
- **Concern** The abstract does not specify how many IDPs were tested, their sequence compositions, charge distributions, or the range of length scales covered beyond the maximum of 809 amino acids. The phrase "all tested length scales" implies a systematic coverage, but the visible material does not demonstrate this.
- **Why it matters** The generalizability of the conclusion depends on the diversity of the benchmark set. If the IDPs are predominantly similar in sequence properties, the conclusion may not extend to other long IDPs with different charge patterns or hydrophobicity profiles.
- **Resolution test** The full manuscript must list all benchmarked IDPs with their lengths, sequence properties, and charge characteristics, and show that the success of the rescaling approach is consistent across this diverse set.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** Yes
- **Axis** Methodological transparency
- **Claim pointer** The authors compare "four well-known Martini 3 variations" for IDPs.
- **Evidence pointer** Abstract; location not provided
- **Concern** The abstract does not identify which four Martini 3 variations were tested, nor does it describe the specific modifications applied in each case. Without this information, the reader cannot assess whether the comparison is fair, whether the variants are representative of the field, or whether the results are reproducible.
- **Why it matters** Reproducibility is a core requirement for computational studies. The identity and precise parameterization of the force field variants are essential for other researchers to apply the findings or to understand the scope of the benchmark.
- **Resolution test** The full manuscript must name the four variants, provide references or parameter files, and describe the exact modifications made to each, including any electrostatic tuning procedures.

### Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Terminology
- **Evidence pointer** Abstract; location not provided
- **Issue** The phrase "general rescaling of interaction parameters" is vague and could encompass a wide range of possible modifications, from uniform scaling to selective adjustments of specific interaction types.
- **Required correction** Specify in the abstract or full text which interaction parameters were rescaled and by what factors, or refer to the methods section for a precise description.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Completeness
- **Affected element** Benchmark scope
- **Evidence pointer** Abstract; location not provided
- **Issue** The abstract mentions "IDPs up to 809 amino acids" but does not state the lower bound of the length range or how many IDPs were included in total.
- **Required correction** Provide the full range of IDP lengths and the number of IDPs studied in the abstract or clearly reference a table in the full manuscript.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Context
- **Affected element** Comparison to prior work
- **Evidence pointer** Abstract; location not provided
- **Issue** The abstract states that prior benchmarks covered IDPs "up to 140 amino acids" but does not indicate how the current results compare to those earlier findings for shorter IDPs.
- **Required correction** Add a sentence in the abstract or full text noting whether the conclusions for short IDPs are consistent with or differ from the present results for long IDPs.

## Risk / unsupported claims
- The claim that bonded-only modifications "fail to reproduce the experimental radius of gyration" is unsupported in the abstract due to the absence of quantitative data.
- The claim that general rescaling yields "acceptable levels of compaction at all tested length scales" is unsupported without defined acceptance criteria and a demonstrated range of length scales.
- The claim that the benchmark is "comprehensive" is not verifiable from the abstract, as the number and diversity of IDPs are not stated.
- The identity and specific parameterization of the "four well-known Martini 3 variations" are not provided, making the comparison non-reproducible from the visible material.