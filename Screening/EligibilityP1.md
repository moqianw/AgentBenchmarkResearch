# P1 原始来源与全文资格筛选（历史记录）

2026-12-10。57条P1全部逐条记录资格判断；并非全部已完成全文筛选。依据本次实际读取的原始摘要、官方项目/数据、相关正文段落或出版商检索摘录。FULL_ELIGIBLE 是已经核查足够方法/实验正文、符合至少一项RQ的研究，可进入证据提取；ABSTRACT_PASS 是原始摘要明确相关、待全文；SOURCE_PASS 是官方项目/数据/协议明确相关、待论文或完整技术文档；PENDING 是检索摘录、访问障碍或疑似版本重合，不能视为通过或排除。

|状态|数量|
|---|---:|
|ABSTRACT_PASS|29|
|SOURCE_PASS|11|
|FULL_ELIGIBLE|7|
|PENDING|10|
|合计|57|

未新增排除。保留原始1,439条记录和497条CORE初筛；不改变历史证据数。

## FULL_ELIGIBLE（7）

|编号|研究|研究类型|原始来源与位置|资格判断|关联问题|
|---|---|---|---|---|---|
|P024|BIM-ARDM|真实人员实验|[来源](https://www.mdpi.com/2075-5309/12/2/140)；§5.1 User Study|11人被试内；纸图对照AR，顺序平衡，每条件30构件；缺陷类别与位置误差明确，非自主Agent。|RQ06,RQ07,RQ08|
|P029|Production BIM Workflows Using Agentic Automation|基准|[来源](https://www.mdpi.com/2075-5309/16/21/4183)；§3 Method, §3.1–3.2|四类生产BIM任务；10模型中仅6个完成全部轨道，每任务单次运行；同一Revit工具契约。|RQ02,RQ07,RQ08,RQ09|
|P034|OBRNIT: Ontology for BIM-Based Robotic Navigation and Inspection Tasks|应用方法/实验|[来源](https://www.mdpi.com/2075-5309/14/8/2274)；Case study / expert survey|BIM与实际障碍不一致时进行重规划；现场第九层漏水案例及33名专家调查，非独立标准化Agent基准。|RQ03,RQ05,RQ08|
|P036|Automating on-site object inspection with a quadruped robot and BIM|应用方法/机器人实验|[来源](https://acris.aalto.fi/ws/portalfiles/portal/199441701/Automating_on-site_object_inspection_with_a_quadruped_robot_and_BIM.pdf)；§3.7, §4, Table 1 (PDF页14–17，含封面)|同一BIM数字孪生与实物，模拟动态障碍和BIM偏差各20次，真实单次6目标；导航、可用图像及分类指标分层。|RQ02,RQ03,RQ05,RQ07,RQ08|
|P038|AI-Powered Conversational Assistance in Augmented Reality for Multi-Step Tasks|真实人员实验|[来源](https://tugraz.elsevierpure.com/ws/portalfiles/portal/106982140/2026-IEEE-DDIA_VR_2026.pdf)；§3.5, §4.1–4.4, §6 (PDF页4–8)|36名参与者、两独立组，三类任务；总时间与扣除AI等待的有效时间分开，NASA-TLX等量表；总耗时未必改善。|RQ02,RQ06,RQ07,RQ08|
|P044|AI Agent Framework Research for Dynamic BIM Query via Retrieval-Augmented Code Generation for IFC|方法及基准|[来源](https://www.mdpi.com/2075-5309/16/14/2786)；§5.2–5.3 / Tables 4,7 / Appendix A|24条查询分简单、关系、复杂各8条，IFC计算参考答案；执行成功、答案准确、代码正确与延迟，检索及自调试消融。|RQ02,RQ04,RQ05,RQ07,RQ08|
|P177|A Metadata-Grounded LLM Framework for Conversational BIM Information Retrieval in Immersive VR Environments|方法及基准|[来源](https://www.mdpi.com/2075-5309/16/16/3168)；Evaluation / §5 / Data Availability|30条BIM查询，预期与返回Element ID集合计算P/R/F1；未成功执行尝试另统计，不能用成功查询准确率代表端到端成功。|RQ04,RQ05,RQ07,RQ09|

## ABSTRACT_PASS（29）

|编号|研究|研究类型|原始来源与位置|资格判断|关联问题|
|---|---|---|---|---|---|
|P001|Embodied Agent Interface: Benchmarking LLMs for Embodied Decision Making|基准|[来源](https://arxiv.org/abs/2410.07166)；Abstract|统一任务及模块输入输出；可诊断最终成功率之外的决策错误。|RQ02,RQ05,RQ07,RQ09|
|P002|EmbodiedBench|基准|[来源](https://proceedings.mlr.press/v267/yang25f.html)；Abstract|1128个任务、4个环境、6类能力子集；视觉驱动的高低层任务。|RQ02,RQ03,RQ05,RQ08|
|P004|VSI-Bench / Thinking in Space|基准|[来源](https://arxiv.org/abs/2412.14171)；Abstract v2|超过5000组视频空间问答；可迁移至离线空间视频评价。|RQ04,RQ05,RQ07|
|P009|BIM-Edit|基准|[来源](https://arxiv.org/abs/2606.20146)；Abstract；https://huggingface.co/datasets/BIM-Edit/BIM-Edit-Tasks 数据查看器|324条编辑任务，数据查看器显示输入IFC、参考IFC、指令、目标、评价字段；尚未读取完整IFC和评价器。|RQ02,RQ04,RQ07,RQ09|
|P010|AEC-Bench|基准|[来源](https://arxiv.org/abs/2603.29199)；Abstract；https://huggingface.co/datasets/nomic-ai/aec-bench Task taxonomy|图纸理解、跨图纸推理及项目协调，有正式评测协议描述。|RQ01,RQ02,RQ04,RQ07|
|P015|ToolSandbox|基准|[来源](https://arxiv.org/abs/2408.04682)；Abstract v2|有状态工具、隐式依赖、用户模拟器及中间与最终里程碑；适合非唯一路径评价。|RQ02,RQ05,RQ07,RQ09|
|P017|τ²-bench|基准|[来源](https://arxiv.org/abs/2506.07982)；Abstract|用户和Agent共同操作共享状态，适合数字/物理角色分工的评价设计；不等同真人实验。|RQ02,RQ06,RQ07|
|P020|BEHAVIOR-1K|基准/仿真平台|[来源](https://proceedings.mlr.press/v205/li23a.html)；Abstract|1000项人本日常活动、50场景和物理语义属性；OmniGibson支持状态交互。|RQ02,RQ03,RQ04|
|P023|LIVIN|基准/数字孪生|[来源](https://arxiv.org/abs/2610.12069)；Abstract v3 (2026-12-07)|30户真实住宅数字孪生，逐阶段人工复核；v3明确列出3D检测、重建、loco-navigation三项评价，旧记录的四项描述需按版本更正。|RQ03,RQ04,RQ05|
|P052|Pro2Assist: Continuous Step-aware Proactive Assistance with Multi-modal Egocentric Perception for Long-horizon Procedural Tasks|方法及评测|[来源](https://arxiv.org/abs/2605.04227)；Abstract v2|AR眼镜连续感知、步骤进度推断、主动提示；公共数据及真实测试台数据评价。|RQ04,RQ06,RQ08|
|P053|Multi-agent framework for schema-guided reasoning and tool-augmented interaction with IFC models|方法及评测|[来源](https://orca.cardiff.ac.uk/id/eprint/186047/)；大学机构库 Abstract|IFC-Agent查询、推理、修改；多跳、坐标变换、图构建及比较评价。|RQ02,RQ05,RQ07|
|P054|Reliable LLM-driven BIM automation through capability-based multi-dimensional evaluation|方法及评测|[来源](https://digitalcommons.mtu.edu/michigantech-p2/2484/)；大学机构库 Abstract|31项组件/装配/系统级任务、238个错误；多属性可靠性与人工BIM脚本对照。|RQ02,RQ05,RQ07,RQ08|
|P080|Plan, Watch, Recover: A Benchmark and Architectures for Proactive Procedural Assistance (EgoProactive / Pro2Bench)|基准及方法|[来源](https://arxiv.org/abs/2606.04970)；Abstract v2|EgoProactive四类任务与偏离恢复；Pro2Bench评价干预时机、规程完成和响应质量。|RQ02,RQ04,RQ06,RQ07|
|P087|A Benchmark for Interactive Augmented Reality Instructions for Assembly Tasks|AR人员实验方法|[来源](https://www.media.mit.edu/publications/a-benchmark-for-interactive-augmented-reality-instructions-for-assembly-tasks/)；Abstract|标准化装配任务及跨任务指标/实验设计；适合作为人因方法参考。|RQ06,RQ07,RQ08|
|P098|Text2BIM: Generating Building Models Using a Large Language Model-Based Multiagent Framework|方法及评测|[来源](https://arxiv.org/abs/2408.08054)；Abstract v2|多Agent生成可编辑BIM，规则检查反馈，三种LLM比较；非现场完整基准。|RQ02,RQ05,RQ07|
|P159|ObjectNav Revisited: On Evaluation of Embodied Agents Navigating to Objects|评价协议|[来源](https://arxiv.org/abs/2006.13171)；Abstract v2|ObjectNav任务、目标成功条件、主体参数与环境规范。|RQ02,RQ05,RQ07|
|P160|On Evaluation of Embodied Navigation Agents|评价协议|[来源](https://arxiv.org/abs/1807.06757)；Abstract|导航定义、泛化、指标与标准场景的共识协议。|RQ05,RQ07,RQ08|
|P186|BIM-based indoor path planning considering obstacles|应用方法/导航|[来源](https://isprs-annals.copernicus.org/articles/IV-2-W4/417/2017/)；Abstract|IFC几何语义、多楼层障碍、2D/3D空间细分建立导航网络并实验验证。|RQ03,RQ05,RQ07|
|P189|Indoor navigation and information sharing for collaborative fire emergency response with BIM and multi-user networking|应用方法/实验|[来源](https://pure.uos.ac.kr/en/publications/indoor-navigation-and-information-sharing-for-collaborative-fire-/)；大学机构库 Abstract|BIM路径、传感器融合定位、多人共享；比较计算时间和定位误差。|RQ03,RQ05,RQ06,RQ07|
|P644|TASKOGRAPHY|基准|[来源](https://arxiv.org/abs/2207.05006)；Abstract|3D场景图上的符号任务规划，隔离视觉学习误差。|RQ02,RQ03,RQ05,RQ07|
|P747|CHAIC|基准|[来源](https://arxiv.org/abs/2411.01796)；Abstract v3|具身Agent观察人员约束和意图，协作规划与长程任务；仿真主体不是真实工人。|RQ02,RQ06,RQ07|
|P750|Habitat-MAS|基准及方法|[来源](https://arxiv.org/abs/2410.22662)；Abstract v2|Habitat-MAS覆盖感知、导航、操作和多楼层重排；依据机器人能力分工。|RQ02,RQ05,RQ06|
|P1022|Habitat-GS|仿真平台及评测|[来源](https://arxiv.org/abs/2604.12626)；Abstract v2|Habitat-Sim集成3DGS和动态人物；点目标及人感知导航评估。|RQ03,RQ05,RQ09|
|P1035|ESI-Bench|基准|[来源](https://arxiv.org/abs/2605.18746)；Abstract v2|OmniGibson中10类29子类主动感知—行动任务；比较主动及被动观测。|RQ02,RQ03,RQ05|
|P1064|E3VS-Bench|基准|[来源](https://arxiv.org/abs/2604.17969)；Abstract v3|99个3DGS场景、2014问答任务，5-DoF主动视角控制与人类对照。|RQ03,RQ04,RQ05,RQ07|
|P1088|SceneTeract|验证接口及基准|[来源](https://arxiv.org/abs/2603.29798)；Abstract v2|分解原子操作，按可达、净空和可通行空间进行确定性几何验证和错误诊断。|RQ02,RQ03,RQ05,RQ07|
|P1225|IndoorR2X|基准及仿真|[来源](https://arxiv.org/abs/2603.20182)；Abstract v4|移动机器人和静态IoT共享语义状态；配置任务、传感器及团队，比较协作效率与可靠性。|RQ03,RQ06,RQ08,RQ09|
|P1330|IndEgo: A Dataset of Industrial Scenarios and Collaborative Work for Egocentric Assistants|数据集及基准|[来源](https://proceedings.neurips.cc/paper_files/paper/2025/hash/8e5dc5969a6174fcaaececd890c7f59b-Abstract-Datasets_and_Benchmarks_Track.html)；Abstract|工业装配、巡检、维修等第一/第三视角数据及双人协作；非自主Agent实地成效。|RQ04,RQ06|
|P1331|The Effect of Augmented Reality on Performance, Task Loading, and Situational Awareness in Construction Inspection Tasks|真实人员实验|[来源](https://hci.cs.umanitoba.ca/publications/details/the-effect-of-augmented-reality-on-performance-task-loading-and-situational)；大学研究组 Abstract|18人双任务研究比较纸图与两AR系统，施工巡检时间、漏检、负荷、情境意识。|RQ06,RQ07,RQ08|

## SOURCE_PASS（11）

|编号|研究|研究类型|原始来源与位置|资格判断|关联问题|
|---|---|---|---|---|---|
|P003|OpenEQA|基准|[来源](https://open-eqa.github.io/)；Abstract / benchmark|真实环境历史观测与主动探索问答，自动评分与人工判断对照。|RQ03,RQ04,RQ05,RQ07|
|P005|Habitat Navigation Challenge 2023|挑战协议|[来源](https://github.com/facebookresearch/habitat-challenge)；官方挑战仓库（已归档）|导航挑战及配置入口；须固定具体挑战版本，不能以通用Habitat代码替代挑战协议。|RQ03,RQ05,RQ07,RQ09|
|P006|PARTNR|基准|[来源](https://aihabitat.org/partnr/)；Task generation / human-in-the-loop|10万任务、空间/时序/能力约束、仿真验证生成与真人参与接口。|RQ02,RQ04,RQ06,RQ07|
|P007|HoloAssist|数据集与子任务基准|[来源](https://holoassist.github.io/)；Abstract / Download|真实头显同步记录和人—人指导，包含错误检测、干预及手部预测；不是自主AI人员实验。|RQ04,RQ06,RQ07|
|P008|IFC-Bench v2 / Agentic Search for BIM Information Extraction: Systematic Evaluation|基准|[来源](https://huggingface.co/datasets/sylvainHellin/ifc-bench)；Dataset structure / question taxonomy / fixed split|可追溯IFC查询数据、划分、数据版本与问答分类；当前未核期刊全文。|RQ04,RQ05,RQ07,RQ09|
|P013|CapNav|基准|[来源](https://makeabilitylab.github.io/CapNav/)；Abstract / inputs and evaluation|室内视频+导航图+移动能力+任务；可行性、路径合法性、可通行性和推理有效性。|RQ02,RQ05,RQ07|
|P018|ALFRED|基准|[来源](https://askforalfred.com/)；Project overview / data explorer|自然语言+第一视角到长程动作序列，包含不可逆状态变化。|RQ02,RQ04,RQ05|
|P019|TEACh|基准|[来源](https://teachingalfred.github.io/)；Project overview / example episode|指挥者与执行者通过文本协作完成仿真任务，区分人类采集和Agent评测。|RQ02,RQ04,RQ06|
|P031|BIMgent / Generating Building Information Models via computer-use agents|方法及基准|[来源](https://github.com/ZihanDDD/BIMgent)；README: evaluation cases / appendices|45个平面图及任务规范，GT目录和评价脚本；期刊卷期2027年1月，在线发布与卷期分开。|RQ02,RQ04,RQ07,RQ09|
|P100|Habitat 3.0: A Co-Habitat for Humans, Avatars, and Robots|环境及基准|[来源](https://aihabitat.org/habitat3/)；Project overview / benchmark tasks|真人在环及虚拟人模型，家庭协同任务；真实人员操作发生于仿真。|RQ03,RQ06,RQ08|
|P1109|ROAM-Bench|基准|[来源](https://rxjfighting.github.io/ROAM-Bench/)；Official project / Benchmark|250任务、27室内环境、11类任务；分别验证结果和探索证据，原arXiv直链仍不可达。|RQ02,RQ05,RQ07|

## PENDING（10）

|编号|研究|研究类型|原始来源与位置|资格判断|关联问题|
|---|---|---|---|---|---|
|P028|BIBIMBAP|基准候选|[来源](https://arxiv.org/abs/2611.09933)；直接访问失败；https://www.isse.tu-clausthal.de/ueber-uns/nachrichtenuebersicht/nachrichtendetail/research-on-benchmarking-llm-based-text-to-bim-systems-accepted-at-ec3-2026|大学公告及检索摘要支持IFC编辑相关性；本次未取得完整原始摘要/正文，保留优先。|RQ02,RQ07,RQ09|
|P035|Mixed Reality Assembly Orchestration for cross-laminated timber construction driven by zero-shot vision and LLM-based reasoning|应用方法|[来源](https://www.sciencedirect.com/science/article/pii/S0926580526003468)；出版商检索摘录，正文未核|MRAO涉及BIM、视觉识别、LLM规划、MR及执行机构；尚需任务和实验全文。|RQ02,RQ06,RQ08|
|P037|MAESTRO: Fine-Tuned Multiagent Large Action Model-Based GenAI Assistant Integrating IoT Sensing, Smart Control, and Extended Reality for Human-Building Interaction|应用方法|[来源](https://ascelibrary.org/doi/10.1061/JCCEE5.CPENG-7915)；出版记录/检索摘录；全文未取得|XR、IoT与多Agent高度相关；尚无法核对任务与评价协议，在线年份和2027卷期另核。|RQ01,RQ05,RQ06|
|P040|ConstrucSim: A Reproducible Platform for Dexterous Humanoid Robot Perception, Planning, and Contact in Construction|环境/平台|[来源](https://ascelibrary.org/doi/10.1061/9780784486979.005)；出版商检索摘录|施工机器人标准环境线索；需原文确认场景、动作、指标及开放性。|RQ03,RQ09|
|P042|Vision-language model-based intelligent assistant for onsite construction safety inspection|应用方法|[来源](https://www.sciencedirect.com/science/article/pii/S092658052500768X)；出版商检索摘录|现场视觉语言安全巡检与几何推理；实验和真值未核。|RQ05,RQ06,RQ07|
|P055|Error Taxonomy and Failure Analysis of Large Language Models for BIM Scripting|错误分类方法|[来源](https://digitalcommons.mtu.edu/michigantech-p2/3025/)；出版记录及摘要式检索结果|与P054同作者、主题高度重合；待全文比较任务、错误样本和实验是否重复，不能双计。|RQ05,RQ07,RQ08|
|P088|Framing the Scene: An Examination of Augmented Reality Head Worn Displays in Construction Assembly Tasks|人员实验|[来源](https://ieeexplore.ieee.org/abstract/document/9090631)；出版商检索摘要|AR头显与纸图木框墙装配比较；需全文核样本与统计。|RQ06,RQ08|
|P183|IFC-QA: A Benchmark for Evaluating LLM Reliability over Industrial Building Information Models|基准候选|[来源](https://openreview.net/forum?id=H6vTDjJMZ9)；OpenReview浏览器验证；PDF亦阻断|检索结果显示工业IFC及推理层级；未取得完整摘要或正文。|RQ04,RQ05,RQ07|
|P184|Enhancing usability and attention alignment in AR-based construction assistance through formative multimodal evaluation|人员实验|[来源](https://www.sciencedirect.com/science/article/pii/S0360835226006601)；出版商检索摘录|施工AR形成性评价、注意分配和反馈改版；全文未核样本、任务及指标。|RQ06,RQ08|
|P1322|BIM-AuditBench: A Granularity-Controlled Benchmark for Evaluating Large Language Models in BIM-based Code Compliance Checking|基准候选|[来源](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7656177)；SSRN检索摘录，原文未取得|BIM规范检查粒度分层；待核任务、数据与评价。|RQ02,RQ05,RQ07|

## 已核查正文的关键方法差异

P036 将仿真与实物统一到同一建筑BIM先验和高层软件栈，分别注入动态障碍与BIM差异。任务成功率是到达视点并拍图的目标比例；定性成功率只在已取得图像上判断可用于巡检；分类P/R/F1仅在定性成功图像上计算。两种模拟场景各20次，真实环境只有1次6目标，不应将条件分类成绩解释为总体成功或充分泛化。论文：§3.7、Table 1、§4。对本项目：区分到达、采集、有效观察、最终巡检结果，使用独立真值并报告每级分母。

P038 采用36人两独立组（有/无对话Agent），组内三类作业难度，头显内PDF手册为共同基线。总耗时由系统日志取得，有AI组另计算扣除等待响应的有效耗时。总耗时不能被有效耗时替代；须同时记录响应延迟、负荷、错误和用户体验。论文：§3.5、§4、§6。真实实验非建筑现场，需迁移验证。

P177 用稳定BIM元素ID对齐Unity几何和元数据，以期望ID集合与实际检索集合算查准/查全/F1，另行记录失败、未映射及重复尝试。论文Evaluation、§5及Data Availability；开源数据与代码是后续核查入口，尚未运行。P044用24条查询及IFC直接计算答案，评价代码正确与实际执行，不把语法正确当成语义正确。

P029的四个生产BIM轨道并非所有模型全覆盖，且每任务只跑一次；不能把跨轨道排名或单次成绩当稳定可靠性。P024和P034是实验/案例方法参考，不计为独立通用Agent Benchmark。

## 版本与证据边界

- P023最新可访问v3明确三项评价，旧记录中四项任务描述需要按版本核对，不把先前摘要当作当前版本结果。
- P054与P055同作者且同主题；未完成全文数据重合核对，保留P055待定，不重复计为独立实验。
- P031与P037需区别2026在线发表和2027卷期。未查到全文不自动排除。此次只验证正文关键方法段，未逐段精读全文或执行代码。P2的99条、其余341条CORE、701条SUPPORT和223条REVIEW后续仍需分层处理。


## 当前状态

旧表保留历史判断；以更新后的 [EligibilityP1.csv](EligibilityP1.csv) 和 [统一资格筛选](Eligibility.md) 为准。P1当前：{"ABSTRACT_PASS":16,"SOURCE_PASS":9,"FULL_ELIGIBLE":23,"PENDING":9}。
