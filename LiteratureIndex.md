# 首轮文献索引

2026-12-10。首轮 10 项 Benchmark / 数据集研究和 2 项 AR 人员实验参考，均已核查原始来源页面（不是全文精读或运行复现）。编号固定，新增研究继续编号。

|ID|研究|年份与类型|任务范围|原始来源及实现|
|---|---|---|---|---|
|P001|Embodied Agent Interface: Benchmarking LLMs for Embodied Decision Making|2024 NeurIPS；模块化评测|目标解释、子目标、动作、状态转换|[论文](https://arxiv.org/abs/2410.07166) · [官方文档](https://embodied-agent-eval.readthedocs.io/en/latest/overview.html) · [代码](https://github.com/embodied-agent-interface/embodied-agent-interface)|
|P002|EmbodiedBench|2025 ICML；交互评测|高层语义、低层导航/操作|[论文](https://proceedings.mlr.press/v267/yang25f.html) · [代码](https://github.com/EmbodiedBench/EmbodiedBench)|
|P003|OpenEQA|2024 CVPR；空间问答|历史观测、主动探索|[项目](https://open-eqa.github.io/) · [代码](https://github.com/facebookresearch/open-eqa)|
|P004|VSI-Bench / Thinking in Space|2025 CVPR；视频问答|视觉空间记忆、推理|[论文](https://arxiv.org/abs/2412.14171) · [项目](https://vision-x-nyu.github.io/thinking-in-space.github.io/)|
|P005|Habitat Navigation Challenge 2023|2023；仿真导航挑战|ObjectNav、ImageNav|[官方仓库](https://github.com/facebookresearch/habitat-challenge) · [指标协议](https://eval.ai/web/challenges/challenge-page/1615/evaluation)|
|P006|PARTNR|2025 ICLR（2024 预印本）；协作规划评测|多智能体任务、人类参与|[论文](https://arxiv.org/abs/2411.00081) · [项目](https://aihabitat.org/partnr/) · [代码](https://github.com/facebookresearch/partnr-planner)|
|P007|HoloAssist|2023 ICCV；真实人员数据集与子任务评测|操作错误、干预、手部预测|[项目/数据](https://holoassist.github.io/) · [微软研究](https://www.microsoft.com/en-us/research/publication/holoassist-an-egocentric-human-interaction-dataset-for-interactive-ai-assistants-in-the-real-world/)|
|P008|IFC-Bench v2 / Agentic Search for BIM Information Extraction: Systematic Evaluation|2026 Automation in Construction；BIM QA|属性、聚合、几何、缺失信息|[论文 DOI](https://doi.org/10.1016/j.autcon.2026.107260) · [数据说明](https://huggingface.co/datasets/sylvainHellin/ifc-bench/blob/main/README.md)|
|P009|BIM-Edit|2026 arXiv；IFC 编辑评测|增删改、几何/语义/拓扑|[论文](https://arxiv.org/abs/2606.20146) · [任务数据](https://huggingface.co/datasets/BIM-Edit/BIM-Edit-Tasks)|
|P010|AEC-Bench|2026 arXiv；工程文档 Agent 评测|图纸、跨图纸、项目协调|[论文](https://arxiv.org/abs/2603.29199) · [代码](https://github.com/nomic-ai/aec-bench) · [数据](https://huggingface.co/datasets/nomic-ai/aec-bench)|
|P011|Augmented reality on industrial assembly line: Impact on effectiveness and mental workload|2022；真实人员实验|AR 与计算机指导、时间、错误、认知负荷|[论文索引](https://pubmed.ncbi.nlm.nih.gov/35561532/)|
|P012|Comparing Head-Mounted and Handheld Augmented Reality Instructions for Manual Assembly Tasks Under Increasing Spatial Task Complexity|2026；真实人员实验|三种设备、三类空间复杂度|[ACM](https://doi.org/10.1145/3820253.3831407)|

P010 同样具备 Benchmark 设计，纳入工程任务参考，但非现场物理执行。上述研究以 Reported 层为主；P005 已核查导航指标源码。P011/P012 属于实验方法参考，不计为 Agent Benchmark。未下载全量数据，未运行评价器。

## 实际首轮检索记录
日期均为 2026-12-10，方式为公开网页检索。以下为实际使用的主题检索式（未获得完整检索引擎结果计数）。
|ID|检索式|保留项|
|---|---|---|
|S001|Embodied Agent Interface benchmark goal interpretation subgoal decomposition action sequencing transition modeling NeurIPS 2024|P001|
|S002|EmbodiedBench benchmark 1128 tasks embodied agents 2025|P002|
|S003|OpenEQA embodied question answering benchmark 1600 180 environments|P003|
|S004|PARTNR benchmark planning reasoning human robot collaboration 100000 tasks|P006|
|S005|HoloAssist egocentric human interaction dataset task guidance 2023|P007|
|S006|IFC-Bench V2 Hellin IFC benchmark 1027 Automation in Construction|P008|
|S007|BIM-Edit benchmark IFC model editing arxiv 2606.20146|P009|
|S008|AEC-Bench construction agent benchmark arxiv 2603.29199|P010|
|S009|Thinking in Space how multimodal large language models see remember recall spaces VSI Bench CVPR 2025|P004|
|S010|Habitat challenge objectnav success SPL navigation metric official|P005|

后续需补充无指定论文名的广泛检索及双向引用追踪；本轮存在种子选择偏差，不能据此声明领域覆盖完备。

## 新仓库复核与补充检索（2026-12-10）
实际公开检索主题：EAI、EmbodiedBench、PARTNR、OpenEQA、HoloAssist、BIM Agent Benchmark / IFC-Bench / BIM-Edit / AEC-Bench、VSI-Bench、Habitat SPL，以及 `construction augmented reality assembly task human study benchmark task guidance time errors NASA TLX`（纳入 P011/P012）。IFC-Bench v2.0.4 的 QA、模型数和答案变化见 Round01-Analysis.md；无完整检索数量，未进行穷尽式检索。BIM-Edit、AEC-Bench 的 arXiv HTML 全文入口本轮无法打开，使用摘要及官方数据说明。

## 第二轮扩展（2026-12-10）

|ID|研究|年份与类型|方向|原始来源|
|---|---|---|---|---|
|P013|CapNav|2026 CVPR|能力条件导航|[原始来源](https://makeabilitylab.github.io/CapNav/)|
|P014|SafeAgentBench|2024 预印本（发表版本待核对）|安全任务规划|[原始来源](https://safeagentbench.github.io/)|
|P015|ToolSandbox|2024 预印本|有状态工具交互|[原始来源](https://arxiv.org/abs/2408.04682)|
|P016|τ-bench|2024 预印本|工具与用户交互|[原始来源](https://arxiv.org/abs/2406.12045)|
|P017|τ²-bench|2025 预印本|双主体共享状态|[原始来源](https://arxiv.org/abs/2506.07982)|
|P018|ALFRED|2020 CVPR|长程具身任务|[原始来源](https://askforalfred.com/)|
|P019|TEACh|2022|对话式具身任务|[原始来源](https://teachingalfred.github.io/)|
|P020|BEHAVIOR-1K|2023 CoRL 论文集|状态目标与物理仿真|[原始来源](https://proceedings.mlr.press/v205/li23a.html)|
|P021|OSWorld|2024 NeurIPS|真实软件操作|[原始来源](https://os-world.github.io/)|
|P022|AgentBench|2024 ICLR|通用智能体|[原始来源](https://arxiv.org/abs/2308.03688)|
|P023|LIVIN|2026 预印本|真实空间数字孪生|[原始来源](https://arxiv.org/abs/2610.12069)|
|P024|BIM-ARDM|2022 Buildings|真实建筑巡检人员实验|[原始来源](https://doi.org/10.3390/buildings12020140)|
|P025|Ego-Exo4D|2024 CVPR / 2025 IJCV|真实作业多视角数据|[原始来源](https://link.springer.com/article/10.1007/s11263-025-02557-6)|
|P026|ScanNet|2017 CVPR|空间感知数据|[原始来源](https://www.scan-net.org/ScanNet/)|
|P027|Matterport3D|2017 3DV|建筑级空间数据|[原始来源](https://3dvision.princeton.edu/projects/2017/Matterport3D/)|
|P028|BIBIMBAP|2026 EC3 / 预印本|IFC CRUD 编程评价|[原始来源](https://ec-3.org/publication/ec32026_271/)|
|P029|Production BIM Workflows Using Agentic Automation|2026 Buildings|生产 BIM 工作流|[原始来源](https://www.mdpi.com/2075-5309/16/21/4183)|
|P030|How Human–Robot Interaction Can Influence Task Performance and Perceived Cognitive Load at Different Support Conditions|2025 Information|人机实验统计方法|[原始来源](https://www.mdpi.com/2078-2489/16/5/374)|

P024、P030 为人员实验参考，P025–P027 为数据与感知评价参考；不计作完整 Agent Benchmark。实际检索主题：long horizon embodied benchmark、BIM construction inspection AR user study、multi floor capability conditioned navigation、stateful tool use benchmark、egocentric human activity dataset、BIM editing benchmark、indoor RGB-D dataset。公开搜索未提供完整筛查计数；未穷尽引文链。

### 补充与引用关联（第三批）
|ID|研究|年份与类型|任务范围|原始来源|
|---|---|---|---|---|
|P031|BIMgent / Generating Building Information Models via computer-use agents|2026 在线发表 / 2027 卷期；2025 workshop|平面图到 BIM GUI 建模|[期刊](https://doi.org/10.1016/j.autcon.2026.107302) · [代码](https://github.com/ZihanDDD/BIMgent)|
|P032|Room-to-Room (R2R)|2018 CVPR|人类导航指令与视觉导航|[项目](https://bringmeaspoon.org/)|
|P033|SciHorizon-eLab|2026 预印本|实验室规程编译、仿真认证及人机作业|[论文](https://arxiv.org/abs/2609.30971) · [项目](https://github.com/SciHorizon-elab/SciHorizon-elab)|

检索关联：P032 使用 P027 Matterport3D；P028 正文 Introduction 引用 P031 的 2025 workshop 版本；P029 Related Work 讨论 P009 BIM-Edit 及其他 BIM 评价。P033 通过可重复实验与 Agent 评价检索发现。仅完成上述局部关联，未完成所有论文的前向/后向引用追踪。
