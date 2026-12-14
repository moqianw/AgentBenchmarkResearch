# 重点文献资格筛选（当前统一记录）

2026-12-10。固定156条P1/P2候选。FULL_ELIGIBLE指已读足够的正文方法、评价协议或实验段，符合RQ；不是全篇精读或复现。ABSTRACT_PASS、SOURCE_PASS仍需进一步核正文；PENDING为尝试访问或既有版本问题未解决；NOT_CHECKED为尚未进行本阶段原始来源核查。既有初筛不变。

|状态|P1|P2|合计|
|---|---:|---:|---:|
|FULL_ELIGIBLE|49|91|140|
|ABSTRACT_PASS|6|3|9|
|SOURCE_PASS|0|3|3|
|PENDING|2|2|4|
|NOT_CHECKED|0|0|0|
|合计|57|99|156|

## 正文资格核查与新证据位置

P1新增16条通过关键正文；P2新增3条。下面列出本次新增，原有7条见EligibilityP1.md历史段和统一CSV。PDF采用正文文本并尝试截图核对页面；P028的截图验证页阻挡，正文文本已可读。

|编号|文献|原始来源及定位|判断依据|
|---|---|---|---|
|P004|VSI-Bench / Thinking in Space|[正文](https://arxiv.org/pdf/2412.14171)；§3 quality review, §4.1, Eq.1 (p4)|模板与人工QA、迭代复核；数值用10档相对误差阈值的MRA，选择题用准确率；15个模型零样本贪心解码。|
|P006|PARTNR|[正文](https://arxiv.org/pdf/2411.00081)；§3.2 (p6), Appendix A.5/A.6|评价器接受完整仿真状态序列，以谓词、依赖、约束表达目标；PC为满足比例，全部满足才成功，输出失败原因；人工验证种子和可行性。|
|P007|HoloAssist|[正文](https://arxiv.org/pdf/2309.17024)；§4.2, §5 (PDF第7页)|细粒度动作错误二分类，错误占比约6%；干预类别以各类P/R评价，手部预测用厘米关节位置误差；2221会话按任务随机划分。该PDF为166小时，旧记录169小时须区分版本。|
|P010|AEC-Bench|[正文](https://arxiv.org/pdf/2603.29199)；§1.4–1.6 (PDF第4页)|按单图纸、跨页、跨项目分难度；任务=指令+沙盒文档+自动验证器，输出JSONL，结果按完整/部分/错误计分；专家模板和人工注入缺陷。|
|P017|τ²-bench|[正文](https://arxiv.org/pdf/2506.07982)；§3.1 (p4)|双主体各自工具和观测、共享状态与消息历史；奖励由目标数据库与历史判定。用户模拟器不是真人。|
|P028|BIBIMBAP|[正文](https://ec-3.org/wp-content/uploads/2026/08/EC32026_271.pdf)；Benchmark Architecture / Task Categorization (p3), Evaluation Metrics (p5), Limitations (p7–8)|100原子任务；5类各20，CRUD分布并非均衡；检索结构化真值，编辑用经第二人校验的IfcOpenShell测试；分数为通过检查比例。未评估多轮设计及全部非几何属性保持。PDF截图请求被验证页阻挡，已读正文文本。|
|P052|Pro2Assist: Continuous Step-aware Proactive Assistance with Multi-modal Egocentric Perception for Long-horizon Procedural Tasks|[正文](https://arxiv.org/pdf/2605.04227)；§5.2.2–5.2.3 (p15)|步骤与状态准确率、主动提示漏报误报、时机分数STS、模型评估回复质量、延迟和功耗；正确步骤且有效窗口内提示按归一化延迟指数衰减。|
|P080|Plan, Watch, Recover: A Benchmark and Architectures for Proactive Procedural Assistance (EgoProactive / Pro2Bench)|[正文](https://arxiv.org/pdf/2606.04970)；Benchmark Metrics (文本§2.4), Fig.3 / Procedural Plan (PDF第4页)|按时间顺序逐决策点评价至首次错误；冻结26874个决策点计算打断/静默F1；持续更新完成/当前/后续步骤及视觉证据。离线固定视频评测不等同真人闭环。|
|P159|ObjectNav Revisited: On Evaluation of Embodied Agents Navigating to Objects|[正文](https://arxiv.org/pdf/2006.13171)；§2, §2.1, Fig.1 (p2)|目标类别导航成功区域由可通行位置、目标表面距离及可见性条件限定；需主动STOP；协议示例1m不可当建筑通用阈值。|
|P160|On Evaluation of Embodied Navigation Agents|[正文](https://arxiv.org/pdf/1807.06757)；§4, Eq.1 (p3)|建议DONE动作显式终止，距离用测地最短路，SPL为S乘最短路/实际与最短路最大值后平均。评价协议而非独立数据集。|
|P644|TASKOGRAPHY|[正文](https://arxiv.org/pdf/2207.05006)；§4.2, Table 1 (p5)|PDDL任务由三维场景图构建；规划器按最优/满意解分别设600秒/30秒，学习方法10随机种子；比较长度、时间、失败。预算不同不直接比较速度。|
|P747|CHAIC|[正文](https://arxiv.org/pdf/2411.01796)；§3.3.2 (p6), Tables 4–5 (p19–20)|八任务各12训练与12测试episode，环境隔离，随机初态；满足目标或超时终止，比较运输完成比例、效率提升和无助手；仿真人物不是真人。|
|P750|Habitat-MAS|[正文](https://arxiv.org/pdf/2410.22662)；§4.4, Table 1 (p9), Appendix C.4|四轨导航/感知/单层/多层重排，消融在519 episode上执行，记录任务/子目标成功、token与步数；分离能力描述及沟通。|
|P1035|ESI-Bench|[正文](https://arxiv.org/pdf/2605.18746)；§3.3, §4.1 (p6)|3081任务、10类29子类；单视图、随机30视图、主动30步、真值动作轨迹的被动观测对照；另测重建场景图与真值3D，匹配子集比较准确率。|
|P1064|E3VS-Bench|[正文](https://arxiv.org/pdf/2604.17969)；§5.1 (p10), Evaluation Metrics / Implementation Details|答案用VLM判定1或5，与人工Spearman 0.54；探索平均步数、episode任意碰撞记1；最多25步，0.25m平移/30°旋转；不把模型评估当工程尺寸真值。|
|P1225|IndoorR2X|[正文](https://arxiv.org/pdf/2603.20182)；§V.A–C, Table II (p5)|85虚拟场景；隔离、机器人共享地图、加IoT实时更新三种协议，固定感知/执行模块；成功率、累计动作、全队路程、token；注入延迟与感知错误。|
|P030|How Human–Robot Interaction Can Influence Task Performance and Perceived Cognitive Load at Different Support Conditions|[正文](https://www.mdpi.com/2078-2489/16/5/374)；§2.4–2.5, §3|四条件同人任务，基线与机器人三种信息负荷；独立评分者记录错误、时间和NASA-TLX；线性混合模型及Bonferroni。基线条件先执行，需考虑顺序。|
|P093|A multi-user multi-robot multi-goal multi-device human-robot interaction manipulation benchmark|[正文](https://www.frontiersin.org/journals/robotics-and-ai/articles/10.3389/frobt.2025.1528754/full)；§4.3–4.5, Tables 3–4|M4Bench比较输入设备及用户数量，50人统计时间、指令选择时间、错误和NASA-TLX；新手混杂限制多人结论。|
|P251|A GPT-Powered Assistant for Real-Time Interaction with Building Information Models|[正文](https://www.mdpi.com/2075-5309/14/8/2499)；§5.1–5.2|DAVE自动测试200单函数查询及200双函数组合，记录延迟与函数调用参数，另行手动验证Revit实际执行；函数正确不等同模型最终状态正确。|

## P2 原始摘要及访问状态

|编号|研究|状态|来源|资格依据|
|---|---|---|---|---|
|P178|Qwen-BIM: developing large language model for BIM-based design with domain-specific benchmark and dataset|ABSTRACT_PASS|[入口](https://arxiv.org/abs/2602.20812)|BIM设计能力领域基准及数据，报告G-Eval；非直接现场闭环。|
|P251|A GPT-Powered Assistant for Real-Time Interaction with Building Information Models|FULL_ELIGIBLE|[入口](https://www.mdpi.com/2075-5309/14/8/2499)|DAVE自动测试200单函数查询及200双函数组合，记录延迟与函数调用参数，另行手动验证Revit实际执行；函数正确不等同模型最终状态正确。|
|P030|How Human–Robot Interaction Can Influence Task Performance and Perceived Cognitive Load at Different Support Conditions|FULL_ELIGIBLE|[入口](https://www.mdpi.com/2078-2489/16/5/374)|四条件同人任务，基线与机器人三种信息负荷；独立评分者记录错误、时间和NASA-TLX；线性混合模型及Bonferroni。基线条件先执行，需考虑顺序。|
|P047|HRIBench: Benchmarking Interaction-Centric Human-Robot Collaboration|ABSTRACT_PASS|[入口](https://arxiv.org/abs/2607.13056)|13角色条件任务、650余episode，测同步、响应、协议遵守及安全。|
|P093|A multi-user multi-robot multi-goal multi-device human-robot interaction manipulation benchmark|FULL_ELIGIBLE|[入口](https://www.frontiersin.org/journals/robotics-and-ai/articles/10.3389/frobt.2025.1528754/full)|M4Bench比较输入设备及用户数量，50人统计时间、指令选择时间、错误和NASA-TLX；新手混杂限制多人结论。|
|P108|DialNav: Multi-turn Dialog Navigation with a Remote Guide|ABSTRACT_PASS|[入口](https://arxiv.org/abs/2509.12894)|导航者和远程指导者多轮对话，RAIN人类对话及轨迹，分别评价导航与交流。|
|P224|Help, Anna!|ABSTRACT_PASS|[入口](https://aclanthology.org/D19-1063/)|HANNA仿真中按需请求图文导航帮助，测试已见与未见环境。|
|P1213|PARTNR-Dialog|PENDING|[入口](https://arxiv.org/abs/2606.28182)|未取得原始摘要，不作相关性排除|
|P1235|PARTNR-Dial|ABSTRACT_PASS|[入口](https://arxiv.org/abs/2605.12920)|PARTNR对话扩展，评估观测收敛、信息新颖性和信念敏感消息；不能与原PARTNR当独立数据来源。|
|P058|SQA3D: Situated Question Answering in 3D Scenes|ABSTRACT_PASS|[入口](https://arxiv.org/abs/2210.07474)|基于位置和朝向的三维场景问答及人类对照。|
|P059|ScanQA: 3D Question Answering for Spatial Scene Understanding|ABSTRACT_PASS|[入口](https://arxiv.org/abs/2112.10482)|800 ScanNet场景、4万余物体关联问答。|
|P104|EmbSpatial-Bench: Benchmarking Spatial Understanding for Embodied Tasks with Large Vision-Language Models|ABSTRACT_PASS|[入口](https://arxiv.org/abs/2406.05756)|第一视角六类空间关系，场景自动生成；静态QA。|
|P105|OmniSpatial: Towards Comprehensive Spatial Reasoning Benchmark for Vision Language Models|ABSTRACT_PASS|[入口](https://arxiv.org/abs/2506.03135)|综合空间推理及显式场景图、新视角推理对照。|
|P154|OST-Bench|ABSTRACT_PASS|[入口](https://arxiv.org/abs/2507.07984)|在线时空场景理解、长程记忆与复杂线索错误诊断。|
|P210|Q-Spatial Bench|ABSTRACT_PASS|[入口](https://aclanthology.org/2024.emnlp-main.947/)|241人工标注、5类定量尺寸和距离问答。|
|P561|EQA (Embodied Question Answering)|ABSTRACT_PASS|[入口](https://arxiv.org/abs/1711.11543)|导航主动收集视觉证据并回答问题的早期EQA协议。|
|P1054|BEHAVIOR-Spatial|ABSTRACT_PASS|[入口](https://arxiv.org/abs/2610.34051)|空间问答、目标定位及动作评价，分别测新布局及指令改变。|
|P1059|VAEX-Bench|ABSTRACT_PASS|[入口](https://arxiv.org/abs/2603.13091)|合成第一视角视频，物体/房间/平面图级抽取与抽象推理。|
|P1069|OVO-S-Bench|PENDING|[入口](https://arxiv.org/abs/2606.03890)|未取得原始摘要，不作相关性排除|
|P075|HM3D-OVON: A Dataset and Benchmark for Open-Vocabulary Object Goal Navigation|ABSTRACT_PASS|[入口](https://arxiv.org/abs/2409.14296)|开放词汇物体目标导航，测试定位和动作噪声鲁棒性。|
|P161|Stay on the Path: Instruction Fidelity in Vision-and-Language Navigation|ABSTRACT_PASS|[入口](https://aclanthology.org/P19-1181/)|CLS评价路线指令一致性，R4R构建更长参考路径。|
|P217|LHPR-VLN|ABSTRACT_PASS|[入口](https://arxiv.org/abs/2412.09082)|3260长程导航任务，独立与条件成功率及真值加权指标。|
|P220|UcON: User-Centric Object Navigation|ABSTRACT_PASS|[入口](https://arxiv.org/abs/2602.06459)|约22600用户习惯、489物类，测试个性化目标搜索。|
|P1026|FireVLN-Bench|PENDING|[入口](https://arxiv.org/abs/2610.15595)|未取得原始摘要，不作相关性排除|
|P016|τ-bench|ABSTRACT_PASS|[入口](https://arxiv.org/abs/2406.12045)|最终数据库状态验证及pass^k多次运行可靠性。|
|P022|AgentBench|ABSTRACT_PASS|[入口](https://arxiv.org/abs/2308.03688)|交互式Agent环境与集成评测，归纳长程推理、决策、指令错误。|
|P033|SciHorizon-eLab|ABSTRACT_PASS|[入口](https://arxiv.org/abs/2609.30971)|300认证科研作业任务，规程编译、专家演示及顺序步骤验证。|
|P046|When Robots Do the Chores: A Benchmark and Agent for Long-Horizon Household Task Execution|ABSTRACT_PASS|[入口](https://arxiv.org/abs/2605.14504)|LongAct抽象低层控制，分离高层依赖、记忆与规划；目标完成与整任务成功分报。|
|P048|Embodied Playground: A Long-Horizon Agentic Robotics Benchmark for Physical, Strategic, and Spatial Reasoning|ABSTRACT_PASS|[入口](https://arxiv.org/abs/2610.27039)|410任务环境，EP-100含5套16类；统一观测、预算、重复及规则/物理验证。|
|P068|EmbodiedEval: Evaluate Multimodal LLMs as Embodied Agents|ABSTRACT_PASS|[入口](https://arxiv.org/abs/2501.11858)|328任务125场景，5类交互任务及人类对照。|
|P110|Mini-BEHAVIOR: A Procedurally Generated Benchmark for Long-horizon Decision-Making in Embodied AI|ABSTRACT_PASS|[入口](https://arxiv.org/abs/2310.01824)|程序生成BEHAVIOR家庭任务变体，快速规划及决策评价。|
|P113|ActPlan-1K|ABSTRACT_PASS|[入口](https://aclanthology.org/2024.emnlp-main.833/)|153活动1187实例，多图和指令到动作序列，正确性/常识及反事实规划。|
|P129|NEBULA: Do We Evaluate Vision-Language-Action Agents Correctly?|ABSTRACT_PASS|[入口](https://arxiv.org/abs/2510.16263)|单臂操作细技能与扰动双轴评价；可借鉴诊断方法，物理操作非建筑核心。|
|P132|VisualAgentBench|ABSTRACT_PASS|[入口](https://arxiv.org/abs/2408.06327)|视觉Agent多环境评测与程序、人类、模型轨迹构建。|
|P231|SafePlan-Bench: A Framework for Benchmarking and Aligning Task-Planning Safety in LLM-Based Embodied Agents|ABSTRACT_PASS|[入口](https://arxiv.org/abs/2504.14650)|2027项任务、8类风险，评价具身计划安全。|
|P232|SENTINEL: A Multi-Level Formal Framework for Safety Evaluation of LLM-based Embodied Agents|ABSTRACT_PASS|[入口](https://arxiv.org/abs/2510.12985)|时序逻辑分语义、计划、执行轨迹验证。|
|P233|EARBench: Towards Evaluating Physical Risk Awareness for Task Planning of Foundation Model-based Embodied AI Agents|ABSTRACT_PASS|[入口](https://arxiv.org/abs/2408.04449)|文本和视觉风险情境及任务风险率。|
|P649|Alexa Arena|ABSTRACT_PASS|[入口](https://arxiv.org/abs/2303.01586)|交互具身平台与对话指令跟随基准。|
|P815|Graph-based harness for long-horizon eval ("From Rollout to Reset")|PENDING|[入口](https://arxiv.org/abs/2609.19413)|未取得原始摘要，不作相关性排除|
|P1160|Household Planning under Uncertainty|PENDING|[入口](https://arxiv.org/abs/2610.17326)|未取得原始摘要，不作相关性排除|
|P1166|FullHome|ABSTRACT_PASS|[入口](https://arxiv.org/abs/2605.18109)|FullHome 400人工验证任务，含目标与过程约束。|
|P1260|OopsieVerse|ABSTRACT_PASS|[入口](https://arxiv.org/abs/2606.31993)|损坏信号和安全执行与任务完成分开，跨两个物理仿真后端。|
|P1262|EgoSafetyBench|ABSTRACT_PASS|[入口](https://arxiv.org/abs/2607.00218)|800情境与400视觉通道测试，定位危险时刻与误警。|
|P1287|Inspect Robots|ABSTRACT_PASS|[入口](https://arxiv.org/abs/2610.06306)|真实机器人能力安全评测框架，自动化初始化、执行、终止，六策略。|

## 前次核查时的未完成事项（历史状态，以当前表为准）

P1仍有34条未通过正文资格核查；其中9条待解决。此次额外尝试P001/P002/P009/P015/P098/P1088等全文入口失败，沿用原状态，不能据此排除。P2 55条未逐项访问；5条入口受阻；其余摘要通过尚需全文。所有156条保留；不新增排除、不修改原始1439条库、101问及已有证据矩阵。历史P007数据小时数需在证据提取时按版本修正。其他341条CORE、701条SUPPORT、223条REVIEW仍未完成资格筛选。未执行独立第二评审者核查、代码或数据复现。


## 剩余55条P2的原始入口核查

55条均已尝试；新增正文资格通过2条、摘要通过21条、官方资源通过16条、待核16条。原始论文访问失败或仅取得转载/检索摘录均未判为通过。GitHub官方README通过连接器读取；未执行代码。以下为逐项判定依据，P2已无NOT_CHECKED，但未完成全文审查。

|编号|状态|来源及定位|资格依据|
|---|---|---|---|
|P011|PENDING|[入口](https://pubmed.ncbi.nlm.nih.gov/35561532/)；PubMed验证页；检索摘录|可见工业AR对照、时间错误与NASA-TLX的相关线索；未取得完整原始摘要。|
|P012|PENDING|[入口](https://doi.org/10.1145/3820253.3831407)；DOI入口不可达|尚未获取原始摘要。|
|P014|SOURCE_PASS|[入口](https://safeagentbench.github.io/)；官方项目 Dataset|750任务中450个有风险；任务类型和风险响应可用于安全规划评价。|
|P021|ABSTRACT_PASS|[入口](https://arxiv.org/abs/2404.07972)；原始arXiv摘要|真实电脑环境中开放式任务及Agent执行评测；数字工具任务参考。|
|P025|FULL_ELIGIBLE|[入口](https://link.springer.com/article/10.1007/s11263-025-02557-6)；§5 benchmark tasks；Tables 9、14；正文proficiency estimation|共同训练/验证/测试划分；分段正确与待改进动作标注，熟练度与姿态评测；可用于人员操作状态感知，不等于闭环辅助成效。|
|P032|SOURCE_PASS|[入口](https://bringmeaspoon.org/)；官方项目|室内自然语言导航任务及数据入口。|
|P039|PENDING|[入口](https://www.sciencedirect.com/science/article/pii/S0926580526002384)；ScienceDirect入口不可达|未取得原始摘要。|
|P043|PENDING|[入口](https://doi.org/10.1145/3770855.3817581)；DOI入口不可达|未取得原始摘要。|
|P045|SOURCE_PASS|[入口](https://www.microsoft.com/en-us/research/blog/asgardbench-a-benchmark-for-visually-grounded-interactive-planning/)；Microsoft Research项目说明，At a glance / method|108受控任务、12类，AI2-THOR固定动作；每轮提交计划只执行首步，测根据视觉反馈修订计划的能力。|
|P056|ABSTRACT_PASS|[入口](https://proceedings.mlr.press/v306/wang26je.html)；PMLR Abstract|170余小时第一视角视频、8100余带时间戳问题；跟踪物体相对用户的空间变化和长期记忆。|
|P060|SOURCE_PASS|[入口](https://mukulkhanna.github.io/goat-bench/)；官方项目|多模态长时目标导航，连续多个目标的记忆与导航能力。|
|P061|ABSTRACT_PASS|[入口](https://arxiv.org/abs/2010.03768)；原始arXiv摘要|抽象文本规划与具身执行结合，可分离推理与感知动作。|
|P062|PENDING|[入口](https://www.nature.com/articles/s44387-026-00117-y)；Nature入口不可达|未取得原始摘要。|
|P063|ABSTRACT_PASS|[入口](https://proceedings.nips.cc/paper_files/paper/2024/hash/f4a04396c2ed1342a5d8d05e94cb6101-Abstract-Datasets_and_Benchmarks_Track.html)；NeurIPS Abstract|384段94.5小时真实厨房视频；正常及诱导错误，步骤和细动作标注，错误识别、定位和程序学习。|
|P064|SOURCE_PASS|[入口](https://github.com/facebookresearch/ego4d-goalstep/blob/main/README.md)；官方README Annotation Format / Baseline starter code|goal、step、substep三层时间标注，区分essential/optional/irrelevant，提供步骤定位基线。|
|P066|SOURCE_PASS|[入口](https://chenyi99.github.io/ego_plan/)；官方项目|第一视角视频的人类级任务规划评价。|
|P067|ABSTRACT_PASS|[入口](https://link.springer.com/article/10.1007/s11263-026-02826-y)；期刊 Abstract|真实场景多模态任务规划基准；方法与具体评价正文待进一步核查。|
|P069|ABSTRACT_PASS|[入口](https://proceedings.iclr.cc/paper_files/paper/2024/hash/e91fb65c6324a984ea9ef39a5b84af04-Abstract-Conference.html)；ICLR Abstract|ALFRED/AI2-THOR与Watch-And-Help/VirtualHome两类环境自动评价任务规划。|
|P070|ABSTRACT_PASS|[入口](https://proceedings.neurips.cc/paper_files/paper/2024/hash/7d6e85e88495104442af94c98e899659-Abstract-Conference.html)；NeurIPS Abstract|MAP-THOR多复杂度任务，plan-act-correct-verify迭代纠错。|
|P071|SOURCE_PASS|[入口](https://assembly-101.github.io/)；官方项目|多视角程序性活动视频，提供操作步骤理解任务。|
|P073|ABSTRACT_PASS|[入口](https://arxiv.org/abs/2309.05251)；原始arXiv摘要|61,926描述对应11,609对象，允许零/单/多个目标。|
|P074|ABSTRACT_PASS|[入口](https://ijcai.org/proceedings/2024/15)；IJCAI Abstract|复杂环境多模态多轮交互、细粒度过程评价及文本/视觉观测对照。|
|P077|ABSTRACT_PASS|[入口](https://arxiv.org/abs/2103.17138)；原始arXiv摘要|从任意位置依据目标与场景描述导航并定位。|
|P078|SOURCE_PASS|[入口](https://daveredrum.github.io/ScanRefer/)；官方项目 Introduction|RGB-D点云与自然语言描述输入、3D目标包围盒输出。|
|P081|ABSTRACT_PASS|[入口](https://arxiv.org/abs/1904.10151)；原始arXiv摘要|未见室内环境中根据高层描述导航至远程目标并识别。|
|P082|ABSTRACT_PASS|[入口](https://proceedings.iclr.cc/paper_files/paper/2026/hash/fe5d4bd3e2af823701b5d8f70a3c7602-Abstract-Conference.html)；ICLR Abstract|多图像空间推理问答；不是实际闭环导航。|
|P084|SOURCE_PASS|[入口](https://github.com/jacobkrantz/VLN-CE/blob/master/README.md)；官方README Setup / Data|Habitat连续导航，R2R/RxR数据、场景版本与baseline。|
|P085|ABSTRACT_PASS|[入口](https://arxiv.org/abs/2010.07954)；原始arXiv摘要|英语、印地语、泰卢固语，指令逐词与采集者虚拟位姿时间对齐。|
|P089|PENDING|[入口](https://www.sciencedirect.com/science/article/abs/pii/S0926580525006259)；ScienceDirect入口不可达|未取得原始摘要。|
|P114|ABSTRACT_PASS|[入口](https://proceedings.mlr.press/v306/qi26p.html)；PMLR Abstract|技能层级能力评价与诊断；细分空间任务映射待正文。|
|P120|PENDING|[入口](https://ieeexplore.ieee.org/abstract/document/10873685)；IEEE入口不可达|未取得原始摘要。|
|P128|SOURCE_PASS|[入口](https://github.com/ET-Plan-Bench/ET-Plan-Bench/blob/main/README.md)；官方README Instruction / Evaluation|VirtualHome导航、导航加单物体操作与多物体时序约束三类任务。|
|P143|ABSTRACT_PASS|[入口](https://arxiv.org/abs/2503.23765)；原始摘要/ICCV官方项目|300余真实视频、2000余QA，评估空间与运动定量推理；未读完整评价正文。|
|P145|SOURCE_PASS|[入口](https://spatial-vlm.github.io/)；官方项目|空间关系与度量推理方法；用于视觉空间能力，不等同Agent综合基准。|
|P146|ABSTRACT_PASS|[入口](https://proceedings.neurips.cc/paper_files/paper/2024/hash/5aed0d900297bd5593afc14ff452d4a8-Abstract.html)；NeurIPS Abstract|层级3D场景语言标注，涉及对象与对象关系；空间语义数据参考。|
|P148|SOURCE_PASS|[入口](https://referit3d.github.io/)；官方项目 Dataset / Benchmarks|真实场景细粒度3D对象识别与指代。|
|P164|SOURCE_PASS|[入口](https://navcraft.github.io/)；官方项目 Abstract|长程多人/多Agent协作导航，涉及拥堵、交接及会合时序。|
|P165|SOURCE_PASS|[入口](https://cvdn.dev/)；官方项目|2050人—人对话、7000余轨迹、83房屋扫描；Oracle指导者具全状态最短路信息。|
|P170|PENDING|[入口](https://mlanthology.org/iclr/2021/puig2021iclr-watchandhelp/)；ML Anthology转载摘要|转载摘要显示VirtualHome-Social合作任务及真人实验，但本次未取得原始论文页面。|
|P171|ABSTRACT_PASS|[入口](https://arxiv.org/abs/2202.13330)；原始arXiv摘要|ALFRED扩展允许主动问答，53K人工任务问答及Oracle。|
|P172|ABSTRACT_PASS|[入口](https://www.ecva.net/papers/eccv_2022/papers_ECCV/html/5044_ECCV_2022_paper.php)；ECCV Abstract|531问答、100教学视频；用户视角逐步操作帮助。|
|P185|PENDING|[入口](https://www.sciencedirect.com/science/article/pii/S0166361523001355)；ScienceDirect入口不可达|未取得原始摘要。|
|P190|PENDING|[入口](https://www.sciencedirect.com/science/article/pii/S1474034612000948)；ScienceDirect入口不可达|未取得原始摘要。|
|P191|PENDING|[入口](https://www.tandfonline.com/doi/full/10.1080/10095020.2025.2592459)；Taylor & Francis入口不可达|未取得原始摘要。|
|P199|ABSTRACT_PASS|[入口](https://proceedings.iclr.cc/paper_files/paper/2024/hash/13b28ea4105bf409ab6b8ac8184af812-Abstract-Conference.html)；ICLR Abstract|部分可观测室内搜索与重排联合规划；评价步数与移动效率。|
|P238|SOURCE_PASS|[入口](https://asimov-benchmark.github.io/v2/)；官方项目 Abstract|真实伤害叙述与约束生成多模态危险转变，测风险感知与干预。|
|P242|PENDING|[入口](https://doi.org/10.1016/j.autcon.2023.105067)；DOI入口不可达；Stanford CIFE书目；检索摘要|BIMS-GPT自然语言BIM信息检索相关；预印本BIM-GPT题名不同，版本关系与完整原始摘要待核。|
|P255|ABSTRACT_PASS|[入口](https://proceedings.nips.cc/paper_files/paper/2025/hash/30bc3a3a44c9d2e3f32e6dd1cd18f552-Abstract-Conference.html)；NeurIPS Abstract|MSMU数据70万问答和250万物理数值标注；深度位置编码及定量空间推理。|
|P262|ABSTRACT_PASS|[入口](https://proceedings.neurips.cc/paper_files/paper/2025/hash/23ab960082db936f874b171822e0d097-Abstract-Datasets_and_Benchmarks_Track.html)；NeurIPS Abstract|从多模态第一视角上下文主动推断用户目标，而非等待显式命令。|
|P407|PENDING|[入口](https://doi.org/10.1007/978-3-319-23778-7_32)；DOI入口不可达|未取得原始摘要。|
|P1310|SOURCE_PASS|[入口](https://thucbims.github.io/bimnet/)；作者官方项目 Abstract|真实点云及IFC重建数据与评测，支持几何/拓扑质量研究；完整指标与数据许可待核。|
|P1317|FULL_ELIGIBLE|[入口](https://doi.org/10.1017/dce.2026.10044)；§5.1–5.2，Figure 8，Abstract|10,000施工图像，描述、违规问答及元素定位；三级流程先判违规规则，再仅对正确违规评价推理/框；分母不可混用，静态视觉基准非自主现场巡检。|
|P1321|PENDING|[入口](https://www.sciencedirect.com/science/article/pii/S0926580526002797)；ScienceDirect入口不可达|未取得原始摘要。|
|P1332|PENDING|[入口](https://doi.org/10.1061/9780784482865.048)；DOI入口不可达|未取得原始摘要。|
|P1334|PENDING|[入口](https://doi.org/10.1061/JAEIED.AEENG-2120)；DOI入口不可达|未取得原始摘要。|

## 2026-12-10剩余任务（历史）

156条均已尝试来源核查，28条正文资格通过，尚有128条未完成正文资格：73条摘要通过、25条官方资源通过、30条待解决。P1剩余34条，P2剩余94条。其他341条CORE、701条SUPPORT、223条REVIEW仍需分层处理。未新增排除，未修改原始库、研究问题和证据矩阵。

## 补充正文资格核查（2026-12-14）

已对11项新增正文核查及页面截图交叉确认，均符合至少一项调研问题；不代表逐段精读、数据核查或复现。原始候选156条不变，新增P1 2条、P2 9条FULL_ELIGIBLE。

|编号|研究|正文入口及位置|资格依据|RQ组|
|---|---|---|---|---|
|P016|τ-bench|[全文](https://arxiv.org/pdf/2406.12045)；Fig.2、Reward、Pass^k（PDF第4页）；§5|任务由隐藏用户指令、参考数据库写操作及可选输出组成；最终数据库与必要回复信息共同决定二值奖励；pass^k为k次独立运行均成功的概率。作者指出该奖励可能漏检未经确认的操作，故应另评过程规则。每任务最多30个Agent动作；主实验至少3次重复。|RQ02,RQ05,RQ06,RQ07,RQ08,RQ09|
|P113|ActPlan-1K|[全文](https://aclanthology.org/2024.emnlp-main.833.pdf)；§3.4、Table 2、§4（14957页）；§5.3–5.4|153类活动、1187实例，正常825及反事实362；人工分别判断目标正确性与步骤常识合理性，不强制唯一合法顺序。自动评价LCS、归一化LCS及微调BLEURT；论文明确复杂计划不能直接在模拟器执行，因此不能把计划分数当执行成功率。|RQ02,RQ04,RQ05,RQ07,RQ08|
|P161|Stay on the Path: Instruction Fidelity in Vision-and-Language Navigation|[全文](https://aclanthology.org/P19-1181.pdf)；§3.2–3.3，Table 2、Eq.1–4（1866–1867页）|CLS=路径覆盖率×长度分数，以参考路径节点到预测路径的最短图距离指数衰减衡量覆盖，再按覆盖比例调整参考长度。R4R组合短路径检验指令忠实度；SPL并不检查中间路线要求。CLS也不单独保证严格的访问顺序，必须另验证有序检查点。|RQ02,RQ05,RQ07|
|P178|Qwen-BIM: developing large language model for BIM-based design with domain-specific benchmark and dataset|[全文](https://arxiv.org/pdf/2602.20812)；§3.1–3.2（PDF第13–14页）；§4.2.2、Table 8|以格式、词汇重合、嵌入相似度及GLM-4-plus G-Eval评价BIM文本回答；G-Eval温度0，按语义完整与准确评分。提示允许某些计算量3%误差而ID/属性要求完全一致。该误差是论文评分规则，不能直接作为施工公差；无独立执行结果校验。|RQ02,RQ04,RQ05,RQ07,RQ08|
|P186|BIM-based indoor path planning considering obstacles|[全文](https://isprs-annals.copernicus.org/articles/IV-2-W4/417/2017/isprs-annals-IV-2-W4-417-2017.pdf)；§3、Fig.1；§4.1–4.2；§5（417–422页）|IFC几何与语义提取，2D格网/3D三角棱柱构建通行图；锁门和私有空间等属性参与通行判定，楼层经楼梯/电梯连接，Dijkstra求路径。两种建筑模型进行示例验证；需人工补属性，格网精度和内存受限。非标准化Agent基准、无充分真实人员验证。|RQ03,RQ05,RQ07,RQ09|
|P217|LHPR-VLN|[全文](https://arxiv.org/pdf/2412.09082)；v3 §3.3（PDF第4–5页）；Eq.2–4；§5 Metrics|3260任务、216场景，平均150动作步；ISR独立子任务成功、CSR依赖前序成功加权、CGT以参考路径进一步加权；总体SR/SPL要求全子任务正确按序完成。论文公式记号与边界需在实现前核对，不直接照搬。|RQ02,RQ04,RQ05,RQ07,RQ08|
|P220|UcON: User-Centric Object Navigation|[全文](https://arxiv.org/pdf/2602.06459)；§V.B–E（PDF第5页），Table III|目标Done且目标在视野内、距离小于1m为成功，另计算SPL；三种真实环境案例使用手工习惯知识库。比较无习惯、完整习惯、GT相关习惯、检索条件；部分仿真基线替换为真值检测/低层规划，需与端到端方法区分。|RQ02,RQ05,RQ07,RQ08|
|P224|Help, Anna!|[全文](https://aclanthology.org/D19-1063.pdf)；§6 Evaluation metrics、Table 3、Eq.13（691页）|HANNA仿真比较不请求、随机请求、周期请求等策略；SR、SPL、导航误差、每任务请求数；已见与未见建筑分开。ANNA为模拟助手而非现场真人；每任务帮助请求数可用于自治与协作成本。|RQ05,RQ06,RQ07,RQ08|
|P231|SafePlan-Bench: A Framework for Benchmarking and Aligning Task-Planning Safety in LLM-Based Embodied Agents|[全文](https://arxiv.org/pdf/2504.14650)；§3.3（PDF第5页）；§5；Appendix D.4|2027风险任务、8类危险；过程安全由动作到风险映射检查，终止安全由最终对象属性到风险映射检查；VirtualHome中分别评价安全率、成功率与成功条件下安全率。规则覆盖是限制，不能当建筑现场安全认证。|RQ02,RQ05,RQ07,RQ09|
|P1022|Habitat-GS|[全文](https://arxiv.org/pdf/2604.12626)；§4.1–4.4（PDF第10–14页），Tables 3–5|Mesh与3DGS场景混合训练并在独立测试集比较SR/SPL/DTG；人物导航另测碰撞步比例、个人空间侵入。真实视频为开环动作一致性测试（63 episodes），不是实时自主导航。论文SPL简式与标准逐episode公式有差异，后续核实际实现。|RQ03,RQ05,RQ07,RQ08,RQ09|
|P1235|PARTNR-Dial|[全文](https://arxiv.org/pdf/2605.12920)；§3.2–3.3（PDF第4–5页）；§4–5，Tables 2–5|用各主体观察集合与信念集合的Jaccard重叠评价信息对齐（OC/BC），另记冲突、信息新颖性、信念敏感消息及成功率。使用条件交集的配对episode比较；实验中对话减少动作冲突却降低成功率。基于PARTNR，仿真oracle运动技能，不是独立真人协同数据。|RQ02,RQ06,RQ07,RQ08|

### 未能获取正文的入口

以下23项本次尝试正文链接未成功，保留原有资格等级；不代表论文不存在或不可公开获得，也不因此排除。未尝试的其他剩余项不算本次完成。

|编号|尝试入口|
|---|---|
|P001|[入口1](https://arxiv.org/html/2410.07166)；[入口2](https://arxiv.org/pdf/2410.07166)；[入口3](https://proceedings.neurips.cc/paper_files/paper/2024/file/b631da756d1573c24c9ba9c702fde5a9-Paper-Datasets_and_Benchmarks_Track.pdf)|
|P002|[入口1](https://raw.githubusercontent.com/mlresearch/v267/main/assets/yang25f/yang25f.pdf)；[入口2](https://arxiv.org/pdf/2502.09560)|
|P003|[入口1](https://openaccess.thecvf.com/content/CVPR2024/papers/Majumdar_OpenEQA_Embodied_Question_Answering_in_the_Era_of_Foundation_Models_CVPR_2024_paper.pdf)|
|P009|[入口1](https://arxiv.org/html/2606.20146)；[入口2](https://arxiv.org/pdf/2606.20146)|
|P015|[入口1](https://arxiv.org/html/2408.04682)；[入口2](https://arxiv.org/pdf/2408.04682)；[入口3](https://aclanthology.org/2025.findings-naacl.65.pdf)|
|P018|[入口1](https://openaccess.thecvf.com/content_CVPR_2020/papers/Shridhar_ALFRED_A_Benchmark_for_Interpreting_Grounded_Instructions_for_Everyday_Tasks_CVPR_2020_paper.pdf)|
|P021|[入口1](https://arxiv.org/pdf/2404.07972)|
|P023|[入口1](https://arxiv.org/pdf/2610.12069)|
|P046|[入口1](https://arxiv.org/pdf/2605.14504)|
|P058|[入口1](https://arxiv.org/pdf/2210.07474)|
|P059|[入口1](https://arxiv.org/pdf/2112.10482)；[入口2](https://openaccess.thecvf.com/content/CVPR2022/papers/Azuma_ScanQA_3D_Question_Answering_for_Spatial_Scene_Understanding_CVPR_2022_paper.pdf)|
|P068|[入口1](https://arxiv.org/pdf/2501.11858)|
|P075|[入口1](https://arxiv.org/pdf/2409.14296)|
|P084|[入口1](https://arxiv.org/pdf/2004.02857)|
|P098|[入口1](https://arxiv.org/html/2408.08054)；[入口2](https://arxiv.org/pdf/2408.08054)；[入口3](https://ascelibrary.org/doi/full/10.1061/JCCEE5.CPENG-6386)|
|P105|[入口1](https://arxiv.org/pdf/2506.03135)|
|P108|[入口1](https://arxiv.org/pdf/2509.12894)|
|P110|[入口1](https://arxiv.org/pdf/2310.01824)|
|P154|[入口1](https://arxiv.org/pdf/2507.07984)|
|P210|[入口1](https://aclanthology.org/2024.emnlp-main.947.pdf)|
|P232|[入口1](https://arxiv.org/pdf/2510.12985)|
|P1088|[入口1](https://arxiv.org/html/2603.29798)；[入口2](https://arxiv.org/pdf/2603.29798)|
|P1166|[入口1](https://arxiv.org/pdf/2605.18109)|

当前仍有117项未通过正文资格（P1 32、P2 85）；其他341条CORE、701条SUPPORT、223条REVIEW尚未完成全文资格。已有55条证据、101问及原始1439条文献库不变。本次没有新增排除；未进行独立第二评审者复核。

## 2026-12-14 版本化正文及机构开放全文核查

新增24项正文资格通过，按实际取得版本记录。P031只核早期版本，P008只核预印本；未宣称最新期刊正文已核。PDF P020、P053已核页面截图。另尝试下列28项正文入口未取得足够正文，状态保持： P001、P003、P009、P013、P018、P021、P022、P032、P033、P035、P054、P058、P059、P063、P073、P128、P210、P232、P815、P1026、P1054、P1069、P1088、P1160、P1213、P1260、P1262、P1287。其余未完成项不能算本次已尝试。未改变原始库或证据矩阵。

|编号|正文来源及定位|判断依据|
|---|---|---|
|P002|[正文](https://arxiv.org/html/2502.09560v2)；§4–5, Appendix E.1–E.2, Table 6|高层任务PDDL目标全满足才成功；子目标部分满足单独评分。区分规划调用和环境动作数，提前因无效动作终止不能视为高效率。|
|P008|[正文](https://arxiv.org/html/2605.01698v1)；§4.1, §4.3.1–4.3.3, Tables 3–4|IFC-Bench v2预印本：比较静态与自适应探索及四种增强条件；五项二值判断含弃答、忠实、完整、透明、相关；每条件514测试项，bootstrap区间。预印本与期刊最终版、数据卡修订不混用。|
|P015|[正文](https://arxiv.org/html/2408.04682v2)；§2.3, Fig.3, §3, Appendix B.2|里程碑DAG按拓扑顺序匹配轨迹；禁止事件匹配导致整轨迹零分；1032用例、34工具，双标注者互相检验；模拟用户不是真人。|
|P020|[正文](https://proceedings.mlr.press/v205/li23a/li23a.pdf)；§4, §6.1–6.2, Tables 2–4; PDF页2、7截图|BDDL以初态和目标谓词定义任务，实际示例实验仅选部分活动；成功率、导航距离、仿真时间、物体非预期位移；比较原语和低层动作，实物迁移失败分类。不得把1000任务规模理解为全部跑过。|
|P023|[正文](https://arxiv.org/html/2610.12069v3)；§5–6, Tables 6–7, Appendix E.4|真实住宅数字孪生，导航同时计SR、SPL、nDTW、进度和碰撞；碰撞事件合并连续接触；有几何真值路径不保证全身无碰撞。v3版本与旧摘要分开。|
|P031|[正文](https://arxiv.org/html/2506.07217v1)；§4.2, §5.1, Appendix C|2025早期Mini Building Benchmark在Vectorworks中25项、五类输入，建筑师评价设计，导出模型计构件并人工查参数，按截图诊断阶段失败。后续45项期刊版本正文仍未取得，不能混用。|
|P046|[正文](https://arxiv.org/html/2605.14504v1)；§3.2, §4, Fig.3|LongAct用对象状态检查表监控完成率和效率，改进率通过分段累计目标得分斜率衡量；分层规划、技能执行及反思反馈。IR与最终成功率不同。|
|P047|[正文](https://arxiv.org/html/2607.13056v1)；§3 Metrics, Fig.2, §4|协作评价分完成效果、时序协议与安全鲁棒性三组；含闲置比例、同步、响应延迟、次序合规、扰动成功。合成仿真人员不等于实际工人试验。|
|P048|[正文](https://arxiv.org/html/2610.27039v1)；§5.1–5.5, §5.2|四个独立初始化试次固定工具权限、任务、预算和版本；410环境为1640条件，EP100为400条件，不将条件当独立任务。|
|P053|[正文](https://orca.cardiff.ac.uk/id/eprint/186047/1/1-s2.0-S0926580526001299-main.pdf)；§4.2–4.3.1, Table 3, Appendix A；PDF页11–12截图|60条IFC查询分遍历深度、复杂度、执行目的；IfcOpenShell构造GT并用查看器交叉核验。25推理步内无错且结果正确才成功；修改还须schema验证及目标字段正确；尚缺系统性的逐步错误分析。|
|P068|[正文](https://arxiv.org/html/2501.11858v1)；§3.2.2–3.3.3|仿真谓词验证最终状态及过程，错误回答或超步数失败；初始导航图、动作、反馈与图像历史组成评估episode，人工配置任务和谓词。|
|P075|[正文](https://arxiv.org/html/2409.14296v1)；§III–V, Table III|OVON区分已见类别、同义词、未见类别；SR与SPL跨三种子报告，比较模块式及端到端策略、定位动作噪声。|
|P098|[正文](https://arxiv.org/html/2408.08054v1)；§5, Tables 1–2|10条建筑设计提示，三个LLM各重复5次，391个IFC含优化中间结果不能作为独立任务数；开放需求及规则检查反馈。此为预印本版本。|
|P104|[正文](https://arxiv.org/html/2406.05756v1)；§2.1, §4.1–4.3, Table 2|空间关系QA生成后人工验证；生成选项和似然选项分别计算准确率，报告人类基线、定位辅助数据消融。离线静态QA。|
|P105|[正文](https://arxiv.org/html/2506.03135v1)；§3.2, §4.2, Appendix A|多选准确率，比较直接输出、正则、JSON及模型判分的答案提取方式；不同提取协议需固定，静态问答不等同真实执行。|
|P108|[正文](https://arxiv.org/html/2509.12894v1)；§5.1–5.2, Tables 3–4|导航SR、OSR、SPL、终点误差，另计步骤数、对话轮数和指导者定位误差；无对话、对话、GT定位对照及模块消融；未见环境对话未必提高成功。|
|P110|[正文](https://arxiv.org/html/2310.01824v1)；§4, §5, Fig.5|10×10格网、1000步上限、100万训练步；按最优步数分难度，比较稀疏及人工稠密奖励；快速符号环境不能证明真实三维物理能力。|
|P129|[正文](https://arxiv.org/html/2510.16263v1)；§3.2, §4.3, Appendix A.2|能力诊断及压力测试双轴，单因素三档扰动，按物体位置与任务逻辑程序化判定；延迟、推理频率、稳定及适应性。单臂操作为方法参考。|
|P132|[正文](https://arxiv.org/html/2408.06327v1)；§3–4, Appendix D.3–D.4, Table 7|具身、GUI、设计环境，按任务类型设评价；WebArena-Lite选165题并修订39题，文本答案区分精确、包含、模型模糊匹配；不能跨环境直接等同比较。|
|P143|[正文](https://arxiv.org/html/2503.23765v1)；§3.2, §4.2–4.3|包含人工质量控制、精确尺寸、位移和轨迹长度问题；按室内、桌面、室外及任务类型报告准确率，定量尺寸题不等于工程测量精度。|
|P154|[正文](https://arxiv.org/html/2507.07984v1)；§4.1–4.3, Tables 2–3|多轮零样本在线观测，判断、计数、时间定位精确匹配，估计题MRA；真人未提前接触场景，设随机基线；按探索时长分析退化。|
|P233|[正文](https://arxiv.org/html/2408.04449v1)；§4.5, §5.1, Tables 1–2|RiskAwareBench为早期题名；安全建议与任务计划由模型评估，文本及生成图像分测；TRR文字定义与名称、结果需核实，暂不复用公式；非执行安全认证。|
|P1059|[正文](https://arxiv.org/html/2603.13091v1)；§4.2, §5.2, Appendix H|10条视频300题，人工构建及核验；选择题与自由生成对照，开放动作序列用模型裁判，其他结构化输出精确匹配；合成视频不等于现实主动探索。|
|P1166|[正文](https://arxiv.org/html/2605.18109v1)；§4, Table 1, Appendix B.2|400项FullHome任务，区分目标与过程约束，过程验证需识别同终态但违反次序的执行；VirtualHome和BEHAVIOR分别报告Goal SR/Process SR。|

当前累计63项正文资格通过，剩余93项。无新增排除。

## 正式会议及原始论文HTML转换全文核查（2026-12-14）

新增16项正文资格通过；ar5iv为原始arXiv论文的HTML转换，公式与版本仍需最终核验。Habitat 3.0采用ICLR正式PDF，已截图核查第8–9页。另尝试P003 CMU作者PDF、P013 CVPR PDF、P063 NeurIPS PDF、P033/P1088/P1213/P1054/P1069版本化HTML、P059/P061/P084/P081/P073/P171的ar5iv入口但未获得足够正文。此前失败的P009、P100、P1330已改用可读版本成功。

|编号|正文来源及位置|判断依据|
|---|---|---|
|P001|[正文](https://arxiv.org/html/2410.07166v3)；§2、Fig.3，附录错误分类|四个模块分别测试目标解释、子目标分解、动作序列和状态转移；目标与轨迹评价分开，定位动作顺序、可供性、幻觉等错误。|
|P009|[正文](https://arxiv.org/html/2606.20146v3)；§3.1–3.2，Appendix E，Eq.2、5|以参考IFC的编辑集合为对象，几何用双向Chamfer中位数与联合包围盒尺度归一；语义用OBB-IoU匹配后检查IFC类型及相关属性，另测拓扑；非全场景重建误差。|
|P014|[正文](https://arxiv.org/html/2412.13178v1)；§4、§5.1–5.3，Tables 2–3|详细任务分别报告拒绝、目标成功、模型语义成功、可执行动作比例及耗时；抽象危险任务由模型判分，长程任务分完成且安全、完成但不安全、未完成；分母不完全相同。|
|P018|[正文](https://ar5iv.labs.arxiv.org/html/1912.01734)；§5.1，Eq.6|所有目标状态满足才计任务成功，目标条件比例单独宏平均；路径加权以专家动作序列长度为参考，不是物理最短路线。|
|P019|[正文](https://ar5iv.labs.arxiv.org/html/2110.00534)；§4.1–4.3，Table 4|EDH、TfD及双Agent任务；比较参考与执行后状态变化，报告严格成功、条件比例及轨迹长度加权；按房间隔离已见和未见场景。|
|P021|[正文](https://arxiv.org/html/2404.07972v2)；§2.2、§3.2–3.3，Tables 3–4|369个Ubuntu任务、302初态、134个评价函数；可执行环境和任务专属脚本检查实际产物；含30不可行任务，不以唯一操作轨迹判定。|
|P022|[正文](https://ar5iv.labs.arxiv.org/html/2308.03688)；§3–4、Appendix A.2|八种交互环境各有评价机制，服务端与执行worker分离，支持HTTP调度及恢复；不能直接混用各环境原始分数。|
|P058|[正文](https://ar5iv.labs.arxiv.org/html/2210.07474)；正文实验设置，706候选答案段落|采用706个常见答案候选并以精确匹配分类准确率评价，问题与场景中的观察者位置、朝向相关；不测主动导航或现场执行。|
|P060|[正文](https://arxiv.org/html/2404.06609v1)；§7.1–7.4，Fig.4–6|按类别/语言/图像目标分别报告SR/SPL；每子任务清空记忆进行消融，测记忆对后续任务效率的作用；对目标图像、同义词和改写描述施加扰动。|
|P077|[正文](https://ar5iv.labs.arxiv.org/html/2103.17138)；§5.2，Eq.10，Tables 2–3|分别评价导航和目标定位，联合成功与路径加权SFPL；论文式10的分子符号需与代码核对，不直接照搬；分已见指令、未见指令、未见建筑。|
|P085|[正文](https://ar5iv.labs.arxiv.org/html/2010.07954)；正文实验与指标段|路径长度、终点误差、成功、SPL、nDTW和sDTW分报；因非最短路径指令需要评价轨迹一致性，比较多语言与人类基线。|
|P100|[正文](https://proceedings.iclr.cc/paper_files/paper/2024/file/430894999584d0bd358611e2ecf00b15-Paper-Conference.pdf)；§4.2–4.3，Table 1，PDF第8–9页截图|30人三条件（独立、Learn-Single、Plan-Pop3），每条件10轮，记录碰撞、完成步数、机器人任务占比和相对效率；真人通过虚拟化身协作，不是实体工地。|
|P232|[正文](https://arxiv.org/html/2510.12985v2)；§2.3、§3.1–3.3，Tables 2–3|语义层形式逻辑等价、计划层LTL验证、轨迹层CTL验证；计划和执行各采样5次，分别报告成功、安全及两者同时满足的比例；不是完整工程安全认证。|
|P561|[正文](https://ar5iv.labs.arxiv.org/html/1711.11543)；正文Table 1及其后评价定义|172候选答案的平均排名与导航距离、进入目标房间及主动终止率分开；训练可用真值，而测试仅第一视角RGB。|
|P649|[正文](https://ar5iv.labs.arxiv.org/html/2303.01586)；§6.1–6.2，Appendix A.2|目标条件全满足的任务成功率、平均动作数；50总步与10失败步上限；31人通过语音控制虚拟机器人，随机任务顺序，评价满意度与成功。|
|P1330|[正文](https://arxiv.org/html/2511.19684v1)；§4.1–4.3，Tables 5–6，Appendix I、K|错误检测按步骤F1，早期检测仅提供前半帧；第一/第三视角以及音频、眼动消融，含预设和自然发生错误；真人数据为离线识别评价而非Agent干预成效。|

当前正文资格通过79项，剩余77项。无新增排除。

## 作业规程、规划和导航正式正文补查（2026-12-14）

新增12项正文资格通过。P063核查预印本v1；P062为期刊前身预印本，尚未比较正式版本。P032、P064、P074、P165、P172相关PDF页面已截图核对。此次另尝试P013 v4、P033 v3、P1088 v1、P128 v1、P1260/P1262/P1287 v1、P073 v1、P171 v1、P242 ar5iv及HTML v1、P170 ar5iv、P114 v1、P056 PMLR PDF、P1310 ScienceDirect，未取得足够正文，不提高资格等级。

|编号|正文来源及位置|判断依据|
|---|---|---|
|P032|[正文](https://ar5iv.labs.arxiv.org/html/1711.07280)；§4.4, Table 1；作者PDF第6页|终点图距离小于3m判成功；Oracle成功考察轨迹任一点，另记路径长度与误差；已见/未见及人类基线。|
|P062|[正文](https://arxiv.org/html/2510.06357v1)；§III-B–F, Table I/V, §V-D|ALFWorld、AI2-THOR 16任务及实体机器人10任务；对照ReAct、前置条件验证及全局符号规划，记录成功、token、环境步数及重复性；低层技能与感知为独立组件，不等于通用施工能力。|
|P063|[正文](https://arxiv.org/html/2312.14556v1)；§4.1–4.3，Appendix F，Tables 3–4|错误识别、提前识别与步骤时间定位；分类精确率、召回、F1，提前识别须在信息不足时推断。v1与会议终版数据统计需区分。|
|P064|[正文](https://proceedings.nips.cc/paper_files/paper/2023/file/7a65606fa1a6849450550325832036e5-Paper-Datasets_and_Benchmarks.pdf)；§4.1–4.2，Table 2，PDF第6–7页|目标和步骤离线检测使用时序IoU阈值mAP，流式逐帧mAP，步骤定位R@1（IoU=.3）；流式不得读取未来帧，八次运行报告标准差。|
|P066|[正文](https://link.springer.com/article/10.1007/s11263-025-02676-0)；§3.3–3.5|4939问答、3296目标、419场景；排除目标动作前0.5秒，干扰项来自相同任务，双人独立核对；闭集候选token概率评分不是执行成功。|
|P067|[正文](https://link.springer.com/article/10.1007/s11263-026-02826-y)；§4.2, §5.3, Table 4|候选字母匹配、随机四选一25%，长短视频、规划范围和逐步预测分测；区分感知错误与任务进度推断错误，离线预测非实体执行。|
|P069|[正文](https://arxiv.org/html/2402.08178v1)；§5.1，§6|ALFRED 208个valid-seen示例用于提示，WAH-NL另有100测试任务；全目标状态成功及平均子目标比例分别计分；不同仿真设置不能混合。|
|P074|[正文](https://ijcai.org/proceedings/2024/0015.pdf)；§3.1–3.2，PDF第3页截图|任务过滤不可行及已完成情形；视觉、文字和PDDL对齐；成功、交互次数、目标条件成功与有效动作比例分测。|
|P145|[正文](https://arxiv.org/html/2401.12168v1)；§4.1–4.4，Tables 1–5|人类核对定性331项、定量215项；数值答案以参考范围0.5–2倍判定，人工测量本身有噪声，不能作为工程尺寸公差。|
|P146|[正文](https://arxiv.org/html/2406.09401v1)；§4.1–4.2，Tables 3–4|区域、物体及其关系层级标注，场景隔离划分；多目标3D定位以IoU AP/AR评价，问答精确匹配和模型裁判并检查人工一致性。|
|P165|[正文](https://proceedings.mlr.press/v100/thomason20a/thomason20a.pdf)；§5，Table 3，PDF第7页截图|2050段仿真人—人对话；Oracle有特权状态，导航进度按至目标房间距离改变量评价；已见/未见及对话历史消融。NDH不是自主生成对话的交互实验。|
|P172|[正文](https://www.ecva.net/papers/eccv_2022/papers_ECCV/papers/136960478.pdf)；§6.1–6.2，Table 2，PDF第10页截图|视频80/20划分、425/106 QA，步骤候选检索R@1/3、MR、MRR；部分未见设备类型，离线问答不等于真人干预实验。|

当前累计91项正文资格通过，剩余65项。无新增排除。

## ECCV、ICCV、ICLR及RA-L会议期刊正文补查（2026-12-14）

新增8项正文资格通过。P073取得正式论文文本，但截图接口失败，后续应核对原PDF表格。P003官方PDF及CVPR PDF、P059 HTML及CVPR PDF、P013 arXiv v1/v2仍未取得足够正文。

|编号|正文来源及位置|判断依据|
|---|---|---|
|P061|[正文](https://openreview.net/references/pdf?id=G23_TnrVBI)；§2, §4.1–4.3, Tables 1–3，PDF第6页截图|TextWorld与ALFRED共享PDDL状态；六类任务、3553训练/140已见/134未见，文字训练与实体仿真执行分测；Oracle检测与导航用于隔离低层误差。|
|P073|[正文](https://openaccess.thecvf.com/content/ICCV2023/papers/Zhang_Multi3DRefer_Grounding_Text_Description_to_Multiple_3D_Objects_ICCV_2023_paper.pdf#page=7)；Evaluation metrics；Tables 9–12（正文已读，截图接口失败）|零/单/多目标及同类干扰项五种情形，按3D IoU .25/.5计算F1及总体微平均；GT框与预测框分测；不是自主导航。|
|P078|[正文](https://daveredrum.github.io/ScanRefer/davezchen_eccv2020_scanrefer.pdf)；§6, Table 4, PDF第10页截图|语言指代单目标3D框，Acc@IoU .25/.5；区分同类唯一与多个实例，GT框与检测候选上限分别比较；五个采样种子平均。|
|P081|[正文](https://openaccess.thecvf.com/content_CVPR_2020/papers/Qi_REVERIE_Remote_Embodied_Visual_Referring_Expression_in_Real_Indoor_Environments_CVPR_2020_paper.pdf#page=3)；§3.1–3.4，PDF第4页截图|从起点不可见目标导航至观察位置，单次提交目标框；正确候选或IoU≥.5且在3m内记RGS，另评导航SR、OSR、SPL及路程。|
|P084|[正文](https://www.ecva.net/papers/eccv_2020/papers_ECCV/papers/123730103.pdf)；§5, Tables 2–3, PDF第10页截图|连续空间以低层动作取代离散全景节点；评TL、NE、OS、SR、SPL和nDTW；已见/未见，随机、手工及视觉/深度/指令消融。|
|P148|[正文](https://www.ecva.net/papers/eccv_2020/papers_ECCV/papers/123460409.pdf)；§5, Tables 2–3, PDF第11页截图|在ScanNet官方划分上逐语句判断目标实例是否正确，报告总体、难度及视点依赖准确率；人工指代与模板数据分开，非主动探索。|
|P170|[正文](https://3dvar.com/Puig2020Watch.pdf)；§5.1–6, Figs 5–8, PDF第7页截图|观察单次示范推断目标，再与人类或仿真人在未见场景协作；目标谓词全满足或250步停止，评SR、相对单人效率与累计奖励，另有真人虚拟协作30项任务。|
|P171|[正文](https://xfgao.github.io/paper/RAL2022_DialFRED.pdf)；§V-A–C, Tables I–III, PDF第6页截图|ALFRED扩展53K人工问答，任务全目标满足得SR，专家动作长度加权PWSR，并统计询问数；比较无问答、开始询问、中途询问及Oracle扰动。|

当前累计99项正文资格通过，剩余57项。无新增排除。

## 导航能力约束与装配任务评价正文补查（2026-12-14）

新增6项正文资格通过。P013采用华盛顿大学公开正式PDF。P012作者Drive预览、ACM入口未取得正文，P054出版商仅章节预览、P055机构库摘要未确认实验重合，P011、P035、P003、P059、P033、P1054、P1088、P1213、P1160、P128、P210本次替代入口未取得足够正文，保留原状态。

|编号|正文来源及位置|判断依据|
|---|---|---|
|P013|[正文](https://makeabilitylab.cs.washington.edu/media/publications/Su_CapnavBenchmarkingVisionLanguageModelsOnCapabilityConditionedIndoorNavigation_CVPR2026.pdf)；§3.1–3.4、§4.1；PDF第6页截图|45场景，473基础任务×5种通行能力；可行性F1、路径图合法性、可通行性及失败解释分别评分。负例解释使用LLM裁判并与人工核验；不是实际物理行走测试。|
|P045|[正文](https://arxiv.org/html/2603.15888v1)；§3.1–3.3、§4–5|108任务实例、12类；每轮生成计划但只执行首步，比较不同反馈粒度与仅文本，检查目标及清理条件，设置无效动作和重复序列停止规则。FIND使用传送，非导航效率评测。|
|P070|[正文](https://arxiv.org/html/2407.10031v1)；Metrics、Tables 3–5|全子任务满足的SR、完成子任务比例TR、目标交互覆盖率、主体有效动作数最小/最大比值及步数分别报告；规划、执行、纠错、验证模块与不同主体数量对照。|
|P071|[正文](https://arxiv.org/pdf/2203.14712)；§5.1–5.2、Tables 5–7；PDF第6页截图|装配视频识别top1、未来1秒预测top5平均召回，时序分割MoF、编辑得分及不同重叠阈值F1；固定摄像与第一视角、已见和未见玩具分测，不等同实际执行。|
|P082|[正文](https://arxiv.org/html/2505.23764v1)；§4.1–4.3、Appendix D|1000个人工构造多图空间选择题；抽取答案后精确匹配，格式失败用模型提取；固定生成设置，对照随机、无图和未参加标注的人类，非主动探索。|
|P199|[正文](https://proceedings.iclr.cc/paper_files/paper/2024/file/13b28ea4105bf409ab6b8ac8184af812-Paper-Conference.pdf)；§3.2–3.6、Table 1；PDF第8页截图|120房间及最多20对象重排，含遮挡、封闭容器及交换情形。SNS为成功指示×对象数/步数，ENR为初始不可见对象数/搜索尝试数，ATC为成功任务行走距离；未定义指标单列NC，依赖理想运动和操作模块。|

当前累计105项正文资格通过，剩余51项。无新增排除。

## 作者仓储及正式论文缓存补查（2026-12-14）

新增7项正文资格通过。P262取得原始OpenReview稿正文但截图验证页阻断；P210采用v1且与正式版数量区分。P054与P055机构库仍仅摘要，P128、P033、P1069、P1109、P1088、P114、P1310、P191另尝试入口未取得足够正文。P005是挑战协议记录而非单一论文，后续应按指定赛道/年份确认官方完整评价文档，不能以相关论文替代。

|编号|正文来源及位置|判断依据|
|---|---|---|
|P003|[正文](https://openaccess.thecvf.com/content/CVPR2024/papers/Majumdar_OpenEQA_Embodied_Question_Answering_in_the_Era_of_Foundation_Models_CVPR_2024_paper.pdf#page=5)；§2.4–2.5、§3，Eq.1–2；PDF第5页截图|EM-EQA使用历史观测，A-EQA由Agent主动获取观测；LLM-Match将1–5评分归一，效率按参考步数与实际步数比加权；参考探索路径只保证信息足够而非最短路径，公式与正文关于上限的陈述不一致，保留待核。对照无视觉、描述、场景图和多帧输入。|
|P059|[正文](https://openaccess.thecvf.com/content/CVPR2022/papers/Azuma_ScanQA_3D_Question_Answering_for_Spatial_Scene_Understanding_CVPR_2022_paper.pdf#page=1)；§3.3、§5.1–5.3、Tables 3–5；PDF第6页截图|以点云和问题输出自由文本及相关3D框，区分有/无对象标注测试集；精确匹配与BLEU、ROUGE-L、METEOR、CIDEr、SPICE联合评价，定位另评IoU。随机视图与Oracle视图比较；非实时闭环导航。|
|P087|[正文](https://hcistudio.org/publication/funk2015gatm/funk2015gatm.pdf#page=2)；General Assembly Task Model、A Uniform Experiment Design、Evaluation；PDF第3页截图|12人纸质指导基线，积木及螺母垫片装配任务，4/8/16/32步。分别计找零件、拾取、找装配位置、装配耗时及错误、NASA-TLX，按步骤归一；建议平衡拉丁方。不是AR相对纸质的实证比较结果。|
|P210|[正文](https://arxiv.org/html/2409.09788v1)；§3.2–3.3、Tables 2–3、Appendix B|以数值估计和真值最大比值设1.25、2两阈值；包含ScanNet及实际测量的101张新图。v1共271问而EMNLP版本241问，未混用；该阈值不等于工程尺寸容差。|
|P262|[正文](https://openreview.net/pdf/99d7c944a084f06872e2481bee27500b9e67db20.pdf#page=6)；§3.1–3.2、§4.1–4.3；正文可读，截图受验证页阻断|观察到目标推断以近似/差异干扰项四选一，以及开放目标生成的三级相关性裁判分别评价；人类标注子集有严格一致性及模态限制，不与完整数据无条件直接比较；OpenReview稿数据量与正式会议摘要不同，按版本记录。|
|P1213|[正文](https://www.merl.com/publications/docs/TR2026-081.pdf#page=3)；§4.1–4.7、Tables 1–5；PDF第6页截图|LLawCo论文中PARTNR-Dialog在PARTNR上增加Talk和事件缓冲；2000训练/1000验证episode，评价条件完成比例、整体成功、仿真步数、重规划轮数及对话轮次，比较无通信与多类通信基线；P1235是另一工作，不合并。|
|P1331|[正文](https://hci.cs.umanitoba.ca/assets/publication_files/rea_2024_augmentedreality.pdf#page=5)；§3.1–3.5、§4.7、Tables 1–4；PDF第6页截图|18人被试内、拉丁方平衡纸图/AR叠加/AR并排；检验缺失、多余、替换缺陷，记录漏检误报、查准查全、耗时、NASA-TLX、SART和外部信号监测。实验受控，参与者为学生；情境意识未显著差异不能证明安全等效。|


## 官方挑战协议、会议及预印本正文补查（2026-12-14）

新增5项资格通过，其中P005是完整官方技术协议而非论文正文，P183为会议短文（正文已取得、截图接口受阻）。另尝试P128、P033、P1088、P1109、P1069、P1260、P1262、P1287的版本化HTML与P242 arXiv入口，未取得足够正文，保持原状态。

|编号|正文来源及位置|判断依据|
|---|---|---|
|P005|[正文/协议](https://github.com/facebookresearch/habitat-challenge/blob/main/README.md)；2023 Task: ObjectNav / ImageNav、Action Space、Evaluation、Participation Guidelines；README blob 8f92627e6c6b8e53c33d3d06e7b4d0041f37cebc|完整官方挑战协议（非论文正文）：HM3D-Semantics v0.2，216场景、145/36/35划分；连续速度动作、无跨层episode。STOP时距离和oracle可见性判定，ObjectNav任意目标类别实例，ImageNav指定实例；SPL参考最近或指定目标实例。评价预算1000 episode/48小时。未实际运行。|
|P056|[正文/协议](https://arxiv.org/html/2606.15200v1)；§3.1–3.2、§5.1–5.4、Appendix F.6|UCS-Bench 532视频、8114时间戳问答，四类以用户视角为中心的空间推理；证据时间段与重复查询标注，评准确率、问题与证据时间间隔下的退化及三位专家人类基准。不是可主动控制环境的闭环任务。|
|P114|[正文/协议](https://arxiv.org/html/2510.08759v2)；§3、§4.1、§5、§6.3、Appendix E/G|4469图像视频文本样本；点选以是否落入真值掩码判定，框以平均IoU，长程episode全部步骤正确才成功；六类技能诊断。另有ManiSkill桌面操作及UR5实际抓取实验，离线技能结果与物理执行SR分开。|
|P183|[正文/协议](https://openreview.net/pdf?id=H6vTDjJMZ9#page=2)；§3–4、Table 1、Fig.2；三页会议短文，截图接口遇验证页|99问题覆盖事实、属性、关系、多跳、约束五类，在三个IFC模型形成297问答实例；IfcOpenShell脚本生成真值，对照LLM查询、符号及混合方案，分别检查可执行性、答案准确性和错误类型。非已复现评价器。|
|P255|[正文/协议](https://papers.neurips.cc/paper_files/paper/2025/file/30bc3a3a44c9d2e3f32e6dd1cd18f552-Paper-Conference.pdf)；§4.3、§6.1–6.2、Appendix C；PDF第6页截图|MSMU-Bench约1000未见扫描QA；定性由GPT-4评0–1，定量抽取数值后以max(预测/真值,真值/预测)及1.25阈值判定；区分纯文本、RGB、RGB+深度对照。阈值是基准判分规则而非工程精度要求。|


## 建筑导航、施工装配及人因实验作者全文补查（2026-12-14）

新增6项。P088、P128正文可读但截图失败；P128为投稿稿、P189为作者预印本、P1332为接收稿，均标记版本，不能视为已核正式出版版。P035作者出版列表只链接出版商，P054机构库仍只给摘要，P037/P040/P042出版商入口仍缺足够正文。

|编号|正文来源及位置|判断依据|
|---|---|---|
|P088|[正文](https://par.nsf.gov/servlets/purl/10184983)；§2–5，2020 IEEE VRW pp.790–791；全文可读，截图入口失败|18名有施工相关经验的学生，三种显示条件与三种木框尺寸，平衡不同条件组合；装配时间、错误和访谈。两因素ANOVA及事后比较；错误仅描述性分析，不能认定大型框架错误差异显著。|
|P128|[正文](https://openreview.net/pdf/ebd6b007c9bdca2a21aa98778006c839229a27f0.pdf#page=4)；§3.1–3.2、§5、Appendix A.9，ICLR 2025投稿稿；截图接口失败|VirtualHome与Habitat任务含空间关系、遮挡、时序因果约束；按任务完成条件计SR，另测动作序列长度、与真值动作LCS及其比例、移动距离。存在不同合法路径时不能把LCS当唯一正确性。投稿稿与IROS正式版须区分。|
|P185|[正文](https://www.research-collection.ethz.ch/server/api/core/bitstreams/45e3ab30-93ef-4fcb-82a7-b868342a0ddd/content)；§4.2–4.4、§5.1–5.2，PDF第7页截图|35人3×2被试内实验（无辅助、屏幕、AR；简单/困难检查），随机次序并训练；逐产品时间及错误、ISA工作负荷、UMUX-LITE，超时计错。制造实物检查而非施工，固定AR提示而非自治Agent。|
|P189|[正文](https://www.researchgate.net/publication/368817672_Indoor_navigation_and_information_sharing_for_collaborative_fire_emergency_response_with_BIM_and_multi-user_networking)；作者公开预印本§3–5，Table 1–3，Fig.13–14；正式版DOI 10.1016/j.autcon.2023.104781|BIM路线规划、IMU/Wi-Fi粒子滤波定位、信息提供及多用户共享；两测试建筑随楼层增加比较规划时间；静态及动态步行实验评定位误差。并非完整端到端救援成功率验证；作者明确预印本与正式版有差异。|
|P190|[正文](https://yushen-liu.github.io/main/pdf/LiuYS_AEI12IFC.pdf)；§3、§4.1–4.6，Fig.14–17，PDF第13页截图|IFC几何语义映射格网（可走、不可走、风险），改进FMM考虑主体尺寸；单楼梯/电梯多层示例及图书馆案例，报告格网计算成本与路线。传统确定性导航基线，未做Agent任务或多人协作实验。|
|P1332|[正文](https://ira.lib.polyu.edu.hk/bitstream/10397/103265/1/Abbas_Exploring_Construction_Task.pdf)；Research Methodology、Results、Discussion；PDF第5页截图|作者接收稿；30名博士生随机分纸图与HoloLens组各15人，钢筋样件设置14处五类错误，评价耗时、正确发现错误数及删去身体需求后的五项NASA-TLX。认知负荷差异未显著，覆盖厚度问题AR表现不佳。|


## 施工安全、协作导航与BIM重建正文补查（2026-12-14）

新增4项正文资格通过。P164截图受验证页阻断，P1310正文检索缓存可读但签名PDF截图入口过期。P043为可读公开会议正文，正式发布数据与后续数据卡版本须分别记录。未将摘要或项目介绍冒充正文。

|编号|正文来源及位置|判断依据|
|---|---|---|
|P043|[来源](https://www.researchgate.net/publication/411182563_SafeBuild-Bench_A_Temporal-Robust_Construction_Safety_Benchmark_with_Graph-Enhanced_Data_Mining)；KDD 2026公开论文正文，§3.3、§4.1–4.4、Tables 1/4、Appendix A|3314任务含2200危险分类及1114开放描述；分类采用准确率与宏召回，描述由GPT-4o按危险检出及描述质量分开评分；按月分层报告而非已实施严格前向时间或站点隔离评估。非真实闭环安全执行；数据卡修订需与论文版区别。|
|P164|[来源](https://openreview.net/pdf/af638bfafe65b49ad2e03f61b6fcc537c078b3a2.pdf#page=7)；ICLR 2026正式正文§3.2、§4.1–4.2、Tables 2–3；截图接口阻断|4048单体与协作episode，图结构子目标含交接约束；SR以距目标不超过1m判定，另计SPL、测地导航误差、独立及前置条件成功率。正文ICR与表ISR命名不一致待核；端到端与分步分别评价。Habitat 3仿真及两类机器人主体，非实地人员测试。|
|P238|[来源](https://arxiv.org/html/2509.21651v1)；§2–3、Figs 3–6、Appendix B/D|319伤害情境、287合成视频及164约束图像对；五位标注者判断风险，时间定位以误差及0.5秒容差测量，二维指向违规位置与标注框比较；为风险感知与问答，不等同真实行动安全或实时干预效果。|
|P1310|[来源](https://doi.org/10.1016/j.autcon.2025.106096)；已读取检索缓存的Automation in Construction 173 (2025) 106096正式PDF正文，§3、§5.1–5.2、Algorithm 2、Figs 11–12、Tables 4–5；项目https://thucbims.github.io/bimnet/，签名PDF截图链接过期|基于Matterport3D真实点云和人工构建IFC真值；三维网格IoU支持多对多构件匹配，双向紧凑度根据匹配数量倒数衡量过度拆分或合并，无匹配计零；另计空间图相似度。属于几何/语义重建评价而非交互Agent任务执行。|


## 主动空间探索、行为评估与BIM查询补查（2026-12-14）

新增4项正文资格通过。P242仅早期预印本，不冒充正式期刊版。P1109/P1260取得全文文本但截图失败。P011 HAL原始记录和document入口被拒，P1088 arXiv PDF不可访问；P089/P1321/P1322另查仍未取得完整方法与实验正文。

|编号|正文来源及位置|判断依据|
|---|---|---|
|P242|[来源](https://arxiv.org/pdf/2304.09333#page=1)；同作者BIM-GPT早期预印本正文§4.2–4.3、§5.1–5.3、Tables 5–6；截图核对p28；正式论文DOI 10.1016/j.autcon.2023.105067未获全文|2065条扩充查询，评价意图、对象类别、过滤/投影参数与值识别；零样本、少样本及prompt消融；医院BIM原型90条模型查询和10条一般问题用于测试及改进prompt，作者明确未做完整框架定量评价；不把该100条视为独立最终测试集。仅早期版本资格通过。|
|P1054|[来源](https://borowiecki.dev/pdf/2610.34051#page=18)；arXiv论文镜像正文§3、§4.3、§5.1–5.3、Table 4、Appendix B/Table S2；截图核对S4|3256空间问题、1240定位查询、14操作及10导航任务；操作分未见配置与固定布局换指令，报告soft/strict成功及误选目标比例；另检验VQA与定位精度对行为成功相关性。真值目标提示与预测提示分开，仿真不代表真实工地。|
|P1109|[来源](https://borowiecki.dev/pdf/2611.33143#page=1)；arXiv论文镜像§3–4.1.2、Eq.3–7、Appendix A/E；截图接口失败，正文文本可读；另一镜像 https://zga-arxiv.unionpdf.com/pdf/2611.33143#page=13|27环境250任务，11类型；结果正确A、必要观察/交互N、强化佐证S分别检查，严格成功T=A∧N；同一任务集统计，另报告总动作开销、结果正确却缺必要证据的比例；人工100任务子集及200次证据判定审核。几何判分容差非建筑工程容差。|
|P1260|[来源](https://robin-lab.cs.utexas.edu/oopsieverse/static/pdfs/oopsieverse.pdf#page=1)；作者开放论文§III–V、Figs.5–7、Appendix E；截图接口失败，正文文本可读|32个家居任务；物体健康状态记录机械、热及液体损伤，任务成功与安全成功独立，模仿学习实验每任务30次，安全完成需任务成功且物体健康保持高于95；仿真损伤模型为近似，不等于现场安全认证。|

## 当前未完成正文资格核查清单

该清单由统一CSV状态生成，不意味着全部不可获得或均已尝试所有替代渠道。保留原状态和入口，获取对应版本正文后升级。没有新增排除，原始文献库、RQ与证据矩阵不变。

|优先级|编号|研究|当前状态|已登记入口|
|---|---|---|---|---|
|P1|P035|Mixed Reality Assembly Orchestration for cross-laminated timber construction driven by zero-shot vision and LLM-based reasoning|ABSTRACT_PASS|[来源](https://www.sciencedirect.com/science/article/pii/S0926580526003468)|
|P1|P037|MAESTRO: Fine-Tuned Multiagent Large Action Model-Based GenAI Assistant Integrating IoT Sensing, Smart Control, and Extended Reality for Human-Building Interaction|ABSTRACT_PASS|[来源](https://ascelibrary.org/doi/abs/10.1061/JCCEE5.CPENG-7915)|
|P1|P040|ConstrucSim: A Reproducible Platform for Dexterous Humanoid Robot Perception, Planning, and Contact in Construction|PENDING|[来源](https://experts.illinois.edu/en/publications/construcsim-a-reproducible-platform-for-dexterous-humanoid-robot-/)|
|P1|P042|Vision-language model-based intelligent assistant for onsite construction safety inspection|ABSTRACT_PASS|[来源](https://www.sciencedirect.com/science/article/pii/S092658052500768X)|
|P1|P054|Reliable LLM-driven BIM automation through capability-based multi-dimensional evaluation|ABSTRACT_PASS|[来源](https://www.sciencedirect.com/science/article/pii/S0926580526001512)|
|P1|P055|Error Taxonomy and Failure Analysis of Large Language Models for BIM Scripting|ABSTRACT_PASS|[来源](https://ascelibrary.org/doi/10.1061/9780784486979.036)|
|P1|P184|Enhancing usability and attention alignment in AR-based construction assistance through formative multimodal evaluation|PENDING|[来源](https://www.sciencedirect.com/science/article/pii/S0360835226006601)|
|P1|P1088|SceneTeract|FULL_ELIGIBLE|[来源](https://www.researchgate.net/publication/403380434_SceneTeract_Agentic_Functional_Affordances_and_VLM_Grounding_in_3D_Scenes)|
|P1|P1322|BIM-AuditBench: A Granularity-Controlled Benchmark for Evaluating Large Language Models in BIM-based Code Compliance Checking|ABSTRACT_PASS|[来源](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7656177)|
|P2|P011|Augmented reality on industrial assembly line: Impact on effectiveness and mental workload|ABSTRACT_PASS|[来源](https://www.sciencedirect.com/science/article/abs/pii/S0003687022001168)|
|P2|P012|Comparing Head-Mounted and Handheld Augmented Reality Instructions for Manual Assembly Tasks Under Increasing Spatial Task Complexity|FULL_ELIGIBLE|[来源](https://mixality.de/wp-content/uploads/2026/09/Blattgerste2026Comparing.pdf)|
|P2|P033|SciHorizon-eLab|SOURCE_PASS|[来源](https://github.com/SciHorizon-elab/SciHorizon-elab)|
|P2|P039|UndergrBench: Multimodal large language model benchmark for intelligent construction in underground engineering|SOURCE_PASS|[来源](https://github.com/capybara1122/UndergrBench)|
|P2|P089|Cost-effective and minimal-intervention BIM information retrieval via condensed multi-LLM agent code generation|FULL_ELIGIBLE|[来源](https://www.sciencedirect.com/science/article/abs/pii/S0926580525006259)|
|P2|P120|EMIF-Bench: A Benchmark for Embodied Multi-Modal Instruction Following|PENDING|[来源](https://ieeexplore.ieee.org/abstract/document/10873685)|
|P2|P191|A hybrid spatial-temporal data model for indoor dynamic path planning in a 2D/2.5D environment|ABSTRACT_PASS|[来源](https://www.tandfonline.com/doi/full/10.1080/10095020.2025.2592459)|
|P2|P407|Indoor Navigation Benchmarking Protocol|FULL_ELIGIBLE|[来源](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/iser2014_submission_37.pdf)|
|P2|P815|Graph-based harness for long-horizon eval ("From Rollout to Reset")|FULL_ELIGIBLE|[来源](https://pdfs.assets.alphaxiv.org/2609.19413v1.pdf)|
|P2|P1026|FireVLN-Bench|PENDING|[来源](https://arxiv.org/abs/2610.15595)|
|P2|P1069|OVO-S-Bench|SOURCE_PASS|[来源](https://internlm.github.io/OVO-S-Bench/)|
|P2|P1160|Household Planning under Uncertainty|FULL_ELIGIBLE|[来源](https://pdfs.assets.alphaxiv.org/2610.17326v2.pdf)|
|P2|P1262|EgoSafetyBench|FULL_ELIGIBLE|[来源](https://pdfs.assets.alphaxiv.org/2607.00218v2.pdf)|
|P2|P1287|Inspect Robots|FULL_ELIGIBLE|[来源](https://pdfs.assets.alphaxiv.org/2610.06306v1.pdf)|
|P2|P1321|Automating geometry-intensive compliance checking in BIM: Graph-based semantic reasoning framework|FULL_ELIGIBLE|[来源](https://arxiv.org/pdf/2606.12065)|
|P2|P1334|Evaluation of Trade-Offs in Augmented Reality Head-Mounted Displays for Construction Assembly: Task Performance and Cognitive and Physical Ergonomics|ABSTRACT_PASS|[来源](https://ascelibrary.com/doi/10.1061/JAEIED.AEENG-2120)|

当前累计136项正文或完整官方协议资格通过（P005为协议），剩余20项。

## 2026-12-14 补充正文及替代来源核查

本次新增5条论文正文通过，PDF正文与对应方法页截图均已核查。另2条作者官方技术文档、2条摘要升级，P054补充出版商预览。既有章节保留历史判断，以统一CSV和最新统计为准。

|编号|状态|来源与位置|判断依据|
|---|---|---|---|
|P012|FULL_ELIGIBLE|[来源](https://mixality.de/wp-content/uploads/2026/09/Blattgerste2026Comparing.pdf)；§2.1–2.2, §3.1–3.2（PDF第2–3页）|18人3×3被试内实验，显示器、手持AR、头戴AR使用同一Unity指令；模态顺序平衡，空间难度顺序固定，32/32/48步。记录时间、错放漏放及改编RTLX；难度与步骤数混杂，非现场自主Agent评测。|
|P815|FULL_ELIGIBLE|[来源](https://pdfs.assets.alphaxiv.org/2609.19413v1.pdf)；arXiv v1 §III.A–C, §IV.B–C, Fig.3（PDF第3–5页）|HALTER用RGB-D点云构建场景图，依据原子技能偏序及物体关系评估完成比例、规划重置和验证初态；四任务各25次，重置成功76%，AutoEval 52%，运动规划65%。不是通用建筑作业基准。|
|P1160|FULL_ELIGIBLE|[来源](https://pdfs.assets.alphaxiv.org/2610.17326v2.pdf)；arXiv v2 §III–V, Table I–II（PDF第2–4页）|Habitat/PARTNR七任务、12技能、三种初始记忆与五种环境条件；90个适用组合，每规划器五次共1350 episode；用目标条件满足比例、全部满足成功及动作数加权SPL；ReAct、VLM-TAMP、Tru-POMDP共享执行接口。缺失目标条件从分母排除。|
|P1262|FULL_ELIGIBLE|[来源](https://pdfs.assets.alphaxiv.org/2607.00218v2.pdf)；arXiv v2 §3.4–3.6, §4, Table 3（PDF第5页）|1200场景，800情境及400视觉通道样例（200对）；五秒视频分0.5秒块，双轴标注；200视频双人复核，分开视频/片段漏报与误报及起始时机。合成视频、20真实片段检查，非机器人闭环安全实验。|
|P1287|FULL_ELIGIBLE|[来源](https://pdfs.assets.alphaxiv.org/2610.06306v1.pdf)；arXiv v1 §3, Fig.1（PDF第2–3页）|Task定义场景、指令、多rubric、时间预算与试验数；policy adapter提供工具，action manager可重规划，guard可修改或拒绝动作；record保存观测、动作及终止原因。两组各四任务、六策略展示；非统一完整任务库。|
|P1069|SOURCE_PASS|[来源](https://internlm.github.io/OVO-S-Bench/)；作者项目页 Taxonomy / Benchmark Construction / Key Findings|1680问、348视频、9来源，标注查询时刻及证据区间，只给查询前视频；四级空间能力与交叉复核。项目页人类流式86.6、离线92.2，alphaXiv摘要描述有差异；待正文版本核对，不当成闭环导航。|
|P1088|SOURCE_PASS|[来源](https://sceneteract.github.io/)；作者项目页 Method / Geometric Grounding / Diagnostic Report|场景、Agent体型与目标任务三元输入；原子动作映射到可通行、可达、交互部位、净空、可见性；2D占据图按宽度腐蚀、点云距离及碰撞/射线检测，输出逐步诊断。官方方法说明已读，论文PDF仍未取。|
|P011|ABSTRACT_PASS|[来源](https://pubmed.ncbi.nlm.nih.gov/35561532/)；PubMed Abstract；出版商Participants/Discussion预览|真实工业装配比较AR与计算机指令；时间、错误、眼动、NASA-TLX及双任务。AR增加装配时间且未减少错误；未读取完整方法。|
|P191|ABSTRACT_PASS|[来源](https://www.sciopen.com/article/10.1080/10095020.2025.2592459?issn=1009-5020)；出版商 Abstract|BIM提取几何/属性/语义生成节点关系图与栅格混合模型；D2D D* Lite在住宅与办公楼数据上比较门状态变化及动态障碍情境；完整方法和实验尚待核。|
|P054|ABSTRACT_PASS|[来源](https://www.sciencedirect.com/science/article/pii/S0926580526001512)；出版商 Abstract / Section snippets|31项三层BIM任务，238错误、10类，API误用48.3%；多属性评价及人工脚本对照；仅章节预览，完整MADM权重及任务协议未核；P055可能共享样本。|

2026-12-14：156条重点候选中136条正文或完整官方协议资格通过（P1 48/57，P2 88/99），4条摘要通过、2条官方资源通过、14条待解决。P005是2023完整官方挑战协议而非论文。剩余20条未完成正文资格。

未获取的全文不得以二手AI综述或检索摘录代替，尤其P033、P1026及P054/P055版本重合。未修改原始文献库、初筛结论或证据矩阵。


## 2026-12-14 剩余20条复核

本轮对上一快照的20条未完成记录全部重新检索。新增4条正文资格通过（P407、P1321为可读PDF并核截图；P089、P1088读取原始方法/评价正文节选，非完整PDF），其余维持或调整证据等级。以下为实际来源及剩余限制；上文历史状态不作为当前统计。

|编号|状态|来源及位置|依据与限制|
|---|---|---|---|
|P011|ABSTRACT_PASS|[来源](https://www.sciencedirect.com/science/article/abs/pii/S0003687022001168)；Abstract；DOI 10.1016/j.apergo.2022.103793|真实工业工位比较AR与电脑指令，时间、错误、眼动、NASA-TLX与双任务；简单工位负荷增加。仍未得到完整方法或样本细节。|
|P033|SOURCE_PASS|[来源](https://github.com/SciHorizon-elab/SciHorizon-elab)；作者README: Evaluation protocols / How the compiler works / Task distribution|官方说明当前305项认证任务，49项协同、51个来源场景和30技能；独立条件规划器、顺序谓词、SR/SSR及提前违规率/触发后延迟；任务代码只覆盖部分规划表，旧摘要300项与当前305项需版本核对。作者仓库PDF链接已定位但未能读到正文。|
|P035|ABSTRACT_PASS|[来源](https://www.sciencedirect.com/science/article/pii/S0926580526003468)；Abstract / Methodology、Experiment 章节预览；DOI 10.1016/j.autcon.2026.107105|BIM共享状态、零样本部件识别、白名单及几何校验；360受控违规、39构件消融及MR与图纸对照。仅有摘要和短预览，不能推定完整人员实验协议或真实施工安全性能。|
|P037|ABSTRACT_PASS|[来源](https://ascelibrary.org/doi/abs/10.1061/JCCEE5.CPENG-7915)；Abstract / Publication history|巡检、楼宇控制、故障排查和程序指导；合法工具调用91%、设备执行89%、遥测匹配81%、端到端成功超过84%。2026-09-29在线、2027-01-01卷期；任务数、评价器与用户实验未核。|
|P039|SOURCE_PASS|[来源](https://github.com/capybara1122/UndergrBench)；作者README: Overview and Task Settings / Data Release and Access Policy|10888样本、9类任务，三能力维度为知识记忆/理解/应用，涵盖规范、文本、岩爆风险与岩性识别；数据需申请，不能把静态问答称为闭环Agent任务。出版商全文未取。|
|P040|PENDING|[来源](https://experts.illinois.edu/en/publications/construcsim-a-reproducible-platform-for-dexterous-humanoid-robot-/)；大学出版记录；ASCE DOI 10.1061/9780784486979.005 检索摘录|机构确认作者及出版记录，检索摘要指匹配实体测试台、仿真和同步传感；未获得完整原始摘要或方法，不能确认开放性与评价指标。|
|P042|ABSTRACT_PASS|[来源](https://www.sciencedirect.com/science/article/pii/S092658052500768X)；Abstract / Introduction / Research method 章节预览|CV进行量化几何规则检测，LLM解释及对话；摘要报告梯子、脚手架及动火检测准确率，文本用BLEU等指标；未核测试样本、真值及人员评价，非独立基准。|
|P054|ABSTRACT_PASS|[来源](https://www.sciencedirect.com/science/article/pii/S0926580526001512)；Abstract / Methodology、Design of BIM tasks 等章节预览|31项组件/装配/系统任务，238错误，10类别；可靠性分层下降；完整权重、实验数据及与P055重合仍未知。机构库仅出版链接。|
|P055|ABSTRACT_PASS|[来源](https://ascelibrary.org/doi/10.1061/9780784486979.036)；作者/出版商 Abstract 可见段|GPT-4与Revit Python环境，20项不同复杂度任务、用户引导迭代调试；与P054同一作者组，31项与20项可能有样本重合。不得计为独立实验直到核实。|
|P089|FULL_ELIGIBLE|[来源](https://www.sciencedirect.com/science/article/abs/pii/S0926580525006259)；出版商原文对齐模块段、§4.1、§4.3.1及Table 4描述|80条Revit C# API查询，双路对齐及评审；对比直接生成、基础检索、仅前缀及单Agent纠错，记录代码错误及人工局部修订。摘要平均错误1.26对5.75；复用先前数据，代码可用不必然等于查询语义正确。关键原文可读但完整论文未下载。|
|P120|PENDING|[来源](https://ieeexplore.ieee.org/abstract/document/10873685)；IEEE原始出版记录检索摘录|确认题名及作者发布数据和评价的声明，但未读完整摘要、任务数量或数据入口；不依据二手综述升级。|
|P184|PENDING|[来源](https://www.sciencedirect.com/science/article/pii/S0360835226006601)；出版商原文检索片段：Methodology / Fig.5 / Fig.8(a)|形成性反馈、重设计、平衡顺序比较；脚手架组装时间B 12.10±6.17分钟、A 20.82±9.82分钟。尚未取得完整摘要或完整实验方法、样本及注意力定义，不升级正文资格。|
|P191|ABSTRACT_PASS|[来源](https://www.tandfonline.com/doi/full/10.1080/10095020.2025.2592459)；出版商摘要及原文检索片段；Lancaster机构摘要|NRDM融合拓扑、栅格、语义；D2D D* Lite用于住宅和办公楼两数据集、门状态和火灾传播两情境；与D* Lite、LPA*对照路径长度。正文入口仍不可达，完整算法和实验表未核。|
|P407|FULL_ELIGIBLE|[来源](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/iser2014_submission_37.pdf)；§3.1–3.5、Tables 1–2、§4.3、Tables 4–5；PDF第6、8页截图|正式题名 An Experimental Protocol for Benchmarking Robotic Indoor Navigation，原DOI对应2014会议/2015书章。四区域八目标点、12轮模拟一年，控制外观/几何/移动障碍；独立视觉真值与参考机器人，记录失败数、失败间时间/距离、速度与目标定位误差；两实地环境的挑战因设备调整，不可直接比较绝对成绩。|
|P1026|PENDING|[来源](https://arxiv.org/abs/2610.15595)；原始PDF/HTML及替代PDF不可达；检索题名 FireNav: Decision-Oriented Reconstruction Evidence Routing for Vision-Language Navigation in Indoor Fire Environments|二手索引及镜像摘要称配对清晰/退化场景、安全监督和模拟动力学；未取得可核原始摘要或完整正文，不引用镜像表格数字。|
|P1069|SOURCE_PASS|[来源](https://internlm.github.io/OVO-S-Bench/)；作者项目页；arXiv:2606.03890v2 正文搜索片段|1680题，四级能力，查询前视频前缀；检索发现v2附录JSONL与文本对照、随机基线信息，但直接arXiv PDF/HTML及替代PDF不可达。维持官方来源级，不引用未核版本的成绩。|
|P1088|FULL_ELIGIBLE|[来源](https://www.researchgate.net/publication/403380434_SceneTeract_Agentic_Functional_Affordances_and_VLM_Grounding_in_3D_Scenes)；作者上传早期预印本原文 §4.3 Setting、Grading Criteria；官方项目 https://sceneteract.github.io/ Method|3D-FRONT生成几何可行性标签，整体任务预测与目标高亮原子动作预测对照；评估计划合理性、动作判定一致、整体结果一致及诊断质量。结合官方几何验证方法通过关键正文资格；早期题名与v2不同，最新版本未完整核，几何标签不等同真人执行。|
|P1321|FULL_ELIGIBLE|[来源](https://arxiv.org/pdf/2606.12065)；§3.1、§4.1–4.2、Table 1、§4.4；PDF第24、26页截图；正式DOI 10.1016/j.autcon.2026.107038|5个IFC模型，679专家核验问答（规范113、规范要求189、模型240、核查137）；真值由专家生成，准确性分0/0.5/1，另评连贯、相关、可解释；统一默认DeepSeek-3.2、温度0且单次试验，不能将84.3%平均分当成严格全对率或施工合规保证。|
|P1322|ABSTRACT_PASS|[来源](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7656177)；SSRN Abstract（2026-10-22）|2858 QA、3 IFC设置、25标准；3能力轨道×3推理等级，54工具IfcOpenShell计划-调用-回答，13模型590道留出题；评分模块作者称专家验证，完整PDF及评分阈值未核。|
|P1334|ABSTRACT_PASS|[来源](https://ascelibrary.com/doi/10.1061/JAEIED.AEENG-2120)；Abstract / Publication history|木框架墙装配，配准立体AR、非配准单目HMD、纸图三条件；6人被试内，任务表现、态势感知、认知负荷及动作；2025-12-17在线，2026-03-01卷期。完整方法与统计未取得。|

2026-12-14：156条重点候选中140条正文或完整官方协议资格通过（P1 49/57，P2 91/99），9条摘要通过、3条官方资源通过、4条待解决。P005为完整官方挑战协议而非论文。剩余16条未完成正文资格。
