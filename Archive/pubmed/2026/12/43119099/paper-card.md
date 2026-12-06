## 01 基本信息

- **标题**：INTEGRATOR: structural elucidation of the INO80 chromatin remodeler via experimentally guided molecular simulations
- **作者**：Nde, Jules; Panapitiya, Gihan; Cheung, Margaret S; Maupin, C Mark; Sardiu, Mihaela E
- **单位**：未提供（基于作者信息推测为美国高校/国家实验室联合团队，具体单位未在摘要中列出）
- **期刊/预印本平台**：Journal of Structural Biology
- **年份**：2026（在线日期 2026-12-01）
- **论文类型**：方法学 + 应用研究（integrative modeling workflow 开发与应用）
- **领域**：结构生物学、计算生物学、染色质重塑、整合建模
- **关键词**：INO80、XL-MS、AWSEM、AlphaFold、整合建模、无序蛋白模块、NHP10
- **DOI/arXiv 号**：10.1016/j.jsb.2026.108393
- **代码**：INTEGRATOR workflow package（文中提及，具体仓库地址未提供）
- **数据**：XL-MS 交联约束数据、INO80 亚基结构信息（具体数据存储位置未提供）
- **阅读日期**：2026-05-15（按当前日期推算）
- **该文在「无序蛋白/相分离 × 蛋白互作 × AI 方法」方向中的位置**：本文属于「IDR/IDP 介导的蛋白互作 × 整合建模（AI + 物理模拟）」交叉方向。其核心贡献在于：将 AlphaFold 预测模型、分子对接、粗粒化 AWSEM MD 与 XL-MS 实验约束整合，用于解析含高度动态/无序模块（NHP10 模块、Ino80 C 端）的大分子组装体结构。该工作为「无序蛋白模块如何招募其他动态模块进入大组装体」提供了结构层面的预测框架，与相分离/凝聚体研究中「多价动态互作驱动组装」的问题高度相关，但其方法学核心是 XL-MS 约束下的整合建模而非相分离模拟。

## 02 一句话总结

本文开发了 INTEGRATOR 工作流，将 XL-MS 交联约束、AlphaFold 亚基模型、分子对接和 AWSEM 粗粒化 MD 整合，解析了酿酒酵母 INO80 染色质重塑复合物中 ARP8、ARP5、NHP10、RVB1/2 模块的空间与动态组织，并预测了此前未知的 NHP10 模块（含 Ino80 脚手架蛋白 C 端无序区）的架构及其招募其他动态模块的潜在角色。

## 03 研究问题

- **具体问题**：INO80 染色质重塑复合物的完整结构组织尚不清楚，尤其是多个动态亚基（NHP10 模块、Ino80 C 端区域）因内在柔性和缺乏高分辨率结构数据而无法通过传统方法（X 射线晶体学、冷冻电镜）解析。
- **为什么重要**：INO80 在 DNA 修复、转录和复制中发挥核心作用；其亚基与相关重塑复合物共享，理解其独特结构组织是理解功能特异性的前提。此外，该复合物中高度动态/无序模块的架构问题与更广泛的「无序蛋白如何介导大组装体形成」问题直接相关。
- **现有方法为何不足**：高分辨率结构方法难以捕获动态/无序区域；单一计算方法（如仅用 AlphaFold 或仅用 docking）无法同时满足全局组装精度与局部动态描述；缺乏将实验约束（XL-MS）与多尺度模拟系统整合的通用工作流。
- **精确的「Can ... ?」研究问题**：Can an XL-MS-informed integrative modeling workflow (combining AlphaFold models, docking, and AWSEM coarse-grained MD) produce a structurally and dynamically consistent model of the INO80 complex, including its previously uncharacterized disordered NHP10 module?

## 04 背景与发展脉络

> 注：以下脉络基于本文框架及其引用的代表性方法，标注为「仅本文框架」；未经外部文献核验的部分已注明。

