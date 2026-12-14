# 研究价值与阅读优先级筛选

2026-12-14。输入：[多标准质量筛选87条](../QualityScreening/Included.csv)，源提交 `e6af2a219933c21a269b5500d649916c93f417cf`。本阶段针对[101项调研问题](../../Research/ResearchQuestions.md)及[现有研究空白](../../Analysis/ResearchGap.md)，目标为建筑空间Agent Benchmark（空间理解、导航、任务规划与执行、BIM和人机协同）。不是再按刊物级别排序，也不是最终纳入或正式质量评价。

## 判定规则

- A 核心必读：直接对应建筑/BIM/XR/实际作业，且有可复用任务定义、真值、评价器、系统性实验或人员对照；或者虽为通用研究，但能提供不可轻易替代的关键评测协议。优先读取任务、数据、指标及实验章节，核对版本、开放数据与代码。
- B 按需选读：补充独特的指标、数据标注、某类环境、基线或实现；只需根据子任务需求和证据缺口读相关章节，暂不安排全文精读。
- C 暂缓阅读：与A/B已有研究高度重叠，或仅涉及静态问答、单一底层能力、离线预测、通用方法，当前边际收益较低。暂缓不是排除或低质量断言。

四个判定维度：与建筑现场/人机协同任务的直接相关性、任务及评价的可迁移性、证据与实验设计的可追溯性、相对其他文献的新增信息。采用逐条定性判定，不人为设定篇数配额、不编造数值评分；一篇按一个主主题归类，可能涉及多个RQ。P1/P2为既有资格核查优先级，不直接决定本轮A/B/C。

|阅读级别|P1|P2|合计|
|---|---:|---:|---:|
|核心必读|22|8|30|
|按需选读|4|26|30|
|暂缓阅读|1|26|27|
|合计|27|60|87|

|主主题|必读|选读|暂缓|
|---|---:|---:|---:|
|通用任务规划与执行评价|3|5|6|
|空间理解、导航与重建环境|9|8|14|
|BIM操作与工程真值|6|3|3|
|人员协同、任务进度与主动辅助|7|12|3|
|现场作业、巡检与人员实验|5|2|1|

## 第一批阅读顺序（12篇）

先建立可迁移任务和评价协议，再覆盖建筑现场、XR、人机协同和IFC工具任务。该顺序为项目执行建议，而非研究质量排名。

|编号|文献|主要用途|
|---|---|---|
|P001|[Embodied Agent Interface: Benchmarking LLMs for Embodied Decision Making](https://arxiv.org/html/2410.07166v3)|通用任务规划与执行评价|
|P002|[EmbodiedBench](https://arxiv.org/html/2502.09560v2)|通用任务规划与执行评价|
|P006|[PARTNR](https://arxiv.org/pdf/2411.00081)|人员协同、任务进度与主动辅助|
|P013|[CapNav](https://makeabilitylab.cs.washington.edu/media/publications/Su_CapnavBenchmarkingVisionLanguageModelsOnCapabilityConditionedIndoorNavigation_CVPR2026.pdf)|空间理解、导航与重建环境|
|P036|[Automating on-site object inspection with a quadruped robot and BIM](https://www.sciencedirect.com/science/article/pii/S0926580525006119)|现场作业、巡检与人员实验|
|P038|[AI-Powered Conversational Assistance in Augmented Reality for Multi-Step Tasks](https://ieeexplore.ieee.org/abstract/document/11457520)|现场作业、巡检与人员实验|
|P053|[Multi-agent framework for schema-guided reasoning and tool-augmented interaction with IFC models](https://www.sciencedirect.com/science/article/pii/S0926580526001299)|BIM操作与工程真值|
|P100|[Habitat 3.0: A Co-Habitat for Humans, Avatars, and Robots](https://proceedings.iclr.cc/paper_files/paper/2024/file/430894999584d0bd358611e2ecf00b15-Paper-Conference.pdf)|人员协同、任务进度与主动辅助|
|P177|[A Metadata-Grounded LLM Framework for Conversational BIM Information Retrieval in Immersive VR Environments](https://www.mdpi.com/2075-5309/16/16/3168)|BIM操作与工程真值|
|P1330|[IndEgo: A Dataset of Industrial Scenarios and Collaborative Work for Egocentric Assistants](https://arxiv.org/html/2511.19684v1)|人员协同、任务进度与主动辅助|
|P008|[IFC-Bench v2 / Agentic Search for BIM Information Extraction: Systematic Evaluation](https://www.sciencedirect.com/science/article/pii/S0926580526005017)|BIM操作与工程真值|
|P070|[Long-Horizon Planning for Multi-Agent Robots in Partially Observable Environments (MAP-THOR)](https://arxiv.org/html/2407.10031v1)|通用任务规划与执行评价|

## 文件入口

- [核心必读 30篇](MustRead.md) · [CSV](MustRead.csv)
- [按需选读 30篇](SelectiveRead.md) · [CSV](SelectiveRead.csv)
- [暂缓阅读 27篇](Deferred.md) · [CSV](Deferred.csv)
- [全部87条逐项判定及理由](Decisions.csv)

## 证据与限制

本轮依据此前资格核查的关键正文记录和已整理研究问题，未重新逐篇下载全文、运行评价器或核实最新出版版本；既有证据中的版本差异、方法局限和可能的发表信息错误继续保留。阅读清单不能作为最终纳入结果或实际实验结论。未通过上一轮质量筛选的53条、未通过正文资格的16条及原始文献库均不变。若后续发现直接相关的新文献、关键证据缺失或题目范围改变，可重新评定。尚无第二评审者，分类为本轮项目导向判断。
