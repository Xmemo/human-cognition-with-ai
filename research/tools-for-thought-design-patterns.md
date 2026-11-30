# Tools for Thought｜Design Patterns & Watchlist / 认知增强工具与设计模式

Updated 2026-11-29. Companion to R1/R2/R3/R4/R6 and the [canonical evidence baseline](baseline-2026-08-29.en.md). This is a design-resource index, not a new evidence baseline. Priority means relevance to research/design, not evidence quality. / 优先级指研究价值，不代表实证等级；不自动修改证据基线。

## Standing watch / 持续观察

| Priority | Source | What to monitor / 跟踪内容 |
|---|---|---|
| P0 | [Microsoft Research Tools for Thought](https://www.microsoft.com/en-us/research/project/tools-for-thought/) · [publications](https://www.microsoft.com/en-us/research/project/tools-for-thought/publications/) · [tools](https://www.microsoft.com/en-us/research/project/tools-for-thought/tools/) | New prototypes, interaction experiments, publications / 新原型、实验和论文 |
| P0 | [CHI workshops](https://www.microsoft.com/en-us/research/project/tools-for-thought/workshops/) | 2025–2026 workshop contributions, subsequent papers and implementations / 会议论文与实现 |
| P0 | [Advait Sarkar](https://www.microsoft.com/en-us/research/people/advait/) | Provocation, cognitive agency, design / 思考挑战与主体性 |
| P0 | [MIT Critical Inker](https://www.media.mit.edu/projects/critical-inker/overview/) · [preprint](https://arxiv.org/abs/2604.07167) | Argument feedback, Socratic writing, further evaluation/code availability / 论证式写作、代码和验证进展 |
| P0 | [Matthew Dennis](https://www.4tu.nl/ethics/members/matthew-dennis/) · [2020 Stoic app paper](https://doi.org/10.1515/humaff-2020-0048) · [2021 Digital Well-Being](https://doi.org/10.1007/s11948-021-00307-8) | Adjacent field: digital self-cultivation, ethics, practical applications / 数字自我修习与伦理；理论研究，不当作干预实证 |
| P1 | [Semantic Reader Open Research Platform](https://openreader.semanticscholar.org/) | Augmented reading, contextual definitions, navigation / 增强阅读 |
| P1 | [Readwise Mastery](https://docs.readwise.io/highlights/guides/mastery) | Retrieval practice and spaced review in real product / 提取练习和间隔复习 |
| P1 | [Kialo Edu](https://www.kialo-edu.com/) · [NotebookLM](https://notebooklm.google.com/) | Argument maps; source-grounded study workflows / 论证地图、基于资料的学习流程 |

## Pattern cards / 设计模式索引

| ID | Pattern / 机制 | Reference tool or study | Concrete interaction / 交互 | Evidence and boundary / 证据边界 |
|---|---|---|---|---|
| T01 | Human-first / 先形成判断 | ExtendAI vs RecommendAI ([MSR](https://www.microsoft.com/en-us/research/project/tools-for-thought/)) | Record rationale, then receive feedback and revise / 先写判断，再看反馈 | Small decision study; effort and anchoring trade-offs |
| T02 | Cognitive forcing / 有条件的认知摩擦 | [Buçinca et al. 2021](https://www.iis.seas.harvard.edu/papers/2021/bucinca2021trust.shtml) | On-demand advice or initial decision; delay is optional and not default recommendation / 按需显示或先判断 | Controlled task study; reliance may decrease; acceptability and individual differences |
| T03 | Provocations / 微型质疑 | [Drosos et al. 2025](https://arxiv.org/abs/2501.17247) | Attach alternatives or critiques to AI suggestions / 在建议旁附反例与替代视角 | Task-specific evaluation; no established long-term transfer |
| T04 | Argument map + Socratic feedback / 论证图与追问 | [Critical Inker](https://arxiv.org/abs/2604.07167), [Kialo](https://www.kialo-edu.com/) | Extract claims and premises, ask writer to examine gaps / 可视化前提并由作者修订 | Critical Inker preprint/prototype, preliminary evaluation; Kialo product affordance, not proof of effect |
| T05 | Scaffolding / 支架式提示 | [Bastani et al. 2025 PNAS](https://doi.org/10.1073/pnas.2422633122) · [study data/code](https://github.com/obastani/GenAICanHarmLearning) | Hints instead of full solutions when goal is learning / 学习任务先提示后答案 | Field RCT in mathematics; assisted vs unassisted performance distinct; do not extrapolate to all tasks |
| T06 | Dynamic choice / 动态选项 | [Promptions official](https://www.microsoft.com/en-us/research/project/tools-for-thought/promptions-repository/) · [code](https://github.com/microsoft/Promptions) | Expose contextual parameters to user / 把生成方向显性化 | Open-source implementation; usability evidence not general agency outcome |
| T07 | Contextual reading / 上下文阅读 | [Semantic Reader](https://openreader.semanticscholar.org/) | Definitions and references inline rather than replacing the paper / 原文内补充术语与引用 | Platform/prototypes; component-specific validation needed |
| T08 | Active recall / 主动回忆 | [Readwise Mastery](https://docs.readwise.io/highlights/guides/mastery) · NotebookLM | Recall or quiz before reveal; optional spacing / 回忆再揭示 | Retrieval practice has wider evidence; product effect and life transfer not inferred |
| T09 | Human-controlled review / 人掌握核验 | [MSR publications](https://www.microsoft.com/en-us/research/project/tools-for-thought/publications/) | Evidence, alternatives, uncertainty, ability to reject / 核验来源与拒绝建议 | Design hypothesis; measure calibrated trust and independent understanding |

## Practice guide / 操作指南

Richard Banks and Sean Rintel, March 2026, [Better Thinking Through AI](https://www.microsoft.com/en-us/research/publication/better-thinking-through-ai-10-strategies-for-using-ai-to-improve-your-thinking/) ([PDF](https://www.microsoft.com/en-us/research/wp-content/uploads/2026/03/10-Strategies-Handout.pdf)). Verified against the one-page handout. Ten strategy summaries (paraphrases): ask questions; surface best practices; notice omissions; leverage user expertise; propose alternatives; anticipate outcomes; identify patterns; decompose tasks; find related material; support learning. / 十种策略：反向提问、寻找成熟方法、发现盲区、放大专业经验、给出替代方案、推演后果、识别模式、拆解任务、寻找关联资料、支持学习。Guide synthesizes research and prototypes, not ten independently validated interventions.

## Tracking procedure / 更新规则

Use existing weekly R4/R2/R6 scans as discovery inputs after this index is reviewed and merged; a separate automation is not required. For each new candidate record canonical URL, date, task, interaction sequence, implementation/demo/license availability, study design/sample/outcomes, limitations, relevant radar and transfer hypothesis. Distinguish commercial product, open-source implementation, lab prototype, conceptual argument, and controlled evidence. Do not infer efficacy from a demo; do not silently promote a design note into the evidence baseline. Verify repo access/license before reuse; no local installation or usability test performed in this initial pass.

For Self-Cultivation Lab, Control/Retention/Variance are useful assessment questions, not mandatory criteria for every archive or life-art product. Long-term tool reliance can be legitimate accessibility or extended cognition; test retention when independent skill formation is the aim. No requirement to add friction to routine tasks. Broader life outcomes need their own evidence.

## Companion project / 关联实验室

[Self-Cultivation Lab — Cultivate Yourself (PR #31)](https://github.com/Xmemo/CC-OPC-OS/pull/31) applies this index to digital tools for living. The philosophy and manifesto live there; empirical cognition evidence remains here. Matthew Dennis is retained as an adjacent archival source rather than a core manifesto reference. / 两库独立维护；本库为认知科学与交互设计的证据来源，实验室为价值与作品创作的转译端。
