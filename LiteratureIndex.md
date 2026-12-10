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

## 第三轮研究空白专项检索（P034–P044）

|ID|研究|年份与类型|方向|原始来源|
|---|---|---|---|---|
|P034|OBRNIT: Ontology for BIM-Based Robotic Navigation and Inspection Tasks|2024 Buildings|BIM 导航与巡检本体|[原始来源](https://www.mdpi.com/2075-5309/14/8/2274)|
|P035|Mixed Reality Assembly Orchestration for cross-laminated timber construction driven by zero-shot vision and LLM-based reasoning|2026 Automation in Construction|BIM+视觉+LLM+MR+执行|[原始来源](https://www.sciencedirect.com/science/article/pii/S0926580526003468)|
|P036|Automating on-site object inspection with a quadruped robot and BIM|2025/2026 期刊条目（卷期待核实）|现场自动巡检|[原始来源](https://www.sciencedirect.com/science/article/pii/S0926580525006119)|
|P037|MAESTRO: Fine-Tuned Multiagent Large Action Model-Based GenAI Assistant Integrating IoT Sensing, Smart Control, and Extended Reality for Human-Building Interaction|2026 ASCE|XR 建筑交互 Agent|[原始来源](https://doi.org/10.1061/JCCEE5.CPENG-7915)|
|P038|AI-Powered Conversational Assistance in Augmented Reality for Multi-Step Tasks|2026 IEEE VR|真实人员多步骤 AR 助手|[原始来源](https://ieeexplore.ieee.org/abstract/document/11457520)|
|P039|UndergrBench: Multimodal large language model benchmark for intelligent construction in underground engineering|2026 Automation in Construction|地下工程 MLLM 能力评测|[原始来源](https://www.sciencedirect.com/science/article/pii/S0926580526002384)|
|P040|ConstrucSim: A Reproducible Platform for Dexterous Humanoid Robot Perception, Planning, and Contact in Construction|2026 ASCE|施工机器人感知、规划及接触|[原始来源](https://doi.org/10.1061/9780784486979.005)|
|P041|Enabling spatial intelligence in the AEC lifecycle: a framework and review of large language models|2026 Artificial Intelligence Review|AEC 空间智能综述|[原始来源](https://doi.org/10.1007/s10462-026-11737-w)|
|P042|Vision-language model-based intelligent assistant for onsite construction safety inspection|2026 Automation in Construction（DOI 年 2025）|现场安全巡检助手|[原始来源](https://doi.org/10.1016/j.autcon.2025.106728)|
|P043|SafeBuild-Bench: A Temporal-Robust Construction Safety Benchmark with Graph-Enhanced Data Mining|2026 KDD|施工安全时序/站点泛化|[原始来源](https://doi.org/10.1145/3770855.3817581)|
|P044|AI Agent Framework Research for Dynamic BIM Query via Retrieval-Augmented Code Generation for IFC|2026 Buildings|BIM 查询工具与纠错|[原始来源](https://www.mdpi.com/2075-5309/16/14/2786)|

本轮为研究空白验证与候选扩展。P034 核查正文，P041 核查出版商摘要，其余主要来自出版商摘要/检索结果，不计为全文精读；部分出版商全文访问失败。实际检索主题：real world construction site embodied agent BIM AR navigation inspection；construction robot BIM navigation inspection；underground construction MLLM benchmark；AR AI task guidance worker。详见 Round03-Construction.md。

## 第四轮关键词扩展（2026-12-10）

新增 53 项来源可追溯的候选/初步纳入研究。此次仅做题名、摘要、项目或出版记录筛选，未完成全文质量审查。年份不明确或版本重合者已标注；不同版本独立记录但不等同不同 Benchmark。完整分类、用途和检索式见 [Search/Round04.md](Search/Round04.md)。

|ID|研究|年份|类型|方向|来源|
|---|---|---|---|---|---|
|P045|AsgardBench: Evaluating Visually Grounded Interactive Planning Under Minimal Feedback|2026|Benchmark|D01,D04|[原始/项目来源](https://www.microsoft.com/en-us/research/blog/asgardbench-a-benchmark-for-visually-grounded-interactive-planning/)|
|P046|When Robots Do the Chores: A Benchmark and Agent for Long-Horizon Household Task Execution|2026|预印本/Benchmark|D01,D04,D05|[原始/项目来源](https://arxiv.org/abs/2605.14504)|
|P047|HRIBench: Benchmarking Interaction-Centric Human-Robot Collaboration|2026|预印本/Benchmark|D06|[原始/项目来源](https://arxiv.org/abs/2607.13056)|
|P048|Embodied Playground: A Long-Horizon Agentic Robotics Benchmark for Physical, Strategic, and Spatial Reasoning|2026|预印本/Benchmark|D01,D04,D05|[原始/项目来源](https://arxiv.org/abs/2610.27039)|
|P049|Long-horizon embodied manipulation: a survey of methods, trends, and challenges|2026|综述|D01,D04|[原始/项目来源](https://link.springer.com/article/10.1007/s44336-026-00048-x)|
|P050|Human–Robot Teaming: A Comprehensive Survey on Collaboration, Communication, and Cognition|2026|综述|D06|[原始/项目来源](https://doi.org/10.1145/3776548)|
|P051|Comprehensive benchmark of large language models for construction engineering and management (CemEval)|2026|Benchmark|D08|[原始/项目来源](https://www.sciencedirect.com/science/article/pii/S0926580526003420)|
|P052|Pro2Assist: Continuous Step-aware Proactive Assistance with Multi-modal Egocentric Perception for Long-horizon Procedural Tasks|2026|方法及实验|D06,D07|[原始/项目来源](https://doi.org/10.1145/3832022)|
|P053|Multi-agent framework for schema-guided reasoning and tool-augmented interaction with IFC models|2026|方法及实验|D05,D08|[原始/项目来源](https://www.sciencedirect.com/science/article/pii/S0926580526001299)|
|P054|Reliable LLM-driven BIM automation through capability-based multi-dimensional evaluation|2026|Benchmark/方法|D05,D08|[原始/项目来源](https://www.sciencedirect.com/science/article/abs/pii/S0926580526001512)|
|P055|Error Taxonomy and Failure Analysis of Large Language Models for BIM Scripting|2026|方法及实验|D05,D08|[原始/项目来源](https://doi.org/10.1061/9780784486979.036)|
|P056|Keep It in Mind: User Centric Continual Spatial Intelligence Reasoning in Egocentric Video Streams (UCS-Bench)|2026 ICML|Benchmark|D02,D07|[原始/项目来源](https://proceedings.mlr.press/v306/wang26je.html)|
|P057|API-Bank: A Comprehensive Benchmark for Tool-Augmented LLMs|2023|Benchmark|D05|[原始/项目来源](https://arxiv.org/abs/2304.08244)|
|P058|SQA3D: Situated Question Answering in 3D Scenes|2023|Benchmark|D02|[原始/项目来源](https://arxiv.org/abs/2210.07474)|
|P059|ScanQA: 3D Question Answering for Spatial Scene Understanding|2022 CVPR|Benchmark|D02|[原始/项目来源](https://arxiv.org/abs/2112.10482)|
|P060|GOAT-Bench: A Benchmark for Multi-Modal Lifelong Navigation|2024 CVPR|Benchmark|D03|[原始/项目来源](https://mukulkhanna.github.io/goat-bench/)|
|P061|ALFWorld: Aligning Text and Embodied Environments for Interactive Learning|2021 ICLR|Benchmark/环境|D01,D04,D05|[原始/项目来源](https://ai2thor.allenai.org/publications/)|
|P062|Constrained natural language action planning for resilient embodied systems|2026|方法及实验|D04,D05|[原始/项目来源](https://www.nature.com/articles/s44387-026-00117-y)|
|P063|CaptainCook4D: A Dataset for Understanding Errors in Procedural Activities|2024 NeurIPS|数据集/Benchmark|D06,D07|[原始/项目来源](https://proceedings.nips.cc/paper_files/paper/2024/hash/f4a04396c2ed1342a5d8d05e94cb6101-Abstract-Datasets_and_Benchmarks_Track.html)|
|P064|Ego4D Goal-Step: Toward Hierarchical Understanding of Procedural Activities|2023 NeurIPS|数据集/Benchmark|D06,D07|[原始/项目来源](https://github.com/facebookresearch/ego4d-goalstep)|
|P065|EgoProceVQA|2026|Benchmark|D07|[原始/项目来源](https://z1oong.github.io/EgoProceVQA/)|
|P066|EgoPlan-Bench: Benchmarking Multimodal Large Language Models for Human-Level Planning|2026期刊；早期预印本|Benchmark|D04,D07|[原始/项目来源](https://chenyi99.github.io/ego_plan/)|
|P067|EgoPlan-Bench2: A Benchmark for Multimodal Large Language Model Planning in Real-World Scenarios|2026期刊；2024预印本|Benchmark|D04,D07|[原始/项目来源](https://link.springer.com/article/10.1007/s11263-026-02826-y)|
|P068|EmbodiedEval: Evaluate Multimodal LLMs as Embodied Agents|2025预印本；2026 workshop|Benchmark|D01,D05|[原始/项目来源](https://arxiv.org/abs/2501.11858)|
|P069|LoTa-Bench: Benchmarking Language-oriented Task Planners for Embodied Agents|2024 ICLR|Benchmark|D04|[原始/项目来源](https://proceedings.iclr.cc/paper_files/paper/2024/hash/e91fb65c6324a984ea9ef39a5b84af04-Abstract-Conference.html)|
|P070|Long-Horizon Planning for Multi-Agent Robots in Partially Observable Environments (MAP-THOR)|2024 NeurIPS|Benchmark/方法|D04,D06|[原始/项目来源](https://proceedings.neurips.cc/paper_files/paper/2024/hash/7d6e85e88495104442af94c98e899659-Abstract-Conference.html)|
|P071|Assembly101: A Large-Scale Multi-View Video Dataset for Understanding Procedural Activities|2022 CVPR|数据集/Benchmark|D06,D07|[原始/项目来源](https://assembly-101.github.io/)|
|P072|The Berkeley Function Calling Leaderboard (BFCL): From Tool Use to Agentic Evaluation of Large Language Models|2025 ICML|Benchmark|D05|[原始/项目来源](https://proceedings.mlr.press/v267/patil25a.html)|
|P073|Multi3DRefer: Grounding Text Description to Multiple 3D Objects|2023 ICCV|Benchmark|D02|[原始/项目来源](https://3dlg-hcvc.github.io/multi3drefer/)|
|P074|MuEP: A Multimodal Benchmark for Embodied Planning with Foundation Models|2024 IJCAI|Benchmark|D04|[原始/项目来源](https://ijcai.org/proceedings/2024/15)|
|P075|HM3D-OVON: A Dataset and Benchmark for Open-Vocabulary Object Goal Navigation|2024 IROS|Benchmark|D03|[原始/项目来源](https://arxiv.org/abs/2409.14296)|
|P076|AgentDojo: A Dynamic Environment to Evaluate Prompt Injection Attacks and Defenses for LLM Agents|2024 NeurIPS|Benchmark|D05|[原始/项目来源](https://papers.nips.cc/paper_files/paper/2024/hash/97091a5177d8dc64b1da8bf3e1f6fb54-Abstract-Datasets_and_Benchmarks_Track.html)|
|P077|SOON: Scenario Oriented Object Navigation With Graph-Based Exploration|2021 CVPR|Benchmark|D03|[原始/项目来源](https://openaccess.thecvf.com/content/CVPR2021/html/Zhu_SOON_Scenario_Oriented_Object_Navigation_With_Graph-Based_Exploration_CVPR_2021_paper.html)|
|P078|ScanRefer: 3D Object Localization in RGB-D Scans Using Natural Language|2020 ECCV|Benchmark|D02|[原始/项目来源](https://daveredrum.github.io/ScanRefer/)|
|P079|StableToolBench: Towards Stable Large-Scale Benchmarking on Tool Learning of Large Language Models|2024 ACL Findings|Benchmark|D05|[原始/项目来源](https://aclanthology.org/2024.findings-acl.664/)|
|P080|Plan, Watch, Recover: A Benchmark and Architectures for Proactive Procedural Assistance (EgoProactive / Pro2Bench)|2026|预印本/Benchmark|D06,D07|[原始/项目来源](https://huggingface.co/papers/2606.04970)|
|P081|REVERIE: Remote Embodied Visual Referring Expression in Real Indoor Environments|2020 CVPR|Benchmark|D03|[原始/项目来源](https://doi.org/10.1109/CVPR42600.2020.01000)|
|P082|MMSI-Bench: A Benchmark for Multi-Image Spatial Intelligence|2026 ICLR|Benchmark|D02|[原始/项目来源](https://proceedings.iclr.cc/paper_files/paper/2026/hash/fe5d4bd3e2af823701b5d8f70a3c7602-Abstract-Conference.html)|
|P083|3DSRBench: A Comprehensive 3D Spatial Reasoning Benchmark|2024预印本|Benchmark|D02|[原始/项目来源](https://3dsrbench.github.io/)|
|P084|Vision-and-Language Navigation in Continuous Environments (VLN-CE)|2020|Benchmark/环境|D03|[原始/项目来源](https://github.com/jacobkrantz/VLN-CE)|
|P085|Room-Across-Room (RxR): Multilingual Vision-and-Language Navigation with Dense Spatiotemporal Grounding|2020|Benchmark|D03|[原始/项目来源](https://ai.google.com/research/rxr/)|
|P086|Ego4D: Around the World in 3,000 Hours of Egocentric Video|2022 CVPR|数据集/Benchmark|D07|[原始/项目来源](https://ego4d-data.org/docs/)|
|P087|A Benchmark for Interactive Augmented Reality Instructions for Assembly Tasks|2015|AR 实验基准|D06,D07|[原始/项目来源](https://www.media.mit.edu/publications/a-benchmark-for-interactive-augmented-reality-instructions-for-assembly-tasks/)|
|P088|Framing the Scene: An Examination of Augmented Reality Head Worn Displays in Construction Assembly Tasks|2020|人员实验|D06,D07,D08|[原始/项目来源](https://ieeexplore.ieee.org/abstract/document/9090631)|
|P089|Cost-effective and minimal-intervention BIM information retrieval via condensed multi-LLM agent code generation|2025/2026|方法及实验|D05,D08|[原始/项目来源](https://www.sciencedirect.com/science/article/abs/pii/S0926580525006259)|
|P090|An Agentic AI and LLM-Based Framework for Probabilistic Cost Estimation from Fragmented BIM Data|2026|方法及实验|D05,D08|[原始/项目来源](https://www.mdpi.com/3042-4720/2/3/8)|
|P091|A comprehensive review of recent advancements in vision-and-language navigation|2026|综述|D03|[原始/项目来源](https://link.springer.com/article/10.1007/s10791-026-09977-z)|
|P092|Spatial Causal Prediction in Video (SCP-Bench)|2025/2026|Benchmark|D02|[原始/项目来源](https://guangstrip.github.io/SCP-Bench/)|
|P093|A multi-user multi-robot multi-goal multi-device human-robot interaction manipulation benchmark|2025|Benchmark/人员实验|D06|[原始/项目来源](https://www.frontiersin.org/journals/robotics-and-ai/articles/10.3389/frobt.2025.1528754/full)|
|P094|Evolutionary perspectives on the evaluation of LLM-based AI agents: a comprehensive survey|2026|综述|D05|[原始/项目来源](https://journal.hep.com.cn/fcs/EN/10.1007/s11704-026-51590-2)|
|P095|AgentDyn: A Dynamic Open-Ended Benchmark for Evaluating Prompt Injection Attacks of Real-World Agent Security System|2026|预印本/Benchmark|D05|[原始/项目来源](https://arxiv.org/abs/2602.03117)|
|P096|A Survey of Spatial Intelligence Benchmarks for MLLMs, VLAs, and World Models|年份待核查|综述索引|D02|[原始/项目来源](https://spatialintelligencesurvey.github.io/)|
|P097|A Survey on Evaluation of Embodied AI|年份待核查|综述索引|D01|[原始/项目来源](https://github.com/EmbodiedAISurvey/Embodied-AI-Eval-Survey)|

### 第四轮续：AEC 引用及专项核查

|ID|研究|年份|类型|方向|来源|
|---|---|---|---|---|---|
|P098|Text2BIM: Generating Building Models Using a Large Language Model-Based Multiagent Framework|2025/2026期刊；2024预印本|方法及实验|D08,D05|[来源](https://doi.org/10.1061/JCCEE5.CPENG-6386)|
|P099|Investigating the Use of ChatGPT for the Scheduling of Construction Projects|2023|方法及实验|D08,D04|[来源](https://www.mdpi.com/2075-5309/13/4/857)|
|P100|Habitat 3.0: A Co-Habitat for Humans, Avatars, and Robots|2024 ICLR|环境/Benchmark|D06,D01|[来源](https://proceedings.iclr.cc/paper_files/paper/2024/hash/430894999584d0bd358611e2ecf00b15-Abstract-Conference.html)|
|P101|A review of LLMs and their applications in the architecture, engineering and construction industry|2025|综述|D08|[来源](https://link.springer.com/article/10.1007/s10462-025-11241-7)|
|P102|Evaluating AI-Generated Durations in Construction Scheduling Using Language Models: Insights from Industry Survey on Adoption, Challenges, and Future Prospects|2026|人员调查|D08,D04|[来源](https://doi.org/10.1061/9780784486962.043)|
|P103|Artificial Intelligence in Construction Project Management: A Systematic Literature Review of Cost, Time, and Safety Management|2026|综述|D08|[来源](https://www.mdpi.com/2075-5309/16/5/1061)|
|P104|EmbSpatial-Bench: Benchmarking Spatial Understanding for Embodied Tasks with Large Vision-Language Models|2024 ACL|Benchmark|D02|[来源](https://arxiv.org/abs/2406.05756)|
|P105|OmniSpatial: Towards Comprehensive Spatial Reasoning Benchmark for Vision Language Models|2026 ICLR|Benchmark|D02|[来源](https://arxiv.org/abs/2506.03135)|
|P106|HomeSafeBench: A Benchmark for Embodied Vision-Language Models in Free-Exploration Home Safety Inspection|2025预印本|Benchmark|D01,D05,D08|[来源](https://arxiv.org/abs/2509.23690)|
|P107|IS-Bench: Evaluating Interactive Safety of VLM-Driven Embodied Agents in Daily Household Tasks|2026 AAAI；2025预印本|Benchmark|D01,D04,D05|[来源](https://arxiv.org/abs/2506.16402)|
|P108|DialNav: Multi-turn Dialog Navigation with a Remote Guide|2025 ICCV|Benchmark|D03,D06|[来源](https://arxiv.org/abs/2509.12894)|
|P109|EgoTaskQA: Understanding Human Tasks in Egocentric Videos|2022 NeurIPS|Benchmark|D02,D07|[来源](https://arxiv.org/abs/2210.03929)|

另见 [Search/CandidateQueue.md](Search/CandidateQueue.md)：经综述及索引发现、待逐篇核实的候选条目，不计入 P 文献数量。

## 来源核查与专项扩展（2026-12-10）

|ID|研究|年份|类型|方向|来源|用途|原候选编号|
|---|---|---|---|---|---|---|---|
|P110|Mini-BEHAVIOR: A Procedurally Generated Benchmark for Long-horizon Decision-Making in Embodied AI|2023预印本|Benchmark|D04,D01|[来源](https://arxiv.org/abs/2310.01824)|程序化长程任务|C001|
|P111|ManiTaskGen|2025预印本|任务生成/Benchmark|D04,D01|[来源](https://manitaskgen.github.io/)|场景条件化的可行操作任务生成|C002|
|P112|VLABench|年份待核对|Benchmark|D04,D05|[来源](https://vlabench.github.io/)|隐含意图、多步规划、操作策略|C003|
|P113|ActPlan-1K|2024 EMNLP|Benchmark|D04|[来源](https://aclanthology.org/2024.emnlp-main.833/)|家庭活动视觉规程规划|C004|
|P114|BEAR: Dissecting Embodied Abilities in Multimodal Language Models through Skill-level Evaluation and Diagnosis|2026 ICML|Benchmark|D01,D04|[来源](https://proceedings.mlr.press/v306/qi26p.html)|原子技能诊断|C005|
|P115|FindingDory: A Benchmark to Evaluate Memory in Embodied Agents|年份待核对|Benchmark|D02,D01|[来源](https://findingdorybenchmark.github.io/)|跨时段具身记忆|C006|
|P116|CALVIN|2022 RA-L|Benchmark|D04,D05|[来源](https://ieeexplore.ieee.org/document/9788026)|长程语言条件操作|C007|
|P117|Mind and Motion Aligned: A Joint Evaluation IsaacSim Benchmark for Task Planning and Low-Level Policies in Mobile Manipulation|2026期刊|Benchmark|D04,D05|[来源](https://link.springer.com/article/10.1134/S1064562425700450)|高层计划和低层策略联合评价|C008|
|P118|The ThreeDWorld Transport Challenge|2021预印本|Benchmark|D04,D05|[来源](https://arxiv.org/abs/2103.14025)|物理约束、任务及运动规划|C009|
|P119|ARNOLD|2023 ICCV|Benchmark|D05,D04|[来源](https://arnold-benchmark.github.io/)|连续状态及目标泛化|C010|
|P120|EMIF-Bench: A Benchmark for Embodied Multi-Modal Instruction Following|2024/2025会议记录|Benchmark|D01,D05|[来源](https://ieeexplore.ieee.org/abstract/document/10873685)|隐式中间操作与指令执行|C011|
|P121|RoboBench: A Comprehensive Evaluation Benchmark for Multimodal Large Language Models as Embodied Brain|2026（会期待核）|Benchmark|D01,D04|[来源](https://robo-bench.github.io/)|具身认知与操作能力|C013|
|P122|MFE-ETP|2024预印本|Benchmark|D04|[来源](https://arxiv.org/abs/2407.05047)|多模态具身任务规划|C014|
|P123|MPCC|2025预印本|Benchmark|D04|[来源](https://arxiv.org/abs/2507.23382)|复杂多模态约束规划|C015|
|P124|PhyBlock|2025 NeurIPS|Benchmark|D04,D02|[来源](https://phyblock.github.io/)|积木装配、空间和物理推理|C016|
|P125|EMMOE|2025预印本|Benchmark|D05,D03|[来源](https://arxiv.org/abs/2503.08604)|开放环境移动操作|C018|
|P126|Visual Room Rearrangement|2021 CVPR|Benchmark|D04,D05|[来源](https://openaccess.thecvf.com/content/CVPR2021/papers/Weihs_Visual_Room_Rearrangement_CVPR_2021_paper.pdf)|初始状态记忆与环境重排|C019|
|P127|ManiSkill-HAB|2025 ICLR|Benchmark|D05|[来源](https://proceedings.iclr.cc/paper_files/paper/2025/hash/27aa3a0e6d63db269977bb2df5607cb8-Abstract-Conference.html)|低层操作与子任务成功|C020|
|P128|ET-Plan-Bench|2025 IROS|Benchmark|D04|[来源](https://github.com/ET-Plan-Bench/ET-Plan-Bench)|时空认知与任务级规划|C021|
|P129|NEBULA: Do We Evaluate Vision-Language-Action Agents Correctly?|2025预印本|Benchmark|D05,D01|[来源](https://arxiv.org/abs/2510.16263)|技能诊断与扰动鲁棒性|C022|
|P130|LIBERO-Plus|2026 CVPR；2025预印本|Benchmark扩展|D05|[来源](https://arxiv.org/abs/2510.13626)|真实变化下鲁棒性；LIBERO衍生|C023|
|P131|ScienceWorld: Is your Agent Smarter than a 5th Grader?|2022 EMNLP|Benchmark|D04,D05|[来源](https://aclanthology.org/2022.emnlp-main.775/)|交互式文本科学实验|C025|
|P132|VisualAgentBench|2025 ICLR|Benchmark|D01,D05|[来源](https://arxiv.org/abs/2408.06327)|具身、GUI及设计统一评测|C026|
|P133|MineDojo|2022 NeurIPS|Benchmark/环境|D01|[来源](https://proceedings.neurips.cc/paper_files/paper/2022/hash/74a67268c5cc5910f64938cac4526a90-Abstract.html)|开放世界交互任务|C027|
|P134|OGBench|2025 ICLR|辅助Benchmark|D05|[来源](https://arxiv.org/abs/2410.20092)|目标条件离线RL；辅助评价|C028|
|P135|RoboCerebra|2025 NeurIPS|Benchmark|D04,D05|[来源](https://arxiv.org/abs/2506.06677)|长程操作及子任务轨迹|C029|
|P136|LIBERO|2023 NeurIPS|Benchmark|D05|[来源](https://libero-project.github.io/main.html)|任务迁移和终身学习|C030|
|P137|RoboCasa|2024（正式会期待核）|环境/Benchmark|D05,D01|[来源](https://github.com/robocasa/robocasa)|室内任务与仿真|C031|
|P138|RoboCasa365|2026 ICLR|Benchmark扩展|D05,D01|[来源](https://arxiv.org/abs/2603.04356)|大规模家居任务；RoboCasa衍生|C032|
|P139|MindCube: Spatial Mental Modeling from Limited Views|年份待核对|Benchmark|D02|[来源](https://mind-cube.github.io/)|有限视角空间配置推理|C036|
|P140|BLINK: Multimodal Large Language Models Can See but Not Perceive|2024 ECCV|Benchmark|D02|[来源](https://zeyofu.github.io/blink/)|视觉几何感知|C037|
|P141|DSI-Bench|年份待核对|Benchmark|D02|[来源](https://dsibench.github.io/)|动态空间关系|C040|
|P142|SITE: towards Spatial Intelligence Thorough Evaluation|2025 ICCV|Benchmark|D02|[来源](https://wenqi-wang20.github.io/SITE-Bench.github.io/)|单图、多图、视频空间智能|C041|
|P143|STI-Bench: Are MLLMs Ready for Precise Spatial-Temporal World Understanding?|2025 ICCV|Benchmark|D02|[来源](https://openaccess.thecvf.com/content/ICCV2025/papers/Li_STI-Bench_Are_MLLMs_Ready_for_Precise_Spatial-Temporal_World_Understanding_ICCV_2025_paper.pdf)|定量姿态、位移与运动|C039|
|P144|RoboSpatial|2025 CVPR|数据集/Benchmark|D02|[来源](https://research.nvidia.com/publication/2025-06_robospatial-teaching-spatial-understanding-2d-and-3d-vision-language-models)|机器人空间关系|C042|
|P145|SpatialVLM|2024 CVPR|方法/数据与评测|D02|[来源](https://spatial-vlm.github.io/)|度量空间关系|C043|
|P146|MMScan|2024 NeurIPS|数据集/Benchmark|D02|[来源](https://proceedings.neurips.cc/paper_files/paper/2024/hash/5aed0d900297bd5593afc14ff452d4a8-Abstract.html)|层级三维语言标注|C050|
|P147|Scan2Cap|2021 CVPR|方法及Benchmark|D02|[来源](https://openaccess.thecvf.com/content/CVPR2021/papers/Chen_Scan2Cap_Context-Aware_Dense_Captioning_in_RGB-D_Scans_CVPR_2021_paper.pdf)|RGB-D场景实例描述|C052|
|P148|ReferIt3D|2020 ECCV|Benchmark|D02|[来源](https://referit3d.github.io/)|SR3D/NR3D三维指代|C053|
|P149|SpaceEra++|2026期刊|方法/数据及评测|D02|[来源](https://pubmed.ncbi.nlm.nih.gov/42113658/)|视频3D空间推理|C054|
|P150|Ego3D-Bench|年份待核对|Benchmark|D02|[来源](https://vbdi.github.io/Ego3D-Bench-webpage/)|第一视角三维问答|C055|
|P151|SpatialScore|2025预印本|Benchmark合集|D02|[来源](https://arxiv.org/abs/2505.17012)|视觉几何与多基准统一|C056|
|P152|iVISPAR|2025 EMNLP|交互Benchmark|D02,D04|[来源](https://aclanthology.org/2025.emnlp-main.1359/)|多步空间推理与人类基线|C057|
|P153|Open3DVQA|2025预印本|Benchmark|D02|[来源](https://arxiv.org/abs/2503.11094)|开放空间三维推理|C058|
|P154|OST-Bench|2025 NeurIPS|Benchmark|D02,D03|[来源](https://arxiv.org/abs/2507.07984)|主动探索在线时空理解|C059|
|P155|EgoThink|2024 CVPR|Benchmark|D02,D07|[来源](https://arxiv.org/abs/2311.15596)|第一视角能力|C061|
|P156|Surprise3D|2025 NeurIPS|数据集/Benchmark|D02|[来源](https://proceedings.neurips.cc/paper_files/paper/2025/hash/a78b27a56bf8505f96710e9ffa9d5edf-Abstract-Datasets_and_Benchmarks_Track.html)|复杂三维空间理解|C063|
|P157|NoisyEQA|2026期刊；2024预印本|Benchmark|D02,D06|[来源](https://www.elspublishing.com/doi/10.55092/rl20260014)|不完美问题及纠错|C064|
|P158|SPAR: From Flatland to Space|2025 NeurIPS|数据集/Benchmark|D02|[来源](https://github.com/LogosIntelligenceLab/SPAR)|三维空间感知及人工验证|C066|
|P159|ObjectNav Revisited: On Evaluation of Embodied Agents Navigating to Objects|2020预印本|评价协议|D03|[来源](https://arxiv.org/abs/2006.13171)|目标导航成功定义|C069|
|P160|On Evaluation of Embodied Navigation Agents|2018预印本|评价协议|D03|[来源](https://arxiv.org/abs/1807.06757)|SPL及公平实验|C070|
|P161|Stay on the Path: Instruction Fidelity in Vision-and-Language Navigation|2019 ACL|Benchmark/指标|D03|[来源](https://aclanthology.org/P19-1181/)|指令路线一致性|C071|
|P162|Interactive Gibson Benchmark (iGibson 0.5)|2019预印本|Benchmark|D03|[来源](https://arxiv.org/abs/1910.14442)|导航与物理交互|C072|
|P163|iGibson 2.0|2021 CoRL|环境|D03,D05|[来源](https://svl.stanford.edu/igibson/)|状态变化和VR示范|C075|
|P164|CoNavBench|年份待核对|Benchmark|D03,D06|[来源](https://navcraft.github.io/)|协作长程导航与交接|C078|
|P165|Cooperative Vision-and-Dialog Navigation (CVDN)|2019|Benchmark|D03,D06|[来源](https://cvdn.dev/)|对话辅助导航|C085|
|P166|ToolAlpaca|2023预印本|工具数据/评测|D05|[来源](https://arxiv.org/abs/2306.05301)|模拟工具及泛化|C089|
|P167|WebArena|2024 ICLR|Benchmark|D05|[来源](https://arxiv.org/abs/2307.13854)|有状态网页真实任务|C092|
|P168|WorkArena|2024 ICML|Benchmark|D05|[来源](https://proceedings.mlr.press/v235/drouin24a.html)|企业软件工作流|C094|
|P169|InjecAgent|2024 ACL Findings|Benchmark|D05|[来源](https://aclanthology.org/2024.findings-acl.624/)|工具输入安全|C095|
|P170|Watch-and-Help|2021 ICLR|Benchmark|D06|[来源](https://mlanthology.org/iclr/2021/puig2021iclr-watchandhelp/)|社会感知与协作|C097|
|P171|DialFRED|2022 RA-L|Benchmark扩展|D06,D04|[来源](https://ieeexplore.ieee.org/document/9837390)|主动询问与指令执行；ALFRED衍生|C099|
|P172|AssistQ|2022 ECCV|数据集/Benchmark|D07,D06|[来源](https://www.ecva.net/papers/eccv_2022/papers_ECCV/html/5044_ECCV_2022_paper.php)|第一视角设备作业问答|C111|
|P173|ProMQA|2025 NAACL|Benchmark|D07|[来源](https://aclanthology.org/2025.naacl-long.579/)|多模态规程理解|C112|
|P174|EPIC-KITCHENS|2018–2022系列|数据集/Benchmark系列|D07|[来源](https://epic-kitchens.github.io/)|真实活动标注|C113|
|P175|EgoSchema|2023|Benchmark|D07,D02|[来源](https://egoschema.github.io/)|长视频语言理解|C116|
|P176|VidEgoThink|2024预印本|Benchmark|D07,D02|[来源](https://adacheng.github.io/VidEgoThink/)|视频QA、层级规划和视觉定位|C118|
|P177|A Metadata-Grounded LLM Framework for Conversational BIM Information Retrieval in Immersive VR Environments|2026 Buildings|方法及Benchmark|D08,D07|[来源](https://doi.org/10.3390/buildings16163168)|Unity/VR/BIM查询，公开元素ID真值与评测数据|新检索|
|P178|Qwen-BIM: developing large language model for BIM-based design with domain-specific benchmark and dataset|2026预印本|Benchmark/数据集|D08|[来源](https://arxiv.org/abs/2602.20812)|BIM设计能力评价及数据|新检索|
|P179|BIMCoder: A Comprehensive Large Language Model Fusion Framework for Natural Language-Based BIM Information Retrieval|2025 Applied Sciences|方法/数据|D08,D05|[来源](https://www.mdpi.com/2076-3417/15/14/7647)|自然语言与结构化BIM查询对|新检索|
|P180|Evaluating large language models (LLMs) for semantic interpretation of IFC-based BIM data|2026 Automation in Construction|方法及评价|D08|[来源](https://www.sciencedirect.com/science/article/abs/pii/S0926580526001202)|IFC文本语义解析|新检索|
|P181|BuildingGPT: Query building semantic data using large language models and vector-graph retrieval-augmented generation|2025/2026期刊|方法及评价|D08|[来源](https://www.sciencedirect.com/science/article/pii/S0360132325013253)|建筑语义设备查询|新检索|
|P182|BuildingGPT2: Enhancing LLM-based building data query with chain-of-thought, retrieval-augmented generation, and fine-tuning|2025/2026期刊|方法及评价|D08|[来源](https://www.sciencedirect.com/science/article/pii/S0926580525007782)|Brick语义、RAG及微调；BuildingGPT衍生|新检索|
|P183|IFC-QA: A Benchmark for Evaluating LLM Reliability over Industrial Building Information Models|2026 AI4X|会议短文/Benchmark候选|D08|[来源](https://openreview.net/forum?id=H6vTDjJMZ9)|工业IFC可靠性；论文规模待查|新检索|
|P184|Enhancing usability and attention alignment in AR-based construction assistance through formative multimodal evaluation|2026期刊|人员实验|D08,D07|[来源](https://www.sciencedirect.com/science/article/pii/S0360835226006601)|施工AR指导、眼动与可用性|新检索|
|P185|Augmented reality for industrial quality inspection: An experiment assessing task performance and human factors|2023期刊|人员实验|D07,D06|[来源](https://www.sciencedirect.com/science/article/pii/S0166361523001355)|有/无AR指导、表现和负荷|新检索|
|P186|BIM-based indoor path planning considering obstacles|2017 ISPRS Annals|方法及实验|D08,D03|[来源](https://isprs-annals.copernicus.org/articles/IV-2-W4/417/2017/)|IFC多楼层障碍路径|新检索|
|P187|Indoor navigation supported by the Industry Foundation Classes (IFC): A survey|2021期刊|综述|D08,D03|[来源](https://www.sciencedirect.com/science/article/pii/S0926580520310165)|IFC导航表示及路径算法|新检索|
|P188|Bridging BIM and Path-Finding Algorithms: A Systematic Review and Analysis of Escape Route Generation|2026 Sustainability|综述|D08,D03|[来源](https://www.mdpi.com/2071-1050/18/20/10490)|BIM疏散路径与数据质量|新检索|
|P189|Indoor navigation and information sharing for collaborative fire emergency response with BIM and multi-user networking|2023 Automation in Construction|方法及实验|D08,D03,D06|[来源](https://www.sciencedirect.com/science/article/pii/S0926580523000419)|定位、导航、多人员信息共享|新检索|
|P190|The IFC-based path planning for 3D indoor spaces|2012/2013期刊|方法及实验|D08,D03|[来源](https://www.sciencedirect.com/science/article/pii/S1474034612000948)|IFC三维路径|新检索|
|P191|A hybrid spatial-temporal data model for indoor dynamic path planning in a 2D/2.5D environment|2025在线|方法及实验|D03,D08|[来源](https://www.tandfonline.com/doi/full/10.1080/10095020.2025.2592459)|IFC场景、门状态动态规划|新检索|
|P192|SCAle-BEM: self- and cross-consistent agentic LLM/VLM framework for geometry identification and automated building energy modeling|2026期刊|方法/Benchmark|D08,D02|[来源](https://www.sciencedirect.com/science/article/abs/pii/S0378778826013745)|视觉几何识别、约束审核与建模|新检索|
|P193|Large language model-based agent Schema and library for automated building energy analysis and modeling|2025 Automation in Construction|方法/框架|D08|[来源](https://www.sciencedirect.com/science/article/pii/S0926580525002845)|建筑能耗Agent接口与任务|新检索|
|P194|LLM-BEM-engineer: a large language model-based multi-agent AI engineer for automated building energy modeling and analysis|2026期刊|方法/Benchmark|D08|[来源](https://www.sciencedirect.com/science/article/pii/S1474034626009018)|建筑能耗验证数据|新检索|
|P195|Hilti x Trimble SLAM Challenge 2026|2026|挑战/数据集（非独立论文已核）|D08,D02,D03|[来源](https://huggingface.co/datasets/Hilti-Research/hilti-trimble-slam-challenge-2026)|施工现场多楼层定位与参考轨迹|新检索|
|P196|AssetOpsBench|年份待核对|项目/Benchmark|D08,D05|[来源](https://github.com/IBM/AssetOpsBench)|设备运维、工单、IoT和多Agent|新检索|
|P197|CladBench|2026|项目/Benchmark（出版状态待核）|D08|[来源](https://github.com/cladbrain/cladbench)|建成环境专业问答|新检索|
|P198|WebArena-Pro|2026预印本|Benchmark扩展|D05|[来源](https://arxiv.org/abs/2611.17955)|异构多模态可复现软件任务|新检索|
|P199|Task Planning for Visual Room Rearrangement under Partial Observability (RoPOR)|2024 ICLR|方法/Benchmark|D04,D05|[来源](https://proceedings.iclr.cc/paper_files/paper/2024/hash/13b28ea4105bf409ab6b8ac8184af812-Abstract-Conference.html)|部分可观测规划及重排指标|新检索|
