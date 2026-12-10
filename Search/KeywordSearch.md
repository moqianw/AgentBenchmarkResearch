# 检索策略执行记录

2026-12-10。关键词主题与实际检索记录集中管理，不按研究批次拆分；时间、检索平台、结果数缺失时明确记录。原始历史记录内容保留，下列段落中旧批次称谓仅用于记录当时的范围，不作为文件结构或研究分类。

## 已有检索记录与证据范围

2026-12-10。当次检索 10 项 Benchmark / 数据集研究和 2 项 AR 人员实验参考，均已核查原始来源页面（不是全文精读或运行复现）。编号固定，新增研究继续编号。
P010 同样具备 Benchmark 设计，纳入工程任务参考，但非现场物理执行。上述研究以 Reported 层为主；P005 已核查导航指标源码。P011/P012 属于实验方法参考，不计为 Agent Benchmark。未下载全量数据，未运行评价器。
日期均为 2026-12-10，方式为公开网页检索。以下为实际使用的主题检索式（未获得完整检索引擎结果计数）。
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
后续需补充无指定论文名的广泛检索及双向引用追踪；当次检索存在种子选择偏差，不能据此声明领域覆盖完备。
实际公开检索主题：EAI、EmbodiedBench、PARTNR、OpenEQA、HoloAssist、BIM Agent Benchmark / IFC-Bench / BIM-Edit / AEC-Bench、VSI-Bench、Habitat SPL，以及 `construction augmented reality assembly task human study benchmark task guidance time errors NASA TLX`（纳入 P011/P012）。IFC-Bench v2.0.4 的 QA、模型数和答案变化见 LiteratureAnalysis.md；无完整检索数量，未进行穷尽式检索。BIM-Edit、AEC-Bench 的 arXiv HTML 全文入口当次检索无法打开，使用摘要及官方数据说明。
P024、P030 为人员实验参考，P025–P027 为数据与感知评价参考；不计作完整 Agent Benchmark。实际检索主题：long horizon embodied benchmark、BIM construction inspection AR user study、multi floor capability conditioned navigation、stateful tool use benchmark、egocentric human activity dataset、BIM editing benchmark、indoor RGB-D dataset。公开搜索未提供完整筛查计数；未穷尽引文链。
检索关联：P032 使用 P027 Matterport3D；P028 正文 Introduction 引用 P031 的 2025 workshop 版本；P029 Related Work 讨论 P009 BIM-Edit 及其他 BIM 评价。P033 通过可重复实验与 Agent 评价检索发现。仅完成上述局部关联，未完成所有论文的前向/后向引用追踪。
当次检索为研究空白验证与候选扩展。P034 核查正文，P041 核查出版商摘要，其余主要来自出版商摘要/检索结果，不计为全文精读；部分出版商全文访问失败。实际检索主题：real world construction site embodied agent BIM AR navigation inspection；construction robot BIM navigation inspection；underground construction MLLM benchmark；AR AI task guidance worker。详见 LiteratureAnalysis.md。
新增 53 项来源可追溯的候选/初步纳入研究。此次仅做题名、摘要、项目或出版记录筛选，未完成全文质量审查。年份不明确或版本重合者已标注；不同版本独立记录但不等同不同 Benchmark。完整分类、用途和检索式见 [Search/KeywordSearch.md](Search/KeywordSearch.md)。
另见 [Search/CandidateQueue.md](Search/CandidateQueue.md)：经综述及索引发现、待逐篇核实的候选条目，不计入 P 文献数量。

## 分方向检索关键词、初筛用途与补充查询

### 关键词扩展记录

日期：2026-12-10。实际使用公开网页搜索，未使用 Scholar/Scopus/WoS 的完整导出；以下为实际检索主题组合。对 P001–P044 按题名及 Benchmark 名称做人工去重，期刊/预印本归并，独立版本或衍生数据可保留并标注关联。纳入条件为能支持至少一个 RQ；不要求开源，方法和数据集、综述单独分类。所有条目处于题名/摘要/项目来源筛选阶段，未精读。