1. **阶段一：高分辨率结构方法（晶体学、冷冻电镜）**
   - 代表性方法：X-ray crystallography、cryo-EM
   - 优点：原子级分辨率
   - 局限：难以捕获动态/无序区域；INO80 多个亚基柔性大、共享亚基多，完整组装体难以获得均一样品
   - 本文位置：本文不依赖单一高分辨率方法，而是将其已有结构信息作为输入之一

2. **阶段二：交联质谱（XL-MS）作为结构约束**
   - 代表性方法：crosslinking mass spectrometry
   - 优点：提供溶液中亚基间空间邻近信息，可捕获动态构象
   - 局限：约束稀疏、非原子级，单独使用无法产生完整结构
   - 本文位置：XL-MS 是本文建模的核心实验约束来源

3. **阶段三：AlphaFold 等 AI 结构预测**
   - 代表性方法：AlphaFold2/AlphaFold-multimer
   - 优点：高质量单亚基/亚复合物结构预测
   - 局限：对大型多亚基复合物、高度动态/无序区域预测不可靠
   - 本文位置：AlphaFold 模型作为亚基输入，而非最终组装方案

4. **阶段四：分子对接与粗粒化 MD**
   - 代表性方法：molecular docking、AWSEM coarse-grained MD
   - 优点：可探索组装构象空间、描述动态行为
   - 局限：单独使用时计算成本高或精度不足，缺乏实验约束引导
   - 本文位置：docking 用于初始组装，AWSEM MD 用于 XL-MS 约束下的 refinement

5. **本文主张的位置**：将上述方法整合为一个可复用的工作流（INTEGRATOR），以 XL-MS 为「锚」，以 AlphaFold 为「构件」，以 docking + AWSEM MD 为「组装与精修引擎」，填补「动态/无序模块在大组装体中的结构预测」这一空白。

## 05 核心痛点

| 痛点 | 表现 | 成因或作者解释 | 文中证据 |
|------|------|----------------|----------|
| INO80 完整结构缺失 | 多个亚基动态、共享，无法获得完整高分辨率结构 | 亚基柔性大、与相关复合物共享导致样品异质性 | 摘要：「several subunits are dynamic and are shared with related remodeling complexes」 |
| NHP10 模块结构未知 | 含 Ino80 C 端区域，此前无结构表征 | 内在柔性 + 缺乏高分辨率数据 | 摘要：「has remained elusive due to its intrinsic flexibility and lack of high-resolution structural data」 |
| 单一计算方法不足 | 仅用 AlphaFold 或 docking 无法处理大型动态组装体 | 各方法单独使用时精度/覆盖度有限 | 摘要：「integrates available structural information, AlphaFold-based subunit models, molecular docking, and coarse-grained AWSEM MD」 |
| 实验约束与模拟脱节 | XL-MS 数据难以直接转化为结构模型 | 缺乏系统化整合工作流 | 摘要：「XL-MS-informed computational modeling workflow」；INTEGRATOR 包的提出 |

## 06 核心思想

**1) 表面方法**：开发 INTEGRATOR 工作流，将 XL-MS 交联约束、已有结构信息、AlphaFold 亚基模型、分子对接和 AWSEM 粗粒化 MD 精修串联，生成 INO80 复合物的整合结构模型。

**2) 核心洞察**：高度动态/无序的蛋白模块（如 NHP10 模块）并非「不可建模」，而是需要将稀疏实验约束（XL-MS）与多尺度计算采样（docking + 粗粒化 MD）结合，在「约束满足」与「构象采样」之间取得平衡。无序模块的「招募功能」可以通过其在组装体中的空间位置和动态范围来预测——即结构预测可以揭示无序蛋白的功能角色。

**3) 可能的普适教训 [Analysis]**：对于 IDP/IDR 介导的蛋白互作，单一 AI 预测（如 AlphaFold）或单一实验方法都不足以刻画动态组装；「实验约束 + 多尺度模拟」的整合策略是处理「部分有序、部分无序」大组装体的可行范式。这一思路可迁移到相分离/凝聚体研究：XL-MS 或 NMR 约束 + 粗粒化 MD 可用于预测凝聚体中多价互作网络的空间组织。

