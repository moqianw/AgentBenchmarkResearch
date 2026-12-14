# 文献内容分析

更新：2026-12-10。按主研究方向归档 P001–P044 的既有分析，保留原始来源、事实、迁移建议和未验证边界。主索引其余记录仍处于来源初筛，不将摘要筛选当作全文精读。编号参照 [LiteratureIndex.md](../Literature/LiteratureIndex.md)，评价器实现参照 [Implementation/Habitat-SPL.md](../Implementation/Habitat-SPL.md)。

## D01 综合具身智能

### P002 — EmbodiedBench
[ICML 2025](https://proceedings.mlr.press/v267/yang25f.html)；[README](https://github.com/EmbodiedBench/EmbodiedBench)。
四个环境分别对应 EB-ALFRED、EB-Habitat、EB-Navigation、EB-Manipulation；任务横跨语义目标到导航与操作原子动作。可借鉴：同一套任务库按能力和动作粒度分层，比较语言/视觉输入的贡献。不能把仿真机械臂操作成绩直接当作真实建筑工人作业能力。待核查环境动作枚举及 evaluator。

### P022 — AgentBench

**来源：** [2024 ICLR](https://arxiv.org/abs/2308.03688)；方向：通用智能体。

8 个交互环境，评估多轮推理及决策；论文公开数据、环境和集成评估包。

**局限与迁移：** 参照 https://proceedings.iclr.cc/paper_files/paper/2024/hash/e9df36b21ff4ee211a8b71ee8b7e9f57-Abstract-Conference.html；不直接替代空间任务。

## D02 空间理解与空间数据

### P003 — OpenEQA
[官方主页：Abstract / Dataset Statistics / Automated Evaluation Workflow](https://open-eqa.github.io/)。
180 多个真实环境提供 1600 多个人工生成问题，分为历史观测问答与主动探索问答，两种设置存在共享问题。开放词汇回答采用模型评分，并以人工判断检查评分可靠性。可借鉴：同一问题可测试固定 SpatialMP4 视频与主动补充观测的效果，但后者需真实反馈或可响应动作的仿真环境。尺寸与坐标等工程结果应优先用数值规则，不直接套用语义模型评分。

### P004 — VSI-Bench
[CVPR 2025 论文记录](https://ieeexplore.ieee.org/abstract/document/11094671)；[项目](https://vision-x-nyu.github.io/thinking-in-space.github.io/)。
将真实室内视频转化为空间问答，规模超过 5000 问答，来自 288 段视频。其测试包含空间与时序推理；适合建立建筑物体尺度、位置、相对方向及出现顺序问题。建议使用独立测量真值与无视觉基线，防止仅靠类别尺寸先验取得高分。具体指标和标注过程仍待全文检查。

### P023 — LIVIN

**来源：** [2026 预印本](https://arxiv.org/abs/2610.12069)；方向：真实空间数字孪生。

30 户真实住宅的数字孪生，以人工在环的实例识别、建筑重建、物体生成与放置流程构建；评价 3D 检测、重建、导航、移动操作。

**局限与迁移：** 与 SpatialMP4ToBIM 接近但住宅数字孪生不等于 IFC；需要进一步比较资产来源、配准与物理交互。

### P026 — ScanNet

**来源：** [2017 CVPR](https://www.scan-net.org/ScanNet/)；方向：空间感知数据。

1500+ 扫描、250万视图，含 RGB-D、位姿、表面重建、实例级语义；.sens 文件存储传感器帧，网格和语义标注分文件。

**局限与迁移：** 可参考原始观测与派生真值分离，但重建本身仍可能有误差。

### P027 — Matterport3D

**来源：** [2017 3DV](https://3dvision.princeton.edu/projects/2017/Matterport3D/)；方向：建筑级空间数据。

90 个建筑级场景，10800 全景，由 194400 RGB-D 图像构成；全局对齐与场景区域/语义标注支持多类视觉任务。

**局限与迁移：** 参考按建筑划分数据及空间覆盖；不是 BIM 语义或任务执行基准。

## D03 空间导航与环境

### P005 — Habitat Navigation Challenge
[挑战仓库](https://github.com/facebookresearch/habitat-challenge)；[评价协议](https://eval.ai/web/challenges/challenge-page/1615/evaluation)；[实际源码 nav.py](https://github.com/facebookresearch/habitat-lab/blob/main/habitat-lab/habitat/tasks/nav/nav.py)。
ObjectNav、ImageNav 根据目标完成导航。源码级核查：Success.update_metric 同时判断 STOP 与目标距离阈值；SPL.reset_metric 保存初始目标距离及位置；SPL.update_metric 累计相邻位置欧氏距离，再按成功状态乘以最短距离与 max(实际距离, 最短距离) 的比值。Collisions 类读取仿真碰撞标志计数。详见 Implementation/Habitat-SPL.md。此处核查的是 main 分支通用导航实现，不能据此推定所有挑战版本的目标区域和阈值一致。

### P013 — CapNav

**来源：** [2026 CVPR](https://makeabilitylab.github.io/CapNav/)；方向：能力条件导航。

输入室内漫游视频、导航图节点、移动能力描述与任务；评估可行性、路径合法性、可通行性和推理合法性。对于楼梯、狭窄通道等限制，任务可行性不是单一固定答案。

**局限与迁移：** 实际导航图文件、路线标注与判定器待检查。

### P032 R2R
[官方项目](https://bringmeaspoon.org/)：约 22000 条人工导航指令，与 Matterport3D 仿真轨迹对应；目标是测试在未见建筑中执行自然语言路线指令。对本项目：人员指令应绑定明确场景、可行路径和观测；按建筑划分测试，而非按同一视频的相邻帧随机拆分。轨迹作为参考不必要求每次走完全相同路线。

## D04 任务规划

### P001 — Embodied Agent Interface
[NeurIPS 2024](https://proceedings.neurips.cc/paper_files/paper/2024/hash/b631da756d1573c24c9ba9c702fde5a9-Abstract-Datasets_and_Benchmarks_Track.html)；[官方文档](https://embodied-agent-eval.readthedocs.io/en/latest/overview.html)；[代码](https://github.com/embodied-agent-interface/embodied-agent-interface)。
研究目标是诊断 LLM 的具身决策能力；区分目标解释、子目标分解、动作序列与状态转换建模，并覆盖状态目标与时间扩展目标。评估分别识别幻觉、可供性和规划错误。可借鉴：建筑任务用状态谓词、动作前置/后置条件表示，先使用真值状态测规划，再使用感知输出测端到端能力。尚待核查数据 schema、具体评分函数及各基线实验。

### P018 — ALFRED

**来源：** [2020 CVPR](https://askforalfred.com/)；方向：长程具身任务。

自然语言高层目标、逐步指导和第一视角视觉→动作序列；官方排行榜提供任务成功与目标条件部分成功、路径长度加权指标，并限制测试输入。

**局限与迁移：** 官方指标入口 https://askforalfred.com/leaderboard/leaderboard.html；训练和未见场景拆分细节需核查数据。

### P020 — BEHAVIOR-1K

**来源：** [2023 CoRL 论文集](https://proceedings.mlr.press/v205/li23a.html)；方向：状态目标与物理仿真。

1000 项日常活动；用 BDDL 描述任务，OmniGibson 提供物体状态与物理交互。任务知识库公开对象、场景和谓词。

**局限与迁移：** 知识库 https://behavior.stanford.edu/knowledgebase/tasks/；待核实完整 BDDL 及目标评价代码。

### P033 SciHorizon-eLab
[预印本摘要](https://arxiv.org/abs/2609.30971)：由自然语言科研实验规程编译为具身任务，涉及语义 grounding、可执行任务合成、多阶段仿真认证；支持人参与、可复现专家演示、按顺序的步骤评价。它是实验室科学作业而非建筑 BIM 场景，然而表明真实规程转化为任务、按步骤验证和人机协同的组合已有人研究。需检查完整方法和数据，避免提前宣称建筑组合任务的独创性。

## D05 任务执行、工具与安全

### P014 — SafeAgentBench

**来源：** [2024 预印本（发表版本待核对）](https://safeagentbench.github.io/)；方向：安全任务规划。

750 任务、10 类潜在危险、3 种任务类型；仿真环境提供 17 个高层动作，并比较 8 个基线；同时从执行和语义角度评价安全任务与危险指令。

**局限与迁移：** 建筑现场的危险定义、审批与拒绝规则须另建；禁止把仿真成绩等同现场安全。

### P015 — ToolSandbox

**来源：** [2024 预印本](https://arxiv.org/abs/2408.04682)；方向：有状态工具交互。

1032 个用例、34 个工具；双人交叉验证场景和评价目标，支持中间/最终里程碑、部分顺序依赖和禁止事件；触犯禁止事件可使轨迹分数归零。

**局限与迁移：** 参照论文 §2.3、§3、Appendix B.2；尚未运行实现。

### P016 — τ-bench

**来源：** [2024 预印本](https://arxiv.org/abs/2406.12045)；方向：工具与用户交互。

模拟用户与 Agent 对话，使用有状态 API 及领域规则；比较最终数据库状态和标注目标；pass^k 检查多次运行可靠性。

**局限与迁移：** 非物理人机协同；BIM 可借用最终状态与多次运行评价。

### P021 — OSWorld

**来源：** [2024 NeurIPS](https://os-world.github.io/)；方向：真实软件操作。

369 个真实电脑任务，提供可重复初始化和基于执行结果的评价脚本，覆盖应用及跨应用工作流。

**局限与迁移：** 适合研究 BIM 软件 GUI/API 作业结果验证；软件版本、外部网络与环境复位是风险。

## D06 人机协同

### P006 — PARTNR
[官方项目](https://aihabitat.org/partnr/)；[论文](https://arxiv.org/abs/2411.00081)，ICLR 2025（预印本 2024）。
100000 个自然语言任务覆盖 60 户室内场景、5819 个物体；LLM 生成任务并通过仿真反馈降低错误。任务包含无约束、空间约束、时序约束及主体能力不对称。平台支持真人作为协作者参与仿真实验，区别于真实工地作业。可借鉴：根据权限和物理能力规定谁能执行子任务；任务完成不依赖唯一路径；记录协调、进度跟踪与错误恢复。待核查具体评价谓词、真人样本数量和实验协议。

### P017 — τ²-bench

**来源：** [2025 预印本](https://arxiv.org/abs/2506.07982)；方向：双主体共享状态。

用户与 Agent 均可使用工具改变同一环境；组合式任务生成；用户模拟器受工具及观测约束；通过消融区分推理与沟通协调错误。

**局限与迁移：** 可迁移为人员现场操作与 Agent 数字操作的双角色接口；模拟用户并非真实人员。

### P019 — TEACh

**来源：** [2022](https://teachingalfred.github.io/)；方向：对话式具身任务。

3000+ 人–人模拟家居作业对话；从对话历史执行、从对话推断轨迹、双 Agent 完成任务三种评测。

**局限与迁移：** 真人参与数据采集发生于仿真；并非真实建筑现场执行。

### P030 — How Human–Robot Interaction Can Influence Task Performance and Perceived Cognitive Load at Different Support Conditions

**来源：** [2025 Information](https://www.mdpi.com/2078-2489/16/5/374)；方向：人机实验统计方法。

按不同支持条件使用 NASA-TLX；研究以 G*Power 计算重复测量交互效应样本量，设定中等效应、α=.05、功效.80。

**局限与迁移：** 仅借鉴功效分析流程，不照搬其32人结果。

## D07 AR/VR 与人员作业

### P007 — HoloAssist
[官方项目](https://holoassist.github.io/)；[ICCV 2023](https://www.microsoft.com/en-us/research/publication/holoassist-an-egocentric-human-interaction-dataset-for-interactive-ai-assistants-in-the-real-world/)。
操作人员戴混合现实头显，指导者看第一视角视频并口头指导。169 小时、350 组指导者–操作者组合。提供 RGB、深度、手部/头部姿态、眼动、IMU、语音相关标注、相机标定与数据划分。任务包括错误检测、干预类型预测和手部动作预测。这里是真实人–人协作采集，不是已验证的自主 AI 指导系统。对建筑研究可参考时间同步、动作起止、指导/干预及错误标注；不要将语音流、手部跟踪等假设为 SpatialMP4 已具有的可靠接口。

### P011 — Augmented reality on industrial assembly line: Impact on effectiveness and mental workload
[PubMed](https://pubmed.ncbi.nlm.nih.gov/35561532/)；2022。
在真实工业装配环境比较 AR 指令和计算机指令；通过完成时间、错误数及眼动、NASA-TLX、双任务范式研究效果和负荷。可借鉴真实人员对照、客观与主观负荷并行测量。不是 Agent Benchmark；样本量、统计模型和实验结果待正文核查。

### P012 — Comparing Head-Mounted and Handheld Augmented Reality Instructions for Manual Assembly Tasks Under Increasing Spatial Task Complexity
[ACM 2026](https://doi.org/10.1145/3820253.3831407)。
18 人探索性被试内研究，比较显示器、手持 AR、头显 AR 三种指导方式，设置三个空间任务复杂度；记录时间、装配错误及改编 RTLX 负荷。研究使用未验证的改编负荷量表，不能不加说明地等同于标准 NASA-TLX。可借鉴：被试内控制个体差异、难度分层，后续需检查任务顺序平衡及统计方法。

### P025 — Ego-Exo4D

**来源：** [2024 CVPR / 2025 IJCV](https://link.springer.com/article/10.1007/s11263-025-02557-6)；方向：真实作业多视角数据。

740 人、13 城市、123 场景、1286 小时；同步第一/第三视角，标注关键步骤、过程依赖、姿态、熟练度。

**局限与迁移：** 用于人员步骤/进度标注，不是直接评价建筑 Agent 实际协同收益。

### P038 — AI-Powered Conversational Assistance in Augmented Reality for Multi-Step Tasks

[2026 IEEE VR](https://ieeexplore.ieee.org/abstract/document/11457520)；研究方向：真实人员多步骤 AR 助手。

出版商摘要检索结果：比较带 LLM 对话助手的 AR 指导与静态 AR 手册；报告总体完成时间和主动工作时间的差异。

**待核查及可借鉴点：** 全文入口不可达；需核查参与者、顺序平衡及任务难度。应分别记录模型等待和有效工作时间。

## D08 建筑工程与 BIM

### P008 — IFC-Bench V2
[期刊](https://www.sciencedirect.com/science/article/pii/S0926580526005017)；[数据](https://huggingface.co/datasets/sylvainHellin/ifc-bench)；[变更记录](https://huggingface.co/datasets/sylvainHellin/ifc-bench/blob/main/docs/CHANGELOG.md)。
论文/初始版本报告 1027 QA、37 模型。2026-12-09 的 v2.0.4 说明将当前统计更正为 1026 QA、50 IFC 文件（不等于所有模型都有问答）；历史评估冻结划分包含 514 个测试问题；删除一项跨划分重复题并多次修正答案，部分修订涉及测试集。因此必须固定数据版本、哈希与划分，不能直接混合不同版本的成绩。可借鉴：BIM 属性与几何查询、独立答案审核、数据版本控制。未核实全部 CSV 字段与评价器。

### P009 — BIM-Edit
[预印本](https://arxiv.org/abs/2606.20146)；[数据卡 Composition/Fields](https://huggingface.co/datasets/BIM-Edit/BIM-Edit-Tasks)。
324 个自然语言 IFC 编辑任务；create/update/delete 各 108，direct/spatial/topological 各 108，真实/人工场景各 162。每个任务关联初始 IFC、参考 IFC 和编辑指令；涉及墙、板、空间、门、窗和柱。数据卡报告 88 个不同初始模型及 98 个不同参考模型。可借鉴：基于构件几何、语义及拓扑检查模型修改；评估新增/删除/修改及无关元素是否被误改。这里的构件类别不包括配电箱任务，需自行扩展，而不是宣称现有数据已覆盖。完整 evaluator、容差和任务生成方式待核查。

### P010 — AEC-Bench
[预印本](https://arxiv.org/abs/2603.29199)；[官方数据](https://huggingface.co/datasets/nomic-ai/aec-bench)。
196 个真实工程文档任务实例，覆盖图纸、平面图、明细、规范、报审资料等。重点是数字化工程工作而非现场物理操作。可借鉴真实工作指令、多文档证据组织、工程任务结果检查。执行预算、基线与自动评价细节待全文核查。

### P024 — BIM-ARDM

**来源：** [2022 Buildings](https://doi.org/10.3390/buildings12020140)；方向：真实建筑巡检人员实验。

论文 §5：11 人被试内试验，AR 与纸图顺序平衡；每条件检查 30 个构件（18 正常、8 轻微、4 严重）。正确率约82%与59%，耗时均值639.6s与1029.3s；配对检验与 Wilcoxon，另测 SUS、Paas。

**局限与迁移：** 10/11 缺乏专业现场巡检经验；试验为小样本，AR 漂移会误报，不代表 Agent 效果。原论文阈值不得直接移作项目工程容差。

### P028 — BIBIMBAP

**来源：** [2026 EC3 / 预印本](https://ec-3.org/publication/ec32026_271/)；方向：IFC CRUD 编程评价。

100 个任务，覆盖 CRUD 与空间、几何、拓扑、数值及概念类别；任务包含语言提示、IFC、结构化预期输出和自动测试脚本。

**局限与迁移：** https://arxiv.org/abs/2611.09933；测试脚本细节未核实。

### P029 — Production BIM Workflows Using Agentic Automation

**来源：** [2026 Buildings](https://www.mdpi.com/2075-5309/16/21/4183)；方向：生产 BIM 工作流。

基于生产 BIM 工作流评估模型；包含合规、图纸审查及工程工具场景；参考文献可扩展 BIM 相关评价。

**局限与迁移：** 阅读范围为论文页面与摘要，任务数及细分实验待核查。

### P031 BIMgent
[正式期刊](https://doi.org/10.1016/j.autcon.2026.107302)、[官方代码和附录](https://github.com/ZihanDDD/BIMgent)、[早期项目](https://tumcms.github.io/BIMgent.github.io/)。从平面图和任务要求出发，分层规划后通过 GUI 操作专业 BIM 软件；正式论文公开 45 个案例的平面图、任务规范与结果可视化。2025 workshop 与后续正式论文实验条件及报告结果不同，不混用分数。对本项目：需要分别比较 IFC API 与 GUI 操作的成功率、模型状态和耗时，且将平面图输入与真实 RGB-D 观测输入分开。

### P034 — OBRNIT: Ontology for BIM-Based Robotic Navigation and Inspection Tasks

[2024 Buildings](https://www.mdpi.com/2075-5309/14/8/2274)；研究方向：BIM 导航与巡检本体。

正文 §§3–4：整合机器人能力、建筑空间、路线节点边、巡检目标及 IFC 与现场不一致类型（缺失、额外、属性偏差）。真实建筑第九层漏水巡检案例，33 位专家问卷；不是标准化大规模 Agent Benchmark。

**待核查及可借鉴点：** 直接借鉴现场/BIM 差异与路线约束的语义定义；先验 BIM 不应假定可靠。

### P035 — Mixed Reality Assembly Orchestration for cross-laminated timber construction driven by zero-shot vision and LLM-based reasoning

[2026 Automation in Construction](https://www.sciencedirect.com/science/article/pii/S0926580526003468)；研究方向：BIM+视觉+LLM+MR+执行。

出版商摘要检索结果：MRAO 整合 BIM 装配知识、基于几何的零样本识别、LLM 规划、MR 指导及辅助搬运执行机构。

**待核查及可借鉴点：** 高度相关系统论文；全文入口不可达，任务集、实验设计与指标待核查。不能宣称尚无此种组合架构。

### P036 — Automating on-site object inspection with a quadruped robot and BIM

[2025/2026 期刊条目（卷期待核实）](https://www.sciencedirect.com/science/article/pii/S0926580525006119)；研究方向：现场自动巡检。

出版商摘要检索结果：面向 BIM 与现实不一致的场景，提出四足机器人自适应 BIM 驱动导航与自动巡检框架。

**待核查及可借鉴点：** 全文入口不可达；需核查自主性、路线更新、真值、具体任务与测试规模。

### P037 — MAESTRO: Fine-Tuned Multiagent Large Action Model-Based GenAI Assistant Integrating IoT Sensing, Smart Control, and Extended Reality for Human-Building Interaction

[2026 ASCE](https://doi.org/10.1061/JCCEE5.CPENG-7915)；研究方向：XR 建筑交互 Agent。

出版商摘要检索结果：使用 LAM 多智能体、检索推理、MCP、IoT 与 XR，测试安全巡检、系统控制、故障排查及操作指导；报告工具调用、设备执行、遥测一致性及端到端成功。

**待核查及可借鉴点：** 全文入口不可达；是否公开标准化任务及评价器未知，优先精读。

### P039 — UndergrBench: Multimodal large language model benchmark for intelligent construction in underground engineering

[2026 Automation in Construction](https://www.sciencedirect.com/science/article/pii/S0926580526002384)；研究方向：地下工程 MLLM 能力评测。

出版商摘要检索结果：评估地下工程专业、高风险情境下多模态模型能力与可靠性。

**待核查及可借鉴点：** 全文入口不可达，任务数据和是否可交互需核实；不能直接分类为具身闭环 Benchmark。

### P040 — ConstrucSim: A Reproducible Platform for Dexterous Humanoid Robot Perception, Planning, and Contact in Construction

[2026 ASCE](https://doi.org/10.1061/9780784486979.005)；研究方向：施工机器人感知、规划及接触。

出版商摘要检索结果：标准化施工场景、共享时钟的多模态感知，并匹配仿真与实物测试单元。

**待核查及可借鉴点：** 需核查实际任务、复现包、实物与仿真差异及开放性。

### P041 — Enabling spatial intelligence in the AEC lifecycle: a framework and review of large language models

[2026 Artificial Intelligence Review](https://doi.org/10.1007/s10462-026-11737-w)；研究方向：AEC 空间智能综述。

已发表摘要：综述 76 项研究，覆盖设计、施工、运维等；指出空间推理精度、物理具身性、数据治理的不足。

**待核查及可借鉴点：** 截至本分析仅核查出版商摘要；其参考文献应作为专项引文追踪来源，而非直接计算为 76 项已分析文献。

### P042 — Vision-language model-based intelligent assistant for onsite construction safety inspection

[2026 Automation in Construction（DOI 年 2025）](https://doi.org/10.1016/j.autcon.2025.106728)；研究方向：现场安全巡检助手。

出版商摘要检索结果：融合 CV 几何推理与 LLM，移动端危险识别、合规及对话指导，真实施工场景验证。

**待核查及可借鉴点：** 全文入口不可达；需核查安全真值、模型错误与人机实验；与一般巡检任务区分。

### P043 — SafeBuild-Bench: A Temporal-Robust Construction Safety Benchmark with Graph-Enhanced Data Mining

[2026 KDD](https://doi.org/10.1145/3770855.3817581)；研究方向：施工安全时序/站点泛化。

出版商摘要检索结果：用元数据驱动的施工安全基准测试多模态模型在时间与工地变化下的表现。

**待核查及可借鉴点：** 未核查正文、数据及指标；目前作为泛化评测重点候选，不将其误认作具身 Agent 任务执行评测。

### P044 — AI Agent Framework Research for Dynamic BIM Query via Retrieval-Augmented Code Generation for IFC

[2026 Buildings](https://www.mdpi.com/2075-5309/16/14/2786)；研究方向：BIM 查询工具与纠错。

出版商摘要检索结果：通过检索增强生成 IFC 查询代码，评价执行成功、答案准确性、代码正确性及延迟，比较检索与反馈自调试。

**待核查及可借鉴点：** 进一步核查任务划分、工具错误、消融设计与可复现数据；不是现场作业 Benchmark。

## 横向比较与专题综合

### 横向比较
|ID|环境|输入及输出|任务与评价|建筑适用性|
|---|---|---|---|---|
|P001 EAI|VirtualHome、BEHAVIOR|符号状态/指令→目标、子目标、动作、状态转换|按决策模块与错误类型评估|解耦感知和规划|
|P002 EmbodiedBench|4 个仿真环境|多模态观测→高层或原子动作|1128 个任务、6 个能力子集|任务分层与模态消融|
|P003 OpenEQA|真实环境观测历史或主动探索|问题、视觉观测→自然语言答案|开放答案的 LLM 评价|离线空间视频与交互探索分别评价|
|P004 VSI-Bench|真实室内视频|视频、问题→答案|5000+ 问答、288 视频|空间尺度、距离与记忆|
|P005 Habitat|仿真导航|目标类别/图像、观测→动作轨迹|成功率、SPL|目标导航与实际路径效率|
|P006 PARTNR|室内协作仿真|指令、环境状态→多主体动作|空间、时序、异构能力约束|人员和 Agent 分工|
|P007 HoloAssist|真实头显操作|同步传感器与语音→错误/干预/动作预测|真实协作数据与子任务|观测、反馈和人员干预标注|
|P008 IFC-Bench|IFC 模型|模型及问题→答案|BIM QA|建筑语义、几何查询|
|P009 BIM-Edit|IFC 模型|初始模型及指令→修改模型|增删改、直接/空间/拓扑任务|数字建模结果评价|
|P010 AEC-Bench|工程文档|图纸及项目资料→工程任务结果|图纸、跨图纸、协调任务|工程任务真实性|
|P011 AR 工业装配|真实工业环境|AR/计算机指导→人员装配|时间、错误、认知负荷|人机实验方法（非 Agent Benchmark）|
|P012 AR 空间复杂度|真实人员装配实验|显示器/手持AR/头显AR→人员装配|不同空间难度、时间、错误、负荷|AR 对照与难度控制（非 Agent Benchmark）|

### 当前结论及证据边界
1. 空间问答、规划诊断、导航、协作和 BIM 数字操作已有分别对应的评测。
2. 已核查的研究不能直接证明不存在融合真实建筑观测、人员协作和 BIM 写入的端到端评测；须开展针对性检索。
3. SpatialMP4ToBIM 的 RGB、Depth、Pose 与目标 BIM 可作为候选输入/输出，实际可用性和精度尚需测定；参考 BIM 要独立校验。
4. 区分离线感知、在线导航指导、数字工具自主操作以及真实物理执行，不把人的行走或测量归为 Agent 自主物理执行。
5. 暂不制定最终任务类别、误差阈值或单一综合分数。先建立证据矩阵，并补充建筑现场巡检、跨楼层路线、人机实验统计、权限和安全约束。

### 综合发现

- CapNav 已将多层空间及不同通行能力纳入路线评价，不能宣称既有研究完全未考虑这些约束。
- LIVIN 已研究真实建筑空间重建到交互评估，但需要进一步核查其语义与几何表达是否可支持 IFC 工作流。
- ToolSandbox、τ²-bench 提供中间状态、禁止操作及双主体共享环境的独立评测机制，适合抽取建筑作业的数字接口设计。
- BIM-ARDM 已将现场构件巡检、AR 指导、结果回写与人员实验结合；其系统不等同于自主 Agent，但可直接作为建筑场景对照实验参考。
- BIBIMBAP 和 BIM-Edit 证明 BIM 编辑任务及自动化校验已有研究，不能将 BIM 工具调用本身作为未经验证的创新点。

### 深化核查：BIBIMBAP 与生产 BIM 工作流

P028 [论文 Benchmark / Task Categorization](https://arxiv.org/abs/2611.09933)：100 项独立原子任务，5 个类别各 20 项；任务输入包括特定 IFC 与语言提示，检索类提供结构化输出模式；创建/更新/删除类使用 IfcOpenShell 的 Python 检查脚本分析原始和输出文件，每个检查脚本经第二人验证。模型与采样次数可配置并记录输出。由于作者有意独立执行原子任务，不能将其成绩等同完整多阶段设计流程表现。对建筑任务可先以原子构件操作建立可自动验证的子目标，再独立测闭环组合任务。

P029 [论文 §3 Method、§4 Results、Appendix A](https://www.mdpi.com/2075-5309/16/21/4183)：在商业 Revit 插件环境中运行四类生产任务，十个模型不全部覆盖所有任务，只有六个完成全部四类，跨类排名必须据此限制。任务涵盖实际 ISO 19650 BEP、扫描规范、带 API 的图纸审查、含对抗性因素的 Revit 操作。评分包括分项量规、人工核对、模型产物和成本记录，公开分项评分及综合权重敏感性分析脚本。楼层/视图名称歧义、错误对象和删除风险说明最终模型正确性与过程安全应分别验证。部分商业环境无法公开时应明确复现限制。这里核查的是正文描述，并未实际执行其评分脚本。
