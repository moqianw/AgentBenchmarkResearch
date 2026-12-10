# 重点文献资格筛选（当前统一记录）

2026-12-10。固定156条P1/P2候选。FULL_ELIGIBLE指已读足够的正文方法、评价协议或实验段，符合RQ；不是全篇精读或复现。ABSTRACT_PASS、SOURCE_PASS仍需进一步核正文；PENDING为尝试访问或既有版本问题未解决；NOT_CHECKED为尚未进行本阶段原始来源核查。既有初筛不变。

|状态|P1|P2|合计|
|---|---:|---:|---:|
|FULL_ELIGIBLE|23|3|26|
|ABSTRACT_PASS|16|36|52|
|SOURCE_PASS|9|0|9|
|PENDING|9|5|14|
|NOT_CHECKED|0|55|55|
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

## 未完成事项

P1仍有34条未通过正文资格核查；其中9条待解决。此次额外尝试P001/P002/P009/P015/P098/P1088等全文入口失败，沿用原状态，不能据此排除。P2 55条未逐项访问；5条入口受阻；其余摘要通过尚需全文。所有156条保留；不新增排除、不修改原始1439条库、101问及已有证据矩阵。历史P007数据小时数需在证据提取时按版本修正。其他341条CORE、701条SUPPORT、223条REVIEW仍未完成资格筛选。未执行独立第二评审者核查、代码或数据复现。