## 07 方法总览

- **输入**：
  - XL-MS 交联约束（亚基间/亚基内交联距离）
  - 已有结构信息（晶体结构、cryo-EM 结构等）
  - AlphaFold 预测的亚基/亚复合物模型
- **输出**：INO80 复合物的整合结构模型，包含各模块（ARP8、ARP5、NHP10、RVB1/2）的空间组织与动态特征
- **模块**：
  1. 结构信息收集与 AlphaFold 建模
  2. 分子对接（初始组装）
  3. AWSEM 粗粒化 MD 精修（XL-MS 约束下）
  4. 模型评估与验证（与交联约束一致性检查）
- **训练**：不涉及传统 ML 训练；AWSEM 为物理模型，AlphaFold 为预训练模型
- **工具**：INTEGRATOR workflow package（具体依赖未在摘要中列出）
- **反馈回路**：XL-MS 约束在 MD 精修中作为打分/约束项，模型输出与约束一致性可反馈调整 docking 初始构象
- **假设**：XL-MS 交联距离在粗粒化尺度上可转化为可满足的约束；AlphaFold 亚基模型在组装体中保持其折叠结构；AWSEM 粗粒化力场足以描述亚基间动态互作
- **文字流程**：收集 XL-MS 数据与已有结构 → 对无结构亚基用 AlphaFold 建模 → 以 docking 生成初始复合物组装 → 在 AWSEM MD 中施加 XL-MS 约束进行精修 → 输出整合模型并评估与约束的一致性 → 分析各模块（尤其 NHP10）的空间组织与动态特征

## 08 核心模块拆解

| 模块 | 功能 | 为何需要 | 输入输出 | 支撑证据 | 移除后的已知或预期影响 |
|------|------|----------|----------|----------|------------------------|
| AlphaFold 亚基建模 | 生成无实验结构亚基的 3D 模型 | INO80 多个亚基缺乏高分辨率结构 | 输入：亚基序列；输出：亚基 3D 模型 | 摘要：「AlphaFold-based subunit models」 | 预期影响 [Analysis]：无 AlphaFold 模型则无法对无结构亚基进行 docking，NHP10 等模块将完全无法建模 |
| 分子对接 | 生成亚基间初始组装构象 | 为 MD 精修提供起始构象 | 输入：亚基模型 + 互作信息；输出：初始复合物构象 | 摘要：「molecular docking」 | 预期影响 [Analysis]：无 docking 则 MD 需从随机/扩展构象开始，采样效率极低 |
| AWSEM 粗粒化 MD 精修 | 在 XL-MS 约束下优化组装构象并采样动态 | 粗粒化 MD 可处理大组装体并描述动态；AWSEM 有结构预测能力 | 输入：初始组装 + XL-MS 约束；输出：精修后的整合模型 | 摘要：「coarse-grained AWSEM molecular dynamics (MD) refinement」 | 预期影响 [Analysis]：无 MD 精修则 docking 构象可能不满足交联约束或物理上不合理 |
| XL-MS 约束整合 | 将实验交联数据转化为 MD 中的约束/打分项 | 实验约束是模型准确性的关键锚点 | 输入：XL-MS 交联对；输出：约束函数/打分项 | 摘要：「XL-MS-informed」；「agrees with crosslinking constraints used during model construction」 | 预期影响 [Analysis]：无 XL-MS 约束则模型缺乏实验锚定，可能产生与实验不符的构象 |
| INTEGRATOR 工作流封装 | 将上述步骤整合为可复用流程 | 提供通用框架供其他复合物使用 | 输入：XL-MS 数据 + 序列 + 已有结构；输出：整合模型 + 分析报告 | 摘要：「we also present INTEGRATOR... a workflow package」 | 预期影响 [Analysis]：无封装则方法难以迁移到其他系统 |

> 注：摘要中未提供消融实验数据，以上「移除后影响」均为 [Analysis] 预期推断，非实测消融结果。