### 筛选后的新增条目

|ID|方向|研究|年份|类型|来源|与 RQ 相关的内容|精读优先级|
|---|---|---|---|---|---|---|---|
|P045|D01,D04|AsgardBench: Evaluating Visually Grounded Interactive Planning Under Minimal Feedback|2026|Benchmark|[来源](https://www.microsoft.com/en-us/research/blog/asgardbench-a-benchmark-for-visually-grounded-interactive-planning/)|视觉与计划预期冲突后的调整；AI2-THOR|高|
|P046|D01,D04,D05|When Robots Do the Chores: A Benchmark and Agent for Long-Horizon Household Task Execution|2026|预印本/Benchmark|[来源](https://arxiv.org/abs/2605.14504)|长程家务任务执行|高|
|P047|D06|HRIBench: Benchmarking Interaction-Centric Human-Robot Collaboration|2026|预印本/Benchmark|[来源](https://arxiv.org/abs/2607.13056)|结构化角色、时序、协调约束与人员行为|高|
|P048|D01,D04,D05|Embodied Playground: A Long-Horizon Agentic Robotics Benchmark for Physical, Strategic, and Spatial Reasoning|2026|预印本/Benchmark|[来源](https://arxiv.org/abs/2610.27039)|物理、战略和空间推理，410 个任务环境|高|
|P049|D01,D04|Long-horizon embodied manipulation: a survey of methods, trends, and challenges|2026|综述|[来源](https://link.springer.com/article/10.1007/s44336-026-00048-x)|评测设置、动作粒度、任务长度及复位条件|高|
|P050|D06|Human–Robot Teaming: A Comprehensive Survey on Collaboration, Communication, and Cognition|2026|综述|[来源](https://doi.org/10.1145/3776548)|人机协作、通信与认知研究索引|中|
|P051|D08|Comprehensive benchmark of large language models for construction engineering and management (CemEval)|2026|Benchmark|[来源](https://www.sciencedirect.com/science/article/pii/S0926580526003420)|工程管理知识、规范和推理；非闭环作业|高|
|P052|D06,D07|Pro2Assist: Continuous Step-aware Proactive Assistance with Multi-modal Egocentric Perception for Long-horizon Procedural Tasks|2026|方法及实验|[来源](https://doi.org/10.1145/3832022)|AR 眼镜持续步骤跟踪及主动指导|高|
|P053|D05,D08|Multi-agent framework for schema-guided reasoning and tool-augmented interaction with IFC models|2026|方法及实验|[来源](https://www.sciencedirect.com/science/article/pii/S0926580526001299)|IFC 多跳查询、坐标变换、图构建|高|
|P054|D05,D08|Reliable LLM-driven BIM automation through capability-based multi-dimensional evaluation|2026|Benchmark/方法|[来源](https://www.sciencedirect.com/science/article/abs/pii/S0926580526001512)|Revit 建模能力、人工脚本对照、纠错|高|
|P055|D05,D08|Error Taxonomy and Failure Analysis of Large Language Models for BIM Scripting|2026|方法及实验|[来源](https://doi.org/10.1061/9780784486979.036)|BIM 脚本错误分类；与前项同作者，独立出版但数据重合待查|高|
|P056|D02,D07|Keep It in Mind: User Centric Continual Spatial Intelligence Reasoning in Egocentric Video Streams (UCS-Bench)|2026 ICML|Benchmark|[来源](https://proceedings.mlr.press/v306/wang26je.html)|连续第一视角视频及带时间戳问题|高|
|P057|D05|API-Bank: A Comprehensive Benchmark for Tool-Augmented LLMs|2023|Benchmark|[来源](https://arxiv.org/abs/2304.08244)|工具检索与 API 调用|中|
|P058|D02|SQA3D: Situated Question Answering in 3D Scenes|2023|Benchmark|[来源](https://arxiv.org/abs/2210.07474)|基于位置、朝向的场景问答|高|
|P059|D02|ScanQA: 3D Question Answering for Spatial Scene Understanding|2022 CVPR|Benchmark|[来源](https://arxiv.org/abs/2112.10482)|三维扫描问答|高|
|P060|D03|GOAT-Bench: A Benchmark for Multi-Modal Lifelong Navigation|2024 CVPR|Benchmark|[来源](https://mukulkhanna.github.io/goat-bench/)|连续多目标、开放类别、文字和图像导航|高|
|P061|D01,D04,D05|ALFWorld: Aligning Text and Embodied Environments for Interactive Learning|2021 ICLR|Benchmark/环境|[来源](https://ai2thor.allenai.org/publications/)|文本与视觉环境对齐；与 ALFRED 有继承关系|高|
|P062|D04,D05|Constrained natural language action planning for resilient embodied systems|2026|方法及实验|[来源](https://www.nature.com/articles/s44387-026-00117-y)|约束规划、符号规划与真实任务验证|高|
|P063|D06,D07|CaptainCook4D: A Dataset for Understanding Errors in Procedural Activities|2024 NeurIPS|数据集/Benchmark|[来源](https://proceedings.nips.cc/paper_files/paper/2024/hash/f4a04396c2ed1342a5d8d05e94cb6101-Abstract-Datasets_and_Benchmarks_Track.html)|人为引入步骤错误、定位和规程学习|高|
|P064|D06,D07|Ego4D Goal-Step: Toward Hierarchical Understanding of Procedural Activities|2023 NeurIPS|数据集/Benchmark|[来源](https://github.com/facebookresearch/ego4d-goalstep)|目标—步骤—子步骤标注|高|
|P065|D07|EgoProceVQA|2026|Benchmark|[来源](https://z1oong.github.io/EgoProceVQA/)|第一视角规程问答；全文题名与发表版本待查|高|
|P066|D04,D07|EgoPlan-Bench: Benchmarking Multimodal Large Language Models for Human-Level Planning|2026期刊；早期预印本|Benchmark|[来源](https://chenyi99.github.io/ego_plan/)|根据目标、历史进度和当前视角预测下一行动|高|
|P067|D04,D07|EgoPlan-Bench2: A Benchmark for Multimodal Large Language Model Planning in Real-World Scenarios|2026期刊；2024预印本|Benchmark|[来源](https://link.springer.com/article/10.1007/s11263-026-02826-y)|真实视频规划；与 v1 同系列，独立数据版本|高|
|P068|D01,D05|EmbodiedEval: Evaluate Multimodal LLMs as Embodied Agents|2025预印本；2026 workshop|Benchmark|[来源](https://arxiv.org/abs/2501.11858)|交互式具身 MLLM 评价|高|
|P069|D04|LoTa-Bench: Benchmarking Language-oriented Task Planners for Embodied Agents|2024 ICLR|Benchmark|[来源](https://proceedings.iclr.cc/paper_files/paper/2024/hash/e91fb65c6324a984ea9ef39a5b84af04-Abstract-Conference.html)|家务规划自动评价|高|
|P070|D04,D06|Long-Horizon Planning for Multi-Agent Robots in Partially Observable Environments (MAP-THOR)|2024 NeurIPS|Benchmark/方法|[来源](https://proceedings.neurips.cc/paper_files/paper/2024/hash/7d6e85e88495104442af94c98e899659-Abstract-Conference.html)|部分可观测、多主体、不同复杂度家务|高|
|P071|D06,D07|Assembly101: A Large-Scale Multi-View Video Dataset for Understanding Procedural Activities|2022 CVPR|数据集/Benchmark|[来源](https://assembly-101.github.io/)|装配/拆卸、多视角及第一视角步骤|高|
|P072|D05|The Berkeley Function Calling Leaderboard (BFCL): From Tool Use to Agentic Evaluation of Large Language Models|2025 ICML|Benchmark|[来源](https://proceedings.mlr.press/v267/patil25a.html)|函数调用和 Agent 工具能力|中|
|P073|D02|Multi3DRefer: Grounding Text Description to Multiple 3D Objects|2023 ICCV|Benchmark|[来源](https://3dlg-hcvc.github.io/multi3drefer/)|文本指代多个 3D 对象|高|
|P074|D04|MuEP: A Multimodal Benchmark for Embodied Planning with Foundation Models|2024 IJCAI|Benchmark|[来源](https://ijcai.org/proceedings/2024/15)|多模态具身规划与控制语言生成|高|
|P075|D03|HM3D-OVON: A Dataset and Benchmark for Open-Vocabulary Object Goal Navigation|2024 IROS|Benchmark|[来源](https://arxiv.org/abs/2409.14296)|开放词汇物体导航|高|
|P076|D05|AgentDojo: A Dynamic Environment to Evaluate Prompt Injection Attacks and Defenses for LLM Agents|2024 NeurIPS|Benchmark|[来源](https://papers.nips.cc/paper_files/paper/2024/hash/97091a5177d8dc64b1da8bf3e1f6fb54-Abstract-Datasets_and_Benchmarks_Track.html)|不可信工具数据、权限、正常任务与安全评价|中|
|P077|D03|SOON: Scenario Oriented Object Navigation With Graph-Based Exploration|2021 CVPR|Benchmark|[来源](https://openaccess.thecvf.com/content/CVPR2021/html/Zhu_SOON_Scenario_Oriented_Object_Navigation_With_Graph-Based_Exploration_CVPR_2021_paper.html)|面向目标物体的场景描述和导航|高|
|P078|D02|ScanRefer: 3D Object Localization in RGB-D Scans Using Natural Language|2020 ECCV|Benchmark|[来源](https://daveredrum.github.io/ScanRefer/)|点云+目标描述→物体定位|高|
|P079|D05|StableToolBench: Towards Stable Large-Scale Benchmarking on Tool Learning of Large Language Models|2024 ACL Findings|Benchmark|[来源](https://aclanthology.org/2024.findings-acl.664/)|虚拟 API、可重复工具评估；ToolBench 扩展|中|
|P080|D06,D07|Plan, Watch, Recover: A Benchmark and Architectures for Proactive Procedural Assistance (EgoProactive / Pro2Bench)|2026|预印本/Benchmark|[来源](https://huggingface.co/papers/2606.04970)|主动干预、偏离计划、恢复步骤及统一评测|高|
|P081|D03|REVERIE: Remote Embodied Visual Referring Expression in Real Indoor Environments|2020 CVPR|Benchmark|[来源](https://doi.org/10.1109/CVPR42600.2020.01000)|导航和远程目标指代定位|高|
|P082|D02|MMSI-Bench: A Benchmark for Multi-Image Spatial Intelligence|2026 ICLR|Benchmark|[来源](https://proceedings.iclr.cc/paper_files/paper/2026/hash/fe5d4bd3e2af823701b5d8f70a3c7602-Abstract-Conference.html)|多图几何、视点变化、空间推理错误分类|高|
|P083|D02|3DSRBench: A Comprehensive 3D Spatial Reasoning Benchmark|2024预印本|Benchmark|[来源](https://3dsrbench.github.io/)|单图三维空间关系|中|
|P084|D03|Vision-and-Language Navigation in Continuous Environments (VLN-CE)|2020|Benchmark/环境|[来源](https://github.com/jacobkrantz/VLN-CE)|连续空间导航与低层动作|高|
|P085|D03|Room-Across-Room (RxR): Multilingual Vision-and-Language Navigation with Dense Spatiotemporal Grounding|2020|Benchmark|[来源](https://ai.google.com/research/rxr/)|多语言、密集时空对齐导航|中|
|P086|D07|Ego4D: Around the World in 3,000 Hours of Egocentric Video|2022 CVPR|数据集/Benchmark|[来源](https://ego4d-data.org/docs/)|真实第一视角视频、记忆、交互等任务|高|
|P087|D06,D07|A Benchmark for Interactive Augmented Reality Instructions for Assembly Tasks|2015|AR 实验基准|[来源](https://www.media.mit.edu/publications/a-benchmark-for-interactive-augmented-reality-instructions-for-assembly-tasks/)|标准化装配任务及纸质指导对照|高|
|P088|D06,D07,D08|Framing the Scene: An Examination of Augmented Reality Head Worn Displays in Construction Assembly Tasks|2020|人员实验|[来源](https://ieeexplore.ieee.org/abstract/document/9090631)|施工木框装配、头显与纸图对照|高|
|P089|D05,D08|Cost-effective and minimal-intervention BIM information retrieval via condensed multi-LLM agent code generation|2025/2026|方法及实验|[来源](https://www.sciencedirect.com/science/article/abs/pii/S0926580525006259)|多 LLM 代码生成、人工干预和成本|高|
|P090|D05,D08|An Agentic AI and LLM-Based Framework for Probabilistic Cost Estimation from Fragmented BIM Data|2026|方法及实验|[来源](https://www.mdpi.com/3042-4720/2/3/8)|碎片化 BIM、多 Agent、概率成本估计|中|
|P091|D03|A comprehensive review of recent advancements in vision-and-language navigation|2026|综述|[来源](https://link.springer.com/article/10.1007/s10791-026-09977-z)|VLN 分类、数据集及后续引文|中|
|P092|D02|Spatial Causal Prediction in Video (SCP-Bench)|2025/2026|Benchmark|[来源](https://guangstrip.github.io/SCP-Bench/)|视频空间及因果预测|中|
|P093|D06|A multi-user multi-robot multi-goal multi-device human-robot interaction manipulation benchmark|2025|Benchmark/人员实验|[来源](https://www.frontiersin.org/journals/robotics-and-ai/articles/10.3389/frobt.2025.1528754/full)|多用户、多机器人、共享自主性|高|
|P094|D05|Evolutionary perspectives on the evaluation of LLM-based AI agents: a comprehensive survey|2026|综述|[来源](https://journal.hep.com.cn/fcs/EN/10.1007/s11704-026-51590-2)|Agent 评估分类与工具评测索引|中|
|P095|D05|AgentDyn: A Dynamic Open-Ended Benchmark for Evaluating Prompt Injection Attacks of Real-World Agent Security System|2026|预印本/Benchmark|[来源](https://arxiv.org/abs/2602.03117)|动态工具安全评价|中|
|P096|D02|A Survey of Spatial Intelligence Benchmarks for MLLMs, VLAs, and World Models|年份待核查|综述索引|[来源](https://spatialintelligencesurvey.github.io/)|空间感知、记忆、推理与动作分类|高|
|P097|D01|A Survey on Evaluation of Embodied AI|年份待核查|综述索引|[来源](https://github.com/EmbodiedAISurvey/Embodied-AI-Eval-Survey)|具身评价文献分类与引用扩展|高|

### 实际检索主题

|方向|实际关键词组合（按主题归并；各搜索结果总数不可用）|
|---|---|
|D01|embodied agent benchmark long horizon task planning benchmark embodied AI benchmark 2024 2025 2026 household interactive; embodied agent planning benchmark ALFWorld ScienceWorld VirtualHome Watch and Help TDW transport challenge MAP THOR; EmbodiedEval evaluate multimodal LLMs embodied agents benchmark|
|D02|3D spatial reasoning benchmark embodied video spatial intelligence benchmark 2025 2026 indoor spatial; spatial reasoning benchmark indoor 3D VLM SQA3D ScanQA 3D benchmark SPAR MMSI MindCube; egocentric video spatial reasoning benchmark spatial intelligence video 2025 2026 VSI Bench U OSI Bench PAI Bench; spatial reasoning benchmark MMSI-Bench 3DSRBench EmbSpatial Bench official arxiv; ScanRefer Multi3DRefer 3D grounding paper official|
|D03|vision language navigation benchmark multi floor indoor object navigation embodied 2024 2025 2026; vision language navigation benchmark REVERIE SOON RxR R2R CE HM3D OVON GOAT bench multi object navigation; vision language navigation continuous environments VLN-CE RxR Room across Room official dataset|
|D04|MAP-THOR benchmark long horizon multi agent planning; Lota Bench language oriented task planners embodied agents MUEP benchmark; EgoPlan-Bench EgoPlan-Bench2 egocentric planning benchmark|
|D05|agent tool use benchmark stateful API evaluation API-Bank ToolBench BFCL AgentDojo WorkArena; AgentDojo stabletoolbench BFCL benchmark tool calling original paper|
|D06|human agent collaboration benchmark embodied human robot collaboration benchmark 2025 2026; human robot collaboration Watch and Help Habitat 3.0 DialNav benchmark|
|D07|augmented reality task guidance benchmark egocentric AI assistant procedural task dataset 2024 2025 2026; AR procedural assistance benchmark Ego4D EgoTaskQA Assembly101 CaptainCook4D AssistQ procedural task; Ego4D Goal Step CaptainCook4D Assembly101 AssistQ benchmark procedural activities; Plan Watch Recover proactive procedural assistance; construction augmented reality benchmark assembly tasks interactive AR instructions MIT construction|
|D08|BIM IFC agent benchmark construction LLM evaluation dataset 2025 2026; BIM large language model construction benchmark Revit modeling Alwashah CEQuest BIM query construction scheduling LLM; benchmarking large language models construction scheduling Prieto BIM natural language Du multi agent code generation BIM|

检索中重复出现的 EmbodiedBench、PARTNR、CapNav、IFC-Bench、BIM-Edit、生产 BIM 工作流及 BIMgent 保留旧编号，未重复计数。排行榜、营销网站及无明确论文记录的聚合页只作为发现入口。部分同名、期刊/会议版本和共享数据的研究仍需全文核验。未提供检索命中数或正式 PRISMA 流程图，不声称检索饱和。

### 专项续检及新增来源

实际检索主题：Text2BIM Generating Building Models large language model based multiagent framework Du Borrmann；construction scheduling using ChatGPT Prieto construction scheduling large language models；LLM agent benchmark building facility management HVAC digital twin construction BIM benchmark；HRIBench HomeSafeBench EARBench interactive safety embodied agent benchmark；Habitat 3.0 co habitat humans avatars robots benchmark official；DialNav Multi-turn Dialog Navigation with a Remote Guide ICCV 2025；EgoTaskQA Understanding Human Tasks in Egocentric Videos NeurIPS；HomeSafeBench embodied vision language models free exploration home safety inspection；IS-Bench interactive safety VLM driven embodied agents daily household tasks。另打开 EmbSpatial-Bench 与 OmniSpatial 原始 arXiv 页面。沿 P029 参考文献发现 Text2BIM 与 Prieto 施工计划研究。

|ID|方向|研究|来源|用途|
|---|---|---|---|---|
|P098|D08,D05|Text2BIM: Generating Building Models Using a Large Language Model-Based Multiagent Framework|[来源](https://doi.org/10.1061/JCCEE5.CPENG-6386)|自然语言生成建筑模型、规则检查反馈|
|P099|D08,D04|Investigating the Use of ChatGPT for the Scheduling of Construction Projects|[来源](https://www.mdpi.com/2075-5309/13/4/857)|工程任务分解、资源与进度计划|
|P100|D06,D01|Habitat 3.0: A Co-Habitat for Humans, Avatars, and Robots|[来源](https://proceedings.iclr.cc/paper_files/paper/2024/hash/430894999584d0bd358611e2ecf00b15-Abstract-Conference.html)|真人与机器人协作仿真|
|P101|D08|A review of LLMs and their applications in the architecture, engineering and construction industry|[来源](https://link.springer.com/article/10.1007/s10462-025-11241-7)|AEC领域任务与参考文献追踪|
|P102|D08,D04|Evaluating AI-Generated Durations in Construction Scheduling Using Language Models: Insights from Industry Survey on Adoption, Challenges, and Future Prospects|[来源](https://doi.org/10.1061/9780784486962.043)|施工计划工期评价、专业人员调查|
|P103|D08|Artificial Intelligence in Construction Project Management: A Systematic Literature Review of Cost, Time, and Safety Management|[来源](https://www.mdpi.com/2075-5309/16/5/1061)|成本、时间、安全相关任务发现|
|P104|D02|EmbSpatial-Bench: Benchmarking Spatial Understanding for Embodied Tasks with Large Vision-Language Models|[来源](https://arxiv.org/abs/2406.05756)|第一视角六类空间关系|
|P105|D02|OmniSpatial: Towards Comprehensive Spatial Reasoning Benchmark for Vision Language Models|[来源](https://arxiv.org/abs/2506.03135)|动态推理、复杂空间逻辑、交互与视角转换|
|P106|D01,D05,D08|HomeSafeBench: A Benchmark for Embodied Vision-Language Models in Free-Exploration Home Safety Inspection|[来源](https://arxiv.org/abs/2509.23690)|主动探索及室内安全巡检|
|P107|D01,D04,D05|IS-Bench: Evaluating Interactive Safety of VLM-Driven Embodied Agents in Daily Household Tasks|[来源](https://arxiv.org/abs/2506.16402)|交互作业的安全与成功联合评价|
|P108|D03,D06|DialNav: Multi-turn Dialog Navigation with a Remote Guide|[来源](https://arxiv.org/abs/2509.12894)|导航人员与远程指导者的多轮对话|
|P109|D02,D07|EgoTaskQA: Understanding Human Tasks in Egocentric Videos|[来源](https://arxiv.org/abs/2210.03929)|第一视角复杂目标导向作业理解|

当次检索合计新增 65 项 P045–P109。依然仅为来源核查及初筛，不增加已精读或已验证证据数。


## 候选逐项来源核查及建筑专项检索

参见 [SourceScreening.md](SourceScreening.md)。实际发现尚有新文献，剩余候选须继续核查。暂定停止规则：所有预设关键词组合完成筛查，核心文献前后向引用追踪至少完成一轮，未核候选归零，且连续两次独立的关键词及引用补查不再发现符合纳入条件的新研究；目前尚未满足。


## 候选专项核查补充

2026-12-10：按未核候选题名继续检索，覆盖空间推理、导航、社会交互、工具、安全约束、规程视频和建筑设计。另检索 SENTINEL/EARBench/AGENTSAFE/SafeMind/HASARD、ASIMOV、COIN/HowTo100M/X-LeBench、Zheng/Fischer BIM-GPT、EPlus-LLM、NADIA、code-compliant structural design。新增来源与筛选依据见 SourceScreening.md。未满足停止标准。


## 剩余候选的精确查询

2026-12-10：检索 AI2-THOR、NavRAG-CE、Seal-Tools、RoboFactory、EgoLife、WhatIsWhere、MSMU-Bench、Q-Spatial++、CEQuest、AgentBench-FC、Where Did I Leave My Keys、Jiang/Dong building energy benchmark。实际结果见 SourceScreening.md，未可靠核对的保留在 CandidateQueue.md。仍有新结果，停止标准未满足。


2026-12-10 补查：WhatIsWhere、Q-Spatial++、NavRAG-CE、Jiang/Dong building energy benchmark，找到 Q-Spatial 官方数据划分、NavRAG 原始论文及新的建筑运行评测论文；仍有两条未核线索。当前搜索结果仍存在新增相关研究，不可宣布停止标准已满足。


## 广泛发现与收集（当前执行方式）

2026-12-10：按照 embodied AI benchmark survey、long horizon embodied benchmark、spatial intelligence benchmark survey、construction BIM LLM agent benchmark、AR/VR task assistance、egocentric procedural assistance、building code compliance、construction inspection、SLAM benchmark 等关键词检索；从 CC0 具身基准目录批量收集七个主题表格及从综述、数据集索引与出版记录继续发现。来源、目录 blob SHA、导入数量及相同标识映射详见 [DiscoverySources.md](DiscoverySources.md)。本次新增1175条发现记录，未做相关性筛选和独立来源核查；仍可继续扩展，未达到检索饱和。既有筛选历史仅供后续阶段使用。
