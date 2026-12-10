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