## 09 关键公式符号

不适用。摘要中未提供具体公式、能量函数或约束函数的数学表达。AWSEM 力场和 XL-MS 约束的具体形式需查阅全文 Methods 部分，但摘要中未给出。

## 10 实验设计与证据链

- **数据集/群体**：酿酒酵母（Saccharomyces cerevisiae）INO80 复合物
- **规模**：INO80 复合物（约 15 个亚基，具体数目未在摘要中给出）
- **指标**：模型与 XL-MS 交联约束的一致性（具体指标如交联距离满足率未在摘要中给出）
- **基线**：未提供（未提及与何种方法对比）
- **预算/计算资源**：未提供
- **骨干/仪器**：AWSEM 粗粒化 MD（具体软件版本未提供）；AlphaFold（版本未提供）；XL-MS 实验平台未提供
- **Oracle 输入**：XL-MS 交联约束（作为实验真值/锚点）
- **评测协议**：模型构建后与交联约束一致性检查；NHP10 模块结构的新颖性评估（此前无结构数据）

| 实验 | 检验的 claim | 对比与条件 | 结果 | 支持的结论 | 不支持更强的结论 | 来源 |
|------|-------------|-----------|------|------------|----------------|------|
| INO80 整合建模 | INTEGRATOR 可生成与 XL-MS 约束一致的 INO80 结构模型 | 模型与交联约束一致性检查 | 模型与建模所用交联约束一致 | 工作流可生成满足实验约束的组装模型 | 未与独立实验（如突变验证、功能实验）交叉验证 | 摘要：「The resulting structural model agrees with crosslinking constraints used during model construction」 |
| NHP10 模块结构预测 | 可解析此前未知的 NHP10 模块架构 | 无先验结构，预测结果 | 获得 NHP10 模块（含 Ino80 C 端）的结构模型 | 整合建模可预测无序/动态模块结构 | 缺乏独立实验验证（如 NMR、SAXS 或突变分析） | 摘要：「highlights the architecture of the previously uncharacterized NHP10 module」 |
| 功能角色预测 | NHP10 模块参与招募其他动态模块 | 结构分析推断 | 预测 NHP10 模块在招募动态模块中发挥作用 | 结构模型可产生功能假说 | 仅为预测，无生化/遗传学验证 | 摘要：「predict the role of highly disordered protein complexes, such as the NPH10 module, in recruiting other dynamic modules」 |

## 11 结论正确解读

- **任务范围**：本文解决的是 INO80 复合物的结构解析，具体为通过整合建模获得各模块（ARP8、ARP5、NHP10、RVB1/2）的空间组织与动态特征。该任务属于「大型多亚基复合物的中等分辨率结构预测」，而非原子级高分辨率结构解析。
- **Oracle/真值输入**：XL-MS 交联约束是模型构建的核心实验锚点。模型「与约束一致」是建模过程的必然结果（约束被用于构建模型），而非独立验证。
- **端到端状态**：工作流已实现从 XL-MS 数据到结构模型的端到端流程，但尚未达到「全自动」——需要人工选择结构信息、判断 docking 结果等。
- **算力成本**：未提供具体计算资源需求。AWSEM 为粗粒化 MD，计算成本低于全原子 MD，但具体规模未知。
- **历史数据依赖**：依赖已有结构信息（晶体结构、cryo-EM 等）和 AlphaFold 预测质量；对无结构同源物的适用性未知。
- **模型依赖**：依赖 AlphaFold 亚基模型准确性、AWSEM 力场对蛋白互作的描述能力、XL-MS 数据质量与覆盖率。
- **最难情形**：高度无序区域（如 Ino80 C 端）的精确构象描述；共享亚基在不同复合物中的构象差异。
- **群体/领域边界**：结果基于酿酒酵母 INO80；人类 INO80 或其他物种的适用性需额外验证。NHP10 模块的功能预测未经实验验证。
- **不确定性**：模型为中等分辨率整合结构，局部构象存在不确定性；NHP10 模块的「招募功能」为结构推断假说，非实验证实。
- **有边界的复述**：本文证明，在 XL-MS 约束引导下，整合 AlphaFold 模型、docking 和 AWSEM 粗粒化 MD 的工作流，能够为酿酒酵母 INO80 复合物生成与交联数据一致的结构模型，并首次提供 NHP10 模块的架构预测；该预测的功能含义（招募动态模块）需要独立实验验证。

## 12 作者自认局限

在提供的摘要材料中，作者未明确列出局限性。摘要中仅提及「several subunits are dynamic and are shared with related remodeling complexes」作为研究动机，未以「limitation」形式讨论方法局限。

**作者提及的相关约束**（非正式局限，基于摘要措辞推断）：
- NHP10 模块「has remained elusive due to its intrinsic flexibility and lack of high-resolution structural data」——暗示该区域的建模存在固有困难。
- 模型「agrees with crosslinking constraints used during model construction」——暗示验证仅基于建模所用约束，未提及独立验证。

## 13 批判性分析

| [Analysis] 观察 | 潜在问题或替代解释 | 为何重要 | 如何检验 | 依据 |
|----------------|-------------------|---------|---------|------|
| 模型验证仅基于建模所用 XL-MS 约束 | 存在循环验证风险：约束用于建模，再用同一约束验证模型，不能独立证明模型准确性 | 若模型仅满足输入约束而无独立验证，结构预测可能过拟合约束或存在系统性偏差 | 留出部分 XL-MS 约束不参与建模，用留出约束验证；或与 SAXS、NMR、突变交联等独立实验对比 | 摘要：「agrees with crosslinking constraints used during model construction」 |
| NHP10 模块功能预测缺乏实验支持 | 「招募动态模块」的结论可能过度解读结构模型 | 无序蛋白功能预测易受模型偏差影响，需谨慎 | 设计 NHP10 或 Ino80 C 端截短突变体，检测 INO80 组装或招募能力变化 | 摘要：「predict the role... in recruiting other dynamic modules」——明确为预测 |
| 未提及与现有 INO80 结构模型的系统对比 | 已有 cryo-EM 或 XL-MS 研究可能提供部分 INO80 结构信息，本文模型与之关系不明 | 若已有结构信息未被充分利用或对比，模型新颖性评估不完整 | 与已发表的 INO80 部分结构（如 Rvb1/2 六聚体、Arp5-Ies6 模块）进行叠加对比 | 摘要仅提及「integrates available structural information」，未说明对比细节 |
| AWSEM 粗粒化力场对无序蛋白的适用性 | AWSEM 主要针对折叠蛋白设计，对 IDR 的构象采样可能不准确 | 若力场对无序区域描述偏差，NHP10 模块预测可能不可靠 | 与全原子 MD 或 IDR 专用力场（如 ff14IDPSFF）对比 NHP10 构象系综 | 摘要未讨论力场对 IDR 的适用性 |
| 未提供模型分辨率或置信度评估 | 整合模型缺乏定量不确定性度量 | 用户无法判断各模块预测的可靠程度 | 提供每个模块的局部置信度（如交联满足率、docking 打分、MD 收敛性） | 摘要未提及置信度评估 |

## 14 Agent 提炼的知识候选

> 面向课题方向：IDP/IDR × 蛋白互作 × AI/物理模拟

1. **「实验约束 + 多尺度模拟」整合范式**：本文的核心可迁移思路是——对于含 IDR 的大组装体，不追求单一方法的「全解」，而是用稀疏实验约束（XL-MS）锚定 + AlphaFold 提供折叠域构件 + 粗粒化 MD 采样动态区域。这一「三明治」策略可直接迁移到相分离/凝聚体研究：用 XL-MS 或 NMR 化学位移扰动作为约束，AlphaFold 预测折叠域结构，粗粒化 MD（如 AWSEM 或 HPS 模型）采样多价互作网络。

2. **IDR 模块的「招募功能」可通过结构预测产生假说**：本文对 NHP10 模块（含 Ino80 C 端 IDR）的预测表明，即使缺乏高分辨率数据，整合建模也能为 IDR 在组装体中的空间位置和潜在互作界面提供可检验的假说。对相分离研究而言，这意味着凝聚体中关键 IDR 的「招募角色」可以通过类似方法初步预测，再通过突变/共定位实验验证。

3. **AWSEM 粗粒化力场作为 IDR 互作模拟工具**：AWSEM 虽为折叠蛋白设计，但其基于能量的粗粒化框架可扩展至 IDR 互作模拟。本文展示了其在大型组装体 refinement 中的实用性，提示可探索 AWSEM 或类似粗粒化模型在 IDR 介导凝聚体形成模拟中的应用。

4. **「模块化」结构解析策略**：将大复合物分解为 ARP8、ARP5、NHP10、RVB1/2 等模块分别建模再整合，这一策略对相分离体系同样适用——可将凝聚体中的互作网络分解为多个「模块」（如特定 IDR-折叠域互作对），分别建模后整合。

5. **XL-MS 约束在粗粒化模拟中的转化方式**：本文展示了如何将交联距离约束转化为 MD 中的约束项。这一「实验约束 → 模拟约束」的转化逻辑可迁移至其他实验数据（如 FRET、NMR 距离、SAXS 轮廓）与模拟的整合。

## 15 与已有知识连接

- **INO80 复合物结构研究**：INO80 是 SWI/SNF 家族染色质重塑复合物，此前已有 cryo-EM 研究解析其部分模块（如 Rvb1/2 六聚体、Arp5-Ies6 模块）结构。本文的整合建模补充了动态模块（NHP10）的结构信息。相关文献：Eustermann et al., Nature 2018（INO80 冷冻电镜结构）；Aramayo et al., NSMB 2018（INO80-核小体复合物）。
- **AWSEM 力场**：AWSEM（Associative memory, Water mediated, Structure and Energy Model）由 Wolynes 组开发，已用于蛋白质折叠和组装模拟。本文将其扩展至大型染色质重塑复合物的 refinement。相关文献：Davtyan et al., JPCB 2012。
- **XL-MS 整合建模**：交联质谱与计算建模整合是结构生物学新兴方向，代表性工具包括 Xlink Analyzer、DisVis、HADDOCK 的 XL-MS 约束模式。本文的 INTEGRATOR 属于该方向在大型动态复合物上的应用。
- **IDP/IDR 介导的组装**：NHP10 模块含 IDR（Ino80 C 端），其「招募动态模块」的预测与 IDP 介导的相分离/凝聚体形成机制（多价弱互作、构象动态）在概念上一致。相关领域：Pi et al., Nature 2024（INO80 与 DNA 损伤凝聚体）；Sabari et al., Science 2018（IDR 介导转录凝聚体）。
- **AlphaFold 在复合物预测中的局限**：AlphaFold-multimer 对大型动态复合物预测精度有限，本文通过整合 XL-MS 和 MD 弥补这一局限，与「AlphaFold + 实验约束」的混合策略趋势一致（如 AF2Complex、AlphaFold 与 SAXS 整合）。

## 16 Agent 生成的研究候选

> 标题：Agent 生成的研究候选

1. **候选名称**：IDR 招募功能的结构预测框架——基于 XL-MS 约束的粗粒化建模在相分离体系中的应用
   - **来源局限/观察**：本文对 NHP10 模块（含 IDR）的招募功能预测缺乏独立实验验证；相分离体系中 IDR 的招募角色同样缺乏结构层面的预测工具
   - **核心假设**：XL-MS 约束 + AlphaFold 折叠域模型 + 粗粒化 MD 可预测凝聚体中 IDR 模块的空间位置和互作界面，从而产生可检验的招募功能假说
   - **相对本文的增量**：将 INTEGRATOR 思路从染色质重塑复合物迁移至相分离/凝聚体体系；引入多价互作网络分析；结合凝聚体特异性实验约束（如 FRAP、光漂白后恢复数据）
   - **初步方法**：选择已知相分离体系（如 NPM1、FUS、DDX4），收集 XL-MS 或 NMR 约束，AlphaFold 预测折叠域，AWSEM 或 HPS 粗粒化 MD 模拟，分析 IDR 模块的空间分布与互作热点
   - **验证方式**：与突变实验（IDR 截短/点突变）对比，检测凝聚体形成能力、招募效率变化；与 cryo-ET 或超分辨成像数据对比
   - **可能的失败模式**：XL-MS 在凝聚体体系中交联效率低；粗粒化力场对多价弱互作描述不足；IDR 构象系综过于宽泛导致预测分辨率不足
   - **创新状态**：unverified

2. **候选名称**：AWSEM-IDR 力场扩展——针对无序蛋白互作的粗粒化模型改进
   - **来源局限/观察**：AWSEM 主要针对折叠蛋白设计，本文未讨论其对 IDR 构象采样的准确性；IDR 介导互作需要更精细的静电/疏水/芳香族相互作用描述
   - **核心假设**：在 AWSEM 框架中引入 IDR 特异性能量项（如芳香族 π-π 相互作用、电荷模式、链刚柔性），可提高 IDR 介导互作模拟的准确性
   - **相对本文的增量**：从「应用 AWSEM」到「改进 AWSEM」；直接面向 IDP/IDR 互作模拟需求
   - **初步方法**：基于 IDR 序列特征（低复杂度区域、电荷分布、芳香族含量）设计能量项；在已知 IDR 互作体系（如组蛋白尾、转录因子激活域）上训练和验证
   - **验证方式**：与全原子 MD（如 ff14IDPSFF、CHARMM36m）对比构象系综；与 NMR 化学位移、SAXS 数据对比
   - **可能的失败模式**：粗粒化模型无法捕捉 IDR 的精细构象偏好；能量项参数化过拟合特定体系
   - **创新状态**：unverified

3. **候选名称**：整合建模在「共享亚基」复合物家族中的泛化——从 INO80 到 SWR1/NuA4
   - **来源局限/观察**：INO80 亚基与 SWR1、NuA4 等复合物共享，本文未探讨共享亚基在不同复合物中的构象差异；这限制了模型对相关复合物的适用性
   - **核心假设**：共享亚基在不同复合物中采用不同构象状态，整合建模可预测这些构象差异并解释功能特异性
   - **相对本文的增量**：从单一复合物到复合物家族比较；引入构象状态分析
   - **初步方法**：对 INO80、SWR1、NuA4 分别运行 INTEGRATOR 流程，比较共享亚基（如 Rvb1/2、Arp4、Act1）的构象差异
   - **验证方式**：与交联数据差异分析对比；与功能实验（不同复合物的染色质重塑活性差异）关联
   - **可能的失败模式**：共享亚基构象差异可能小于建模精度；不同复合物的 XL-MS 数据可比性差
   - **创新状态**：unverified

4. **候选名称**：IDR 介导的「招募-组装」动态过程模拟——从静态结构到动态组装路径
   - **来源局限/观察**：本文提供的是静态整合结构，未模拟 IDR 模块的招募动态过程；IDR 介导的组装本质上是动态过程
   - **核心假设**：在 INTEGRATOR 结构基础上，结合增强采样 MD 或动力学模拟，可揭示 IDR 模块招募其他亚基的动态路径和中间态
   - **相对本文的增量**：从静态结构到动态机制；直接关联 IDR 介导组装的时间维度
   - **初步方法**：以 INTEGRATOR 输出结构为起点，用 AWSEM 或全原子 MD 模拟 IDR 模块的招募过程；分析自由能景观和过渡态
   - **验证方式**：与单分子 FRET、stopped-flow 动力学实验对比；与突变体动力学变化对比
   - **可能的失败模式**：IDR 构象空间巨大导致采样不足；招募过程时间尺度超出模拟能力
   - **创新状态**：unverified